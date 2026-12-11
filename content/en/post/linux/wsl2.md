---
title: WSL2 Installation and Usage Guide
slug: wsl2
date: 2026-05-13
description: "From installation to daily use: a complete guide to setting up WSL2, covering distro management, resource limits, and troubleshooting the problems that actually come up."
tags:
  - wsl
  - windows
categories:
  - linux
---

WSL (Windows Subsystem for Linux) is Microsoft's Linux compatibility layer for Windows 10/11: it runs Linux commands without a virtual machine and without dual booting. WSL2 swaps in a real Linux kernel, striking a better balance between performance, compatibility, and resource usage.[^1]

The difference between WSL1 and WSL2 is not just a version number — one translates system calls, the other is a lightweight VM. Pick wrong and you walk straight into file I/O and network behavior problems. What follows covers the choice first, then installation, initial setup, resource limits, and troubleshooting.

## WSL1 or WSL2

WSL2 shipped with Windows 10 in 2019. The core improvement: WSL1 translates Linux system calls into Windows system calls through a translation layer and is only partially compatible, while WSL2 runs in a lightweight VM on a real Linux kernel and offers full system call compatibility.

| Dimension          | WSL1                | WSL2                    | Traditional VM |
| :----------------- | :------------------ | :---------------------- | :------------- |
| Linux kernel       | None (translation layer) | Full kernel        | Full kernel    |
| System calls       | Partial             | Full                    | Full           |
| Linux directory I/O | Slow               | 3-5x faster             | Fast           |
| Access to Windows directories | Fast     | Slightly slower (cross-filesystem) | Slow |
| Memory usage       | Low                 | Slightly higher         | High           |
| Boot speed         | Fast                | Seconds                 | Slow           |

WSL2 extracts tar archives up to 20 times faster than WSL1, runs operations like `git clone` roughly 2-5 times faster, and also supports GPU acceleration and Linux GUI applications.

> Verdict: pick WSL2 for the vast majority of cases. If you frequently access files in Windows directories, consider keeping WSL1 for a specific distro.

## Installation

### Prerequisites

- OS version: Windows 10 2004 (build 19041) or later, or Windows 11
- CPU: virtualization supported and enabled (Intel VT-x / AMD-V)

> Tip: press `Win + R`, type `winver`, and press Enter to check your OS version.

### One-command install (recommended)

Open PowerShell or Windows Terminal as administrator:

```powershell
wsl --install
```

The command enables the WSL and Virtual Machine Platform components, installs the latest kernel, sets WSL2 as the default, and installs Ubuntu. Restart the computer afterwards.[^2]

### Install other distros

```powershell
wsl --list --online        # list available distros
wsl --install -d Debian    # install a specific one
```

| Option           | Description                              |
| :--------------- | :--------------------------------------- |
| `--distribution` | Distro name                              |
| `--no-launch`    | Do not launch automatically after install |
| `--web-download` | Download from the web instead of the Microsoft Store |
| `--location`     | Custom install directory                 |

### Manual install (alternative)

When `wsl --install` is unavailable:

1. Press `Win + R`, type `appwiz.cpl`, press Enter, and click "Turn Windows features on or off"
2. Tick "Windows Subsystem for Linux" and "Virtual Machine Platform", then restart
3. In an administrator PowerShell, run `wsl --set-default-version 2`
4. Install the distro you need from the Microsoft Store[^3]

## Initial setup

### Username and password

The first launch of a distro prompts you to create a Linux username and password. That account is independent of your Windows account and has `sudo` permission by default.

> Note: nothing appears on screen while you type the password — that is normal security behavior.

If you forget the password, enter as root from PowerShell and reset it:

```powershell
wsl -u root
# or with a specific distro: wsl -d Ubuntu -u root
```

```bash
ls /home # list user names
passwd <username>
```

### Update packages

```bash
sudo apt update
sudo apt upgrade -y
```

### Switch the package mirror (users in China)

```bash
bash <(curl -sSL https://linuxmirrors.cn/main.sh)
```

### Install Windows Terminal

Install "Windows Terminal" from the Microsoft Store to manage WSL / PowerShell / CMD in tabs. Setting Ubuntu as the default profile is recommended.[^4]

## Resource limits

By default WSL2 can take up to 80% of your physical memory. Cap it in `%UserProfile%\.wslconfig` (that is `C:\Users\<username>\.wslconfig`):

```ini
[wsl2]
memory=8GB                # maximum memory
processors=4              # CPU core count
swap=4GB                  # swap partition size
localhostForwarding=true  # localhost forwarding
```

> Tip: after editing, run `wsl --shutdown` to shut down completely; it takes effect once WSL starts again about 8 seconds later.

## Common commands

### WSL management commands (run in PowerShell / CMD)

| Command                            | Description                                  |
| :--------------------------------- | :------------------------------------------- |
| `wsl --status`                     | Show WSL status and default version          |
| `wsl -l -v`                        | List distros and their versions              |
| `wsl` / `wsl -d <distro>`          | Launch the default or a specific distro      |
| `wsl -t <distro>`                  | Terminate a specific distro                  |
| `wsl --shutdown`                   | Terminate all WSL instances and VMs          |
| `wsl --set-default-version 2`      | Set WSL2 as the default                      |
| `wsl --set-version <distro> 2`     | Convert a distro to WSL2                     |
| `wsl --update`                     | Update the WSL kernel                        |
| `wsl --unregister <distro>`        | Uninstall a distro (deletes the root filesystem) |
| `wsl --export <distro> <file.tar>` | Export as a tar backup                       |

### Basic Linux commands (run inside a WSL terminal)

| Command    | Description                       |
| :--------- | :-------------------------------- |
| `uname -a` | Kernel version and architecture   |
| `df -h`    | Disk space                        |
| `free -h`  | Memory usage                      |
| `pwd`      | Current directory                 |
| `ls -lah`  | List all files (including hidden) |

## FAQ

**Q: The command is not recognized, or the install fails?**
Confirm virtualization is enabled in the BIOS (Intel VT-x / AMD-V) and check that the WSL and Virtual Machine Platform features are on.

**Q: `wsl --list --online` cannot fetch the list?**
Usually a network problem (no access to `raw.githubusercontent.com`). Change the DNS or configure a proxy.

**Q: WSL2 uses too much memory?**
Limit memory and CPU through `.wslconfig`, as described above.

**Q: WSL2 cannot use a proxy?**
The default WSL2 NAT network is isolated from the host. Enable mirrored networking in `.wslconfig`:

```ini
[wsl2]
networkingMode=mirrored
```

Or set the proxy environment variables manually inside WSL.

## Conclusion

What WSL2 is worth is turning "I need a Linux" from a chore into one command. Only three things really shape daily use: install with `wsl --install` rather than enabling features by hand (skip it and you are on your own with component versions); use Windows Terminal rather than conhost (copy-paste, split panes, and font rendering are all the latter's weak spots); and cap resources explicitly with `.wslconfig` (the default eats half your memory, and `vmmem` climbing to several GB is routine).

In a domestic network environment there is one extra step: switch the package mirror, or `apt` crawls along at tens of KB/s.[^5]

Cross-filesystem performance is the last thing that is easy to overlook — keep projects under `/home`, not under `/mnt/c`. The latter goes over the 9P protocol, and small file reads and writes are an order of magnitude slower.

## References

- [Linux command cheatsheet](linux-commands-cheatsheet.md): the Linux commands you use most
- [PowerShell 7 introduction and setup](../windows/pwsh/pwsh-intro/index.md): the command line on the Windows side
- [Git line endings: LF, CRLF, and the whole-file diff pitfall](../git/git-line-endings.md): line endings across filesystems

[^1]: [Microsoft Learn - Set up a WSL development environment](https://learn.microsoft.com/zh-cn/windows/wsl/setup/environment)

[^2]: [Ubuntu - Install Ubuntu on WSL 2](https://ubuntu.com/tutorials/install-ubuntu-on-wsl2)

[^3]: [Microsoft Learn - Comparing WSL versions](https://learn.microsoft.com/zh-cn/windows/wsl/compare-versions)

[^4]: [Microsoft Learn - Advanced settings configuration in WSL](https://learn.microsoft.com/zh-cn/windows/wsl/wsl-config)

[^5]: [Linux Mirrors - one-command mirror switch](https://linuxmirrors.cn/)
