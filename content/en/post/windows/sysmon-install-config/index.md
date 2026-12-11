---
title: Installing and Configuring Sysmon End to End
slug: sysmon-install-config
date: 2026-11-15T07:03:00+08:00
description: Getting Sysmon running from scratch — the standalone and Win11 built-in routes, loading the SwiftOnSecurity config file, and three pieces of evidence that confirm the config really took effect.
tags:
  - sysmon
  - windows
  - security
  - event-log
categories:
  - windows
---

When Sysmon shows no network or DNS events after installation, the install is usually not the problem: it has two halves, a service and a config. The service does the collecting, the XML config decides the scope, and the default config covers process creation only.

By the end you can tell whether the machine is running the standalone or the Win11 built-in build, and whether the config is actually in force.

## Three checks before installing

Administrator rights, no leftover install, matching architecture. The standalone and Win11 built-in builds are mutually exclusive, so first confirm what is already on the machine:

```powershell
# 1. Elevation: an unelevated terminal prints False even when the account is in Administrators
$id = [Security.Principal.WindowsIdentity]::GetCurrent()
([Security.Principal.WindowsPrincipal]$id).IsInRole('Administrator')
# 2. Existing install
Get-Service *sysmon* -ErrorAction SilentlyContinue
# 3. Architecture
$env:PROCESSOR_ARCHITECTURE   # AMD64 / ARM64 / x86
```

Do not use `whoami /groups | findstr "S-1-5-32-544"` to test elevation: an unelevated administrator account also matches the `Group used for deny only` line, so it looks like a pass while installing or switching configs still tells you to run as administrator.

Uninstall any leftover first — the two routes use different commands:

```powershell
.\Sysmon64.exe -u    # standalone
sysmon -u            # built-in
```

## Standalone build

[Download](https://learn.microsoft.com/zh-cn/sysinternals/downloads/sysmon) the zip from the Sysinternals site and extract it; the three executables are split by architecture:

| File            | Architecture | Used on     |
| :-------------- | :----------- | :---------- |
| `Sysmon.exe`    | x86          | 32-bit systems |
| `Sysmon64.exe`  | x64          | 64-bit systems |
| `Sysmon64a.exe` | ARM64        | ARM64 devices |

Open an **administrator** terminal in that directory:

```powershell
.\Sysmon64.exe -accepteula -i                        # default config
.\Sysmon64.exe -accepteula -i .\sysmonconfig.xml     # install straight into a config
```

`-accepteula` accepts the licence automatically; without it the installer stops and waits for confirmation. A successful install prints six lines — the service and the driver are each installed once and started once:

```text
Sysmon64 installed.
SysmonDrv installed.
Starting SysmonDrv.
SysmonDrv started.
Starting Sysmon64..
Sysmon64 started.
```

The driver is boot-start: it loads at boot before the filesystem is ready, which is how process activity from before the service starts gets recorded. Its image path is written as `\SystemRoot\SysmonDrv.sys`, so the file lands in the system root rather than in `System32\drivers`:

```powershell
sc.exe qc SysmonDrv
```

In the output `START_TYPE` is `0 BOOT_START`, and `BINARY_PATH_NAME` gives the location the driver file actually landed in.

## Win11 built-in build

Windows 11 ships Sysmon as an optional feature; once enabled, the program is maintained through system updates. Two lines in an administrator terminal:

```powershell
Enable-WindowsOptionalFeature -Online -FeatureName Sysmon
sysmon -i
```

The install event for the built-in build carries `-i` alone on the command line and needs no `-accepteula`, since the licence comes with the system; the config is simply loaded afterwards. The two routes are mutually exclusive — installing the built-in build takes over the standalone build's service and driver:

| Item            | Standalone build            | Win11 built-in build       |
| :-------------- | :-------------------------- | :------------------------- |
| Binary          | `Sysmon64.exe` in the extracted directory | System `System32` directory |
| Service name    | `Sysmon64`                  | `Sysmon`                   |
| Driver location | Root of the system drive    | `System32\drivers` directory |
| Version at time of writing | 15.22 (tracks the Sysinternals site) | 10.0.26100.x (tracks system updates) |

Check what landed by service name and driver file:

```powershell
Get-Service *sysmon*                                  # Sysmon64 / Sysmon
Test-Path C:\Windows\SysmonDrv.sys                    # standalone driver
Test-Path C:\Windows\System32\drivers\sysmondrv.sys   # built-in driver
```

## The config: SwiftOnSecurity

The community de facto standard is the single-file config maintained by SwiftOnSecurity, usable out of the box[^1]. Loading it does not require reinstalling the service:

```powershell
Invoke-WebRequest -Uri https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml -OutFile .\sysmonconfig.xml
sysmon -c .\sysmonconfig.xml             # built-in
.\Sysmon64.exe -c .\sysmonconfig.xml     # standalone
sysmon -s | Select-Object -First 1       # built-in; for standalone use .\Sysmon64.exe -s
```

It is normal for the schema version the config declares to differ from the one the program supports: this config says `4.50` while the manifest listed by `sysmon -s` is `4.91`, and it still prints `Configuration file validated.` and `Configuration updated.` after loading.

What the config buys you is coverage: on the same machine, measured in practice, the earliest 9 events under the default config carried only IDs `1`, `4`, `5` and `16` (process create, process terminate, config change); after switching to this config, IDs `3`, `11` and `22` appeared (network connect, file create, DNS query).

## Confirming the config is in force

Events in the log do not mean the config you wanted is the one in use.

Step one, look at the config change event `ID 16`: its `Configuration` field is the path written at load time and `ConfigurationFileHash` is the file's hash. Press `Win+R`, type `eventvwr` and press Enter, then open in **Event Viewer**:

```text
Event Viewer → Applications and Services Logs → Microsoft → Windows → Sysmon → Operational
"Filter Current Log" on the right → set Event ID to 16
```

![Sysmon provider under Applications and Services Logs in Event Viewer](eventvwr.png)

Step two, compare the hash against the file on disk. The value in the event carries a `SHA256=` prefix and upper-case letters, while `Get-FileHash` output has no prefix — strip it before comparing:

```powershell
Get-FileHash .\sysmonconfig.xml -Algorithm SHA256
```

When the two match, the file in force is that one.

Step three, look at the `RuleName` field: the community config gives its key rules names and writes the rule name when one fires (measured in practice: `T1099`, `InvDB`, `Usermode`); the default config has no rule names and the field is always `-`. A value other than `-` means rules really are matching, not merely that the service is running.

The IDs you will see most in the log:

| ID   | Event          | When it appears                    |
| :--- | :------------- | :--------------------------------- |
| `1`  | ProcessCreate  | A program starts                   |
| `3`  | NetworkConnect | A process opens or accepts a TCP/UDP connection |
| `5`  | Process terminate | A process exits                 |
| `11` | File create    | A file is created or overwritten   |
| `16` | Config change  | A config is loaded or refreshed    |
| `22` | DNS query      | A process resolves a domain name   |

`Attempted to perform an unauthorized operation.` when reading the log means insufficient permissions: add the account to the built-in `Event Log Readers` group (read-only access) and reopen the terminal.

```powershell
net localgroup "Event Log Readers" $env:USERNAME /add
```

## Day-to-day maintenance

| Command            | Effect                            |
| :----------------- | :-------------------------------- |
| `sysmon -c`        | Print the config currently in force |
| `sysmon -c <file>` | Switch config without reinstalling the service |
| `sysmon -c --`     | Restore the default config        |
| `sysmon -u`        | Uninstall the service and driver  |
| `sysmon -?`        | Show every parameter              |

The table writes `sysmon` throughout: on the built-in build that is `C:\Windows\System32\sysmon.exe` (already on PATH), on the standalone build substitute `.\Sysmon64.exe` from the extracted directory. Switching config also needs administrator rights, `-c` included — running it unelevated returns `You need to launch Sysmon as an Administrator.` with exit code `740`, which is `ERROR_ELEVATION_REQUIRED`.

## Conclusion

Installing Sysmon is a one-off action; the config is the part you maintain long term. Take a mature config as the starting point and use the config hash and `RuleName` to confirm it is really doing something — that is worth more than reinstalling over and over.

## References

- [PowerToys clean reinstall: why winget does not work](../powertoys-clean-reinstall.md): the same uninstall-and-reinstall pattern
- [The cost of disabling UAC](../dont-disable-uac.md): why administrator rights are needed

[^1]: [SwiftOnSecurity/sysmon-config exported config](https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml)
