---
title: How to Remove Entries from the Right-click Menu
slug: context-menu-cleanup-guide
date: 2026-07-16
description: "Taking the leftover Armoury Crate entry as the example, three ways to clean up the context menu: switch it off in the app, delete the registry key, or use a third-party menu manager."
tags:
  - asus
  - armoury-crate
  - context-menu
  - registry
  - system-optimization
categories:
  - windows
---

> An extra "Armoury Crate" or "Game Library" entry when you right-click the desktop or a folder usually comes from ASUS Armoury Crate. It does not affect system performance, it just makes the menu longer. There are three ways to clean it up — switch it off inside the app, delete the registry key, or use a third-party context-menu manager — chosen by whether you still use the software.[^1]

**Armoury Crate** is the all-in-one system control utility ASUS builds for its ROG, TUF and related product lines, handling lighting, performance modes and driver updates. On install it adds a shortcut to the system context menu by default; once you no longer use it, or the entry simply gets in the way, removing it is worth doing.

## What it looks like

The "Armoury Crate" or "Game Library" (gamelibrary) entry usually sits in the lower middle of the context menu and opens the Armoury Crate main window when clicked. ASUS registers it through a shell extension in the system registry, and even after the main program is uninstalled the key sometimes survives, leaving the menu entry in place.

## Solutions

### Method 1: switch it off inside Armoury Crate (best if you keep the app)

If you still use Armoury Crate and do not want to uninstall it, turning the entry off in the app's own settings is the safest and cleanest route. The steps:

1. Open **Armoury Crate** (from the Start menu or a desktop shortcut).
2. Find **Settings** in the sidebar on the left (usually a gear icon) and click it.
3. Switch to the **Game Library** tab.
4. Find the switch for **Quick menu** or **Context menu** and **turn it off** or clear the checkbox.
5. Close the settings window; the entry disappears from the context menu immediately (sometimes it takes an Explorer restart or a fresh sign-in).

This leaves every other feature of the app intact, and you can switch the entry back on whenever you need it.

> Also: the official uninstall tool is on the [Armoury Crate Uninstall Tool page](https://armoury-crate.com/#download)

### Method 2: delete it through Registry Editor (for leftovers after uninstalling)

If you removed Armoury Crate through Control Panel or the uninstall tool and the menu entry stubbornly remains, the matching key in the registry was probably never cleaned up. Delete the key by hand:

> **Warning**: editing the registry carries risk. Follow the steps exactly and do not delete anything unrelated. Back up the registry first.

1. Press **Win + R** to open the Run dialog.
2. Type `regedit` and press Enter to open Registry Editor.
3. Copy and paste this path into the address bar at the top, then press Enter to jump there:

   ```text
   HKEY_CLASSES_ROOT\Directory\Background\shell\gamelibrary
   ```

4. In the tree on the left, find the key named **gamelibrary** (a subkey of shell).
5. Right-click that key, choose **Delete**, and click Yes in the confirmation prompt.
6. Close Registry Editor and **reboot** (or restart Explorer); the entry is gone.

> **Alternative paths**: if that path does not exist, check whether any of these contain a similar key:
>
> - `HKEY_CLASSES_ROOT\Directory\shell\gamelibrary`
> - `HKEY_CURRENT_USER\Software\Classes\Directory\Background\shell\gamelibrary`
>
> Different ASUS software versions may register in slightly different places, but it is normally named `gamelibrary` under `shell`.

### Method 3: use a third-party context-menu manager (easiest, newcomer-friendly)

If you would rather not touch the registry, or the low-level editing makes you nervous, a dedicated context-menu manager will do. These offer a graphical interface that enables or disables any entry.

Two common choices:

- **Huorong Security**: ships a "context menu manager" that can disable Armoury Crate entries individually. Straightforward, and free.[^2]
- **Geek Uninstaller**: primarily an uninstaller, but its "context menu" module removes unwanted entries quickly.[^3]

**The general steps** (Huorong as the example):

1. Download and install Huorong Security.
2. Open the main window and click **Security tools** on the left.
3. Find and open the **Context menu manager** tool.
4. Look through the list for anything tied to `Armoury Crate` or `gamelibrary`.
5. Click **Disable** or **Delete** on the right.

The advantage is simplicity plus one-click undo, so a mistake is easy to take back.

## Comparing the methods

| Method            | When it applies            | Difficulty | Risk                    | Effect                             |
| :---------------- | :------------------------- | :--------- | :---------------------- | :--------------------------------- |
| Switch off in app | Still using Armoury Crate  | Easy       | None                    | Immediate, reversible              |
| Delete the registry key | Uninstalled but left behind | Moderate | Medium (wrong deletion) | Complete, needs a reboot           |
| Third-party tool  | Anyone, newcomers especially | Easiest  | Low (the tool can undo) | Disable or delete at once, reversible |

## FAQ and advice

**Q: How do I know whether Armoury Crate is still installed?**  
A: Search for "Armoury Crate" in the Start menu — if the icon turns up, it is installed. You can also check the notification area for the Armoury Crate tray icon.

**Q: I have an ROG, a TUF or a TUF Gaming model — does it matter?**  
A: Armoury Crate covers the whole ASUS gaming range (ROG, TUF, TUF Gaming and so on), and the context-menu entry behaves the same way, so the methods above all apply. Some older models may still run the legacy "ROG Gaming Center", but the treatment is comparable.

**Q: Will deleting the registry key break anything else?**  
A: Removing only the `gamelibrary` key leaves normal system operation alone. Delete other keys by mistake and software can misbehave, which is why the path above should be followed exactly.

**Q: What if I want the entry back later?**  
A: Switched off with method 1, switch it back on. Deleted with method 2, reinstall Armoury Crate. Disabled with method 3, re-enable it in the tool.

## Appendix: Baidu Netdisk and Quark Netdisk entries

Cloud-drive clients register in two places at once, `shell` and `shellex\ContextMenuHandlers`; deleting them leaves the program itself working, only the context-menu entry disappears. This `.reg` uses delete syntax directly (a leading minus sign inside the brackets means delete):

```text
Windows Registry Editor Version 5.00

;; Quark Netdisk
[-HKEY_CLASSES_ROOT\*\shell\QuarkCloudDrive.upload]
[-HKEY_CLASSES_ROOT\Directory\shell\QuarkCloudDrive.backup]
[-HKEY_CLASSES_ROOT\Directory\shell\QuarkCloudDrive.upload]

;; Baidu Netdisk
[-HKEY_CLASSES_ROOT\*\shellex\ContextMenuHandlers\YunShellExt]
[-HKEY_CLASSES_ROOT\*\shell\YunShellExplorerCommand]
[-HKEY_CLASSES_ROOT\Directory\shellex\ContextMenuHandlers\YunShellExt]
[-HKEY_CLASSES_ROOT\Directory\shell\YunShellExplorerCommand]
```

Save it as a `.reg` file and double-click to import; export the matching key as a backup first so a wrong deletion can be imported straight back. Writes under `HKEY_CLASSES_ROOT` need administrator rights, so allow the UAC prompt.

## Conclusion

The Armoury Crate entry in the context menu does not affect system performance, it just makes the menu longer. Still using the app, take method 1; uninstalled with the entry left behind, take method 2; unwilling to touch the registry, take method 3 — all three can be undone, and the only difference is whether "reversible" means an in-app switch, a re-imported registry backup, or a button in a tool.[^4]

## References

- [Adding a Markdown file type to the right-click New menu](add-md-to-context-menu.md): going the other way and putting an entry in
- [Fixing registry icon paths by hand](fix-registry-display-icon/index.md): finding a path by GUID

[^1]: [Armoury Crate official support page](https://www.asus.com/cn/support/FAQ/1044459/)

[^2]: [Huorong Security](https://www.huorong.cn/)

[^3]: [Geek Uninstaller official download](https://geekuninstaller.com/)

[^4]: [Windows registry basics — Microsoft Support](https://support.microsoft.com/zh-cn/windows)
