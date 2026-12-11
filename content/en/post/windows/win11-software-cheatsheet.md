---
title: Windows 11 Local Software Cheat Sheet
slug: win11-software-cheatsheet
date: 2026-11-16T06:00:00+08:00
description: Starting from x86, x64 and ARM64, this is the local software on a Windows 11 machine grouped by purpose, with licence tags, install paths and the commands for auditing your own list.
tags:
  - windows
  - software
  - cheatsheet
  - installation
categories:
  - windows
---

This is not a list of must-install recommendations. It is a base map of what is on the machine, what each program does and how its licence works. For day-to-day operations and shortcuts, see [Windows 11 Efficient Operations and Shortcuts Guide](win11-efficient-operations-guide.md).

The tags used in the tables below:

- **Open source**: source is public and the software is usually free to use; commercial use and redistribution still depend on the specific licence.
- **Free**: free to use, source not necessarily public.
- **Freemium**: core features are free; Pro tiers, advanced features or commercial licences are paid.
- **Paid**: requires a one-off purchase or a subscription.

## Read the installer first: x86, x64, ARM64

The first thing you meet when downloading software is not features but architecture. Pick the wrong one and the installer may refuse outright, or install and then crash on launch.

| Label  | Meaning                                        | Runs on                   | Notes                                                   |
| :----- | :--------------------------------------------- | :------------------------ | :------------------------------------------------------ |
| x86    | 32-bit x86, also called 32-bit or i386         | 32-bit and 64-bit Windows | 4 GB memory addressing limit, common in old software    |
| x64    | 64-bit x86, also called x86-64, AMD64 or win64 | 64-bit Windows            | The most common label, cannot be installed on 32-bit Windows |
| ARM64  | 64-bit ARM, also called aarch64                | ARM64 Windows             | Snapdragon laptops and the like, can emulate x64/x86    |
| x86_64 | Another spelling of x64                        | Same as x64               | Do not read it as "the 64-bit build of x86"             |
| amd64  | Another spelling of x64                        | Same as x64               | Not exclusive to AMD processors, Intel uses it too      |

A few points that get mixed up:

- **Check the machine first**: Settings → System → System info → System type, or run `$env:PROCESSOR_ARCHITECTURE` in PowerShell. `AMD64` means x64; an ARM laptop returns `ARM64`; an old machine may return `x86`.
- **Compatibility**: 64-bit Windows runs both x86 and x64. ARM64 Windows runs ARM64 and, through an emulation layer, x64/x86. 32-bit Windows runs x86 only.
- **Two Program Files folders**: `C:\Program Files` holds 64-bit programs by default and `C:\Program Files (x86)` holds 32-bit ones. 32-bit programs run on a 64-bit system through WOW64, so one product can end up with both sets installed.
- **What to pick on the download page**: prefer x64; when the page only offers x86, a 64-bit system can still install it; on an ARM laptop prefer ARM64 and fall back to x64 emulation when there is no ARM64 build. Drivers must match the architecture — a 32-bit driver cannot be installed on a 64-bit system.

## Installers beyond EXE: MSI, portable builds and package managers

They all start with a double-click, but the mechanics differ a lot. Knowing the form saves half the pitfalls.

| Form            | Typical files                          | Install method             | Uninstall method                        | Notes                                                                    |
| :-------------- | :------------------------------------- | :------------------------- | :-------------------------------------- | :----------------------------------------------------------------------- |
| MSI             | `.msi`                                 | Double-click or `msiexec /i` | Apps and features                       | Windows Installer database, supports silent installs, common in enterprise deployment |
| EXE installer   | `setup.exe`, `install.exe`            | Next, next, finish         | Apps and features or its own uninstaller | Usually NSIS (Nullsoft Scriptable Install System), Inno Setup or InstallShield; may bundle extras |
| Portable        | `.zip`, `.7z`, a single exe           | Extract and run            | Delete the directory                    | Writes no uninstall entry, config may sit in the program directory, runs from a USB stick |
| MSIX/Store      | `.msix` (Microsoft app package format), Store apps | The Store or a double-click | Apps and features          | Sandboxed with restricted permissions, updated through the Store          |
| Package manager | `winget`, `scoop`, `choco`           | Command line               | Command line                            | Unified install and upgrade; scoop is close to portable                   |

A few more terms:

- **An MSI is not a fancier EXE.** It records installation data as a database, so repair, uninstall and silent install are all better defined, which is why enterprise bulk deployment prefers it. `msiexec /i package.msi /qn` is a silent install with no interface at all.
- **EXE installers** usually wrap one of NSIS (Nullsoft Scriptable Install System), Inno Setup or InstallShield. The "next" screens may push a browser, an archiver or a toolbar; choose the custom install and clear the boxes you do not want.
- **Portable builds** are also called green builds or no-install builds. They normally write no registry keys or uninstall entries, so deleting the directory is the uninstall; some still write config to `%APPDATA%`, so check the program directory for `data` or `config` folders before deleting anything.
- **MSIX/Store apps** (the Microsoft app package format) behave like phone apps: they live in a sandbox, cannot casually touch `Program Files` and have restricted permissions.
- **Package managers** suit command-line tools and common GUI programs. `winget list` shows what is installed, `winget upgrade` shows what can be upgraded, `scoop list` shows what scoop installed.
- **Online versus offline installers**: a file name containing `web` is usually only a downloader that needs a connection during installation; `offline` or `full` means the complete package, which is the one to take without a network.
- **A single-file EXE is not necessarily portable.** Some single-file builds are just self-extracting installers that still write to the registry and show a wizard; whether it has an uninstall entry is the clearest test.

The forms you will meet most often:

```text
setup.exe / install.exe      common file names for an EXE installer
package.msi                  an MSI installer package
msiexec /i package.msi /qn   silent install
scoop list                   what scoop has installed
where.exe command            which location on PATH a command resolves to
```

## Where programs install, and how to remove them

Windows spreads programs across a few places by default:

- 64-bit programs: `C:\Program Files`
- 32-bit programs: `C:\Program Files (x86)`
- Current user only: `%LOCALAPPDATA%\Programs`
- Custom directory: `D:\Program Files`, for instance

Some judgement calls:

- **Installing to D: only moves the program files**; the registry entries, Start menu entries and uninstall entries stay on C:.
- **Uninstall through Settings → Apps → Installed apps or the program's own uninstaller**, never by deleting the `Program Files` folder. Deleting it leaves services, drivers and registry keys behind, and the next install of the same product can then conflict.
- **Portable builds are the reverse**: deleting the directory is the uninstall. If important configuration lives in the program directory, copy the whole folder away before deleting it.
- **User data usually sits in `%APPDATA%`, `%LOCALAPPDATA%` or `Documents`** and uninstalling may leave it in place. Back up browser profiles, editor extensions and chat history before a reinstall.
- **Choosing "install for me only" usually needs no administrator**, and the program lands in `%LOCALAPPDATA%\Programs`; "install for all users" needs administrator and lands in `Program Files`.

## System, files and screenshots

This group covers what you touch every day: finding files, unpacking archives, viewing images, taking screenshots and uninstalling.

| Software         | Version | What it does                                                                                        | Tag         |
| :--------------- | :------ | :-------------------------------------------------------------------------------------------------- | :---------- |
| Everything       | 1.4.1   | Answers a file-name search across every disk in a second, far faster than File Explorer; it only indexes, it does not move files | Free        |
| PowerToys        | 0.96.1  | Microsoft's own productivity toolset: window layouts, bulk rename, colour picker and keyboard mapping | Open source |
| Bandizip         | 6.29    | Compression and extraction with a handy context menu, image preview inside archives and automatic extraction | Freemium    |
| Honeyview        | 5.53    | Fast for manga and images, and it turns pages straight out of an archive                             | Free        |
| Geek Uninstaller | 1.6     | Uninstalls software and clears the leftovers, cleaner than the built-in uninstaller                  | Freemium    |
| UsbTreeView      | 4.8     | Expands USB devices into a port tree, for troubleshooting "I plugged it in and nothing happened"      | Free        |
| Snipaste         | 2.11    | Pins a screenshot to the screen so you do not switch windows while copying from a reference; F1 captures, F3 pins | Freemium    |
| Huorong Security | 6.0     | Lightweight antivirus plus pop-up blocking, free for personal use; one antivirus per machine is enough | Free        |

## Hardware monitoring and performance

Open these only when building a machine, stress testing or chasing stutter; they do not need to sit in the tray the rest of the time.

| Software            | Version | What it does                                                                                                  | Tag         |
| :------------------ | :------ | :------------------------------------------------------------------------------------------------------------ | :---------- |
| OpenHardwareMonitor | 0.9.6   | Open-source hardware monitoring for temperature, voltage and fan speed; the version is old and may not read newer platforms in full | Open source |
| Core Temp           | 1.18    | CPU temperature and power only, can sit in the tray, convenient for watching temperatures during a stress test  | Free        |
| FanControl          | 285     | Draws fan curves against temperature and manages CPU and case fans together; free but the source is not public | Free        |
| GPU-Z               | 2.61    | Graphics card specifications, sensors and BIOS, the usual tool when buying or checking a card                  | Free        |
| CrystalDiskMark     | 9.0     | Sequential and random disk benchmarks, the way to verify performance after an SSD upgrade                      | Free        |
| NVIDIA App          | 11.0    | NVIDIA driver updates, game tuning and ShadowPlay capture, the replacement for GeForce Experience              | Free        |
| GPU Tweak III       | 1.7     | Overclocking, fan curves and monitoring for ASUS cards; some features may be limited on other brands            | Free        |
| PawnIO              | 2.2     | The low-level driver that lets FanControl and friends read motherboard sensors; nothing to open after installing | Open source |
| WPTx64              | 8.100   | Windows Performance Toolkit, with wpr and wpa for system-wide performance traces                               | Free        |

## Browsers, network and communication

Two or three browsers are enough, as long as accounts and bookmarks sync; network tools follow the scenario.

| Software    | Version | What it does                                                                     | Tag         |
| :---------- | :------ | :------------------------------------------------------------------------------- | :---------- |
| Chrome      | 157     | The main browser, with the least friction for extensions and account sync        | Free        |
| Edge        | 157     | Ships with the system and covers PDF reading, translation and IE mode, worth keeping | Free        |
| Firefox     | 160     | An independent engine, useful as a backup or for private browsing, and some sites work better in it | Open source |
| Clash Verge | 2.5     | Proxy client on the mihomo core with rule-based routing; it carries no nodes, so supply your own subscription | Open source |
| TeamSpeak   | 5.0     | Low-latency voice for group gaming, and it can connect to a self-hosted server    | Free        |

## Office, reading and writing

This group spans documents, notes, ebooks and formula entry. The real question is not which is best but who the file has to reach: if the deliverable is a Word document, use Office; if a note will be maintained for years, use Markdown.

| Software             | Version | What it does                                                                              | Tag         |
| :------------------- | :------ | :---------------------------------------------------------------------------------------- | :---------- |
| Office               | 2019    | Local Word, Excel and PowerPoint, a one-off purchase rather than a Microsoft 365 subscription | Paid        |
| Microsoft OfficePLUS | —       | Microsoft's official template and asset plugin, for finding layouts for slides and CVs     | Free        |
| Typora               | 1.14    | WYSIWYG Markdown editor; exporting to PDF or Word is painless                              | Paid        |
| Obsidian             | 1.14    | A local Markdown vault with strong backlinks and plugins; free for personal use, sync and publishing are paid | Freemium    |
| calibre              | 9.15    | Ebook library management, format conversion and metadata fetching, standard kit for Kindle users | Open source |
| Pandoc               | 3.3     | The Swiss army knife of document conversion on the command line: Markdown, DOCX, HTML and PDF in any direction | Open source |
| Mathpix              | 03.00   | Screenshots of formulas into LaTeX, far less typing for papers and notes; the free quota is limited | Freemium    |
| ShouXin IME          | 3.3     | A lightweight Chinese input method with no ads and no pop-ups; its dictionary is weaker than the big vendors' | Free        |

## Image, video and audio

Playback, screen recording, animated wallpapers and key visualisation all sit here. Most are opened for a specific task and do not need to start with the system.

| Software            | Version | What it does                                                                        | Tag         |
| :------------------ | :------ | :------------------------------------------------------------------------------------ | :---------- |
| PotPlayer           | 26.08   | Local video player: fast to start, light on resources, good subtitle support          | Free        |
| VLC                 | 3.0     | The universal player that will attempt a damaged file, a network stream or an obscure format, and transcode as well | Open source |
| OBS Studio          | 32.2    | Screen recording and live streaming with scenes and sources you can arrange           | Open source |
| Wallpaper Engine    | —       | Animated wallpapers from Steam, with plenty of Workshop content                       | Paid        |
| keyviz              | 2.1     | Shows keypresses and mouse actions on screen, for recording tutorials and demos        | Open source |
| MeowMic             | 0.2     | Real-time microphone noise reduction, BGM mixing and global shortcuts, for streaming and group gaming | Free        |
| NetEase Cloud Music | 3.1     | Listening, playlists and comments; Vinyl VIP unlocks higher audio quality and part of the catalogue | Freemium    |

## Development and runtimes

The most mixed group: editors, version control, language runtimes, containers and the Linux subsystem all live here. The finer layering and the PATH explanation are in [Windows development environment](dev-env-map.md); this only lists what is installed and what it is for.

### Editors and version control

| Software         | Version | What it does                                                                                    | Tag         |
| :--------------- | :------ | :---------------------------------------------------------------------------------------------- | :---------- |
| VS Code          | 1.146   | The main code editor, with a large extension ecosystem and convenient remote development          | Free        |
| WebStorm         | 2026.2  | JetBrains's JS/TS IDE, strong at refactoring and debugging; free for non-commercial personal use  | Freemium    |
| Git              | 2.55    | Version control on the command line; commits, branches and merges all go through it               | Open source |
| GitHub Desktop   | 3.6     | A Git GUI client for committing and reading diffs when you would rather not memorise commands     | Open source |
| DeepSeek Harness | 0.2     | A desktop AI coding agent; the app is free, model API usage is billed separately                  | Free        |

### Languages and runtimes

| Software        | Version   | What it does                                                                                      | Tag         |
| :-------------- | :-------- | :------------------------------------------------------------------------------------------------ | :---------- |
| Anaconda3       | 2024.06   | A Python distribution plus the conda package manager, with scientific libraries ready out of the box; free for personal use | Freemium    |
| Node.js         | 22 and 25 | The JS runtime, with versions switched through nvm-windows; 22.23.4 for daily work, 25.1 as a fallback | Open source |
| Eclipse Temurin | 21        | An OpenJDK 21 LTS build, for developing and running Java                                            | Open source |
| Go              | 1.26      | The Go toolchain, compiling single-file binaries                                                    | Open source |
| .NET SDK        | 10 and 6  | The development kit for C# and .NET, runtime included; 6.0 kept for older projects                  | Open source |
| PowerShell      | 7.6       | The cross-platform PowerShell, side by side with the 5.1 that ships with the system                 | Open source |

### Containers, sites and the system

| Software       | Version | What it does                                                                                     | Tag         |
| :------------- | :------ | :----------------------------------------------------------------------------------------------- | :---------- |
| Docker Desktop | 4.96    | A container development environment on the WSL2 backend; free for individuals and small teams      | Freemium    |
| Hugo           | 0.168   | Static site generator, suited to blogs and documentation                                           | Open source |
| Vim            | 9.1     | The modal editor in the terminal, quick for editing configuration on a server, with a steep learning curve | Open source |
| Unity Hub      | 3.17    | Unity engine and project manager; the personal edition is free below the revenue threshold         | Freemium    |
| WSL            | 2.6     | The Linux subsystem inside Windows, running Ubuntu and Linux toolchains                            | Free        |
| MATLAB         | R2024b  | Matrix maths, simulation and Simulink, common in engineering; commercial software, used under a licence | Paid        |

## Databases

Only three local databases are installed: one general client, one MySQL and one SQL Server Express.

| Software   | Version | What it does                                                                                              | Tag         |
| :--------- | :------ | :-------------------------------------------------------------------------------------------------------- | :---------- |
| DBeaver    | 26.1    | A general database client that connects to MySQL, SQL Server and PostgreSQL; the community edition is open source | Open source |
| MySQL      | 8.0.43  | Relational database with Server, Workbench, Shell and Router; GPL open source                              | Open source |
| SQL Server | 2022    | Microsoft's relational database, free Express edition, instance name `TEW_SQLEXPRESS`; the Developer edition is free too | Freemium    |

## Portable software

Portable builds write no uninstall entry, so the system's uninstall list never shows them.

| Software            | Version   | Notes                                                                         |
| :------------------ | :-------- | :---------------------------------------------------------------------------- |
| Geek Uninstaller    | 1.6.0.200 | Uninstall tool that clears leftovers and context-menu entries; runs from a USB stick too |
| UsbTreeView         | 4.8.0.0   | USB device tree and port occupancy, for diagnosing peripheral problems        |
| OpenHardwareMonitor | 0.9.6.0   | Open-source hardware monitoring, no installation needed                       |
| Snipaste            | 2.11.3    | Screenshots and pinning to the screen, with configuration in the program directory |
| LibreSprite         | 1.0.0.0   | Open-source pixel art editor, a fork of Aseprite, development build           |

A note on LibreSprite: it is the open-source fork of Aseprite, suited to sprites, pixel art and simple animation, licensed under GPLv2. The `development` in the directory name marks this as a development build, with fewer features and less stability than an official release; if you only want to draw, look for a stable version first.

Portable is not absolutely clean either: some programs write configuration to `%APPDATA%`, some write file associations to the registry. The test is simple — does it have an uninstall entry, and does its configuration travel with the program directory.

## Low-level components: do not uninstall these casually

A good share of the installation list is not software at all but runtimes, drivers and development components. A pile of VC++, .NET and SQL Server entries is no cause for alarm; other programs usually depend on them.

| Component                               | Purpose                                                     | Advice                                                    |
| :-------------------------------------- | :---------------------------------------------------------- | :-------------------------------------------------------- |
| Visual C++ Redistributable 2010–2022    | Many games and programs depend on it; x86 and x64 are two separate sets | Keep both; do not uninstall just because it looks duplicated |
| .NET Runtime and Desktop Runtime        | The runtime basis for C# and .NET programs; 6, 8 and 10 may coexist | Keep what applications require; an older version is not necessarily a substitute |
| NVIDIA driver components                | Graphics driver, HD Audio, PhysX, FrameView and so on       | Update them all through NVIDIA App, never uninstall individually |
| SQL Server shared components            | ODBC, OLE DB, Browser, Shared Management Objects            | Keep them while you still connect to SQL Server            |
| WebView2                                | The embedded browser engine many applications use, in Office and every kind of client | Do not uninstall it, or applications may show a blank window |
| Windows SDK and WPT                     | Development and profiling tools, wpr and wpa live inside    | Uninstall if you do not develop, keep it if you do         |
| Epic, XNA, VSTO and similar dependencies | Prerequisites of a game launcher or a development framework | Keep them while unsure; their footprint is usually small   |
| PawnIO                                  | The hardware sensor driver FanControl needs                 | Do not uninstall it while you use FanControl               |

## Audit your own machine

Once you have read someone else's list, generate your own. These commands run directly in PowerShell.

### List installed software with winget

```powershell
winget list
winget upgrade
```

`winget` is the package manager built into Windows and lists both Store apps and classic desktop programs. `winget list` shows what is installed, `winget upgrade` shows what has an update. If the command is missing, install App Installer from the Store.

### Complete the uninstall list from the registry

```powershell
$paths = @(
  'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*'
  'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*'
  'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*'
)
Get-ItemProperty $paths -ErrorAction SilentlyContinue |
  Where-Object DisplayName |
  Sort-Object DisplayName |
  Select-Object DisplayName, DisplayVersion, Publisher, InstallLocation
```

The three paths cover 64-bit programs, 32-bit programs and programs installed for the current user. `Where-Object DisplayName` filters out updates and patches that carry no name; `InstallLocation` is sometimes empty, which means the installer never wrote that field, not that the program is missing.

### Confirm the machine's architecture

```powershell
$env:PROCESSOR_ARCHITECTURE
Get-CimInstance Win32_Processor | Select-Object Name, Architecture
```

`AMD64` is x64, `ARM64` is ARM, `x86` is 32-bit. In `Win32_Processor`'s `Architecture`, 9 means x64 and 12 means ARM64.

### Find portable software

```powershell
Get-ChildItem 'D:\Program Files' -Recurse -Filter *.exe -File |
  Select-Object FullName
```

Change the path to your own portable software directory. Portable software is ultimately just exe files, so a different directory means a different path; to find where a command lives, use `where.exe <command>` and it lists every program of that name on PATH.

### Export a list with Geek

Geek's export produces an HTML list. Once exported, filter it by Publisher and install location, which is faster than clicking through Settings item by item.

### Find where a program is actually installed

```powershell
Get-Command code | Select-Object Source
where.exe code
```

`Get-Command` shows the command that finally resolves, `where.exe` lists every match on PATH. If the two disagree, there are usually two installations, or a stale path left behind in PATH.

## Field notes from a winget bulk upgrade

This time I upgraded every winget-sourced package with a single command:

```powershell
winget upgrade --all --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
```

Of 37 candidates, 35 were actually attempted: 4 failed outright and 31 reported success, 3 of which still needed cleanup. The tables above keep the pre-upgrade snapshot; this section records the versions actually reached and the pitfalls hit along the way.

### Before and after

| Software      | Before                    | After                     | Notes                                                                       |
| :------------ | :------------------------ | :------------------------ | :-------------------------------------------------------------------------- |
| Anaconda3     | 2024.06-1 / Python 3.12.4 | 2026.07-1 / Python 3.14.6 | The install location moved from D: to C:, so conda entry points had to be rebuilt |
| Pandoc        | 3.3                       | 3.14                      | Uninstalling the old version failed, and succeeded after elevation          |
| OBS Studio    | 32.2.1                    | 33.0.0                    | Quit OBS completely first                                                   |
| WSL           | 2.6.3                     | 3.0.5                     | An MSIX package, needs administrator                                        |
| GPU Tweak III | 1.7.8.6                   | 2.1.8.0                   | Reboot after installing                                                     |
| Git           | 2.55.0.3                  | 2.56.0.4                  | Fine                                                                        |
| Hugo          | 0.168.0                   | 0.170.0                   | Fine                                                                        |
| PowerShell    | 7.6.10                    | 7.6.10                    | The new version is MSIX, and winget does not upgrade across install technologies |
| Bandizip      | 6.29                      | 6.29                      | The old version was kept on purpose                                         |
| MySQL         | 8.0.43                    | 8.0.43                    | 8.4 only sat alongside it, and was removed afterwards                        |
| PowerToys     | 0.96.1                    | 0.96.1                    | winget did not detect the main program                                      |

### The four packages that really failed

| Software      | Symptom                          | Cause                                                                          | Fix                                                          |
| :------------ | :------------------------------- | :----------------------------------------------------------------------------- | :----------------------------------------------------------- |
| Bandizip 7.47 | `Installer hash does not match.` | The vendor replaced the package behind a fixed URL and the SHA256 in the winget manifest was not updated | Do not bypass the hash; wait for the manifest update or install by hand |
| Pandoc 3.14   | Uninstalling the old version returned `1603` | The MSI log shows `Error 1730`: uninstalling needs administrator, and both the cached MSI and the `D:\download` source were gone | Retry from an elevated PowerShell; failing that, install the 3.14 MSI, or repair 3.3 and uninstall again |
| OBS 33.0.0    | Installer returned `exit code 6` | OBS or a plugin still held the DLLs, so NSIS could not replace the files        | Exit OBS from the tray and confirm no `obs64.exe`; otherwise reboot and upgrade again |
| WSL 3.0.5     | `0x80073d28`                    | WSL is an MSIX package, a machine-wide install needs administrator, and `--silent` does not elevate | Run `winget upgrade` from an elevated PowerShell            |

Bandizip was deliberately left at 6.29 this time; Pandoc, OBS and WSL were all confirmed on the new version in `winget list` after the fixes. The "12 versions could not be determined" at the end of the log refers to uninstall entries with no version number such as Steam games and SQL Server, not to failures.

### Three packages that reported success but still needed cleanup

**Anaconda** had the largest impact. After winget reported success, the old directory `D:\ProgramData\anaconda3` was deleted and the new install landed in `C:\ProgramData\anaconda3`, but PATH and the conda initialisation block in PowerShell still pointed at D:, so `conda` and `python` did not work in a new terminal. The fix was to run `conda init powershell` again with the `conda.exe` from the new location and reopen the terminal. The existing `pixel_rpg` and `py_env` environments were still in the user directory and were not lost.

One more detail: `auto_activate_base` is `False`, so a new terminal does not enter base automatically and `python` only exists after `conda activate base`. That is not an install failure.

**MySQL** was a fake upgrade. winget reported `Successfully installed` for 8.4.9, but 8.0 and 8.4 merely sat side by side in two directories: the `MySQL80` service still ran 8.0, and port 3306, the data directory and the `mysql` client were all still 8.0; 8.4 had no service and no data directory, so only its binaries were installed. A real cross-major upgrade has to go through the MySQL Installer migration flow, and 8.4 must not be pointed straight at 8.0's `Data` directory. In the end 8.4 was uninstalled and 8.0 kept. MySQL Workbench likewise ended up with both 26.10 and 8.0 CE, a duplicate of the same kind, so uninstall whichever you do not need.

**GPU Tweak III** reported `Restart your PC to finish installation.` after installing, and the registry already read 2.1.8.0, but `PendingFileRenameOperations` still held files waiting to be replaced. One reboot cleared the pending entries, and only then was the installation complete.

### Two packages that did not upgrade

- **PowerShell 7.7**: the installed version is the MSI build 7.6.10 and 7.7 in the source is MSIX. The winget log says plainly `Skipping Microsoft.PowerShell as available upgrades use a different install technology`, so it will not cross from MSI to MSIX by itself. To upgrade, install the 7.7 MSI, or uninstall 7.6 first and then install the MSIX.
- **TeamSpeak 6.0.0-beta4.1**: the available version is a beta, and the log only pulled the manifest without starting an install. `--all` does not move a stable 5.0.0 to a pre-release version; to try the beta, name the package explicitly.

### Why PowerToys says there is no available upgrade

PowerToys on this machine is 0.96.1 and the newest in the source is 0.102.3101, yet `winget install Microsoft.PowerToys` keeps returning `No available upgrade found`.

The reason is that winget only detects three MSIX context-menu packages (FileLocksmith, ImageResizer, PowerRename), all at 0.96.1; the main program has no uninstall entry in the registry, and `C:\Program Files\PowerToys` is empty.

The 0.102.3101 installer in the source is a burn EXE, and winget will not treat "MSIX context menu" as "burn main program" when upgrading. This case only goes through the Microsoft Store or the official `PowerToysUserSetup` installer.

### Rules learned this time

- **`winget upgrade --all` is not a universal updater.** It suits ordinary MSI/EXE packages and is poor at MSIX, per-user installs, portable builds and upgrades that cross install technologies.
- **Look at the install form before upgrading.** The `Installer Type` in `winget show <package>` exposes the difference between MSI, MSIX, burn and zip in advance.
- **Elevate when elevation is needed.** Uninstalling an MSI or installing an MSIX fails outright without administrator, and `--silent` will not raise a UAC prompt for you.
- **Close programs before upgrading.** Software such as OBS that loads DLLs returns `exit code 6` if it is not fully exited.
- **Do not bypass hash validation.** A hash mismatch is usually not a network problem but a vendor having replaced the package before the manifest was updated; skipping the check installs the risk onto the machine.
- **Reported success does not mean usable.** Anaconda's PATH, MySQL's service and data directory and GPU Tweak's reboot all need separate verification.
- **Pin the versions you keep on purpose.** `winget pin add --id <package> --blocking` stops `--all` from touching them; but a program's own updater is outside winget's control, so Bandizip's `Updater.exe` has to be disabled separately.
- **Back up a database before a major upgrade.** For a jump like MySQL 8.0 to 8.4, run `mysqldump` first rather than swapping the binaries directly.

## How to use this list

- **Pick by need; do not install the whole list.** Keep one tool per job, at most two or three browsers and exactly one antivirus.
- **Command-line tools come from winget or scoop**, GUI programs from the vendor's installer; check the download page for x64 or ARM64 rather than grabbing the wrong architecture.
- **Choose the custom install** and clear the bundled extras; if "current user only" is offered, you can skip administrator rights.
- **Installing to D: saves space on C:**, but the uninstall entries stay on C:; if you want copy-and-run, take the portable build.
- **Run `winget upgrade` regularly, but do not run `--all` blindly.** Read the list first and handle MSIX, betas, portable builds and databases separately; update graphics drivers with NVIDIA App rather than installing some "driver master" of unknown origin.
- **Read the licence before commercial use.** Free for personal use is not free for business, and Bandizip, TeamSpeak and Unity are exactly the cases to check closely.
- **Back up portable directories and configuration in `%APPDATA%`**, which saves a lot of reconfiguration when the system is reinstalled.

This list keeps changing with the machine. Next time you reinstall, run the commands above first and then decide what to install.
