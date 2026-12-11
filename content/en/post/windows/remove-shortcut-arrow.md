---
title: Removing the Shortcut Arrow in Windows
slug: remove-shortcut-arrow
date: 2026-11-24T04:08:41+08:00
description: How overlay icons work and how to clear the shortcut arrow with a command or the registry editor, plus a layered diagnosis of the white-page icon problem, an icon cache rebuild and how to change one shortcut's icon.
tags:
  - windows
  - registry
  - icon
  - shortcut
  - troubleshooting
categories:
  - windows
---

The little arrow in the bottom-left corner of a desktop shortcut is an overlay that Explorer draws on top of the icon. Change one registry value and it disappears without breaking anything a shortcut does. What follows explains why it is there, gives both the command-line and the graphical route, and then walks through the case where a few icons collapse into a blank sheet of paper afterwards.

## How the arrow gets drawn

The icon a shortcut displays is really two layers: the target program's own icon, with a small overlay icon stacked on the bottom-left corner. That overlay is the arrow by default.

Windows keeps this family of system-drawn icons in the `Shell Icons` registry key, one number per icon type, and number 29 is the shortcut arrow. Fill 29 with a fully transparent icon and Explorer still draws the overlay — it just draws nothing you can see. The shortcut itself, double-clicking, Start menu tiles and taskbar pins are all unaffected. This works the same way on Windows 10 and 11.

Do not do the opposite and delete the shortcut's `IsShortcut` marker. That marker tells the system "this is a shortcut"; delete it and the arrow does vanish, but Start menu tiles, taskbar pins and the relevant context-menu entries break along with it.

To check the current setting:

```powershell
reg query "HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\Shell Icons" /v 29
```

If the output contains `29    REG_SZ    %systemroot%\system32\imageres.dll,197`, it already points at the transparent icon; a "value not found" message means the default arrow is still in place. `%systemroot%` is the system directory (on most machines, the Windows folder on the system drive), `imageres.dll` is the icon library shipped with Windows, and `,197` selects the 197th icon in that library.

Icon 197 is itself fully transparent — every size from 16 to 256 pixels is blank — so using it as the overlay amounts to drawing something that cannot be seen.

## Three concepts

Before troubleshooting, separate these three things; every step below targets one of them.

### The shortcut

A `.lnk` file stores only two pieces of information that matter: where the target program is, and whether to override the icon. Right-click → Properties shows the Target field; if the target has been deleted or moved, the icon degrades into a blank sheet.

### The icon source

An icon can come from three places: resources embedded in the program's exe, a dll icon library (which is what `imageres.dll` is), or a standalone `.ico` file. A shortcut prefers the icon location set on itself and only falls back to the target exe's icon when none is set. When the source is gone, Windows shows its "unknown file" blank sheet.

### The icon cache

So that opening the desktop does not mean decoding every icon again, Explorer caches the results per file in:

```text
%LOCALAPPDATA%\Microsoft\Windows\Explorer\iconcache_*.db
```

There is one file per size (16/32/48/256) plus an index file; older systems also leave a `%LOCALAPPDATA%\IconCache.db` behind. The cache does not expire just because a registry value changed, so after you swap the overlay icon an individual shortcut may keep showing the result it resolved before the change — which is where "the arrow is gone but the icon turned white" comes from.

## Removing the arrow from the command line

Open a terminal as administrator: right-click the Start menu → Terminal (Admin) or Windows PowerShell (Admin), and accept the UAC prompt.

```powershell
reg add "HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\Shell Icons" /v 29 /d "%systemroot%\system32\imageres.dll,197" /t reg_sz /f
```

A reply of `The operation completed successfully.` means the write went through. Then restart Explorer:

```powershell
taskkill /f /im explorer.exe; start explorer.exe
```

The desktop and taskbar blink once, the icons reload, and the arrow is gone. Restarting Explorer is mandatory because it reads `Shell Icons` once at startup and a running process will not read it again.

If the desktop does not come back, press `Ctrl + Shift + Esc` for Task Manager → File → Run new task → type `explorer.exe` and press Enter.

## Removing the arrow with the registry editor

If the command line is not your thing, the graphical route needs administrator rights just the same.

### Open the registry editor

Press `Win + R`, type `regedit` and press Enter, then accept the UAC prompt.

### Navigate to Explorer

Paste this into the address bar at the top:

```text
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer
```

Press Enter and the tree on the left expands with `Explorer` selected.

### Create the Shell Icons key

Right-click `Explorer` → New → Key and name it `Shell Icons` (one space in the middle). If it already exists, just open it.

### Create the 29 value

Right-click the empty area on the right → New → String Value, name it `29`, then double-click it and set Value data to:

```text
%systemroot%\system32\imageres.dll,197
```

After clicking OK you should see an entry named `29` of type `REG_SZ`.

### Restart Explorer

Press `Ctrl + Shift + Esc` for Task Manager, find Windows Explorer → right-click → Restart. The desktop refreshes and the arrow is gone.

## When icons turn into blank sheets

The typical symptom: the arrow is gone, but a few shortcuts — commonly Electron apps such as VS Code or WorkBuddy — show a blank page while every other shortcut is fine, and double-clicking still opens them.

Clear up one misunderstanding first: the transparent icon 197 is not covering the whole image. It only affects that small overlay in the bottom-left corner, so an icon that turns entirely white means the problem sits in the icon source or the icon cache layer.

### Work out which layer is broken

| Symptom                                                    | Most likely                 | Next step                        |
| :--------------------------------------------------------- | :-------------------------- | :------------------------------- |
| No arrows anywhere, a few icons white                       | Icon cache                  | Rebuild the icon cache           |
| Only one shortcut white, double-click fails                 | Shortcut or target is gone  | Inspect the shortcut             |
| All icons white, scrambled, or all showing the same image   | Icon cache corrupted wholesale | Rebuild the icon cache        |
| Icons fine but the arrow came back                          | Registry value missing or reverted | Check it with `reg query` |

### Inspect the shortcut

Right-click that shortcut → Properties and check whether the file the Target field points at still exists; if the Change Icon dialog shows a custom icon location, confirm that file exists too.

A command-line check is more direct (substitute your own file name):

```powershell
$lnk = (New-Object -ComObject WScript.Shell).CreateShortcut("$env:USERPROFILE\Desktop\Visual Studio Code.lnk")
$lnk.TargetPath
$lnk.IconLocation
Test-Path $lnk.TargetPath
```

A `True` from that command means the target exists. If it does not, recreate the shortcut: right-click the exe → Send to → Desktop (create shortcut).

### Inspect the icon source

Open the directory holding the exe in File Explorer and look at whether the exe itself shows a normal icon. If it does, the icon source is intact; now create a second shortcut to the same exe — if the new one is white as well, a single damaged `.lnk` file is essentially ruled out and the cache is the suspect.

### Rebuild the icon cache

Try the cheap refreshes first:

- Press `F5` on the desktop;
- Hold `Ctrl` and scroll the mouse wheel to change icon size, forcing a redraw;
- Run the refresh command that ships with Windows once:

  ```powershell
  ie4uinit.exe -show
  ```

Those sometimes work immediately, but measured in practice they do nothing for the "some icons went white after the overlay icon change" case — the cache files really have to be deleted.

Open PowerShell as the current user (**no administrator rights needed here**) and run these in order:

```powershell
Stop-Process -Name explorer -Force
Remove-Item "$env:LOCALAPPDATA\Microsoft\Windows\Explorer\iconcache_*.db" -Force
Remove-Item "$env:LOCALAPPDATA\IconCache.db" -Force -ErrorAction SilentlyContinue
Start-Process explorer
```

What each line does:

| Command                                  | Effect                                                              |
| :--------------------------------------- | :------------------------------------------------------------------ |
| `Stop-Process -Name explorer -Force`     | Stops Explorer; the desktop and taskbar disappear briefly, which is normal |
| Deleting `iconcache_*.db`                | Deletes the per-size icon cache databases                           |
| Deleting `IconCache.db`                  | Clears the leftover cache file from older systems; skipped if absent |
| `Start-Process explorer`                 | Starts Explorer again                                               |

**The icons may still be white after the first restart.** The cache files have only just been recreated and are 0 bytes at that point, so the icons wait for Explorer to decode them again — one more Explorer restart usually settles it. To verify: after the restart the cache file sizes are no longer 0.

```powershell
Get-ChildItem "$env:LOCALAPPDATA\Microsoft\Windows\Explorer\iconcache_*.db" | Select-Object Name, Length
```

The side effect is small: the first time you open the desktop and folders after clearing the cache the icons are decoded again, so it feels a little slow, and no file is affected.

### Still a blank sheet?

Check in this order:

1. Use `reg query` to verify the 29 value — an ASCII comma, `197` rather than `-197`, and no mangled path spelling.
2. Undo the change as a control:

   ```powershell
   reg delete "HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\Shell Icons" /v 29 /f
   taskkill /f /im explorer.exe; start explorer.exe
   ```

   After undoing it, clear the cache once more and restart. If the icons come back normal and only the arrow returns, the problem is in the overlay layer rather than in the shortcut or the program; write the 29 value back and clear the cache again.

3. Do not delete `IsShortcut` just to get rid of the arrow, and do not use "one-click beautify / one-click de-arrow" tools of unknown provenance — they tend to change many other registry entries along the way, and it is hard to undo afterwards.

If every icon is wrong, including the Start menu and taskbar, restart the machine first; if it is still wrong, create a new user account as a control to tell whether the user-level cache or the system-level icon library is the damaged part.

## Changing the icon of a single shortcut

Some shortcuts are not broken at all — the icon is simply wrong: the target program carries no icon resource (which is the case for `wintoast.exe` from Git for Windows), so Windows can only draw a generic white window. Or you just want a different icon. What you change is the icon location recorded in the `.lnk`; the program itself is untouched.

### The graphical route

Right-click the shortcut → Properties → Shortcut tab → Change Icon → Browse, pick an `.ico` file, or pick an exe/dll (it may bundle several icons — choose one from the list) → click OK the rest of the way.

Many programs keep their icons in the install directory; when you cannot find one, search that directory for `*.ico` first. The icon that ships with Git lives at `D:\Program Files\Git\ucrt64\share\git\git-for-windows.ico`.

### The command line

```powershell
$lnkPath = "$env:USERPROFILE\Desktop\Git for Windows.lnk"
$icoPath = "D:\Program Files\Git\ucrt64\share\git\git-for-windows.ico"

$shortcut = (New-Object -ComObject WScript.Shell).CreateShortcut($lnkPath)
$shortcut.IconLocation = "$icoPath,0"
$shortcut.Save()
```

The `IconLocation` format is "path,index". An `.ico` file holds a series of separate images, so `0` takes the first one (normally also the largest); only icons inside an exe or dll need the index to pick one out.

If the desktop does not change, press `F5` first, or right-click an empty spot on the desktop → Refresh. If the old icon is still showing, follow the "Rebuild the icon cache" steps above — changing a shortcut's icon runs into the same stale cache records, and one Explorer restart may not be enough.

### Does the target program even have an icon?

View the exe at Large icons: if it is a white window with a blue square in the middle, the exe has no icon resource, and the shortcut follows suit with the generic window — the shortcut is not at fault. Opening the Change Icon dialog and finding the list empty says the same thing.

In that case just point the shortcut at an `.ico`. When choosing one, prefer files that contain 16/32/48/256 in multiple sizes, otherwise the icon goes blurry when the desktop icons are enlarged or when you switch to list view; `git-for-windows.ico` carries 23 sizes, which is plenty.

Conversely, if the icon source is fine but the icon shows as a blank sheet (after a Unity Hub update, for example), it is almost certainly the cache — go straight to the previous section.

## Restoring the default arrow

From an administrator terminal:

```powershell
reg delete "HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\Shell Icons" /v 29 /f
taskkill /f /im explorer.exe; start explorer.exe
```

Only the `29` value is deleted; other settings under `Shell Icons` are left alone. The arrow returns once Explorer restarts; if a few icons go white again, clear the cache once as described above.

## Conclusion

The transparent-icon approach only changes the overlay in the corner, the shortcut's `IsShortcut` marker stays as it was, and Start menu and taskbar behaviour is unaffected. If you do end up with blank-sheet icons, work out whether it is the shortcut, the icon source or the cache before following the steps above. To change one shortcut's icon, see the previous section; to change the icon the exe itself carries, see [three ways to change an exe's icon](change-exe-icon.md).
