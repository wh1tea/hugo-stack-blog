---
title: "Git Ignore Configuration: Global, Project and Repository-Local"
slug: git-ignore-config
date: 2026-11-22
description: Split ignore rules across the repository .gitignore, the local .git/info/exclude and a global core.excludesFile, with snippets to copy and ways to verify them
tags:
  - git
  - configuration
  - cli
categories:
  - git
---

Three layers of ignore files cover almost every case: rules **shared with the team** belong in the repository's `.gitignore`, rules that **apply to this repository but only to you** belong in `.git/info/exclude`, and rules **tied to your machine** belong in a global file configured once for every repository. Git applies all three, and a project-level `!` rule can re-include a file matched by a global rule.

## Division of responsibilities

| Location | What goes there | Why |
| :--- | :--- | :--- |
| Project `.gitignore` | Dependencies, build output, environment files, toolchain artifacts, logs and databases | Shared with the team, evolves with the project and must be versioned in the repository |
| Repository-local `.git/info/exclude` | Personal notes, local debug scripts and one-off temporary directories for this repository only | Affects just this working copy and is never committed, so it neither pollutes team rules nor widens global ones |
| Global `~/.gitignore_global` (`core.excludesFile`) | Private tool directories, editor swap files, OS metadata, local temporary backups | Tied to your machine, uniform across repositories, nothing to share with the team |

All three sets apply at once. When rules compete for the same path, the precedence order is the project `.gitignore`, then `.git/info/exclude`, then the global `core.excludesFile`; within one file, the last matching pattern wins.

## Global ignores: personal environment

Write and register the file from PowerShell 7:

```powershell
@'
# === Private tool and AI directories ===
.agent/
.private/
.cursor/
.claude/
.continue/

# === Editor swap files ===
*.swp
*.swo
*~

# === OS-generated files ===
# Windows
Thumbs.db
ehthumbs.db
Desktop.ini
$RECYCLE.BIN/
*.lnk
# macOS
.DS_Store
.AppleDouble
.LSOverride
._*
# Linux
.directory
.Trash-*

# === Local temporary backups ===
*.bak
*.tmp
*.temp
*.orig
'@ | Set-Content -Path "$HOME\.gitignore_global" -Encoding utf8NoBOM

git config --global core.excludesFile "$HOME/.gitignore_global"
```

Git Bash / macOS / Linux:

```bash
cat << 'EOF' > ~/.gitignore_global
# Private tool and AI directories
.agent/
.private/
.cursor/
.claude/
.continue/
# Editor swap files
*.swp
*.swo
*~
# OS-generated files (Windows)
Thumbs.db
ehthumbs.db
Desktop.ini
$RECYCLE.BIN/
*.lnk
# OS-generated files (macOS)
.DS_Store
.AppleDouble
.LSOverride
._*
# OS-generated files (Linux)
.directory
.Trash-*
# Local temporary backups
*.bak
*.tmp
*.temp
*.orig
EOF

git config --global core.excludesFile ~/.gitignore_global
```

Three pitfalls come up again and again:

- **Use a single-quoted here-string `@'...'@` in PowerShell.** With double quotes, `$RECYCLE` in `$RECYCLE.BIN/` is expanded as a variable before the file is written, so the rule no longer matches.
- **`-Encoding utf8NoBOM` requires PowerShell 7+.** Windows PowerShell 5.1 rejects that encoding; upgrade to PowerShell 7, or write the file with the Git Bash snippet above.
- **`foo/` and `foo` are not interchangeable.** A trailing slash matches directories only; without it the pattern matches both files and directories of that name, so you never need both lines.

## Project-level ignores: shared with the repository

Create `.gitignore` at the repository root:

```gitignore
# === Environment files (may hold secrets; never commit) ===
.env
.env.*
!.env.example
!.env.sample

# === Dependencies and front-end builds ===
node_modules/
dist/
build/
out/
.next/
.nuxt/
.output/
.cache/
.parcel-cache/
.turbo/
coverage/
.nyc_output/
*.tsbuildinfo

# === Editor and IDE (keep team-shared config) ===
.vscode/*
!.vscode/settings.json
!.vscode/tasks.json
!.vscode/launch.json
!.vscode/extensions.json
.idea/

# === Back-end artifacts ===
__pycache__/
*.py[cod]
.venv/
venv/
*.egg-info/
.pytest_cache/
.mypy_cache/
.ruff_cache/
target/
.gradle/

# === Logs and databases ===
*.log
logs/
*.db
*.sqlite
*.sqlite3
```

The IDE rule has to be `.vscode/*`, not `.vscode/`: Git cannot re-include files whose parent directory is already excluded, so only excluding the directory contents lets the later `!` exceptions work. Drop rules such as `build/` if the project does not actually produce that directory.

## Repository-local ignores: for your eyes only

`.git/info/exclude` lives inside the Git metadata directory. It is never versioned and never travels with `git clone`, so it only affects the current repository. The pattern syntax is identical to `.gitignore`, and the file is the right home for files that should be ignored in this repository but nowhere else: personal notes, local debug scripts, a log directory that exists only on this machine, or an IDE setting you do not want to impose on the team.

```bash
# Locate the exclude file; the path may differ in worktrees and submodules
git rev-parse --git-path info/exclude

# Append a rule for this repository only
echo 'scratch-notes.md' >> "$(git rev-parse --git-path info/exclude)"
```

Note that `git rev-parse --git-path` prints a path relative to the current directory when run from a subdirectory (for example `../.git/info/exclude`), so wrapping it in `$(...)` is the safe way to use it. Changes take effect immediately with no extra configuration. Like `.gitignore`, `!` rules in `.git/info/exclude` can override a global rule, but cannot re-include a file whose parent directory is excluded. One more thing: because the file is local, it cannot protect secrets or encode team conventions — `.env` still belongs in the project-level `.gitignore`.

## Verifying and troubleshooting

```bash
git check-ignore -v .DS_Store .env.local node_modules .vscode/settings.json scratch-notes.md
```

Each `-v` line has the form `source:line:pattern<TAB>path`; the first column names the layer that matched — `.gitignore`, `.git/info/exclude` or the global path. A normal pattern match means the file is ignored; `.vscode/settings.json` matches the `!` exception line, which means it is not ignored — running `git check-ignore` on that path alone without `-v` prints nothing (exit status 1 means no path was ignored; 0 means at least one was).

Ignore rules never apply retroactively to tracked files. A file that has already been staged or committed has to be removed from the index first, keeping the local copy:

```bash
git rm -r --cached <file>
```

## Conclusion

Which layer a rule belongs to depends on who it is for: rules the whole team must follow and that evolve with the code go in the project `.gitignore`; rules that are specific to this repository but matter only to you go in `.git/info/exclude`; rules that hold on any machine and in any repository go global. Files that may contain secrets, `.env` above all, always stay in the project-level file, because that contract is shared by everyone working in the repository.

## References

- [Untracking Files and Unlinking a Repository in Git](git-untrack-and-unlink.md): `git rm --cached` and the rest of repository cleanup
- [Git Basics: From Install to First Push](git-quickstart.md): installation, first repository and basic `.gitignore` rules
