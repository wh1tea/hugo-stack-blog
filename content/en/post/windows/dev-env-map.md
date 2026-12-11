---
title: The Windows Development Environment
slug: dev-env-map
date: 2026-11-01T15:05:00+08:00
description: A map of the Windows environment — who owns which runtime, how the package managers divide the work, why each PATH entry exists, and four real version and PATH pitfalls.
tags:
  - windows
  - environment
  - conda
  - nodejs
categories:
  - windows
---

When `where.exe` returns two or three results for one command, the tool is usually installed just fine — several systems are each putting something on PATH. Here is a table laying out the version, source and location of every layer, followed by why each PATH entry is there.

## Layer overview

| Layer     | Commands                                                                         | Version                                         | Source                   | Location                                                                  |
| :-------- | :------------------------------------------------------------------------------- | :---------------------------------------------- | :----------------------- | :------------------------------------------------------------------------ |
| Python    | `conda -v`/`python -v`/`conda env list`                                          | base 3.12.4 · py_env 3.12.13 · pixel_rpg 3.9.23 | conda                    | `D:\ProgramData\anaconda3`, `%USERPROFILE%\.conda\envs`                    |
| Node      | `nvm -v`/`nvm list`/`node -v`/`npm -v`                                           | 22.23.4                                         | nvm-windows 2.1.0-beta.6 | `%LOCALAPPDATA%\Author Software\nvm`                                      |
| JVM       | `java -version`/`javac -version`                                                 | Temurin 21.0.8                                  | official MSI             | `C:\Program Files\Eclipse Adoptium`                                       |
| Go        | `go version`                                                                     | 1.26.5                                          | official MSI             | `C:\Program Files\Go`                                                     |
| .NET      | `dotnet --list-sdks`/`dotnet --list-runtimes`/`dotnet --version`/`dotnet --info` | SDK 10.0.403 · 6.0.428                          | official MSI             | `C:\Program Files\dotnet`                                                 |
| Container | `docker -v`/`docker version`/`docker info`                                       | Docker 29.9.1                                   | Docker Desktop           | `C:\Program Files\Docker`                                                 |
| Editor    | `code -v`/`webstorm -v`                                                          | VS Code · WebStorm 2026.2                       | user installer           | `%LOCALAPPDATA%\Programs\Microsoft VS Code`, `D:\Program Files\JetBrains`  |
| Terminal  | `pwsh -v`/`oh-my-posh version`                                                   | PowerShell 7.6.9 + oh-my-posh 30.6.5            | —                        | `C:\Program Files\PowerShell\7`                                           |

## Runtimes

The three Python environments split their duties like this: `base` should hold nothing but conda itself, yet 402 pip packages have accumulated in it — the number most worth watching on this machine. `py_env` carries data processing and scripting (pandas, matplotlib, ruamel.yaml), and `pixel_rpg` is a pixel game project from the 3.9 era.

Node keeps only two versions, 22.23.4 for daily use and 26.13.0 in reserve. `pnpm` and `yarn` take no global install: the shims in `.nodejs` are pulled on demand by corepack (pnpm 12.16.1, yarn 1.22.22), and the only global package is npm 10.9.9 itself.

Of the two .NET SDKs, 6.0.428 is out of support and kept only for old projects. Docker is installed, but the daemon does not start by default — launch it when needed.

## How the package managers split up

| Channel | What belongs here                  | Current state on this machine            |
| :------ | :--------------------------------- | :--------------------------------------- |
| winget  | GUI programs and a few CLI tools   | Hugo 0.168, VS Code, WebStorm, Bandizip  |
| scoop   | Small CLI utilities                | sass 1.106.1, programming fonts — 2 packages |
| choco   | Things needing a compiler or driver | VS 2022 Build Tools and others — 18 packages |

Three managers coexisting is fine. The rule is that **one program gets exactly one source**; install it twice and one copy goes. Language runtimes are the exception — each answers to conda, nvm or an official MSI instead.

## What PATH is made of

Thirteen user-level entries and 29 machine-level ones, in four groups by purpose:

| Category    | Typical entries                                | Belongs on PATH?                          |
| :---------- | :--------------------------------------------- | :---------------------------------------- |
| Version switch | `...\nvm`, `...\nvm\.nodejs`                  | Yes, but only the junction, never a version directory |
| Package manager shim | `scoop\shims`, `chocolatey\bin`, `WindowsApps` | Yes — fixed directories, one entry however many packages |
| Shipped by the runtime | the four anaconda3 entries, `Go\bin`, Adoptium's `bin` | Yes, written at machine level by the installer |
| IDE / GUI   | VS Code, WebStorm, GitHub Desktop, Obsidian    | Yes, and they only affect launching from the command line |

The numbers change, the rule does not: **every entry should be a distribution directory, not a version directory**. Once a path like `installs\v22.23.4` lands on PATH, switching versions means editing PATH.

To find dead entries:

```powershell
$path = [Environment]::GetEnvironmentVariable('Path', 'User') + ';' +
        [Environment]::GetEnvironmentVariable('Path', 'Machine')
$path -split ';' | Where-Object { $_ -and -not (Test-Path -LiteralPath $_.TrimEnd('\')) }
```

Two entries currently match, both at machine level (Maven and Cursor), and fixing them needs administrator rights.

## Four pitfalls

**Upgrading an IDE appends to PATH and never removes the old entry.** WebStorm has written 2024.1.5, 2026.1 and 2026.2 onto this machine in turn, and the first two went dead on uninstall. Put a junction such as `D:\Tools\jetbrains\current` on PATH and retarget the junction on upgrade, and nothing accumulates.

**choco's `python` is a meta package.** It drags in `python3` and `python314` with it; removing it needs administrator rights, and a failure halfway leaves a `C:\Python314` containing only `Lib` and `Scripts` (no `python.exe`) plus a `python3.14.exe` shim pointing at it.

**`conda clean` cannot free the `pkgs` directory.** Those 2.6 GB are hard-linked and shared with the `base` environment; `conda clean -a` clears tarballs only, and measured here it reclaimed 275 MB.

**Uninstalling a GUI program does not clean PATH.** Ollama, TeX Live and Cursor each left a dead path behind, and only an active check turns them up.

## Conclusion

To tell whether an environment has been installed twice over, start with how many sources `where.exe` returns. Give each runtime a single owner, keep only distribution directories on PATH, and let the shims handle the rest.

## References

- [Before you start programming](../tutorial/before-programming.md): the environment inventory from zero
- [PowerShell 7: getting started and configuration](pwsh/pwsh-intro/index.md): choosing a command line
- [Git for Windows configuration guide](../git/git-for-windows.md): the three choices when installing Git
