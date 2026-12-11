---
title: "Every conda Command Fails After conda activate in pwsh: Full Troubleshooting and Fix Record"
slug: conda-pwsh-activate-fix
date: 2026-08-22T07:46:42+08:00
description: "In pwsh 7, running conda activate py_env leaves the prompt unchanged and makes every conda subcommand fail with invalid choice: ''. This is the full record from symptom to root cause to fix, plus a close look at the pwsh 7 native argument-passing pitfall behind it."
tags:
  - conda
  - pwsh
  - windows
  - troubleshooting
categories:
  - python
---

On Windows, managing conda environments with PowerShell 7 (pwsh) produces two odd symptoms right after `conda activate py_env`: the prompt never shows `(py_env)`, and any conda subcommand you run next (`conda env list`, `conda install`, and so on) fails with `invalid choice: ''`.[^1]

At first glance it looks like a failed activation. It is not — activation works fine. The real pitfall sits between conda's PowerShell activation script and the way pwsh 7 passes arguments to native commands: the activation script writes two environment variables as empty strings, the module forwards them to `conda.exe` verbatim, and the `Standard` passing mode that has been the default since pwsh 7.3 hands those empty strings straight to the native process, so the parser rejects them with `invalid choice: ''`.[^2]

## The symptom

Environment: Windows 11 + Anaconda (`D:\ProgramData\anaconda3`, conda 24.11.3) + PowerShell 7.6.5, with the conda environment `py_env` at `C:\Users\<username>\.conda\envs\py_env`.

Run the following in pwsh:

```powershell
conda activate py_env
```

No error of any kind, but the prompt does not change at all. Then:

```powershell
conda env list
```

Output:

```text
usage: conda-script.py [-h] [-v] [--no-plugins] [-V] COMMAND ...
conda-script.py: error: argument COMMAND: invalid choice: '' (choose from 'activate', 'clean', 'commands', 'compare', 'config', 'create', 'deactivate', 'env', 'export', 'info', 'init', 'install', 'list', 'notices', 'package', 'build', 'content-trust', 'convert', 'debug', 'develop', 'doctor', 'index', 'inspect', 'metapackage', 'render', 'skeleton', 'token', 'server', 'repo', 'pack', 'remove', 'uninstall', 'rename', 'run', 'search', 'update', 'upgrade')
```

Note one detail: `conda env list` works **before** `conda activate py_env` and breaks after it. That working-then-broken sequence turned out to be the single most useful clue.

## Step one: did activation actually take effect

Rule out the basics first — does the environment exist:

```powershell
conda env list
```

The output shows `py_env` does exist. Next, did Python switch:

```powershell
python -c "import sys; print(sys.prefix)"
# C:\Users\<username>\.conda\envs\py_env
```

Python already points at `py_env`, which means **activation itself works** — the environment variables, `PATH`, and the Python interpreter all switched over.

> Key insight: the problem is not a failed activation but a broken conda call chain after a successful one.

## Follow the error

`invalid choice: ''` comes from conda's command-line parser (argparse): it received an **empty string** where a subcommand belongs and does not recognize it. So the question becomes: **who passed an empty string to conda.exe?**

In pwsh, `conda` is not an executable but an alias:

```powershell
Get-Command conda

CommandType     Name      Version  Source
-----------     ----      -------  ------
Alias           conda     0.0      Invoke-Conda
```

`Invoke-Conda` comes from the PowerShell module `Conda.psm1` that ships with Anaconda (`D:\ProgramData\anaconda3\shell\condabin\Conda.psm1`). It is loaded by this hook in the pwsh profile:

```powershell
# output of the conda.exe shell.powershell hook (excerpt)
$Env:CONDA_EXE = "D:\ProgramData\anaconda3\Scripts\conda.exe"
$Env:_CE_M = $null
$Env:_CE_CONDA = $null
Import-Module "$Env:_CONDA_ROOT\shell\condabin\Conda.psm1"
```

Open the module source and look at `Invoke-Conda`; ordinary subcommands are forwarded like this:

```powershell
function Invoke-Conda() {
    ...
    default {
        # ordinary subcommands are forwarded to conda.exe verbatim
        & $Env:CONDA_EXE $Env:_CE_M $Env:_CE_CONDA $Command @OtherArgs;
    }
}
```

Note that it unconditionally passes two variables: `$Env:_CE_M` and `$Env:_CE_CONDA` — exactly the two the hook initializes to `$null`. Meanwhile `conda activate` goes through `Enter-CondaEnvironment` in the module, which applies the activation script's output to the current session with `Invoke-Expression`. Compare the variables before and after activate:

| Variable       | Before activate | After activate                           |
| :------------- | :-------------- | :--------------------------------------- |
| `_CE_M`        | `$null`         | `""` (empty string)                      |
| `_CE_CONDA`    | `$null`         | `""` (empty string)                      |
| `CONDA_PREFIX` | not set         | `C:\Users\<username>\.conda\envs\py_env` |
| `CONDA_SHLVL`  | not set         | `1`                                      |

**conda's activation script writes `_CE_M` / `_CE_CONDA` as empty strings.** The two variables are only placeholders conda uses when it calls itself internally, and the change in their value looks harmless — until it runs into pwsh 7's argument-passing rules.

## The key difference: argument passing in pwsh 7

When PowerShell calls a native command (an exe), `$PSNativeCommandArgumentPassing` decides how `$null` and empty strings among the arguments are handled:[^3]

| Mode       | Empty string argument | Applies to                              |
| :--------- | :-------------------- | :-------------------------------------- |
| `Legacy`   | **Dropped**           | Windows PowerShell 5.1, pwsh before 7.3 |
| `Standard` | **Passed as-is**      | pwsh 7.3 and later (default)            |

The full causal chain is now clear:

1. The activation script run by `conda activate py_env` sets `_CE_M` / `_CE_CONDA` to empty strings.
2. From then on, every `conda xxx` call forwards both variables through `Invoke-Conda` unchanged.
3. pwsh 7's `Standard` mode passes `""` to conda.exe as-is.
4. conda's command-line parser takes the first `""` as the subcommand → `invalid choice: ''`.

Why does it work before activate? Because `_CE_M` is still `$null` then, and pwsh drops `$null` arguments when calling native commands, so conda.exe receives a clean `env list`. Windows PowerShell 5.1 never hits this at all — its `Legacy` mode drops empty strings as well.

## Testing the hypothesis

Two experiments check the hypothesis from opposite directions.

**Experiment 1: restore `_CE_M` / `_CE_CONDA` to `$null`**

```powershell
conda activate py_env
$env:_CE_M = $null
$env:_CE_CONDA = $null
conda env list    # back to normal ✓
```

**Experiment 2: switch argument passing back to `Legacy`**

```powershell
$PSNativeCommandArgumentPassing = 'Legacy'
conda activate py_env
conda env list    # back to normal ✓
```

Both directions pass, so the root cause is confirmed.

## Root cause

This was not a single-point failure but three factors stacking up:

1. The PowerShell activation script in conda 24.11.3 writes `_CE_M` / `_CE_CONDA` as empty strings instead of leaving them `$null`.
2. The `Conda.psm1` module forwards both variables to `conda.exe` unconditionally.
3. The `Standard` argument passing that pwsh 7.3+ uses by default sends empty strings to native commands as-is, so conda's parser reports `invalid choice: ''`.

Two secondary factors complete the illusion of a failed activation:

- **No `(py_env)` in the prompt**: oh-my-posh (managed through x-cmd) overrides the `prompt` function defined by the conda module. `CONDA_PROMPT_MODIFIER` is set, but nothing renders it.
- **Test contamination**: launching pwsh from WSL drags WSL's `PATH` in (including the `py_env` directory), so those variables must be cleared before the real scenario reproduces. The Windows registry holds no persisted CONDA variables.

## Fixes

### Option 1: one line of config (the one adopted)

Add one line to the end of the pwsh profile (`$PROFILE`, that is `Documents\PowerShell\Microsoft.PowerShell_profile.ps1`):

```powershell
$PSNativeCommandArgumentPassing = 'Legacy'
```

How it works: pwsh 7 falls back to the Legacy behavior of 5.1 and drops empty string arguments. The side effect is global — empty string arguments passed to any other tool get dropped too, which goes unnoticed in the vast majority of cases. Open a new pwsh window after the change.

### Option 2: a wrapper function with zero side effects

If you would rather not touch global argument passing, replace the alias with a function that only resets the two variables after `activate` / `deactivate`:

```powershell
Remove-Item Alias:conda -ErrorAction SilentlyContinue
function conda {
    Invoke-Conda @args
    if ($args[0] -in @('activate', 'deactivate')) {
        $env:_CE_M = $null
        $env:_CE_CONDA = $null
    }
}
```

You must delete the alias first — in PowerShell an alias takes priority over a function, so without removing it the function never runs.

### Prompt display (optional)

To get `(py_env)` into the prompt you need to add a conda / environment segment to the oh-my-posh theme config. This has nothing to do with whether activation succeeds; it is purely cosmetic, and skipping it does not affect usage.

## Verifying the fix

Open a new pwsh after the fix and walk the whole flow:

```powershell
conda activate py_env
conda env list
# py_env               *  C:\Users\<username>\.conda\envs\py_env   ← normal, with the * marker

python -c "import sys; print(sys.prefix)"
# C:\Users\<username>\.conda\envs\py_env
```

`conda env list` no longer errors and python points at `py_env` correctly, so the problem is solved.

## The troubleshooting method

In hindsight the `Legacy` setting is the least valuable part of this — the method is what counts.

Step one is to reduce the symptom to the smallest reproducible problem: not "activation failed" but "after activate, conda subcommands receive an empty string argument". Once the boundary is that sharp, all that remains is finding who passed the empty string.

Step two is to look at the timeline: diffing variables before and after activate points straight at `_CE_M` / `_CE_CONDA`. The error message is itself part of the answer — the `''` in `invalid choice: ''` is the empty string, and asking who passed it leads to `Invoke-Conda`.

Third, verify a hypothesis from both directions. Only when resetting the variables manually and switching to `Legacy` both fix it is the root cause confirmed; if just one of them works, you have found an intermediate link rather than the source.

Finally, separate appearance from function: a missing prompt marker is not a failed activation. Confirm that python really switched before deciding whether the prompt needs fixing.

Next time a command works in the old environment and errors in the new one, check version differences first — this case was a behavior change in pwsh 7.3's argument passing that caught every user upgrading from 5.1.

[^1]: [How conda environment activation works](https://docs.conda.io/projects/conda/en/latest/dev-guide/deep-dives/activation.html)

[^2]: Related reading: [fixing a crashed conda plugin](conda-libmamba-solver-queryformat-fix.md), [WSL2 installation and usage guide](../linux/wsl2.md)

[^3]: PowerShell docs: [`$PSNativeCommandArgumentPassing`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_parsing?view=powershell-7.6)
