---
title: "Migrating from x-cmd to native Oh My Posh: troubleshooting a locked theme"
slug: x-cmd-powershell
date: 2026-07-23T19:25:00+08:00
description: A complete record of installing x-cmd in PowerShell, managing Oh My Posh through it, hitting a theme that would not change after an upgrade, tracing the root cause, and finally uninstalling x-cmd in favour of installing native Oh My Posh straight from winget.
tags:
  - pwsh
  - x-cmd
  - oh-my-posh
  - terminal
  - theme
categories:
  - windows
---

I used x-cmd to install Oh My Posh in PowerShell, and after the upgrade to 30.x the theme would no longer change. Tracing it all the way into the x-cmd source code ended with uninstalling it and installing native Oh My Posh straight from winget.[^1]

The failure shape deserves its own write-up: a middle-layer tool silently broke because the upstream changed a mechanism, with zero error output and only the behaviour quietly wrong.

## Why x-cmd

x-cmd is an open-source multi-tool manager and shell enhancement tool that bills itself as "Shell Superpowers for AI Agents". It installs all kinds of command-line tools on Windows with one command and ships its own terminal theme management covering three systems: built-in x-cmd themes, Starship and Oh My Posh. Theme files are downloaded automatically and are usable the moment you pick one.

For someone who just wants "a nice-looking prompt", `x ohmyposh use dracula` handles installation, configuration and skinning in a single command, sparing you from downloading binaries by hand and writing profile entries. That looked like real convenience, and it is why I picked it in the first place.

## Installing x-cmd

Run the official one-line installer in PowerShell:

```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

This command downloads Git-Bash and x-cmd, then runs `x pwsh --setup` to configure the PowerShell environment. x-cmd installs into `~/.x-cmd.root`, writes nothing system-wide and needs no administrator rights.

If the PowerShell execution policy is `Restricted`, open it up first:

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Restart PowerShell after the install and x-cmd is ready.

### Profile injection

`x pwsh --setup` injects bootstrap code into `Microsoft.PowerShell_profile.ps1`:

```powershell
if (Test-Path "$HOME\.x-cmd.root\local\data\pwsh\_index.ps1") {
    Set-ExecutionPolicy Bypass -Scope Process
    . "$HOME\.x-cmd.root\local\data\pwsh\_index.ps1"
}; # boot up x-cmd.
```

From then on, every time PowerShell starts, `_index.ps1` loads the x-cmd environment, including PATH management, the `x` command and cd history.

## Installing Oh My Posh through x-cmd

The ohmyposh module in x-cmd supports lazy loading: the Oh My Posh binary is downloaded automatically the first time you run a theme command. The version installed at the time was 25.11.1, with the binary at:

```text
~/.x-cmd.root/local/data/pkg/sphere/X/tree.win.x64.0/oh-my-posh/v25.11.1/bin/oh-my-posh.exe
```

### Switching themes

```bash
x ohmyposh use dracula   # apply the Dracula theme
x ohmyposh use montys    # switch to another theme
x ohmyposh ls            # list all available themes
x ohmyposh current       # show the current theme
```

### How theme configuration works

Every time you run `x ohmyposh use`, x-cmd does two things:

1. Write the theme choice into `~/.x-cmd.root/local/cfg/theme/use/powershell/default` (two lines: vendor plus theme name)
2. Call Oh My Posh's `init` to generate the theme script, overwriting `~/.x-cmd.root/local/cfg/theme/use/powershell/default.ps1`

At startup `_index.ps1` sees that `default.ps1` exists and loads it, and the prompt theme takes effect. This mechanism worked fine throughout the Oh My Posh 25.x era.

## Updating Oh My Posh

One day I ran the update command and upgraded Oh My Posh to the latest version:

```bash
x ohmyposh update
```

After the upgrade the version jumped from 25.11.1 to 30.6.5, a leap across several major versions (x-cmd installed the new binary into the `v25.11.1` package directory and kept the old one as a `.oh-my-posh.exe.old` backup).

I did not pay attention to the size of that version jump until the theme started misbehaving.

## Finding the problem

After the upgrade the theme was "stuck":

- Running `x ohmyposh use montys`, `x ohmyposh use dracula` and so on over and over changed nothing at all
- The prompt stayed on Oh My Posh's built-in default style (`username ~ path in pwsh at time`)
- Not a single error anywhere; every command returned success

This is the classic silent failure: the outermost layer of the tool chain looks fine and the problem sits deep inside. The only way in was to start from the file system.

## Investigation

### Mapping the load chain

First, where does the prompt come from:

```text
PowerShell profile
  └─ bootstrap code loads _index.ps1 (the x-cmd environment)
       └─ detects and loads theme/use/powershell/default.ps1 (the Oh My Posh init script)
            └─ each render calls oh-my-posh print to output the prompt
```

### Checking the generated theme script

Opening `default.ps1`, the very first line is wrong:

```powershell
$env:POSH_SESSION_ID = "6a5dc7aa-cc8f-40cc-b989-8033369f4801"; $env:POSH_CONFIG = '';
```

`POSH_CONFIG` is an empty string: the theme configuration path never made it into the script. Now the theme selection file:

```text
$ cat local/cfg/theme/use/powershell/default
ohmyposh
dracula
```

The selection file clearly says `dracula`, yet the generated script has an empty configuration. In other words, x-cmd knows which theme to use but fails to pass it to Oh My Posh.

### Locating x-cmd's generation logic

The x-cmd source sits in the version directory `v/<hash>/mod/ohmyposh/lib/load`, and the function that generates the theme script looks like this:

```bash
___x_cmd_ohmyposh___shellconfig(){
    local shellname="$1"
    local name="$2"
    local x_=; ___x_cmd_ohmyposh_which_ "$name" || return $?
    POSH_THEME="$x_" ___x_cmd_ohmyposh_run init "$shellname" --print
}
```

The last line is the key: it passes the theme path to `oh-my-posh init` through the **environment variable** `POSH_THEME`, expecting init to bake it into the generated script. That raises the suspicion: does the new Oh My Posh `init` still read `POSH_THEME`?

### Verification experiments

I ran experiments directly against the old and new binaries. The old backup is `.oh-my-posh.exe.old` (25.11.1) and the new one is `bin/oh-my-posh.exe` (30.6.5).

**Experiment one: what init reads when generating the script**

```bash
# set the POSH_THEME environment variable, then run init --print
POSH_THEME='C:/.../montys.omp.json' oh-my-posh init pwsh --print
```

Result on the new version: `$env:POSH_CONFIG = ''`, the environment variable is ignored.

```bash
# switch to the --config argument
oh-my-posh init pwsh --config 'C:/.../montys.omp.json' --print
```

Result on the new version: `$env:POSH_CONFIG = 'C:\...\montys.omp.json'`, the argument works.

**Experiment two: what print reads at runtime**

| Version       | print + `POSH_THEME` environment variable | print + `POSH_CONFIG` environment variable |
| :------------ | :----------------------------------------------- | :------------------------------------------------ |
| 25.11.1 (old) | renders the matching theme ✓                     | default theme ✗                                   |
| 30.6.5 (new)  | default theme ✗                                  | renders the matching theme ✓                      |

**Experiment three: is the configuration file itself fine**

```bash
oh-my-posh print primary --config dracula
oh-my-posh print primary --config montys
```

The two themes produce different output and both render correctly, so the theme configuration files are perfectly fine. The problem is only that the path is not passed in.

### Two dead ends

**Dead end one: environment variables are not passed into WSL.**

The test environment was WSL, and when calling a Windows exe directly, environment variables are not forwarded to the Windows process. How to confirm:

```bash
TESTENVVAR=hello cmd.exe /c "echo %TESTENVVAR%"
# outputs %TESTENVVAR% verbatim - the environment variable did not get through
```

So my early tests of the `POSH_THEME` environment variable from WSL, all of which produced the default theme, were an illusion. The correct approach is to write the environment variables into a `.cmd` file and execute it with `cmd.exe`.

**Dead end two: print reads a cache.**

Several print runs produced byte-identical output, and for a while I suspected the configuration loading was broken. In reality Oh My Posh caches the render result in `%LOCALAPPDATA%\oh-my-posh\omp.cache`, and later print calls read that cache straight away. Clear the cache directory and test each case again, and the themes immediately differed.

### Root cause

Putting the experiment results together, the root cause is clear:

The ohmyposh module in x-cmd is still on the 25.x era `POSH_THEME` mechanism, while Oh My Posh 30.x introduced two incompatible changes:

1. `init` only reads the `--config` argument when generating the script and ignores the `POSH_THEME` environment variable
2. `print` only reads the `POSH_CONFIG` environment variable at runtime and no longer accepts `POSH_THEME`

So every time x-cmd regenerates `default.ps1` it ends up with `POSH_CONFIG = ''`; at runtime there is no configuration, and it falls back to the built-in default theme. Switching to any theme does nothing, which looks exactly like "the theme is fixed and cannot be changed", with no error of any kind.

### A side finding

The investigation also turned up a leftover block of manual initialisation code in the profile:

```powershell
$ompBin = "$Home\.x-cmd.root\local\bin\oh-my-posh.exe"
if (Test-Path $ompBin) {
    & $ompBin init pwsh --config "...\dracula.omp.json" | Invoke-Expression
}
```

The `~/.x-cmd.root/local/bin/oh-my-posh.exe` it points at had long since disappeared, so the `Test-Path` guard skipped it silently and it was dead code. Should that path ever come back, this block would pin the theme to dracula and cause the same "cannot change it" symptom.

## Why I gave up on x-cmd

With the root cause clear there were two choices: wait for x-cmd to fix the module, or bypass x-cmd and use Oh My Posh directly. I chose the latter, for these reasons:

**Strengths (a fair assessment of x-cmd)**

- Comprehensive: package management, themes, fonts, cd history, AI-assisted commands, one-command install on Windows without admin rights
- Good ecosystem integration: 130+ themes pulled automatically and usable immediately
- Actively maintained: 4.5k stars on GitHub, Apache-2.0, with steady community iteration

**Weaknesses (first-hand lessons)**

- Fragile compatibility with upstream tools: the oh-my-posh module stayed on the 25.x mechanism, and when upstream jumped to 30.x it died silently with no error at all
- Bulky: the whole `~/.x-cmd.root` is about 830MB (it bundles Git-Bash and more)
- Opaque: it generates a 1400+ line init script and a multi-layered module system, which is expensive to debug

In one sentence: the idea is good, but the fate of any "middle layer" tool is to shatter the moment upstream changes. For nothing more than a prompt theme, that complexity is not worth carrying.

## Uninstalling x-cmd

```powershell
x boot clear   # remove the auto-load code for x-cmd from the startup configuration
```

Then delete the whole directory via the recycle bin:

```powershell
Remove-Item "$HOME\.x-cmd.root" -Recurse -Force   # deleting via the recycle bin is recommended
```

Checking for leftovers afterwards: no x-cmd entries in either the user or the system PATH, no scheduled tasks, no `x-cmd.bat`. So x-cmd only modified PATH per session through the profile, and deleting the directory uninstalls it cleanly.

> Note: `x boot clear` does not actually remove the bootstrap code that was added to the profile by hand; it only became dead code once the directory was gone and the `Test-Path` guard stopped matching. The final cleanup happened in the profile rewrite below.

## Reinstalling: native Oh My Posh straight from winget

### Installation

```powershell
winget install JanDeDobbeleer.OhMyPosh -s winget
```

What winget actually installs is the MSIX package, located at:

```text
C:\Program Files\WindowsApps\ohmyposh.cli_30.6.5.0_x64__96v55e8n804z4\
```

The command alias is added to PATH automatically (through an app execution alias under `AppData\Local\Microsoft\WindowsApps`), and the package ships 122 official themes in its `themes` directory, ready to use out of the box.

### Rewriting the profile

The final contents of `Microsoft.PowerShell_profile.ps1`:

```powershell
# ══ oh-my-posh prompt ═══════════════════════════════════════
# To switch themes: just change the theme name after --config (dracula / montys / agnoster ...)
# All built-in themes: oh-my-posh init pwsh --config <Tab> or Get-PoshThemes
oh-my-posh init pwsh --config dracula | Invoke-Expression

# Fix: after conda activate, _CE_M/_CE_CONDA are set to empty strings,
# and pwsh 7's Standard native argument passing forwards "" verbatim, making conda subcommands report invalid choice: ''
# Restore the Legacy behaviour of 5.1 (drop empty string arguments)
$PSNativeCommandArgumentPassing = 'Legacy'
```

A few key points:

- `--config` takes the **theme name** directly (such as `dracula`) rather than a hard-coded absolute path. The profile re-runs init and resolves the theme path on every start, so future winget upgrades of Oh My Posh will never leave a stale path or a locked theme
- One init line replaces x-cmd's entire bootstrap chain, minimising the dependency surface
- `$PSNativeCommandArgumentPassing = 'Legacy'` is the setting from the earlier fix for conda's empty `_CE_M` error under pwsh 7 and must be kept

### Verification

Cold-start a brand new pwsh session and confirm:

```powershell
$env:POSH_CONFIG          # points at ...\themes\dracula.omp.json ✓
Get-Command prompt        # type is Function (Oh My Posh has taken over) ✓
$PSNativeCommandArgumentPassing  # Legacy ✓
```

## Day-to-day use: switching themes

With the native setup, switching themes takes two steps:

1. Edit the profile and replace the theme name after `--config` with the target theme
2. Reopen the terminal

Use `Get-PoshThemes` to preview the theme list. Theme icons need Nerd Fonts to display fully; Meslo Nerd Font is recommended[^2] and can be selected in the terminal font settings.[^3]

## Conclusion

The root cause this time: the Oh My Posh module in x-cmd still passed the theme path through the 25.x era `POSH_THEME` environment variable, while Oh My Posh 30.x has fully switched to the `--config` / `POSH_CONFIG` mechanism. The theme script the module generated had an empty configuration, so at runtime it silently fell back to the default theme, producing a "theme fixed and unchangeable" symptom.

Bypassing the middle layer, winget plus a single init line in the profile is simpler and more stable: a single dependency, worry-free upgrades and obvious theme switching. It is also a real lesson about intermediate tools: the convenience of wrapping a manager is paid for with the maintenance cost of following upstream changes.

If you want to jump straight to the result, it only takes three steps[^4].

1. If all you want is a prompt theme, just run `winget install JanDeDobbeleer.OhMyPosh` and do not bring in x-cmd
2. Add one line to the profile: `oh-my-posh init pwsh --config dracula | Invoke-Expression`
3. To change themes, change the theme name; preview with `Get-PoshThemes` first[^5]

## Further reading

- [Terminal prompt configuration: showing the conda environment with Oh My Posh, plus theme recommendations](terminal-theme-conda-prompt.md): themes and the conda prompt
- [Oh My Posh Not Showing the Conda Environment Name: A Full Walkthrough of Python Segment Troubleshooting](oh-my-posh-python-segment.md): the order to check things when a segment does not show

## Appendix

The ps1 that used x-cmd before the change

```powershell
if (Test-Path "$HOME\.x-cmd.root\local\data\pwsh\_index.ps1") {
    Set-ExecutionPolicy Bypass -Scope Process;
    . "$HOME\.x-cmd.root\local\data\pwsh\_index.ps1"
};  # boot up x-cmd.

$ompBin = "$Home\.x-cmd.root\local\bin\oh-my-posh.exe"
if (Test-Path $ompBin) {
    # 1. add the binary directory to the PATH of this session
    $env:PATH = "$Home\.x-cmd.root\local\bin;$env:PATH"
    # 2. initialise (replace the theme path with the one you want, or pick it with x ohmyposh)
    & $ompBin init pwsh --config "$Home\.x-cmd.root\local\data\ohmyposh\config\dracula.omp.json" | Invoke-Expression
}

# oh-my-posh init pwsh --config "$env:LOCALAPPDATA\x-cmd.root\local\data\ohmyposh\config\dracula.omp.json" | Invoke-Expression

# function prompt {
#     $path = Get-Location
#     Write-Host "PS " -NoNewline -ForegroundColor Green
#     Write-Host "$path" -NoNewline -ForegroundColor Green
#     Write-Host "> " -NoNewline -ForegroundColor Green
#     return " "
# }

# function Show-Tree {
#     param($Path = '.', $MaxDepth = 2)
#     $Path = Resolve-Path $Path
#     function recurse($dir, $level) {
#         if ($level -gt $MaxDepth) { return }
#         $indent = '  ' * $level
#         Write-Host "$indent$(Split-Path $dir -Leaf)"
#         Get-ChildItem $dir -Directory | ForEach-Object {
#             recurse $_.FullName ($level + 1)
#         }
#     }
#     recurse $Path 0
# }
# Show-Tree

# Fix: after conda activate, _CE_M/_CE_CONDA are set to empty strings,
# and pwsh 7's Standard native argument passing forwards "" verbatim, making conda subcommands report invalid choice: ''
# Restore the Legacy behaviour of 5.1 (drop empty string arguments)
$PSNativeCommandArgumentPassing = 'Legacy'

```

[^1]: [Oh My Posh official documentation](https://ohmyposh.dev/docs/)

[^2]: [Meslo Nerd Font](https://github.com/ryanoasis/nerd-fonts)

[^3]: [Oh My Posh GitHub repository](https://github.com/JanDeDobbeleer/oh-my-posh)

[^4]: [x-cmd GitHub repository](https://github.com/x-cmd/x-cmd)

[^5]: [x-cmd official documentation](https://cn.x-cmd.com/)
