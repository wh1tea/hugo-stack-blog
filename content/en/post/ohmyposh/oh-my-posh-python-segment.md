---
title: "Oh My Posh Not Showing the Conda Environment Name: A Full Walkthrough of Python Segment Troubleshooting"
slug: oh-my-posh-python-segment
date: 2026-08-25T08:26:25+08:00
description: After conda activate the prompt does not show the environment name. Here is how oh-my-posh debug traced the root cause to display_mode and fetch_virtual_env in the Python segment, plus a custom theme copy fix and three verified scenarios.
tags:
  - oh-my-posh
  - conda
  - python
  - pwsh
  - prompt
categories:
  - windows
---

After `conda activate py_env` the prompt does not move at all: no `(py_env)`, no Python icon. The environment really is activated (`python` resolves to the environment path), but Oh My Posh simply refuses to acknowledge it.[^1]

The problem lies in two attributes the theme sets for the Python segment, `display_mode` and `fetch_virtual_env`. `CONDA_DEFAULT_ENV` is never read from beginning to end. What follows is the diagnosis, the conclusion from the source code, and three measured scenarios after the fix.

## The symptom: no change in the prompt after activating a conda environment

Environment: oh-my-posh 30.6.5 (winget MSIX install), the jandedobbeleer theme, conda 24.x, pwsh 7.6.[^2]

After `conda activate py_env` both `CONDA_DEFAULT_ENV` and `CONDA_PREFIX` are set correctly, and `python -c "import sys; print(sys.prefix)"` also points at the environment directory, yet the prompt shows no environment name whatsoever.

## Locating the problem with oh-my-posh debug

Do not guess. First check whether the segment is enabled at all:

```powershell
oh-my-posh debug
```

The Segments table at the end of the output is the key:

```text
Path(true)          -   1 ms
Git(false)          -   1 ms
Node(false)         -   0 ms
Python(false)       -   1 ms
```

`Python(false)` means the segment is not enabled at all, so this is not a rendering problem. `debug` also prints the execution log of every segment (`[DEBUG] ... segment: Python`), which shows exactly which branch of the logic it took.

## Reading the theme config and the source to find the root cause

### The Python segment in the theme looks like this

In v30 themes the segment configuration key is `options` (the `properties` written in older online tutorials is the old structure). The built-in jandedobbeleer segment:

```json
{
  "type": "python",
  "style": "powerline",
  "template": " \uE235 {{ if .Error }}{{ .Error }}{{ else }}{{ .Full }}{{ end }} ",
  "options": {
    "display_mode": "files",
    "fetch_virtual_env": false
  }
}
```

Those two switches explain the symptom directly:

- `display_mode: "files"`: show only when the current directory contains Python files or a virtual environment folder, unrelated to environment variables
- `fetch_virtual_env: false`: even when it does trigger, it does not read `VIRTUAL_ENV` / `CONDA_ENV_PATH` / `CONDA_DEFAULT_ENV`, so `.Venv` stays empty

### The four values of display_mode

| Value         | Display condition                                                                                  |
| :------------ | :------------------------------------------------------------------------------------------------- |
| `files`       | The directory has `.py` / `.ipynb` files or a `.venv`, `venv`, `virtualenv` and similar folder (the jandedobbeleer built-in default) |
| `environment` | A virtual environment is active (`VIRTUAL_ENV` or `CONDA_DEFAULT_ENV` and the like are set)                              |
| `context`     | Either of the above                                                                                |
| `always`      | Always shown                                                                                       |

Conda's `CONDA_DEFAULT_ENV` is recognised in the v30 source; the problem is that the theme sets `display_mode` to `files`, so Conda environment variables never enter the check.

### Two extra findings

- **The pure and dracula themes have no Python segment at all**: it is not "hidden by default", it was simply never written. To show the environment name you have to add the segment yourself
- **`display_virtual_env` in online tutorials is the old attribute name**: in the v30.6.5 source the corresponding switch is called `fetch_virtual_env`, so copying the old tutorials fails silently

## The fix: a custom copy of the theme

Built-in themes live under the WindowsApps directory: they are read-only, and the MSIX path changes on every upgrade. The right approach is to copy one into your user directory and edit that copy, pointing `--config` at the full path so upgrades do not affect it.

```powershell
# Theme directory
mkdir $HOME\.config\oh-my-posh\themes
```

The patched jandedobbeleer version changes only the `options` and the template of the Python segment:

```json
{
  "type": "python",
  "style": "powerline",
  "template": " \uE235 {{ if .Venv }}{{ .Venv }}{{ else }}{{ .Full }}{{ end }} ",
  "options": {
    "display_mode": "environment",
    "fetch_virtual_env": true,
    "home_enabled": true
  }
}
```

`home_enabled: true` must be added: the default is `false`, which means that in the home directory (where a new terminal starts) the segment stays hidden even when an environment is active. This is the easiest trap to miss.

dracula has no segment at all, so insert the same one after the `node` segment, with colours that match the theme:

```json
{
  "type": "python",
  "style": "powerline",
  "powerline_symbol": "\uE0B0",
  "background": "#6272a4",
  "foreground": "#f8f8f2",
  "template": " \uE235 {{ if .Venv }}{{ .Venv }}{{ else }}{{ .Full }}{{ end }} ",
  "options": {
    "display_mode": "environment",
    "fetch_virtual_env": true,
    "home_enabled": true
  }
}
```

Finally point the init line in `$PROFILE` at the copy (theme names resolve only against the built-in MSIX directory, so a custom file needs its full path):

```powershell
oh-my-posh init pwsh --config "$HOME\.config\oh-my-posh\themes\dracula.omp.json" | Invoke-Expression
```

## Verification across three scenarios

Instead of relying on a real conda activation (the interop test environment is not clean), set the environment variables by hand to simulate it and run `oh-my-posh debug --config <copy path>` for each scenario:

| Scenario                        | Setup                      | Result          | Render                                     |
| :------------------------------ | :------------------------- | :-------------- | :----------------------------------------- |
| conda active + outside home     | `CONDA_DEFAULT_ENV=py_env` | `Python(true)`  | `py_env` appears in the prompt             |
| conda active + home directory   | same, then `Set-Location $HOME` | `Python(true)`  | shown as expected (`home_enabled` working) |
| no environment + outside home   | clear `CONDA_*`             | `Python(false)` | not shown, behaviour is correct            |

## Pitfalls hit during diagnosis

- The conda hook fails to load under WSL interop: when `pwsh.exe` is started from WSL, the `conda init` hook in the profile reports "the expression is not a valid command", so the test environment cannot be trusted. The clean way to verify is to set the environment variables by hand instead of relying on a real activation
- The WindowsApps directory cannot be enumerated from WSL: the theme file path is not reachable, but `oh-my-posh debug` prints the resolved theme path in its output, so extract it with a regex
- The pwsh execution policy blocks scripts on WSL paths: a `.ps1` under `\\wsl.localhost\...` is judged unsigned, so add `-ExecutionPolicy Bypass` and copy the script to `%TEMP%` before running it

## Conclusion

The root cause in one sentence: the `display_mode: "files"` plus `fetch_virtual_env: false` of the built-in jandedobbeleer Python segment make the segment recognise only files or venv folders in the directory, so Conda's `CONDA_DEFAULT_ENV` is ignored entirely; pure and dracula have no Python segment at all.

In practice there are three steps: when a segment does not show, check its enabled state with `oh-my-posh debug` first; when reading segment configuration, use the v30 `options` key and the `fetch_virtual_env` attribute name; and always edit themes through a copy in your user directory with a full-path `--config`, never the built-in WindowsApps files.

For related prompt configuration see [Terminal prompt config: making Oh My Posh show the conda environment](terminal-theme-conda-prompt.md) (an older approach with outdated attribute names); for the fix to subcommands failing after conda activation see [invalid choice reported after conda activate](../conda/conda-pwsh-activate-fix.md).

[^1]: [Oh My Posh Python segment documentation](https://ohmyposh.dev/docs/segments/python)

[^2]: [oh-my-posh source src/segments/python.go](https://github.com/JanDeDobbeleer/oh-my-posh/blob/main/src/segments/python.go)
