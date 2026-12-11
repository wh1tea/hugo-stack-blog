---
title: "Win+R Run Window: Command Reference and Tips"
slug: how-to-use-run
date: 2026-07-14
description: A reference of common commands for the Win+R Run window, grouped by system management, Control Panel, network and remote access, plus history recall, path completion and environment variable tips.
tags:
  - windows
  - productivity
categories:
  - windows
---

> `Win + R`, or searching `run` from the `win` key, opens the Run window

## Command reference

### Core system management

These commands bring up the lowest-level management tools in one step.

| Command        | What it does                                  | Where the name comes from      |
| -------------- | --------------------------------------------- | ------------------------------ |
| `control`      | Open Control Panel                            | Control Panel                  |
| `regedit`      | Open Registry Editor                          | Registry Editor                |
| `gpedit.msc`   | Local Group Policy Editor (Pro/Enterprise)    | Group Policy Editor (MMC)      |
| `services.msc` | Local services                                | Services (MMC)                 |
| `compmgmt.msc` | Computer Management (disk management, device management and more) | Computer Management (MMC)      |
| `devmgmt.msc`  | Device Manager                                | Device Management (MMC)        |
| `diskmgmt.msc` | Disk Management                               | Disk Management (MMC)          |
| `secpol.msc`   | Local Security Policy                         | Security Policy (MMC)          |
| `eventvwr.msc` | Event Viewer                                  | Event Viewer (MMC)             |
| `msconfig`     | System Configuration Utility (manages startup items) | Microsoft System Configuration |
| `winver`       | Show the Windows version                      | Windows Version                |
| `msinfo32`     | Show detailed system information              | Microsoft Info (32-bit)        |

### Control Panel extensions (.cpl)

Commands with the `.cpl` suffix open a specific settings panel directly.

| Command        | What it does                              | Where the name comes from       |
| -------------- | ----------------------------------------- | ------------------------------- |
| `appwiz.cpl`   | Programs and Features (uninstall software) | Application Wizard              |
| `ncpa.cpl`     | Network connection settings               | Network Connections Properties? |
| `sysdm.cpl`    | System properties (including environment variables) | System Device Manager?          |
| `firewall.cpl` | Windows Firewall settings                 | Firewall                        |
| `inetcpl.cpl`  | Internet properties                       | Internet Control Panel          |
| `desk.cpl`     | Display settings / screen resolution      | Desktop                         |
| `powercfg.cpl` | Power options                             | Power Configuration             |
| `mmsys.cpl`    | Sound and audio devices                   | Multimedia System               |

### Everyday utilities

Windows' own small tools, called directly.

| Command             | What it does      | Where the name comes from    |
| ------------------- | ----------------- | ---------------------------- |
| `calc`              | Calculator        | Calculator                   |
| `notepad`           | Notepad           | Notepad                      |
| `mspaint`           | Paint             | Microsoft Paint              |
| `write` / `wordpad` | WordPad           | WordPad (formerly Write)     |
| `snippingtool`      | Snipping Tool     | Snipping Tool                |
| `osk`               | On-Screen Keyboard | On-Screen Keyboard          |
| `charmap`           | Character Map     | Character Map                |
| `magnify`           | Magnifier         | Magnifier                    |

### Network and remote access

| Command       | What it does              | Where the name comes from          |
| ------------- | ------------------------- | ---------------------------------- |
| `cmd`         | Command Prompt            | Command                            |
| `powershell`  | PowerShell terminal       | PowerShell                         |
| `mstsc`       | Remote Desktop Connection | Microsoft Terminal Services Client |
| `\\<IP address>` | Open a shared folder      | Network path format                |

### Troubleshooting and logs

| Command    | What it does                                  | Where the name comes from |
| ---------- | --------------------------------------------- | ------------------------- |
| `taskmgr`  | Task Manager                                  | Task Manager              |
| `eventvwr` | Event Viewer                                  | Event Viewer              |
| `resmon`   | Resource Monitor                              | Resource Monitor          |
| `perfmon`  | Performance Monitor                           | Performance Monitor       |
| `dxdiag`   | DirectX Diagnostic Tool (view hardware configuration) | DirectX Diagnostic        |
| `cleanmgr` | Disk Cleanup                                  | Clean Manager             |

### Users and permissions

| Command                  | What it does                             | Where the name comes from      |
| ------------------------ | ---------------------------------------- | ------------------------------ |
| `lusrmgr.msc`            | Local Users and Groups (Pro/Enterprise)  | Local User Manager (MMC)       |
| `netplwiz`               | Advanced user account management         | Network Place Wizard           |
| `control userpasswords2` | User Accounts                            | Control Panel + User Passwords |

### System actions and folder shortcuts

| Command                 | What it does                             | Where the name comes from   |
| ----------------------- | ---------------------------------------- | --------------------------- |
| `explorer`              | Open File Explorer (`Win + E`)           | Windows Explorer            |
| `%temp%`                | Open the temporary folder                | Environment variable (Temp) |
| `shell:startup`         | Open the Startup folder                  | Shell command               |
| `shutdown -s -t <seconds>` | Shut down after a delay              | Shutdown                    |
| `shutdown -a`            | Cancel a scheduled shutdown              | Abort                       |
| `shutdown -r -t <seconds>` | Restart after a delay                | Reboot                      |
| `logoff`                | Sign the current user out                | Log Off                     |

## Practical tips

### Run as administrator

For commands that need higher privileges — changing system configuration, say — **do not press Enter** after typing; press **`Ctrl + Shift + Enter`** instead and the program runs as administrator. That shortcut matters for editing system files and carrying out advanced management tasks.

### Walking back through the command history

The Run window remembers the commands you have run most recently. Open it and press the **up arrow (↑)** to step back through them one at a time, or the **down arrow (↓)** to move forward again. It saves retyping common commands, and the history holds up to 26 entries.

### Path autocompletion

When typing a path into the Run window, press **`Tab`** to complete it automatically instead of typing the whole thing out.

### URLs and file paths directly

Beyond system commands, the Run window accepts several other kinds of input:

- A URL (such as `www.google.com`), which opens the browser at that site
- A folder path (such as `C:\Windows`), which opens that folder
- A file name or program name, which launches the matching program

### Using environment variables

System environment variables work in the Run window as quick jumps:

- `%temp%` — opens the current user's temporary folder
- `%appdata%` — opens the application data folder
- `%userprofile%` — opens the user directory

### Custom quick launch

To start a third-party program quickly from Win+R, copy a **shortcut (.lnk)** to it into `C:\Windows`. Typing the shortcut's file name in the Run window (such as `vscode`) then launches that program.

## A mnemonic for the commands

Plenty of Win+R commands follow a pattern:

- **`taskmgr`** = task + mgr (manager) → Task Manager
- **`cleanmgr`** = clean + mgr (manager) → Disk Cleanup
- **`calc`** = short for calculator
- **the `.msc` suffix** = **.msc (Microsoft Management Console snap-in)**, the snap-in configuration file saved by the Windows Microsoft Management Console (MMC) for system administration and automation, as in `services.msc` and `devmgmt.msc`
- **the `.cpl` suffix** = a Control Panel item, as in `ncpa.cpl` and `appwiz.cpl`

## Typical scenarios

### Scenario 1: the machine freezes

`Win + R` → type `taskmgr` → Enter, and Task Manager is up to kill the unresponsive program. It is more elegant and faster than `Ctrl + Alt + Delete`.

### Scenario 2: slow startup

`Win + R` → type `msconfig` → Enter, then disable unnecessary startup items on the Startup tab.

### Scenario 3: no network connection

`Win + R` → type `ncpa.cpl` → Enter, which goes straight to network connections to check the adapter or change the IP configuration.

### Scenario 4: freeing up the C drive

`Win + R` → type `%temp%` → Enter, select everything (Ctrl+A) and delete all the temporary files at once; or type `cleanmgr` for Disk Cleanup.

### Scenario 5: checking the hardware

`Win + R` → type `dxdiag` → Enter, and the full hardware configuration and system information are right there.

## Appendix: `cd` does not switch drives in cmd

Open a command line from the Run window with `cmd`, and `cd D:\Projects` changes only the "current directory" on the D drive — the prompt stays on C, because cmd's `cd` does not switch drives:

```cmd
C:\Users\<username>>cd D:\Projects

C:\Users\<username>>
```

Three ways to switch:

```cmd
C:\Users\<username>>cd /d D:\Projects
D:\Projects>

C:\Users\<username>>D:
D:\Projects>

C:\Users\<username>>pushd D:\Projects
D:\Projects>
```

`cd /d` switches the drive and enters the target directory in one step; `D:` switches only the drive, and the directory is remembered from the earlier `cd`; `pushd` pushes onto a stack, and `popd` takes you back. PowerShell has no such problem — `Set-Location D:\Projects` just works.

## References

- [Windows 11 efficiency and keyboard shortcut guide](win11-efficient-operations-guide.md): shortcuts and window management
- [The Windows development environment](dev-env-map.md): where the tools these commands open are installed
