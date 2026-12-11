---
title: "PowerToys Clean Reinstall: Why winget Fails"
slug: powertoys-clean-reinstall
date: 2026-11-20T00:20:00+08:00
description: "From 0.96.1 to 0.102.3290: per-user install, context-menu packages, registry leftovers, and why winget cannot see the main program."
tags:
  - windows
  - software
  - installation
  - pwsh
categories:
  - windows
---

After PowerToys 0.96.1 started misbehaving I planned to uninstall and reinstall it. PowerToys is not quite a normal application: the main program is a per-user install, it has no entry in "Apps and features", and winget cannot recognise it either. This post records only the steps and pitfalls from uninstalling to getting 0.102.3290 working.

## The short answer

A per-user PowerToys install lands in two directories:

| Item              | Location                             | On uninstall                        |
| :---------------- | :----------------------------------- | :---------------------------------- |
| Main program      | `%LOCALAPPDATA%\PowerToys`           | Delete                              |
| Personal settings | `%LOCALAPPDATA%\Microsoft\PowerToys` | Keep if configured, delete otherwise |

Beyond the directories, three other things need handling:

- Three MSIX (Microsoft app package format) context-menu packages; 0.102 adds one more, `SparseApp`. All of them are normal components.
- The preview, thumbnail and context-menu extensions under `HKCU\Software\Classes\CLSID` (CLSID is a COM class identifier) that point at `%LOCALAPPDATA%\PowerToys`.
- The `installed` flag under `HKCU\Software\Microsoft\PowerToys`, plus the PowerToys Run identifier inside `AppUserModelId`.

Delete only the main program directory and the CLSIDs are left dangling; Explorer preview, thumbnails or the right-click menu may then throw errors.

## Uninstalling: order matters more than commands

1. Stop every `PowerToys*` process first.
2. Remove all `*PowerToys*` MSIX packages. If one refuses to go, restart Explorer and try again.
3. Restart Explorer to release the shell extension DLLs (dynamic link libraries).
4. Delete `%LOCALAPPDATA%\PowerToys` and the Start menu shortcut; keep the settings directory if you want it.
5. Clear the entries under `HKCU\Software\Classes\CLSID` that point at the old directory, then clear `AppUserModelId` and `installed`.
6. Reboot once, then install the new version.

The order is the point: **stop the processes, delete the MSIX packages, restart Explorer, then delete the directories**. Do it the other way round and the DLLs are easily still in use, leaving half the files behind halfway through the deletion.

This machine had no PowerToys service, scheduled task or startup entry, so the script skips all three; if you are doing this on another machine, check for them before deleting anything.

## Why winget cannot help

winget was no use here, for two reasons.

```text
winget install Microsoft.PowerToys
winget uninstall Microsoft.PowerToys
winget show Microsoft.PowerToys
winget list --name PowerToys
```

First, **it identified the wrong thing**. The old main program registered no uninstall entry, so winget saw only the three 0.96.1 MSIX context-menu packages. `winget install Microsoft.PowerToys` therefore kept reporting "already installed, no upgrade available", and `winget uninstall` could not touch the main program either.

Second, **its source lags behind**. At the time of this check `winget show Microsoft.PowerToys` reported 0.102.3101, while GitHub already had 0.102.3290. Even if winget could install it, it would install the older build.

After the official `PowerToysUserSetup` is installed, winget does see the main program:

```text
PowerToys (Preview) x64    XP89DCGQ3K6VLD    0.102.3290.0    msstore
```

But the `Microsoft.PowerToys` source still says 0.102.3101. Do not mix the two identities; from here on, update through the check-for-updates button in PowerToys settings, or keep downloading `PowerToysUserSetup` from GitHub — do not overwrite it from the old source.

## Installing and verifying

Download the per-user installer from GitHub Releases; this time it was:

```text
PowerToysUserSetup-0.102.3290.0-x64.exe
```

**Run it as a normal user, do not "Run as administrator".** This is a per-user install; running it elevated can install machine-wide and leave you with a second copy.

Verifying after the install:

```powershell
(Get-Item "$env:LOCALAPPDATA\PowerToys\PowerToys.exe").VersionInfo.FileVersion
Get-AppxPackage *PowerToys* | Select-Object Name,Version
```

The result was `0.102.3290.0`, all four MSIX packages were 0.102.3290 as well, and every process started from `%LOCALAPPDATA%\PowerToys`. A second look at the CLSIDs found all 15 pointing at files that exist, with nothing dangling.

`winget list --name PowerToys` shows both the msstore package and the MSIX menu packages; that is normal and does not mean two copies are installed.

## Appendix: PowerShell clean-up script

Add `-RemoveSettings` when you have no personal configuration; drop it when you do, to keep `%LOCALAPPDATA%\Microsoft\PowerToys`. The script restarts Explorer, so save your work first.

```powershell
param(
    [switch]$RemoveSettings
)

$ErrorActionPreference = 'Stop'
$appDir = Join-Path $env:LOCALAPPDATA 'PowerToys'
$settingsDir = Join-Path $env:LOCALAPPDATA 'Microsoft\PowerToys'
$startMenu = Join-Path $env:APPDATA 'Microsoft\Windows\Start Menu\Programs\PowerToys (Preview)'

# 1. Stop the processes
Get-Process *PowerToys* -ErrorAction SilentlyContinue |
    Stop-Process -Force -ErrorAction SilentlyContinue
Start-Sleep -Seconds 2

# 2. Remove the MSIX menu packages
Get-AppxPackage *PowerToys* | Remove-AppxPackage -ErrorAction SilentlyContinue

# 3. Restart Explorer to release the DLLs
Stop-Process -Name explorer -Force -ErrorAction SilentlyContinue
Start-Sleep -Seconds 2
if (-not (Get-Process explorer -ErrorAction SilentlyContinue)) {
    Start-Process explorer.exe
}
Start-Sleep -Seconds 1

# Remove them again, in case the first pass hit a file in use
Get-AppxPackage *PowerToys* | Remove-AppxPackage -ErrorAction SilentlyContinue

# 4. Remove the program directory and the Start menu shortcut
if (Test-Path $appDir) {
    try {
        Remove-Item $appDir -Recurse -Force -ErrorAction Stop
    } catch {
        Write-Warning "Cannot delete the program directory, rerun after a reboot: $appDir"
    }
}
if ($RemoveSettings -and (Test-Path $settingsDir)) {
    Remove-Item $settingsDir -Recurse -Force -ErrorAction SilentlyContinue
}
if (Test-Path $startMenu) {
    Remove-Item $startMenu -Recurse -Force -ErrorAction SilentlyContinue
}

# 5. Clear the CLSIDs that point at the old directory
$clsidTargets = foreach ($key in Get-ChildItem 'HKCU:\Software\Classes\CLSID' -ErrorAction SilentlyContinue) {
    foreach ($sub in 'InprocServer32','LocalServer32') {
        $serverKey = Join-Path $key.PSPath $sub
        if (Test-Path $serverKey) {
            $server = (Get-Item $serverKey).GetValue('')
            if ($server -like "*$appDir*") {
                $key.PSPath
                break
            }
        }
    }
}
$clsidTargets | ForEach-Object {
    Remove-Item $_ -Recurse -Force -ErrorAction SilentlyContinue
}

# 6. Clear AppUserModelId
Get-ChildItem 'HKCU:\Software\Classes\AppUserModelId' -ErrorAction SilentlyContinue |
    Where-Object { $_.PSChildName -like '*PowerToys*' } |
    Remove-Item -Recurse -Force -ErrorAction SilentlyContinue

# 7. Drop the installed flag
Remove-ItemProperty 'HKCU:\SOFTWARE\Microsoft\PowerToys' -Name 'installed' -ErrorAction SilentlyContinue

Write-Host 'Clean-up finished. A reboot before installing PowerToys is recommended.'
```

## References

- [Windows 11 local software cheat sheet](win11-software-cheatsheet.md): what else is installed on this machine
- [The Windows development environment](dev-env-map.md): which layer each install ends up in
