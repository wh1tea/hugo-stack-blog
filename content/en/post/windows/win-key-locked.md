---
title: "Win Key Dead: Check Whether It Is Locked First"
slug: win-key-locked
date: 2023-05-12T17:00:00+08:00
description: Three reasons the Win key stops responding — the keyboard's own Fn lock, a rewritten Scancode Map, or software swallowing the key — with the command to confirm each cause and how to recover.
tags:
  - windows
  - keyboard
  - shortcut
categories:
  - windows
---

When a lone Win keypress does nothing and combinations fail as well, do not reinstall the driver yet: most of the time the keyboard has locked itself, or the keyboard mapping in the system has been changed.

## The keyboard's own lock (most common)

Plenty of mechanical and external keyboards offer a Win lock so you do not hit the key by accident while gaming. The combination varies by vendor:

- `Fn + Win` toggles it
- `Fn + Left Win` locks, `Fn + Right Win` unlocks (some 104-key boards)
- A few brands bury it in a function key (such as `Fn + F12`) — check the keyboard manual

A laptop's Game Mode switch may lock the Win key as a side effect. Try pressing through the options; if that restores it, this is the category.

## The system keyboard mapping was rewritten

Read this registry key:

```powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Keyboard Layout' |
  Select-Object -ExpandProperty 'Scancode Map' -ErrorAction SilentlyContinue
```

On a clean system there is no `Scancode Map` value under that key (measured in practice: absent by default on Win 11). If it exists, some program has changed the scancode mapping — key remapping tools, some gamepad drivers and remote control software all write it, and the Win key may have been mapped to a no-op. Order of handling: export a backup of that registry key first, then delete `Scancode Map`, then reboot.

## Software intercepting the key

Full-screen games, keyboard macro tools (PowerToys Keyboard Manager, AutoHotkey scripts) and remote control software can all swallow Win combinations. To confirm: exit the suspect process in Task Manager and try again, or reproduce it after a "clean boot" (disable every non-Microsoft service in `msconfig`).

## Web keyboard testers are no help here

The browser never receives the Win key: the system takes the keypress for itself (and opens the Start menu), so the page does not get the event. Testing whether the Win key is broken on a keyboard tester site is therefore pointless — plugging in a different keyboard is a faster check.

## Conclusion

The troubleshooting order: try the Fn combination unlock first, then inspect `Scancode Map`, then rule out software interception; only after all three are excluded do the driver and the keyboard hardware come into it.

## References

- [Windows 11 efficient operations and shortcuts guide](win11-efficient-operations-guide.md): what else the Win key can do
- [The Win+R run dialog: command reference and tips](how-to-use-run.md): confirm the keystroke arrives first
