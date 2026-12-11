---
title: Fixing a Registry Icon Path by Hand
slug: fix-registry-display-icon
date: 2026-09-30T12:00:00+08:00
description: When an app's icon in the installed programs list turns into a blank page and reinstalling does nothing, pointing the registry DisplayIcon value at the real executable makes Windows fetch the right icon again.
tags:
  - registry
  - icon
  - windows
  - troubleshooting
categories:
  - windows
---

An icon in the "Installed apps" list that has turned into a blank sheet — and survives a reinstall — usually means the path behind `DisplayIcon` in the registry is dead. Windows cannot find the icon file and falls back to the default blank document. Pointing that value back at the real main executable is the most direct fix.

## Locating the registry key

Press `Win + R`, type `regedit` and open Registry Editor.

Paste one of these paths into the address bar at the top and press Enter:

```text
计算机\HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall
```

Or:

```text
计算机\HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall
```

The left pane lists a subkey for every installed program, usually named after a random GUID or the software. Click through them until the right pane shows a `DisplayName` value equal to the target program (for example `Typora`).

## Editing DisplayIcon

In the right pane of that key, find the string value (REG_SZ) named `DisplayIcon`.

- If it exists: double-click it and set the value data to the full path of the main `exe`.
- If it does not: right-click the empty area → New → String Value, name it `DisplayIcon`, then double-click and fill in the path.

Append `,0` to the path so the first icon resource of that program is used:

```text
C:\Program Files\Typora\Typora.exe,0
```

If the software is installed on the D drive, right-click the desktop shortcut → Properties → Open file location, confirm the real `exe` path, then enter that.

![fix-registry-display-icon.png](fix-registry-display-icon.png)

## Applying and verifying

Click OK, close Registry Editor and reboot. The icon cache re-reads the registry after a restart, and in most cases the icon comes back.

If it is still blank after the reboot, restart the "Windows Explorer" process; failing that, delete `%localappdata%\IconCache.db` and reboot again to force the icon cache to be rebuilt.

## Conclusion

The registry's `DisplayIcon` value must point at an `exe` path that actually exists, with `,0` on the end selecting the first icon resource. Change it, reboot once, and let the system pick the icon up again.

## References

- [Three ways to change an .exe icon](../change-exe-icon.md): the three routes for swapping an icon
- [Ghost entries in the Open with menu: a leftover file association](../open-with-ghost-entries/index.md): another kind of registry residue
