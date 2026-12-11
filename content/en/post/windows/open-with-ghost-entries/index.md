---
title: "Ghost Entries in Open With: Tracing and Cleaning Up a Leftover File Association"
slug: open-with-ghost-entries
date: 2026-11-25T12:52:18+08:00
description: After reinstalling Motrix with winget, the right-click Open with list gained two icon-less Motrix.exe entries and an already uninstalled Quark Netdisk that launches Motrix. Starting from the three registry sources behind the menu, here are the full steps to locate, back up, clean and verify — applicable to leftover associations from any software.
tags:
  - windows
  - registry
  - file-association
  - troubleshooting
categories:
  - windows
---

After installing Motrix I found the Open with list on `.torrent` files had gone crooked: two identical `Motrix.exe` entries with the generic icon, one "Quark Netdisk" that had been uninstalled long ago, and clicking Quark Netdisk launched Motrix.

Three symptoms that look like one problem are actually three registry records that know nothing about each other. The order to understand them in: how the Open with list is assembled, where each entry comes from, how to back up and clean up, and how to verify the result.

## What it looks like

![open-with-ghost-entries](./open-with-ghost-entries.png)

The first three entries are what this post is about; the last two ship with Windows.

Two clues matter. Neither `Motrix.exe` entry has an icon, which means the registry record behind it never set one. "Quark Netdisk" has both an icon and a name, and the two belong to different programs.

For context, Quark Netdisk has not been on this machine for a while (the uninstall left things behind), and Motrix is a fresh 1.8.19 install:

```powershell
winget install -e --id agalwood.Motrix
```

Its executable sits at `C:\Users\<username>\AppData\Local\Programs\Motrix\Motrix.exe`.

## How the Open with list is built

In one sentence: it is a merge of three kinds of records, and rubbish in any one of them adds an entry to the menu.

| Source            | Registry location                                                            | Where the display name and icon come from                   |
| :---------------- | :--------------------------------------------------------------------------- | :---------------------------------------------------------- |
| Application registration | `HKCU\Software\Classes\Applications\<exe>`                                   | `FriendlyAppName` under `shell\open`, `DefaultIcon` on the root key |
| ProgID registration | `HKCU\Software\Classes\<ProgID>`                                             | The same; missing either one falls back                  |
| Extension association | `HKCU\Software\Classes\<ext>`, `...\Explorer\FileExts\<ext>\OpenWithProgids` | References the ProgIDs above                             |

Without `FriendlyAppName` the display name falls back to the exe file name; without `DefaultIcon` only the generic icon remains. That is exactly what produced the two drab `Motrix.exe` entries — not a Motrix that ships no icon, but two records that set none.

The menu also skips entries whose program cannot be resolved. This machine still has a `qbittorrent.exe` in `OpenWithList`, but qBittorrent was uninstalled long ago and the menu shows nothing. Residue does not always surface; something has to hold it up.

## Three records, three origins

### Ghost one: `Applications\Motrix.exe` pointing at a deleted directory

```text
> reg query "HKCU\Software\Classes\Applications\Motrix.exe" /s

HKEY_CURRENT_USER\Software\Classes\Applications\Motrix.exe\shell\open\command
    (Default)    REG_SZ    "D:\Other program Files\Motrix-1.8.19-win\Motrix.exe" "%1"
```

The whole of `Applications\Motrix.exe` holds a single `shell\open\command`, with no `FriendlyAppName` and no `DefaultIcon`. The path it points at, `D:\Other program Files\Motrix-1.8.19-win\`, came from an earlier manual install of mine; the folder is long gone and the registry record stayed.

### Ghost two: the auto-generated `torrent_auto_file`

```text
> reg query "HKCU\Software\Classes\torrent_auto_file" /s

HKEY_CURRENT_USER\Software\Classes\torrent_auto_file\shell\open\command
    (Default)    REG_SZ    "D:\Other program Files\Motrix-1.8.19-win\Motrix.exe" "%1"
```

`*_auto_file` is the ProgID Windows creates when you tick "Always use this app": the naming rule is the extension plus `_auto_file`, and the content is whatever program path existed at the moment of the choice. This record was written during that D-drive install too, so it points at the same dead path.

Nothing inside it offers a `FriendlyAppName`, so the display name falls back to the exe name in the command line — which makes it indistinguishable from ghost one. That is where the two duplicate `Motrix.exe` entries came from.

### Ghost three: a `FriendlyAppName` in `Torrent` that was never overwritten

```text
> reg query "HKCU\Software\Classes\Torrent" /s

HKEY_CURRENT_USER\Software\Classes\Torrent
    (Default)    REG_SZ
    URL Protocol    REG_SZ

HKEY_CURRENT_USER\Software\Classes\Torrent\DefaultIcon
    (Default)    REG_SZ    C:\Users\<username>\AppData\Local\Programs\Motrix\resources\torrent.ico

HKEY_CURRENT_USER\Software\Classes\Torrent\Shell\Open
    (Default)    REG_SZ    Open with Motrix
    FriendlyAppName    REG_SZ    夸克网盘

HKEY_CURRENT_USER\Software\Classes\Torrent\Shell\Open\command
    (Default)    REG_SZ    "C:\Users\<username>\AppData\Local\Programs\Motrix\Motrix.exe" "%1"
```

The icon is Motrix's, the command is Motrix's, even the `Shell\Open` default says `Open with Motrix` — and yet the Chinese `FriendlyAppName` above still names Quark Netdisk. Explorer prefers that value when picking the display name, so the record renders as Quark Netdisk while the click launches the Motrix in the command.

Why did the name stay with Quark? My inference: `Torrent` is a very generic ProgID name, Quark Netdisk claimed it earlier and wrote its `FriendlyAppName`; Motrix's installer later took over the `.torrent` association and overwrote the icon and the command, but not the name. The order of events cannot be proven from the registry, but "new icon and command, old name" is itself evidence that two installers edited one record.

The default value of `.torrent` under `Classes` still pointed at this `Torrent`, and `OpenWithProgids` listed both `Torrent` and `torrent_auto_file` — all three records showed up in the menu.

### Also: double-clicking was broken too

```text
> reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\FileExts\.torrent\UserChoice" /v ProgId

    ProgId    REG_SZ    Applications\Motrix.exe
```

The default program was registered as `Applications\Motrix.exe`, whose command points at the dead D-drive path. So installing Motrix does not restore double-clicking on its own; the default-program layer still points down a road that does not exist. The same location holds a `UserChoiceLatest` pointing at `torrent_auto_file`, the signature of the last "Always use" choice.

## Why reinstalling does not fix it

`winget install` only lays files down in `%LOCALAPPDATA%\Programs\Motrix` and writes its own protocol registration; it does not tidy up anyone else's old associations, and it has no way to judge whether that old D-drive record is still wanted. So after the reinstall the new program exists, not one old record has gone, and the menu is as crooked as before.

On top of that, the `.torrent` association was rewritten by two programs in turn, leaving `FriendlyAppName`, `DefaultIcon` and `shell\open\command` at values from different eras. Neither "install it again" nor "pick Open with once more" repairs that — the latter just writes another `torrent_auto_file` and makes the menu worse.

## Back up first

What gets deleted are keys under `HKCU\Software\Classes`, a location holding all-user ProgIDs and `Applications` records; a wrong deletion affects other file types. Export the whole tree first.

```powershell
reg export "HKCU\Software\Classes" "D:\backup\HKCU-Software-Classes.reg"
reg export "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\FileExts" "D:\backup\HKCU-FileExts.reg"
```

The first export came out at 23 MB, the second at 451 KB. Lopsided as those numbers look, both are worth having — double-clicking the `.reg` file merges everything back, far faster than hunting for a recovery method.

## The fix

One principle: every extension ends up landing on exactly one usable record.

### Point the application registration back at the current install

```powershell
reg add "HKCU\Software\Classes\Applications\Motrix.exe\shell\open\command" /ve /d '"C:\Users\<username>\AppData\Local\Programs\Motrix\Motrix.exe" "%1"' /f
reg add "HKCU\Software\Classes\Applications\Motrix.exe\shell\open" /v FriendlyAppName /d "Motrix" /f
reg add "HKCU\Software\Classes\Applications\Motrix.exe\DefaultIcon" /ve /d 'C:\Users\<username>\AppData\Local\Programs\Motrix\Motrix.exe,0' /f
```

The single-quoted `/d` argument on the first line is deliberate: the value itself contains double quotes, and wrapping it in double quotes with backslash escapes makes PowerShell pass `\"` through to `reg.exe` verbatim, which fails outright with `Invalid syntax`. Outer single quotes with inner double quotes is the form that writes — I tried it on this machine and only the second worked.

Besides the command, `FriendlyAppName` and `DefaultIcon` are filled in, and the latter is what matters here: with them the record displays as "Motrix" with the program's own icon instead of a bare exe name.

### Remove the two dead ProgIDs

```powershell
reg delete "HKCU\Software\Classes\torrent_auto_file" /f
reg delete "HKCU\Software\Classes\Torrent" /f
```

`torrent_auto_file` points at a dead path and serves no purpose. The problem with `Torrent` is that Quark wrote its name into it, and leaving it there only passes "Quark Netdisk" on to the next program that registers a `.torrent` handler.

### Make `.torrent` point at exactly one entry

```powershell
reg add    "HKCU\Software\Classes\.torrent" /ve /d "Applications\Motrix.exe" /f
reg delete "HKCU\Software\Classes\.torrent" /v Torrent_backup /f
reg delete "HKCU\Software\Classes\.torrent\OpenWithProgids" /v torrent_auto_file /f
reg delete "HKCU\Software\Classes\.torrent\OpenWithProgids" /v Torrent /f
```

`Torrent_backup` is a REG_SZ with an empty string, of unknown origin and no use. The two values under `OpenWithProgids` are the ropes pulling deleted ProgIDs back into the menu, and they have to be cut as well.

The `FileExts` side has the same pair:

```powershell
reg delete "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\FileExts\.torrent\OpenWithProgids" /v torrent_auto_file /f
reg delete "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\FileExts\.torrent\OpenWithProgids" /v Torrent /f
reg delete "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\FileExts\.torrent\UserChoiceLatest" /f
reg delete "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\FileExts\.torrent\OpenWithList" /v b /f
reg add    "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\FileExts\.torrent\OpenWithList" /v MRUList /d "a" /f
```

The last two lines handle `OpenWithList`: `b` refers to the long-gone `qbittorrent.exe`, and after deleting it `MRUList` goes from `ab` to `a` so Explorer does not look for a slot that no longer exists.

### Leave `UserChoice` alone

`FileExts\.torrent\UserChoice` holds a `Hash` besides `ProgId`, computed by the system from the extension, the ProgID and the current user's security identifier (SID)[^1]. Editing `ProgId` by hand invalidates the hash, and Explorer then prompts once for "How do you want to open this file?".

In this failure the `ProgId` itself was fine (`Applications\Motrix.exe` was correct; the command behind it was not), so `UserChoice` stayed untouched and only the command was repaired. The hash stays valid and no extra picker appears.

### Clearing the Quark leftovers while at it

`HKCU\Software\Classes` still holds 56 keys Quark left behind: `Quark`, `QuarkHTM`, `QuarkHTM.*`, `QuarkCloudDriveHTM.*`. They reference only two executables:

```text
D:\Program Files\quark\Quark\quark.exe
C:\Users\<username>\AppData\Local\Programs\QuarkCloudDrive\quark_cloud_drive.exe
```

Neither path exists, so the rule is blunt: if the exe named in the command line or the icon path is missing, that ProgID is dead. Sweeping `HKCU\Software\Classes` with that rule means extracting each exe path and running `Test-Path` over it, no manual enumeration needed.

After the clean-up, six more extensions turned out to have `UserChoice` pointing at those dead ProgIDs: `.gvi`, `.gxf`, `.nuv`, `.rec`, `.rpl`, `.vro`. They are gone too. None of these ever had a working program, so deleting `UserChoice` just returns them to "no default program", which beats pointing at a program that does not exist.

`HKLM\Software\Classes` holds Quark leftovers as well — `Quark`, `QuarkHTM`, `QuarkAI.ContextMenu` and friends — but that is the global location, needs administrator rights, and was left alone this time. They do not affect the Open with list; at most they leave an inconspicuous entry in the right-click menu.

## Verifying

First where the extension lands:

```cmd
> reg query "HKCU\Software\Classes\.torrent"

    (Default)    REG_SZ    Applications\Motrix.exe
> reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\FileExts\.torrent\OpenWithList"

    MRUList    REG_SZ    a
    a          REG_SZ    Motrix.exe
```

Then what the system actually resolves. `AssocQueryString` was queried for the same extension before and after the fix: beforehand the `EXECUTABLE` item returned the failure code `0x800401F5`[^2] and `COMMAND` still held the D-drive path.

Afterwards `COMMAND` is `"C:\Users\<username>\AppData\Local\Programs\Motrix\Motrix.exe" "%1"`, `EXECUTABLE` points at a file that exists, `FRIENDLYAPPNAME` reads `Motrix`, and `DEFAULTICON` is `C:\Users\<username>\AppData\Local\Programs\Motrix\Motrix.exe,0`.

Confirming the path in the command really is there:

```powershell
Test-Path 'C:\Users\<username>\AppData\Local\Programs\Motrix\Motrix.exe'
# True
```

Once the registry is changed the right-click menu should update at once — Explorer re-reads these keys every time it opens the menu. If the old entries persist, restart Explorer:

```powershell
taskkill /f /im explorer.exe
explorer.exe
```

Note that this closes every open Explorer window.

## Pitfalls worth knowing

- **`assoc` and `ftype` cannot verify any of this.** I tried `assoc .torrent` and got "File association not found for extension .torrent" while the registry plainly had a value; `ftype` on `Applications\Motrix.exe` reported not found as well. Both commands only see what is registered as a file type in HKCR (the `HKEY_CLASSES_ROOT` shown in Registry Editor); they neither read `FileExts\UserChoice` nor treat `Applications` registrations as file types, so judging by them gives the opposite answer.
- **`HKCU` and `HKLM` are two different things.** An uninstaller clearing user-level associations under `HKCU` is normal, but plenty of installers write only to `HKLM`; conversely, the records your own "Always use" choices create live only in `HKCU`, out of reach of the uninstaller.
- **Do not count on third-party "association repair" tools.** They typically delete the whole `UserChoice` for the extension and make you choose again, at the price of redoing every choice for that extension — and they do not cure half-old, half-new records where the name and the program are mismatched.
- **Icons and associations are two separate mechanisms.** The menu icon comes from `DefaultIcon`, while taskbar entries and file icons go through the icon cache; if `DefaultIcon` changes but the icon does not, the cache needs clearing, not the association.

## Conclusion

Looking back, nearly the whole cost of this failure was not knowing where the menu's entries come from. Once `Applications`, ProgID and `FileExts` each have a clear job, the three symptoms fall into place: two ghosts were old paths never cleaned, the third was a generic ProgID whose name was never overwritten, and the default-program layer was dragged down by the same dead command.

The same approach cleans up leftover associations from any software: find the record behind the menu entry with `reg query`, judge it dead or alive by whether the exe exists, then delete only the dead and repair only the wrong pointers, leaving `UserChoice` alone where possible.

Cleaning the right-click menu itself is a separate topic; I wrote up [how to remove entries from the right-click menu](context-menu-cleanup-guide.md) earlier and the two read well side by side.

[^1]: `UserChoice`'s `Hash` is computed by the system from the extension, the ProgID and the current user's security identifier, then stored in the registry as a fixed string; change `ProgId` without updating `Hash` and Explorer treats the choice as invalid, prompting with "How do you want to open this file?".

[^2]: `0x800401F5` is `CO_E_APPNOTFOUND`, "application not found". Returning it when querying `EXECUTABLE` means the path in the command line cannot resolve to a real file.
