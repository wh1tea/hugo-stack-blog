---
title: Three Ways to Change an .exe Icon
slug: change-exe-icon
date: 2026-08-24T01:24:05+08:00
description: "Changing a Windows program icon: patch the exe resources or just the shortcut? Starting from a failed Start In error, comparing a dedicated tool, the rcedit command line and shortcuts."
tags:
  - exe
  - icon
  - shortcut
  - pwsh
categories:
  - windows
---

There are fundamentally two ways to change a program icon on Windows: modify the icon resource inside the `.exe` file, or change only the icon the shortcut displays. The first is permanent but touches the original file; the second is safe but applies to the shortcut alone. What follows starts with a failed attempt to change a shortcut icon, then compares the three common approaches.

## In practice: a shortcut icon that refuses to change

Changing the icon on the shortcut bundled with Git for Windows fails in the properties dialog:

> The folder 'D:\Program Files\Git\mingw64\binwintoast.exe' specified in the Start In box is not valid. Make sure that the folder exists and that the path is correct.

On the surface Start In is invalid, but the root cause is a defect in the shortcut file itself.

### Cause

Reading the shortcut fields with PowerShell shows TargetPath pointing at `wintoast.exe` correctly, while WorkingDirectory (Start In) was filled in with the exe file rather than its directory:

```powershell
$sh = New-Object -ComObject WScript.Shell
$s = $sh.CreateShortcut("$env:AppData\Microsoft\Windows\Start Menu\Programs\Git for Windows.lnk")
$s.TargetPath         # D:\Program Files\Git\mingw64\bin\wintoast.exe  correct
$s.WorkingDirectory   # D:\Program Files\Git\mingw64\bin\wintoast.exe  the problem
```

Git for Windows' installer generated this shortcut, and it wrote the Start In field wrong. Double-clicking still works — the target is valid — but the properties dialog validates Start In as an existing folder whenever it saves, and that validation failure rejects the whole edit, icon included.

### Fix

A script corrects Start In and sets the icon in one go:

```powershell
$sh = New-Object -ComObject WScript.Shell
$s = $sh.CreateShortcut("$env:AppData\Microsoft\Windows\Start Menu\Programs\Git for Windows.lnk")
$s.WorkingDirectory = "D:\Program Files\Git\mingw64\bin"
$s.IconLocation = "D:\Program Files\Git\mingw64\share\git\git-for-windows.ico,0"
$s.Save()
```

The properties dialog behaves again and the icon is replaced. The lesson: when the properties dialog refuses to save, read the shortcut fields first — the usual culprit is a bogus Start In or target path.

## Method 1: a dedicated tool (recommended, simplest)

Editing the `.exe` itself is the friendliest route for newcomers:

- **Resource Hacker**: the classic free resource editor. `File -> Open` the exe, expand `Icon` in the tree on the left, right-click the icon and pick `Replace Icon...`, choose the `.ico` file and `Save`.
- **QIcon Changer**: drag and drop. Drag the exe to the left, the ico to the right, hit `Apply`.
- **GUI-EXE-Icon-Editor**: previews the original icon, converts PNG/JPG to ICO automatically, and backs up the original file before writing.

## Method 2: a command-line tool (good for batches)

**rcedit** is a popular command-line resource editor that also changes version information and other resources:

```powershell
rcedit "your-program.exe" --set-icon "your-icon.ico"
```

It is fast and scriptable, which suits processing many files at once.

## Method 3: a shortcut (leaves the original alone)

Right-click the exe and choose Create shortcut; then right-click the shortcut → Properties → Shortcut tab → Change Icon, and browse to the `.ico`. Only the shortcut's displayed icon changes and the original file is untouched, which makes this the safest option.

## Caveats

1. **Back up the original**: copy the exe before modifying it, so a mistake cannot corrupt the file
2. **Icon format**: make sure it is `.ico`; convert with an online tool or IcoFX first if not
3. **Administrator rights**: when the target lives in a system directory such as `C:\Windows`, the editing tool has to run as administrator
4. **Program compatibility**: programs with strong code signing or self-protection may refuse the change

## Choosing between the three

| Method    | Pros                              | Cons                                    | Best for                         |
| :-------- | :-------------------------------- | :-------------------------------------- | :------------------------------- |
| Dedicated tool | Simple, friendly interface   | Needs third-party software installed     | Everyone, newcomers especially    |
| Command-line tool | Fast, batch-friendly, scriptable | Commands to memorise, unfriendly    | Developers and power users        |
| Shortcut  | Safest, original file untouched   | Only the shortcut, not the file itself   | Anyone who wants a quick cosmetic change |

## Conclusion

Pick the route by what you actually want: to change the exe icon permanently, use Resource Hacker or rcedit; to make a desktop icon look better, a shortcut is the safest bet; and when the properties dialog complains that Start In is invalid, check the shortcut's WorkingDirectory field with PowerShell and fix the start location before touching the icon.

## References

- [Fixing registry icon paths by hand](fix-registry-display-icon/index.md): another way to repair an icon path
- [Removing the shortcut arrow on Windows](remove-shortcut-arrow.md): a shortcut's appearance is editable too
