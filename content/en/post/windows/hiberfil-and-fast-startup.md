---
title: "hiberfil.sys and Fast Startup: why shut down is not really off"
slug: hiberfil-and-fast-startup
date: 2026-11-28
description: What lives in C:\hiberfil.sys, how Fast Startup serialises the kernel session and reads it back, and why that makes NTFS volumes read-only on dual-boot machines, keeps driver updates from taking effect, and eats C-drive space — with the powercfg commands and how to verify each claim.
tags:
  - windows
  - hibernation
  - fast-startup
  - dual-boot
  - power-management
categories:
  - windows
---

On a Windows install with Fast Startup enabled, clicking "Shut down" does not destroy the kernel session — it is serialised into `C:\hiberfil.sys` and loaded back on the next boot. This post covers what that file holds, which operations bypass it, and why developers run into read-only NTFS volumes and driver updates that never take effect.

## What is inside hiberfil.sys

`C:\hiberfil.sys` is the hibernation image, written only on the Hibernate and Fast Startup paths, and its job is to persist memory state across a power cycle. It is a hidden system file; Explorer will not show it and you cannot delete it by hand.

Its size is not set directly, but through a percentage:

| Parameter | Effect | Constraint |
| :--- | :--- | :--- |
| `powercfg /h /size <n>` | Cap the file as a percentage of physical memory | `powercfg /h /?` states the default cannot go below 40; the Learn docs say 50 |
| `powercfg /h /type reduced\|full` | Reduced or full image | A reduced image only supports hiberboot |
| `powercfg /h off` | Disable hibernation and release the file | Fast Startup stops working with it |

Actual size tracks memory size and system configuration, and starts at several GB in practice. To check whether the file exists on the current machine (elevated terminal):

```powershell
Get-Item C:\hiberfil.sys -Force | Select-Object Length
```

## Shut down, restart, hibernate: three different paths

| Operation | User session | Kernel session | Writes hiberfil.sys |
| :--- | :--- | :--- | :--- |
| Hibernate | Kept | Kept | Yes |
| Shut down (Fast Startup on) | Logged off | Kept until next boot | Yes |
| Restart | Logged off | Rebuilt | No |

### Fast Startup is "log off, then hibernate the kernel"

On shutdown, Windows first logs off every user session — application processes all terminate — then serialises the **kernel session and hardware driver state** into `hiberfil.sys` and cuts power. The next boot skips hardware initialisation and driver enumeration and loads the image straight back into RAM. Only the kernel-side state is in that file; user processes were already gone before the write.

That is what separates it from hibernate: hibernate persists the whole memory image, so open windows come back where they were. Fast Startup keeps the kernel only; user space always starts over.

Drivers can tell the two resume paths apart: the `Power` member of the system set-power IRP (`IRP_MN_SET_POWER`) states whether this is a fast startup or a wake from hibernation[^1].

### Restart discards all of it

A restart bypasses Fast Startup entirely and runs the full cold boot: new kernel session, devices enumerated again, drivers reloaded. That is the substantive difference from "shut down", and every troubleshooting tip below rests on it.

## Three consequences for developers

### Stale kernel state keeps updates from taking effect

Use "shut down" only, and the kernel memory and driver state stay the ones from the last real boot. Install an update, upgrade a GPU driver, change a kernel-related registry value, then shut down and power on — the change may never reach the running kernel, and the symptom is "it says it installed but the old version is still there". The only way to tell is to restart and see whether the symptom disappears.

### NTFS volumes go read-only on dual-boot systems

Fast Startup leaves the NTFS volume marked as hibernated (dirty), and metadata may still have unwritten changes. Seeing that state, Linux refuses a read-write mount and forces read-only — that is exactly what `mount.ntfs-3g` does, unless you pass `remove_hiberfile`, which throws the hibernation file away and loses any unsaved Windows session with it[^2].

The fix belongs on the Windows side: disable Fast Startup or hibernation, then shut down properly, rather than forcing a read-only mount from Linux.

### SSD wear and boot time are both overstated

- **Write wear**: RAM loses its contents on power loss anyway, so there is no extra write there; a few GB per shutdown is negligible against a modern SSD's TBW rating.
- **Boot gain**: skipping kernel and driver initialisation is noticeable on spinning disks and older machines; on NVMe the difference is usually a few seconds.

So keep it or not depending on which side you care about. On a development machine, "clean state" usually wins.

## Managing it with powercfg

Every command below needs an elevated terminal.

### See the current state first

```powershell
powercfg /a
```

The output lists available and unavailable sleep states with the reason for each. Excerpt from a 32 GB development machine with hibernation already off:

```text
The following sleep states are available on this system:
    Standby (S3)

The following sleep states are not available on this system:
    Hibernate
        Hibernation has not been enabled.

    Fast Startup
        Hibernation is not available.
```

The line that matters is the reason on `Fast Startup`: "Hibernation is not available". Fast Startup depends on hibernation, so turning hibernation off disables it as a side effect.

### Turn hibernation off and reclaim the space

```powershell
# Disables hibernation and Fast Startup; Windows reclaims the space held by C:\hiberfil.sys
powercfg /h off
```

### Keep Fast Startup only

```powershell
# Hand size control back to the OS first, then switch to a reduced image
powercfg /h /size 0
powercfg /h /type reduced
```

`/type reduced` produces a reduced hibernation file. Microsoft's documentation says it only supports hiberboot — enough for Fast Startup, not enough for full hibernate. You must let the OS manage the default size (`/size 0`) before switching the type, otherwise the file still counts as a full image.

### Restore the default

```powershell
powercfg /h on
```

### The same switch in the GUI

`control` → Power Options → Choose what the power buttons do → Change settings that are currently unavailable; the "Turn on fast startup" checkbox at the bottom is the same setting. Once hibernation is off, the checkbox disappears or greys out.

## Two details that trip people up

**The `/size` floor has two published values**: `powercfg /h /?` says 40, the Learn documentation says 50[^3]. Do not treat 40 as guaranteed when scripting.

**`HiberbootEnabled` can disagree with reality**: this registry value records that the option is ticked, but it only takes effect while hibernation is available. After hibernation is disabled it can still read `1`:

```powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager\Power' |
    Select-Object HiberbootEnabled
```

A `1` here does not mean Fast Startup is running. The `Fast Startup` line in `powercfg /a` is the verdict.

## Wrap-up

Fast Startup trades kernel state consistency for a few seconds of boot time. On a development machine, `powercfg /h off` is the sane default: several GB back on the system drive, and every restart gives you a clean kernel. `powercfg /h on` restores the previous behaviour when you want it.

[^1]: [Microsoft Learn - Distinguishing Fast Startup from Wake-from-Hibernation](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/distinguishing-fast-startup-from-wake-from-hibernation)

[^2]: [mount.ntfs-3g(8) manual page](https://man.archlinux.org/man/mount.ntfs-3g.8)

[^3]: [Microsoft Learn - Powercfg command-line options](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/powercfg-command-line-options)