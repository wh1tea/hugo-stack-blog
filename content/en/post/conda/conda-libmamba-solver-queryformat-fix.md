---
title: "Fixing a Crashed Conda Plugin: libmambapy QueryFormat Error"
slug: conda-libmamba-solver-queryformat-fix
date: 2026-07-13
description: Conda fails at startup with "module 'libmambapy' has no attribute 'QueryFormat'", and every conda command stops working. This records the root cause and three progressively heavier fixes, from removing the broken plugin to editing .condarc by hand.
tags:
  - environment
  - troubleshooting
  - windows
  - conda
categories:
  - python
---

Opening a command line prints:

```bash
Error while loading conda entry point: conda-libmamba-solver (module 'libmambapy' has no attribute 'QueryFormat')
```

Worse, every conda command — including `conda info`, `conda config`, `conda install` — prints this line first, so a lot of work grinds to a halt. This is the root cause plus three progressively heavier fixes.

## Root cause

Since version 22.11, conda has shipped libmamba as an optional dependency solver backend. Compared with the traditional solver, libmamba uses a core resolution engine written in C++ and runs several to several dozen times faster.[^1]

That architecture relies on two pieces:

- conda-libmamba-solver: the conda plugin package that bridges conda and libmamba
- libmambapy: the Python bindings for libmamba, exposing its API at the Python level[^2]

When `conda-libmamba-solver` and `libmambapy` versions mismatch — for example conda was upgraded and the old solver still references a `QueryFormat` attribute that the new libmambapy removed — this error fires.

The nasty part is that conda loads every registered plugin at startup. So even `conda config --set solver classic`, which would switch back to the classic solver, is blocked by the same error before it runs.

## Fixes

Ordered from least to most involved, any one of them will do.

### Option 1: skip plugin loading, then remove the broken package (recommended)

Set an environment variable so conda skips plugin loading, then delete the broken package directly:

```powershell
$env:CONDA_SOLVER = "classic"
conda remove conda-libmamba-solver --yes
```

If this fails on permissions, your Anaconda is a system-level install and you need Option 2.

### Option 2: delete the plugin files by hand (for system permission problems)

When Anaconda lives in a protected directory such as `ProgramData` or `Program Files`, a regular user cannot delete files through `conda remove`. Elevate to administrator and work on the file system directly:

```powershell
# run PowerShell as administrator, then go to site-packages
cd D:\ProgramData\anaconda3\Lib\site-packages\

# take ownership first, then delete
takeown /F conda_libmamba_solver /R /D Y
icacls conda_libmamba_solver /grant "$env:USERNAME`:F" /T /Q
Remove-Item -Recurse -Force conda_libmamba_solver

# repeat the same for the other three directories
takeown /F conda_libmamba_solver-24.1.0.dist-info /R /D Y
icacls conda_libmamba_solver-24.1.0.dist-info /grant "$env:USERNAME`:F" /T /Q
Remove-Item -Recurse -Force conda_libmamba_solver-24.1.0.dist-info

takeown /F libmambapy /R /D Y
icacls libmambapy /grant "$env:USERNAME`:F" /T /Q
Remove-Item -Recurse -Force libmambapy

takeown /F libmambapy-2.0.5.dist-info /R /D Y
icacls libmambapy-2.0.5.dist-info /grant "$env:USERNAME`:F" /T /Q
Remove-Item -Recurse -Force libmambapy-2.0.5.dist-info
```

Open a new terminal afterwards and conda should work again.

### Option 3: edit .condarc directly (the fallback)

If neither of the above works, bypass conda entirely and edit the config file:

Open `C:\Users\<username>\.condarc` and make sure it contains:

```yaml
solver: classic
```

If the file does not exist, create it with that content.

## Verifying the fix

Open a new PowerShell window and run:

```powershell
conda info
```

- `Error while loading conda entry point` no longer appears
- The conda version and environment information display normally
- `conda install` / `conda create` and friends work again[^3]

## Afterwards

The root of this problem is the weak permission isolation of a system-level Anaconda install, compounded with the version coupling of conda's plugin system:

- A system-level install (under `ProgramData`) leaves the user unable to repair a broken package on their own
- `conda-libmamba-solver` is a conda entry point plugin, so it loads during startup and creates a deadlock where the fix cannot run

If you get to choose, install Anaconda/Miniforge under your user directory (`C:\Users\<username>\`). Then `conda remove` just works and you never need elevation.

## More on Option 2

This is a PowerShell force-delete script for Windows, aimed at wiping the `libmamba` leftovers out of Anaconda. You normally reach for this kind of low-level brute force only when the standard `conda remove` fails on insufficient permissions, files in use, or a broken uninstaller.

### Locating the directory

```powershell
cd D:\ProgramData\anaconda3\Lib\site-packages\
```

`cd` moves to where site-packages physically lives. If Anaconda is installed on another drive (say `C:\Users\xxx\anaconda3`), adjust this step accordingly.

### The core three-step combo (using `conda_libmamba_solver` as the example)

#### ① `takeown /F conda_libmamba_solver /R /D Y`

Seize ownership of the files and folders. `/F` names the target path, `/R` walks every subfolder and file recursively, and `/D Y` makes the "are you sure" dialog default to yes so the script can run unattended.

Necessity comes from the Windows permission model: even an administrator cannot by default delete files created by `SYSTEM` or `TrustedInstaller`. `takeown` first swaps the owner to the current administrator account, paving the way for the next grant.

#### ② ``icacls conda_libmamba_solver /grant "$env:USERNAME`:F" /T /Q``

Explicitly grant the current user full control. `$env:USERNAME` reads the logged-in user name, `:F` means Full Control and covers read, write, modify, and delete, `/T` applies the permission recursively to every child item, and `/Q` is quiet mode with no per-item success log.

Granting again after taking ownership is necessary because ownership and access permissions are two separate mechanisms: being the owner does not put a delete entry in the ACL. This step is what actually hands you the key.

#### ③ `Remove-Item -Recurse -Force conda_libmamba_solver`

Perform the physical delete. `-Recurse` clears all child content inside the folder, and `-Force` forces handling of read-only, hidden, and system attributes and skips confirmation prompts.

### Repeating it for four directories

The script then applies exactly the same treatment to four directories:

| Directory                                | What it is                                                                                                            |
| :--------------------------------------- | :-------------------------------------------------------------------------------------------------------------------- |
| `conda_libmamba_solver`                  | The core Python business logic through which `conda` calls the `libmamba` solver.                                      |
| `conda_libmamba_solver-24.1.0.dist-info` | Install metadata for that library (version, dependency list, entry points); `pip` and `conda` use it to see the package. |
| `libmambapy`                             | The Python wrapper around the C++ core solver `libmamba` (a binary extension, usually a `.pyd` dynamic library).        |
| `libmambapy-2.0.5.dist-info`             | Version metadata for that wrapper layer.                                                                               |

All four have to go because the standard `conda remove libmamba` sometimes uninstalls only the metadata (dist-info) and leaves the source package, or the other way round. None of the four may remain — every one must be physically removed before Anaconda fully "forgets" the `libmamba` solver was ever installed.

### Risks and caveats (read this)

- Irreversible: `Remove-Item -Force` does not go through the Recycle Bin, so a delete is a permanent loss. Delete the wrong path — a typo in a folder name — and the whole Python environment can fall over.
- Breaks dependency integrity: if the current conda environment uses `libmamba` as its default solver (`conda config --set solver libmamba`), `conda install` errors out immediately after the delete, and you must switch back to the classic solver: `conda config --set solver classic`.
- Leftover `.pyc` caches: after a force delete, `__pycache__` cache directories may be scattered in the site-packages root. They do not affect execution, but if you want them gone, search and delete them by hand.
- Command-line quoting trap: `/grant "$env:USERNAME`:F"` in the script is PowerShell-specific variable expansion (the backtick escapes the colon so PowerShell does not read `:F` as part of the variable name). Pasting the command straight into CMD (Command Prompt) errors out — it must run in an administrator PowerShell window.

### A cleaner and safer alternative (try this first)

Before resorting to manual deletion, try conda's own safe uninstall:

```powershell
# switch to the classic solver first so the uninstall does not hit dependency conflicts
conda config --set solver classic
# force the uninstall (ignoring dependency errors)
conda remove libmambapy conda-libmamba-solver --force
# or let mamba clean up the debris (if you still have mamba installed)
mamba clean --all
```

If those commands do not help, come back and run the PowerShell script.

### What this script costs you

Its essence is to seize the highest file permission on Windows and manually clear components conda cannot delete itself. It is tightly scoped — it only touches `libmamba`-related files and harms nothing else — but it bypasses the package manager's consistency checks, which makes it an unconventional move.

Once permissions have been changed, those ACLs stay in the `base` environment: reinstalling `conda-libmamba-solver` does not need another permission pass, but the next time a similar permission problem shows up, read the `icacls` output first instead of elevating again right away.

## References

- [Every conda command fails after conda activate in pwsh: full troubleshooting record](conda-pwsh-activate-fix.md): another error from the same conda plugin
- [PowerShell 7 introduction and setup](../windows/pwsh/pwsh-intro/index.md): version behavior in pwsh 7

[^1]: [Stackoverflow: Solve conda-libmamba-solver error after updating conda](https://stackoverflow.com/questions/77617946/solve-conda-libmamba-solver-libarchive-so-19-error-after-updating-conda-to-23)

[^2]: [Github-`libarchive`: "library not loaded" or "cannot open shared object file"](https://github.com/conda/conda-libmamba-solver/issues/283)

[^3]: [StackOverflow: Error loading conda entry point conda-libmamba-solver](https://stackoverflow.com/questions/79192819/error-while-loading-conda-entry-point-conda-libmamba-solver-module-libmambapy)
