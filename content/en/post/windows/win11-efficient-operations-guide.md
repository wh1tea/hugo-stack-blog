---
title: Windows 11 Efficient Operations and Shortcuts Guide
slug: win-shortcuts-guide
date: 2026-07-18
description: The high-frequency Windows 11 shortcuts and efficiency tricks — window management, horizontal scrolling, virtual desktops, File Explorer and system-wide actions — laid out as tables by category.
tags:
  - shortcut
  - productivity
  - keyboard
  - virtual-desktop
categories:
  - windows
---

> Windows 11 shortcuts organised by scenario, each one paired with what actually happens when you press it. Window management, horizontal scrolling and virtual desktops get their own sections, and anywhere a mouse drag can be avoided, it is.[^1]

## Basic shortcuts (the ones worth memorising)

| Shortcut              | What it does                                                       |
| --------------------- | ------------------------------------------------------------------ |
| `Ctrl + C`            | Copy the selection                                                 |
| `Ctrl + X`            | Cut the selection                                                  |
| `Ctrl + V`            | Paste what was copied or cut                                       |
| `Ctrl + Z`            | Undo the last action                                               |
| `Ctrl + Y`            | Redo an undone action                                              |
| `Alt + F4`            | Close the current window or program                                |
| `Alt + Tab`           | Switch between open windows (hold Alt and keep pressing Tab to step through them) |
| `Alt + Shift + Tab`   | Switch windows in reverse                                          |
| `Ctrl + Shift + Esc`  | Open Task Manager directly                                         |
| `Ctrl + Alt + Delete` | Open the security options screen (Task Manager, Lock and so on)    |
| `Win + D`             | Show the desktop (press again to bring every window back) — more useful than `Win + M` |
| `Win + M`             | Minimise all windows (restore with `Win + Shift + M`)              |
| `Win + E`             | Open File Explorer                                                 |
| `Win + R`             | Open the Run dialog                                                |
| `Win + L`             | Lock the computer                                                  |
| `Win + Pause/Break`   | Open the System properties window                                  |

## Window management: snapping, switching and layouts

Windows 11 improved Snap Layouts, and the keyboard is faster than hovering with the mouse.

| Shortcut                  | What it does                                                       |
| ------------------------- | ------------------------------------------------------------------ |
| `Win + Tab`               | Open Task View to see every window and virtual desktop thumbnail    |
| `Win + Up`                | Maximise the current window                                        |
| `Win + Down`              | Minimise or restore the current window (restores if maximised)      |
| `Win + Left/Right`        | Snap the window to the left or right half (press again for a quarter of the screen) |
| `Win + Shift + Left/Right` | Move the current window to the other monitor (multi-monitor setups) |
| `Win + Z`                 | Open the snap layout menu for the current window (arrow keys and Enter to choose) |
| `Win + T`                 | Cycle through apps on the taskbar (Enter opens one)                |
| `Win + Number (1-9)`      | Open the pinned program at that position on the taskbar (or switch to its open instance) |

**Working as a sequence:**

- Snap with `Win + Left/Right` first, then adjust the vertical extent with `Win + Up/Down` to build a multi-tasking workspace quickly.
- While snapping, Windows 11 suggests other windows to fill the empty space; `Win + Z` speeds the layout up further.

## Horizontal scrolling and navigation: stop dragging the scrollbar

Horizontal scrolling is a frequent need in Excel, on long code lines and on wide web pages. These three techniques remove the mouse drag entirely.

### Shift + wheel (external mouse)

Hold `Shift` while scrolling the wheel up or down and the page pans left and right. It works in most applications: browsers, Excel, VS Code, PDF readers.

**Where it earns its keep:**

- Browsing dozens of columns of data in Excel.
- Reading very long lines in a code editor (with word wrap off).
- Panning across wide images or timelines in a browser.

### Jump to the edges (Ctrl + arrow keys, Home/End)

In text, tables or file lists, moving one character at a time with the arrow keys is far too slow; these combinations move in jumps:

| Shortcut                | Effect                                                                    |
| :---------------------- | :------------------------------------------------------------------------ |
| `Ctrl + ←` / `Ctrl + →` | Move by **word** in text; in Excel jump to the left or right edge of the current data region |
| `Ctrl + Home`           | Jump to the **start** of the document or sheet (A1, or the first line of the file) |
| `Ctrl + End`            | Jump to the **end** of the document or sheet (the last cell holding data, or the last line of the file) |

In Excel, `Ctrl + arrow key` jumps along the row or column to the boundary of the contiguous non-empty region, and adding `Ctrl + Shift + arrow key` selects that whole region — a large speed-up for data work.

### Two-finger swipe (the laptop's own gesture)

On a laptop, put two fingers together on the touchpad and swipe left or right and the page scrolls horizontally. The gesture is on by default in Windows 11, and its sensitivity is adjustable under Settings → Bluetooth & devices → Touchpad.

| Method          | Works on        | Advantage                              |
| :-------------- | :-------------- | :------------------------------------- |
| Shift + wheel   | External mouse  | No extra hardware, works immediately    |
| Two-finger swipe | Laptop touchpad | One-handed and natural                 |
| Ctrl + arrow keys | Keyboard      | Jumps rather than scrolls, so it is more precise |

**Recommendation:** use whichever suits the hardware in front of you; the three complement each other.

## File Explorer shortcuts

| Shortcut                | What it does                      |
| ----------------------- | --------------------------------- |
| `Alt + D` or `Ctrl + L` | Select the address bar            |
| `Alt + ↑`               | Go to the parent directory        |
| `Alt + ←/→`             | Navigate back / forward through history |
| `Ctrl + N`              | Open a new window in the current folder |
| `Ctrl + Shift + N`      | Create a new folder               |
| `Alt + Enter`           | View the properties of the selection |
| `F2`                    | Rename the selected file or folder |
| `Ctrl + D`              | Delete the file to the Recycle Bin |
| `Shift + Delete`        | Delete permanently (skips the Recycle Bin) |
| `Ctrl + W`              | Close the current File Explorer window |

## System and settings shortcuts

| Shortcut              | What it does                                                 |
| --------------------- | ------------------------------------------------------------ |
| `Win + I`             | Open the Settings app                                        |
| `Win + A`             | Open the Action Center (quick settings and notifications)     |
| `Win + N`             | Open the notification and calendar panel                      |
| `Win + P`             | Switch the projection / display mode (PC screen only, Extend, Duplicate and so on) |
| `Win + H`             | Start voice typing (dictation)                                |
| `Win + S` / `Win + Q` | Open search                                                  |
| `Win + G`             | Open the Game Bar (Xbox Game Bar)                             |
| `Win + K`             | Open the Connect panel (cast to or connect a device)          |
| `Win + U`             | Open accessibility settings                                  |
| `Win + Plus (+)`      | Open Magnifier and zoom in                                    |
| `Win + Minus (-)`     | Zoom Magnifier out                                            |
| `Win + Esc`           | Close Magnifier                                               |

## Screenshot and recording shortcuts

| Shortcut          | What it does                                                                |
| ----------------- | --------------------------------------------------------------------------- |
| `Win + PrtSc`     | Capture the full screen and save it to the Pictures > Screenshots folder     |
| `PrtSc`           | Capture the full screen to the clipboard                                    |
| `Win + Shift + S` | Open Snipping Tool, pick a region (rectangle, freeform, window or full screen) and capture it to the clipboard |
| `Win + Alt + R`   | Start or stop screen recording (Xbox Game Bar)                              |

## Virtual desktops: separating your work

Virtual desktops are one of the highlights of Windows 11 and suit separating work, study and entertainment.[^2]

| Shortcut                  | What it does                                            |
| ------------------------- | ------------------------------------------------------- |
| `Win + Ctrl + D`          | Create a new virtual desktop                             |
| `Win + Ctrl + Left/Right` | Switch left or right between virtual desktops            |
| `Win + Ctrl + F4`         | Close the current virtual desktop (its windows move to the previous one) |

> **Tip:** give each desktop its own wallpaper so you can tell them apart at a glance; right-click a program icon on the taskbar to pin it to a specific virtual desktop.

## Browser and text editing shortcuts (common to most apps)

| Shortcut                  | What it does                            |
| ------------------------- | --------------------------------------- |
| `Ctrl + T`                | Open a new tab in the browser           |
| `Ctrl + W` or `Ctrl + F4` | Close the current tab                   |
| `Ctrl + Shift + T`        | Reopen the most recently closed tab     |
| `Ctrl + Tab`              | Switch to the next tab                  |
| `Ctrl + Shift + N`        | Open an incognito / private window (browsers) |
| `Ctrl + B`                | Toggle bold (in editors that support it) |
| `Ctrl + I`                | Toggle italic                           |
| `Ctrl + U`                | Toggle underline                        |
| `Ctrl + A`                | Select everything                       |
| `Shift + arrow keys`      | Select character by character or line by line |
| `Ctrl + Shift + arrow keys` | Select by word (the counterpart of `Ctrl + arrow key`) |

**Terminal only** (Windows Terminal / CMD / PowerShell):

- `Ctrl + Shift + C` / `Ctrl + Shift + V`: copy / paste (the terminal also supports right-click by default).
- `Ctrl + R`: search command history.

## Other useful shortcuts

| Shortcut                 | What it does                               |
| ------------------------ | ------------------------------------------ |
| `Win + Space`            | Switch input method                        |
| `Win + Ctrl + Shift + B` | Restart the graphics driver (fixes a black screen or display trouble) |
| `Win + .` / `Win + ;`   | Open the emoji, clipboard history and symbol panel |
| `Win + V`                | Open clipboard history (must be enabled in Settings first) |

## Techniques that actually save time

### Use virtual desktops properly

- Create a separate desktop per task (work, entertainment, study) and switch with `Win + Ctrl + Left/Right`.
- Drag windows between desktops in Task View (`Win + Tab`) to stay focused.

### Tune the taskbar and Start menu

- Pin frequently used programs to the taskbar and launch them with `Win + number`.
- Adjust the Start menu layout under Settings > Personalization > Start and remove tiles you rarely use.
- Turn on taskbar auto-hide (Settings > Personalization > Taskbar) to reclaim screen space.

### Reach files quickly

- Pin frequently used folders to Quick Access in File Explorer (right-click the folder > Pin to Quick Access).
- Use `Win + E` to open it and `Ctrl + Shift + N` to create a folder on the spot.

### Use clipboard history

- Enable clipboard history (`Win + V`) so several copied items are kept (text and images) and can be pasted repeatedly.
- Sync the clipboard to the cloud (Settings > System > Clipboard) to share it across several Windows devices.

### Search and run

- Use search (`Win + S`) to find files, apps or settings quickly.
- Type `calc` (Calculator), `notepad` (Notepad) and the like into the Run dialog (`Win + R`) to launch programs directly.
- Useful commands: `cmd` (Command Prompt), `powershell`, `shutdown /s /t 0` (shut down immediately), `ipconfig` (view network information).

### Combining split screen with multi-tasking

- In Excel, jump to the target row with `Ctrl + arrow key`, pan to the target column with `Shift + wheel`, then select the region with `Ctrl + Shift + arrow keys` — one continuous motion.
- With several monitors, `Win + Shift + Left/Right` moves the current window to another display.

### Customising and extending shortcuts

- Use Microsoft PowerToys to define your own shortcuts or remap the keyboard. Its FancyZones feature builds complex window layouts for multi-monitor users.
- PowerToys also provides Keyboard Manager for resolving shortcut conflicts.[^3]

### Closing background programs

- Open Task Manager with `Ctrl + Shift + Esc` to see resource usage and end tasks.
- Clean up startup items regularly (Task Manager > Startup) to shorten boot time.

### Voice typing and accessibility

- Use the voice typing shortcut (`Win + H`) to turn speech into text quickly, which suits notes and long-form input.
- Adjust high contrast, Magnifier and so on under Settings > Accessibility to tune the visual experience.

### Cloud services and OneDrive

- Sync important files to OneDrive so they are reachable anywhere.
- Use OneDrive Files On-Demand to save local storage (right-click the OneDrive folder > Free up space).

### Updates and maintenance

- Keep Windows 11 current (Settings > Windows Update) for new features and performance work.
- Clean temporary files with Disk Cleanup or Storage Sense (Settings > System > Storage).

## Practising them together

The value of these shortcuts comes from combining them, not from memorising them in isolation. Work through them by category and you have muscle memory within a week:

- **Day one:** basics (Ctrl+C/V/Z/Y, Alt+Tab, Win+D/E/R/L).
- **Day two:** window management (Win+arrows, Win+Tab, Win+number).
- **Day three:** horizontal scrolling (Shift+wheel, Ctrl+arrow keys, touchpad gesture).
- **Day four:** virtual desktops (Win+Ctrl+D / Left / Right / F4).
- **Day five:** system-wide (Win+I/S/V/Shift+S/H).
- **Days six and seven:** practise deliberately in real work.

Every shortcut you internalise is one less mouse movement, and the accumulation shows up as noticeably smoother operation.

## Caveats

- **Shortcut conflicts:** third-party software may already claim a shortcut; check its settings or sort it out with PowerToys.
- **System differences:** some features (voice typing, for instance) vary with the Windows 11 build or the regional settings.
- **Learning curve:** virtual desktops and split screen take getting used to; start with the simple parts and expand.

## References

- [The Win+R run dialog: command reference and tips](how-to-use-run.md): the command list for the Run dialog
- [Windows 11 local software cheat sheet](win11-software-cheatsheet.md): the programs these shortcuts point at

[^1]: [Windows 11 keyboard shortcuts for accessibility](https://support.microsoft.com/zh-cn/accessibility/windows/windows-keyboard-shortcuts-for-accessibility)

[^2]: [Tips for using virtual desktops in Windows 11](https://support.microsoft.com/zh-cn/windows/experience/configure-multiple-desktops-in-windows)

[^3]: [Keyboard shortcuts in Microsoft 365](https://support.microsoft.com/zh-cn/office/keyboard-shortcuts)
