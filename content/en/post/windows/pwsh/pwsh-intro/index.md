---
title: Getting Started with PowerShell 7
slug: pwsh-intro
date: 2026-07-12T00:00:00+08:00
description: How PowerShell 7 differs from 5.1, plus a practical profile file that covers the oh-my-posh prompt, x-cmd integration and a conda compatibility fix, ready to copy into a new machine.
tags:
  - pwsh
  - terminal
  - oh-my-posh
  - conda
categories:
  - windows
---

The blue window that ships with Windows is **Windows PowerShell 5.1**, and it has not been updated in years. **PowerShell 7** (the `pwsh` command) is its successor: cross-platform, faster, installable alongside the old version, and it keeps its profile in a separate file.

If you want to understand what a shell actually is first, read [What is a command shell?](https://learn.microsoft.com/en-us/powershell/utility-modules/aishell/concepts/what-is-a-command-shell?view=ps-modules).

## What PowerShell 7 is

The fundamental difference between PowerShell 7 and Windows PowerShell 5.1 is the runtime underneath: 5.1 runs on .NET Framework while PowerShell 7 runs on **.NET Core** (later releases on .NET 5+). That makes it work on Windows, macOS and Linux, and the executable was renamed from `powershell.exe` to `pwsh.exe` so both versions can sit side by side.

### Install and launch

Install it from GitHub Releases or the Microsoft Store, then type `pwsh` in a terminal to get in and `exit` to leave.

To start a clean session **without loading any profile** — very useful when debugging profile problems — use:

```powershell
pwsh -NoProfile
```

## What a profile is

A PowerShell profile is a script that runs automatically at every startup. Put aliases, functions, variables and module imports in it and they apply to every session.

There are several profile locations. The `$PROFILE` variable points at the current user's profile for the current host, usually:

```text
$HOME\Documents\PowerShell\Microsoft.PowerShell_profile.ps1
```

Note that PowerShell 7 and Windows PowerShell 5.1 keep their profiles in separate files, so neither affects the other. To edit it quickly in Notepad:

```powershell
notepad $PROFILE
```

If the file does not exist, Notepad offers to create it — choose Yes.

## A practical profile

This profile covers the oh-my-posh prompt, the x-cmd integration, and one compatibility fix for conda.

### Initialising the oh-my-posh prompt

oh-my-posh is the most popular prompt theming tool for PowerShell right now, and it can show Git status, the Python environment, the current path and more.

```powershell
oh-my-posh init pwsh --config 'dracula' | Invoke-Expression
```

**What it does:** initialises the prompt with the named theme file (`dracula`). Swap in another theme file, or drop the `--config` part and run `oh-my-posh init pwsh | Invoke-Expression` for the default theme. `dracula` does not support the conda patch; the walkthrough is in [terminal themes and the conda prompt](../../../ohmyposh/terminal-theme-conda-prompt.md).

### The conda compatibility fix (important)

If you manage Python environments with conda and you are on **PowerShell 7.5 or later**, `conda activate` very likely fails with:

```text
error: argument COMMAND: invalid choice: ''
```

**Why:** PowerShell 7.5 changed the way empty environment variables are passed along. conda relies internally on two environment variables, `_CE_M` and `_CE_CONDA`; under older PowerShell versions an empty string was silently dropped, but from 7.5 the empty string is handed to the conda child process verbatim, so conda parses it as a command name.

**Fix:** add this line to your profile:

```powershell
$PSNativeCommandArgumentPassing = 'Legacy'
```

That restores the old behaviour (empty string arguments are discarded) and conda works again.

> **A more thorough fix:** upgrade conda to **25.1.1 or later**. That release fixes the problem upstream, and the setting above is no longer needed.

## The full profile

```powershell
# ══ oh-my-posh prompt ═══════════════════════════════════════
# Custom theme directory: ~\.config\oh-my-posh\themes\ (built-in themes sit in WindowsApps, are read-only and move on upgrade — never edit them in place)
# Patched theme ready: dracula.omp.json (python segment fixed: conda env shown + home directory visible)
# Switch theme: change the file name after --config below (jandedobbeleer / dracula)
oh-my-posh init pwsh --config "$HOME\.config\oh-my-posh\themes\dracula.omp.json" | Invoke-Expression

# ══ conda compatibility fix ═════════════════════════════════
# PowerShell 7.5+ passes empty strings through to conda, which then throws the invalid choice error
# Restore Legacy behaviour: discard empty string arguments
$PSNativeCommandArgumentPassing = 'Legacy'
```

## Conclusion

What you gain from moving off 5.1 is cross-platform support and startup speed; what it costs is rewriting your profile, and conda users need one extra compatibility line.

Do not copy the whole profile above on day one. Install `pwsh` first, run `pwsh -NoProfile` to see the default state, then add the oh-my-posh block, the x-cmd block and the conda fix to your `$PROFILE` one section at a time — whichever section breaks, delete that one.
