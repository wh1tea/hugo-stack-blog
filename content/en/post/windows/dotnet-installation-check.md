---
title: ".NET Installation and Version Management: The Complete Guide"
slug: dotnet-installation-check
date: 2026-08-19T10:00:00+08:00
description: Checking whether .NET is installed, reading version numbers and support lifecycles, and how to upgrade and uninstall with several versions installed — including dotnet-core-uninstall and global.json pinning.
tags:
  - dotnet
  - sdk
  - runtime
categories:
  - windows
---

It started with a desktop fan that needed [FanControl](https://getfancontrol.com/) to regulate, which depends on .NET 10 — and that turned up a pile of old and new SDKs and runtimes mixed together on the machine. What follows strings together three things: confirming an installation, reading version numbers, and upgrading or uninstalling, with commands for Windows, macOS and Linux.

## Checking whether .NET is installed

The most general way is to run the `dotnet` command in a terminal (Command Prompt, PowerShell or bash).[^1]

```bash
# List every installed SDK
dotnet --list-sdks

# List every installed runtime (ASP.NET Core and .NET Core included)
dotnet --list-runtimes

# Show the SDK version in use by default
dotnet --version

# Print detailed environment information (OS, paths and so on)
dotnet --info
```

If the terminal returns a list of version numbers, .NET is installed; if it says "'dotnet' is not recognized as an internal or external command", it is not.

> **Note:** these commands apply only to .NET Core / .NET 5+ (modern .NET), not to the legacy .NET Framework (4.x and earlier). Checking .NET Framework requires Control Panel or the registry.

## Reading version numbers and lifecycles

You may see a version such as `6.0.428`, formatted as `major.minor.patch`. Microsoft sets an explicit support window for every major version:

| Version | Support type        | End of life | Status as of 2026-08                  |
| :------ | :------------------ | :---------- | :------------------------------------ |
| .NET 6  | LTS (long-term support) | 2024-11-12 | Out of support, upgrade now       |
| .NET 7  | STS (standard term support) | 2024-05-14 | Out of support                 |
| .NET 8  | LTS                 | 2026-11-10  | Still supported, but expiring soon    |
| .NET 9  | STS                 | 2026-05-12  | Out of support                        |
| .NET 10 | LTS                 | 2027-11-09  | The latest LTS, strongly recommended  |

**The key principle**: always stay on an LTS version inside its support window (currently .NET 10 and .NET 8) so security updates and fixes keep arriving.

## Upgrade and uninstall strategy

### When to upgrade

- The version you run is already EOL (such as .NET 6, 7 or 9).
- Your project wants new language features or performance improvements.
- You want dependencies in CI/CD kept current.

### Installing a new version

Official download page: https://dotnet.microsoft.com/download[^2][^3]

Through a package manager (recommended):

```text
# Windows (winget)
winget install Microsoft.DotNet.SDK.10

# macOS (Homebrew)
brew install dotnet-sdk

# Ubuntu/Debian (apt)
sudo apt install dotnet-sdk-10.0
```

### Uninstalling old versions safely

Old versions take up disk space and may carry security risk. Before uninstalling, confirm:

1. **Whether a project pins the old version**: run `findstr /s /i /m "<TargetFramework>net6.0" *.csproj` in the project root, and if it returns anything, change the target framework first.
2. **Whether `global.json` is involved**: if one exists and names an old SDK version, update or delete the file.

Ways to uninstall:

- **Graphical**: remove it through "Add or remove programs" (Windows) or the matching package manager.
- **Command line**: use Microsoft's official `dotnet-core-uninstall` tool ([GitHub releases](https://github.com/dotnet/cli-lab/releases)):[^4]

```bash
# List the SDKs and runtimes available for uninstall
dotnet-core-uninstall list

# Remove a specific SDK
dotnet-core-uninstall remove --sdk 6.0.428

# Remove a specific runtime
dotnet-core-uninstall remove --runtime 6.0.36
```

> **Important:** when IIS hosts sites on Windows, uninstalling the .NET 6 hosting bundle can take shared components with it and leave IIS sites returning HTTP 500. Stop IIS first, or move every site to the newer version.

## Several versions side by side, and choosing the default

Installing more than one .NET version is normal. The `dotnet` command picks the highest installed version by default, and `global.json` pins a specific one:

```json
{
  "sdk": {
    "version": "10.0.400"
  }
}
```

Runtimes roll forward more gracefully, so a .NET 8 application can run on a machine with only .NET 10 installed (via the `rollForward` policy), though not every case substitutes seamlessly. When an application depends explicitly on an older runtime, keep that runtime.

## Conclusion

Several versions coexisting is not the problem; not knowing what is installed is. Seven or eight SDKs and three or four runtimes sit there untouched until a project fails to compile with "framework not found", and then the whole version matrix has to be worked out from scratch.

The pitfalls in tidying this up cluster in two places: uninstalling without checking what projects depend on, so `dotnet-core-uninstall` removes a runtime still in use; and removing the runtime behind sites hosted on IIS, after which the application pool will not start. Neither is covered by "back it up first" — each site and each `global.json` has to be checked one by one.

## References

- [The Windows development environment](dev-env-map.md): which other runtimes live on a development machine
- [Windows 11 local software cheat sheet](win11-software-cheatsheet.md): the inventory of software on this machine

[^1]: [The dotnet-core-uninstall tool](https://github.com/dotnet/cli-lab)

[^2]: [.NET official download page](https://dotnet.microsoft.com/download)

[^3]: [.NET lifecycle policy](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core)

[^4]: [Introduction to .NET](https://learn.microsoft.com/zh-cn/dotnet/core/introduction)
