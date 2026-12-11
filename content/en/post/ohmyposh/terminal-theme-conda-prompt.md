---
title: "Terminal prompt configuration: showing the conda environment with Oh My Posh, plus theme recommendations"
slug: terminal-theme-conda-prompt
date: 2026-08-23T14:30:00+08:00
description: Configure Oh My Posh to show the conda environment name in the Dracula theme, with Oh My Bash theme recommendations and how to restore the default prompt.
tags:
  - wsl
  - terminal
  - oh-my-posh
  - oh-my-bash
  - conda
categories:
  - windows
---

Whether the current conda environment name shows up in your prompt depends on two things working together: whether the theme has a `python` segment, and whether conda's own prompt has been switched off. Turn both on and you get a duplicate like `(py_env) (py_env)`; turn on only one and you may see nothing at all.

The configuration paths differ between the two platforms:[^1]

- On Windows / WSL use Oh My Posh, edit the `python` segment in the theme, and deal with the duplicate against conda's own prompt.
- On Linux / macOS use Oh My Bash: pick a theme, and restore the default prompt when you do not want to leave a trace.

## Oh My Posh: making the Dracula theme show the conda environment

Oh My Posh's Dracula theme does not show the conda environment name by default. The core idea is to edit the theme configuration file and add the right attributes to the `python` segment.

### Locating and backing up the theme file

First find the Dracula theme configuration file `dracula.omp.json`:

- Usual location: `C:\Users\<your username>\AppData\Local\Programs\oh-my-posh\themes\`
- How to find it: run `Get-PoshThemes` in PowerShell, which lists all themes and their paths

Back it up before you touch it, in case the edit goes wrong.

### Adding the configuration

Open `dracula.omp.json` in a code editor such as VS Code, find the place in the `"blocks"` array where you want the conda environment name to appear (usually near the `path` or `git` information), and add or modify a `"type": "python"` segment in the corresponding `"segments"` array:

```json
{
  "type": "python",
  "style": "plain",
  "foreground": "#98C379",
  "properties": {
    "display_mode": "environment",
    "display_virtual_env": true,
    "display_version": false,
    "home_enabled": true,
    "prefix": "(",
    "postfix": ") "
  }
}
```

What the settings mean:

| Field                                | Description                                                  |
| :----------------------------------- | :----------------------------------------------------------- |
| `"type": "python"`                   | Tells Oh My Posh this is a Python-related segment             |
| `"style": "plain"`                    | Plain text style, blending in with the Dracula theme         |
| `"foreground": "#98C379"`             | A soft green that goes with the Dracula theme                |
| `"display_mode": "environment"`       | The key setting: show the environment name instead of the Python version |
| `"display_virtual_env": true`          | Enable the virtual environment name (conda environments count too) |
| `"display_version": false`             | Hide the Python version number so it does not duplicate the environment name |
| `"home_enabled": true`                 | Make sure the segment also shows in the user's home directory |
| `"prefix": "("` and `"postfix": ") "` | Control the display format, for example `(py_env)`                |

Save the file and restart the terminal (PowerShell or Windows Terminal) for the change to take effect.

### Verification and troubleshooting

If the change does not take effect, check in this order:

1. Run the diagnostic command: execute `oh-my-posh debug` in PowerShell and check whether the `python` segment reports any errors in the output.
2. Confirm conda is initialised: make sure `conda activate <env name>` runs normally in PowerShell.
3. Check the theme file path: confirm that the `oh-my-posh init ... --config` command in the PowerShell profile (`$PROFILE`) points at the modified `dracula.omp.json`.
4. Check the conda setting: run `conda config --show changeps1` and make sure the value is `False`. If it is not, run `conda config --set changeps1 False` to switch off conda's own prompt modification.
5. Alternative configuration: if the above does not work, try this simplified version:[^2]

```json
{
  "type": "python",
  "style": "plain",
  "foreground": "#98C379",
  "properties": {
    "display_virtual_env": true,
    "display_version": false,
    "home_enabled": true,
    "prefix": "(",
    "postfix": ") "
  }
}
```

This configuration shows the environment name through `"display_virtual_env": true` and hides the version number with `"display_version": false`.

### Avoiding a duplicate `(base)`

Sometimes two `(base)` appear at once, because both conda itself and Oh My Posh are writing the environment name into the prompt.

The fix is to change the load order in the PowerShell profile. Make sure the init code from `conda init` runs **before** `oh-my-posh init`, so that the `prompt` function defined later by Oh My Posh overrides conda's prompt and the duplicate disappears. Just swap those two lines in the `$PROFILE` file.

## Oh My Bash: theme recommendations and switching

Oh My Bash ships with more than 100 built-in themes, from minimal to elaborate, so there is plenty to choose from.[^3]

### Popular themes

| Theme name | Style                              | Core features                                        | Notes                                          |
| :--------- | :--------------------------------- | :--------------------------------------------------- | :--------------------------------------------- |
| agnoster   | Modern, colourful, segmented       | Shows the full path, Git status, command exit status | Needs a Powerline font, otherwise it may garble |
| powerline  | Powerline-like                     | Segmented path display, information at a glance      | Also needs Powerline font support              |
| roderik    | Colourful                          | Shows the full path, including Git status            | —                                              |
| font       | Minimal, restrained (the default)  | Shows only the user name, host name and current directory name | Suits people who want maximum simplicity |
| purity     | Clean, information-focused         | Extensible, for example showing Python, Go, Java environments | Suits developers who want multi-language environment hints |
| morris     | Traditional, clear                 | A conventional prompt style that is easy to read and copy | Suits people who prefer a classic look   |

### Steps to switch themes

1. Open the Bash configuration file `~/.bashrc`.
2. Find the `OSH_THEME` variable and fill in the theme name, for example:

   ```bash
   OSH_THEME="agnoster"
   ```

3. Save the file and run `source ~/.bashrc` for the change to take effect.

A few tips for picking a theme:

- If you cannot decide, set `OSH_THEME="random"` and a different theme is picked every time you open a terminal.
- The `OMB_THEME_RANDOM_CANDIDATES` and `OMB_THEME_RANDOM_IGNORED` variables control the candidate pool for random themes or exclude the ones you dislike.

### Finding more themes

- The official Wiki has screenshots and detailed notes for every theme and is the best place to browse.
- Communities such as GitHub have plenty of personal and modified themes shared by other developers.
- There are also switcher tools such as `oh-my-bash-theme-switcher`, which let you fuzzy-search and switch themes quickly from the terminal.

## Restoring the default prompt

If you want to stop using a theme and go back to the default Bash look, there are several ways:

### Option one: switch back to the default theme (recommended)

Keep the Oh My Bash framework and just switch the theme back to the default `font`:

1. Edit `~/.bashrc` and change `OSH_THEME` to:

   ```bash
   OSH_THEME="font"
   ```

2. Run `source ~/.bashrc` for it to take effect.

### Option two: restore the original .bashrc backup

To go all the way back to the state before Oh My Bash was installed, use the backup file generated automatically during installation:

1. Find the backup file:

   ```bash
   ls ~/.bashrc.omb-*
   ```

   You will see something like `~/.bashrc.omb-20230520-123456`.

2. Overwrite the current `.bashrc` with the backup file (replace the timestamp with the actual file name):

   ```bash
   cp ~/.bashrc.omb-timestamp ~/.bashrc
   ```

3. Run `source ~/.bashrc` for it to take effect.

### Option three: uninstall Oh My Bash completely

To remove Oh My Bash and all of its configuration entirely, run the bundled uninstall script:

```bash
uninstall_oh_my_bash
```

That command cleans up and restores the original `.bashrc` file.

## Conclusion

The pitfalls on the two platforms are exact opposites. On the Oh My Posh side, a missing environment name is usually a hard-coded `"template"` in the segment overriding the default value, or a `python` segment whose `properties` lack `display_mode`; changing those lines is enough. Showing it twice means conda's own `changeps1` is still on, so both sides are rewriting the prompt.

On the Oh My Bash side it is simpler: a theme is just one `OSH_THEME` line in `.bashrc`, so switching or reverting touches only that line. What really needs care is never editing `.bashrc` by overwriting it wholesale: back it up first, then edit.

The troubleshooting order is fixed: run `oh-my-posh debug` to look at the segment output, then check the load order in `$PROFILE`, and only then suspect the theme file itself. Pick themes for usefulness; the more segments, the slower the startup.

## Further reading

- [Oh My Posh Not Showing the Conda Environment Name: A Full Walkthrough of Python Segment Troubleshooting](oh-my-posh-python-segment.md): diagnosing a Python segment that does not show
- [Migrating from x-cmd to native Oh My Posh: troubleshooting a locked theme](x-cmd-powershell.md): dropping the intermediate tool
- [Getting started with and configuring PowerShell 7](../windows/pwsh/pwsh-intro/index.md): where PowerShell 7 keeps its profile files

[^1]: [Oh My Posh official documentation](https://ohmyposh.dev/docs)

[^2]: [Conda official documentation — prompt configuration](https://docs.conda.io/en/latest/)

[^3]: [Oh My Bash official repository](https://github.com/ohmybash/oh-my-bash)
