---
title: Adding a Markdown File Type to the Right-click New Menu
slug: add-md-to-context-menu
date: 2026-07-16
description: Three ways to get Markdown into the right-click New menu — editing the registry by hand, importing a .reg file, or using Typora's built-in registration — with troubleshooting for each case when it fails.
tags:
  - registry
  - typora
  - markdown
  - productivity
categories:
  - windows
---

Windows' right-click **New** menu offers a text document, a Word document and a few other formats, but no Markdown. Creating one means making a file and renaming it with a `.md` extension every time, which wears thin quickly.

There are three ways to put `.md` into that menu: editing the registry by hand is the most general, importing a `.reg` file is the least work, and Typora's built-in registration is the most convenient — though it does not always succeed in practice. All three touch the same registry location, so any one of them will do.

## Method 1: edit the registry by hand (most general)

If registry work holds no fear for you, add the entry yourself. **Export a registry backup first** in case something goes wrong.

1. **Install a Markdown editor** (Typora is the example here; with another editor you will need to swap in its program path later).
2. Press `Win + R`, type `regedit` and hit Enter to open Registry Editor.
3. Paste or navigate to this path in the address bar at the top:

   ```text
   Computer\HKEY_CLASSES_ROOT\.md
   ```

   (Typing `HKEY_CLASSES_ROOT\.md` jumps straight there as well)

4. Click the `.md` key in the left pane, find the `(Default)` entry in the right pane, double-click it, and set its **value data** to `Typora.md` (for another editor, put in the matching ProgID — Obsidian, for instance, is `Obsidian.md`).
5. Right-click the `.md` key in the left pane → New → **Key**, and name the new key `ShellNew`.
6. Select `ShellNew`, right-click the empty space on the right → New → **String Value**, and name it `NullFile` (the value data stays empty).
7. Close Registry Editor and **reboot** (or restart Explorer) for the change to take effect.[^1]

After the reboot, right-click on the desktop or inside a folder → New, and the "Markdown File" entry is there. New `.md` files open in Typora by default, which is what the association set in step 4 decides.

## Method 2: import a .reg file (the low-effort version)

If the manual route feels tedious, save the block below as `add_md_new.reg` and double-click it. **Note**: this script assumes Typora and the usual install location. If Typora lives somewhere else on your machine, change the executable paths in `FriendlyAppName` and `FriendlyCache` yourself.

```reg
Windows Registry Editor Version 5.00

[HKEY_CLASSES_ROOT\.md]
@="Typora.md"

[HKEY_CLASSES_ROOT\.md\ShellNew]
"NullFile"=""

[HKEY_CLASSES_ROOT\Typora.md]
@="Markdown File"
"FriendlyCache"="D:\\Program Files\\Typora\\Typora.exe"
"FriendlyAppName"="Typora"

[HKEY_CLASSES_ROOT\Typora.md\DefaultIcon]
@="D:\\Program Files\\Typora\\Typora.exe,0"

[HKEY_CLASSES_ROOT\Typora.md\shell\open\command]
@="\"D:\\Program Files\\Typora\\Typora.exe\" \"%1\""
```

Double-click the saved file, confirm the import, then restart Explorer. To switch to Obsidian or another editor, replace `Typora.md` with the matching ProgID and correct the program paths to wherever they actually are on your machine.

## Method 3: Typora's built-in registration (recent versions)

Recent Typora releases expose a graphical registration option, which should be the easiest of the three. Open Typora, go to **File → Preferences → General**, and in the file association area click **Add to context menu** or the button of that name; in theory that completes the registration for you.

In practice the click did nothing when I tried it (version 1.14.1-dev), possibly because of the current user's permissions or a system policy. **If the button does nothing for you**, use method 1 or 2 instead — they are more reliable and do not depend on Typora's internals.

## Caveats and extensions

- **Permissions**: writing to `HKEY_CLASSES_ROOT` needs administrator rights. If importing the `.reg` file reports a failure, run Registry Editor as administrator, or when merging the `.reg` file make sure the current user has write access.
- **Associating another editor**: with Obsidian, VS Code and the like, replace `Typora.md` in the registry entries above with the corresponding identifier and fix the program path. VS Code's ProgID is usually `VisualStudioCode.md`, with the path `"C:\Users\<username>\AppData\Local\Programs\Microsoft VS Code\Code.exe" "%1"`.
- **Removing the entry**: delete the `HKEY_CLASSES_ROOT\.md\ShellNew` key and restore the `.md` default value to `txtfile` or whatever it was before.
- **Several Markdown editors side by side**: with more than one installed, right-click → New still opens whichever program is the default for `.md`. Right-click any `.md` file → Open with → Choose another app, tick **Always use this app**, and the association changes.

## Conclusion

All three approaches land in the same place: the `ShellNew` key under `HKEY_CLASSES_ROOT\.md`, and the ProgID that the `.md` default value points at. So "Markdown is missing from the New menu" has only two possible causes — `ShellNew` was never written, or it was written but the current user lacks the rights.

Troubleshooting takes two steps: first `reg query HKEY_CLASSES_ROOT\.md\ShellNew` to see whether the key exists; if it does, check whether `NullFile` is a string value. If both pass, restart Explorer so it re-reads the registry.

## References

- [How to remove entries from the right-click menu](context-menu-cleanup-guide.md): what to do when you add the wrong one
- [Fixing registry icon paths by hand](fix-registry-display-icon/index.md): other path problems in the registry

[^1]: [ShellNew key reference in the Windows registry](https://learn.microsoft.com/en-us/windows/win32/shell/launch)
