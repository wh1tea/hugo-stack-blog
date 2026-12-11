---
title: The PowerShell Equivalent of Deleting a Directory
slug: remove-item-force
date: 2025-09-04
description: How to do rm -rf public in PowerShell — the standard command, the alias form and the fully written-out version, plus what the -Force switch does and the CMD counterpart to the same delete.
tags:
  - pwsh
  - cli
categories:
  - windows
---

In PowerShell the most direct equivalent of `rm -rf public` is `Remove-Item -Recurse -Force public`. PowerShell also accepts `rm` as an alias for `Remove-Item`, so you can type `rm` directly, but the arguments have to change to match. For what `-rf` means on the Bash side, see [what rm -rf means and why it is risky](rm-rf.md).[^1]

## The equivalent commands

| Command type | How it is written                         | Notes                                                        |
| :----------- | :---------------------------------------- | :----------------------------------------------------------- |
| Standard     | `Remove-Item -Recurse -Force public`     | Complete and the clearest standard form.                     |
| Using an alias | `rm -r -fo public`                     | `-r` is the alias for `-Recurse`, `-fo` the alias for `-Force`. |
| Fully written out | `Remove-Item -Path public -Recurse -Force` | Names the `-Path` parameter explicitly; the most readable. |

> Note: typing `rm -rf public` directly in PowerShell usually does not work, because `-rf` is parsed as one token rather than two separate parameters.

## Before you run it

1. The operation is irreversible: `Remove-Item -Recurse -Force` deletes files permanently and does not move them to the Recycle Bin. Check the path before you press Enter.
2. About `-Force`: it mainly exists to delete files carrying the hidden or read-only attribute. Without it PowerShell usually asks for confirmation; with it, those prompts are skipped and the delete runs silently.
3. Permissions: if you hit an "access denied" error, run PowerShell as administrator.

## Going further: define your own function

If you run this command often, define a small function in PowerShell the way you would in Bash to shorten it:

```powershell
function rmrf($path) { Remove-Item $path -Recurse -Force }
```

After that you only need to type `rmrf public`.

## Aside: the command in CMD

If you are in CMD (Command Prompt), the equivalent is:

```cmd
rmdir /s /q public
```

Here `/s` deletes the directory and everything inside it, and `/q` runs quietly with no confirmation prompt.

[^1]: [PowerShell and Linux command comparison](https://github.com/shiwenxin123/PowerShell-Linux-Command-Manual)
