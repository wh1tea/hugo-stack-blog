---
title: "Win+V Copies but Will Not Paste: Diagnosis and Fix"
slug: win-v-paste-not-working
date: 2026-11-11T00:30:00+08:00
description: Win+V lists the history and the item does reach the clipboard, yet nothing is pasted — confirm whether the panel issues a paste at all, then re-register the input experience package to fix it.
tags:
  - troubleshooting
  - clipboard
  - shortcut
categories:
  - windows
---

`Win+V` opens the history and lets you select an entry, and the selected item really does land on the clipboard, but clicking it or pressing Enter does not deliver it to the caret — you still have to press `Ctrl+V` afterwards. This is not a permissions problem or third-party interference: Windows "input experience" — the system component behind the `Win+.` emoji panel and the `Win+V` clipboard panel — never issues the paste action.

Three self-checks: the package version, the clipboard history setting, and reading the current clipboard with `Get-Clipboard`. Then count simulated keystrokes with a script to separate "never issued" from "issued and intercepted", and finally re-register the input experience package. The whole procedure was verified once on a Windows 11 26H2 machine (`build 26300.9818`).

**Selecting an entry in `Win+V` should normally do two things automatically: ① write the content to the clipboard; ② simulate a `Ctrl+V` for you. In this failure step ① succeeds and step ② never happens.**

## The problem

```powershell
# Version of the package behind the Win+V panel
# Healthy looks like 1000.26100.x
(Get-AppxPackage MicrosoftWindows.Client.CBS).Version
# Clipboard history switch for the current user
# Healthy output contains EnableClipboardHistory : 1
Get-ItemProperty 'HKCU:\Software\Microsoft\Clipboard' -Name EnableClipboardHistory
# Read the text currently on the clipboard
Get-Clipboard
```

| Observation                         | Healthy value       | Meaning                                                    |
| :---------------------------------- | :------------------ | :--------------------------------------------------------- |
| Package version                     | Like `1000.26100.x` | This is the package the `Win+V` panel lives in            |
| `EnableClipboardHistory`            | `1`                 | Clipboard history switch; if `0`, turn it on under the path below |
| `Get-Clipboard` after selecting an item | Returns that item | The copy step is fine                                      |

```text
Win+I > System > Clipboard > Clipboard history
```

The symptom is that `Win+V` lists the history, but clicking an entry or pressing Enter leaves the caret with nothing.

## The cause

The panel does not take focus: after `Win+V` the foreground window stays as it was, and the keystrokes are consumed by a keyboard hook it installs temporarily (a low-level keyboard hook — a program that receives key events before they reach the target window, which a script can therefore count). On selecting an entry it is supposed to do two things — write the content to the clipboard and simulate a `Ctrl+V` — and measured in practice the second one does not happen.

Two terms first:

- `TextInputHost.exe`: the host process of Windows input experience; the panels you see after `Win+.` or `Win+V` are rendered by it.
- Feature experience pack (`MicrosoftWindows.Client.CBS`): a component package distributed with system updates that contains the input experience code, versioned like `1000.26100.x`. `(Get-AppxPackage MicrosoftWindows.Client.CBS).Version` looks it up.

Getting this far depends on counting keyboard hook events.

## Diagnosis: does the panel issue any keystroke?

Press `Win+.` and pick an emoji, then see whether it can be inserted into the same input box. If it can, the simulated-keystroke channel of input experience works and the problem is confined to the paste step; if the emoji will not insert either, the component as a whole is broken, and after re-registering you also need to run a system file check.

Then a scripted control: the criterion is the `LLKHF_INJECTED` flag in the keyboard hook event, which marks whether a keystroke was pressed by a human or simulated by a program. Save this as `probe.ps1` and run it for 60 seconds, pressing `Win+V` and clicking one history entry during the run:

```powershell
param([int]$Seconds = 60)
Add-Type -AssemblyName System.Windows.Forms
Add-Type @"
using System;
using System.Runtime.InteropServices;
public class KbdProbe {
  const int WH_KEYBOARD_LL = 13;
  delegate IntPtr Proc(int n, IntPtr w, IntPtr l);
  [StructLayout(LayoutKind.Sequential)] struct K { public uint vk, scan, flags, time; public IntPtr extra; }
  [DllImport("user32.dll")] static extern IntPtr SetWindowsHookEx(int id, Proc p, IntPtr m, uint t);
  [DllImport("user32.dll")] static extern bool UnhookWindowsHookEx(IntPtr h);
  [DllImport("user32.dll")] static extern IntPtr CallNextHookEx(IntPtr h, int n, IntPtr w, IntPtr l);
  static Proc _p = Call; static IntPtr _h;
  public static int Injected, Real;
  static IntPtr Call(int n, IntPtr w, IntPtr l) {
    if (n >= 0) {
      var k = (K)Marshal.PtrToStructure(l, typeof(K));
      if ((k.flags & 0x10) != 0) Injected++; else Real++;
    }
    return CallNextHookEx(_h, n, w, l);
  }
  public static void Hook() { if (_h != IntPtr.Zero) UnhookWindowsHookEx(_h); _h = SetWindowsHookEx(WH_KEYBOARD_LL, _p, IntPtr.Zero, 0); }
  public static void Unhook() { if (_h != IntPtr.Zero) { UnhookWindowsHookEx(_h); _h = IntPtr.Zero; } }
}
"@
$end = (Get-Date).AddSeconds($Seconds)
[KbdProbe]::Hook()
while ((Get-Date) -lt $end) {
  [KbdProbe]::Hook()
  [System.Windows.Forms.Application]::DoEvents()
  Start-Sleep -Milliseconds 800
}
[KbdProbe]::Unhook()
"real={0} injected={1}" -f [KbdProbe]::Real, [KbdProbe]::Injected
```

| Output                    | Meaning                                            | Next step                                     |
| :------------------------ | :------------------------------------------------- | :-------------------------------------------- |
| `injected=0`, `real` non-zero | The panel issued no simulated keystroke at all | Fix it with the steps under "What to do"      |
| `injected` above 0        | The keystroke went out but was swallowed            | Look for third-party keyboard hooks and security software; this is not the failure path here |

Re-hooking every 0.8 seconds is the crux of this script: low-level keyboard hooks queue in installation order and **the most recently installed sits at the head of the chain**, so the panel installs its own hook when it opens — without re-hooking you sit behind it and never see the keystrokes it emits.

## What to do

Run this in Windows PowerShell (administrator):

```powershell
# 1. Find the clipboard history service for the current user, usually named like cbdhsvc_xxxx
$svc = Get-Service 'cbdhsvc_*' | Select-Object -First 1

# 2. Force a restart of that service
Restart-Service -Name $svc.Name -Force

# 3. End the input experience host process; the system starts it again automatically
Get-Process TextInputHost -ErrorAction SilentlyContinue | Stop-Process -Force

# 4. Find the feature experience pack MicrosoftWindows.Client.CBS
$cbs = Get-AppxPackage MicrosoftWindows.Client.CBS

# 5. Re-register it using AppxManifest.xml from the package install directory
#    Nothing is downloaded or deleted; -DisableDevelopmentMode registers in non-developer mode
Add-AppxPackage -Register (Join-Path $cbs.InstallLocation 'AppxManifest.xml') -DisableDevelopmentMode
```

Then **reboot**. The three things are: restart the clipboard user service, end the input experience process, and re-register the feature experience pack (rebuilding its registration state).

Restarting only Explorer (`explorer.exe`) or `TextInputHost.exe` is not enough — both were restarted individually during the failure and nothing changed; it only recovered after the re-registration plus a reboot.

## Verifying

After the reboot press `Win+V` and click a history entry; the content should appear at the caret directly. Press Enter once more to confirm. Both behaving means it is fixed.

## When it will not fix

Run a system file check first:

```powershell
# System File Checker: scan for and repair system files
sfc /scannow
```

If that does not help either, consider an in-place repair install, which keeps your files and installed apps:

```text
Settings > System > Recovery > Fix problems using Windows Update > Reinstall now
```

If you cannot wait for the diagnosis, use a third-party clipboard manager (Ditto, CopyQ); they paste through their own simulated keystrokes and do not depend on input experience. The same symptom is reported on Microsoft Q&A, but the usual Windows catch-all of `sfc`, `DISM` and re-registering every app package does not always cure it[^1].

## Conclusion

For panel failures, separate "the action was never issued" from "it was issued and then intercepted": when the hook counter shows `injected=0` and emoji injection from the same component works, the component's state is essentially pinned down, and re-registering that package does more than adjusting settings one at a time.

## References

- [Win key dead: check whether it is locked first](win-key-locked.md): another input failure with the same shape
- [Windows 11 efficient operations and shortcuts guide](win11-efficient-operations-guide.md): other clipboard-related shortcuts

[^1]: [Microsoft Q&A report on Win+V paste failure](https://learn.microsoft.com/zh-hk/answers/questions/3943900/win10-win-v?orderby=oldest&page=1)

## Attachment: fix-clipboard-paste.ps1

```powershell
# requires -Version 5.1
<#
  Repair script for the Win+V clipboard panel copying but not pasting
  Must be run in an [administrator] PowerShell

  Usage:
    powershell -NoProfile -ExecutionPolicy Bypass -File .\fix-clipboard-paste.ps1
    powershell -NoProfile -ExecutionPolicy Bypass -File .\fix-clipboard-paste.ps1 -SkipHealth   # skip DISM/SFC
#>
[CmdletBinding()]
param([switch]$SkipHealth)

$ErrorActionPreference = 'Continue'
function Step($t) { Write-Host "`n=== $t ===" -ForegroundColor Cyan }

$isAdmin = ([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()
).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
if (-not $isAdmin) {
  Write-Host "Administrator rights required: rerun this script in an administrator terminal." -ForegroundColor Red
  exit 1
}

Step "0/5 System info"
$cv = Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion'
"Version: {0} build {1}.{2}" -f $cv.DisplayVersion, $cv.CurrentBuild, $cv.UBR
$cbs = Get-AppxPackage -Name MicrosoftWindows.Client.CBS
"Windows feature experience pack (CBS): {0}" -f $(if ($cbs) { $cbs.Version } else { "not found" })

Step "1/5 Restart the Clipboard User Service"
$svc = Get-Service 'cbdhsvc_*' | Select-Object -First 1
if ($svc) {
  "Service: {0}" -f $svc.Name
  Restart-Service -Name $svc.Name -Force
  Start-Sleep -Seconds 2
  "Status: {0}" -f (Get-Service $svc.Name).Status
}

Step "2/5 End the TextInputHost process"
Get-Process -Name TextInputHost -ErrorAction SilentlyContinue | ForEach-Object {
  "Ending pid {0}" -f $_.Id
  Stop-Process -Id $_.Id -Force
}
Start-Sleep -Seconds 2

Step "3/5 Re-register the Windows feature experience pack"
if ($cbs) {
  $manifest = Join-Path $cbs.InstallLocation 'AppxManifest.xml'
  if (Test-Path $manifest) {
    "Registering: {0}" -f $manifest
    Add-AppxPackage -Register $manifest -DisableDevelopmentMode -ErrorAction Continue
  } else {
    "AppxManifest.xml not found, skipping"
  }
}

Step "4/5 Reset the app settings of input experience (settings.dat)"
$settings = Join-Path $env:LOCALAPPDATA 'Packages\MicrosoftWindows.Client.CBS_cw5n1h2txyewy\Settings\settings.dat'
if (Test-Path $settings) {
  $bak = "$settings.bak-$(Get-Date -Format yyyyMMddHHmmss)"
  try {
    Rename-Item -LiteralPath $settings -NewName (Split-Path $bak -Leaf) -Force -ErrorAction Stop
    "Backed up as: {0}" -f $bak
  } catch {
    "Rename failed (process still holding it?): {0}" -f $_.Exception.Message
  }
} else {
  "settings.dat not found, skipping"
}

if (-not $SkipHealth) {
  Step "5/5 System component health check (DISM + SFC, 10-30 minutes, Ctrl+C to skip)"
  Write-Host ">> DISM /Online /Cleanup-Image /RestoreHealth" -ForegroundColor Yellow
  DISM.exe /Online /Cleanup-Image /RestoreHealth
  Write-Host ">> sfc /scannow" -ForegroundColor Yellow
  sfc.exe /scannow
} else {
  Step "5/5 DISM/SFC skipped"
}

Write-Host "`nAll steps finished. Please [reboot], then test: input box → Win+V → click or Enter on a history entry." -ForegroundColor Green
Write-Host "If it still copies without pasting, this is a defect in the input experience component of this Windows build and the next step is an in-place repair install (files and apps preserved)." -ForegroundColor Yellow
```
