---
title: Global and Project-Level Git Ignore Configuration
slug: git-ignore-config
date: 2026-11-22
description: Split ignore rules between a global core.excludesFile and the repository .gitignore, with config snippets to copy and ways to verify them
tags:
  - git
  - configuration
  - cli
categories:
  - git
---

Splitting ignore rules across two files is the least fussy arrangement over time: rules **tied to your machine** go in a global ignore file configured once for every repository, while rules **tied to the project output** go in the repository's `.gitignore` and travel with the code. Git applies both sets, and a project-level `!` rule can re-include a file matched by a global rule.

## Division of responsibilities

| Location | What goes there | Why |
| :--- | :--- | :--- |
| Global `~/.gitignore_global` (`core.excludesFile`) | Private tool directories, editor swap files, OS metadata, local temporary backups | Tied to your machine, uniform across repositories, nothing to share with the team |
| Project `.gitignore` | Dependencies, build output, environment files, toolchain artifacts, logs and databases | Needs differ per project and the list must evolve with the repository |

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

## Verifying and troubleshooting

```bash
git check-ignore -v .DS_Store .env.local node_modules .vscode/settings.json
```

Each `-v` line has the form `source:line:pattern<TAB>path`. A normal pattern match means the file is ignored; `.vscode/settings.json` matches the `!` exception line, which means it is not ignored — running `git check-ignore` on that path alone without `-v` prints nothing (exit status 1 means no path was ignored; 0 means at least one was).

Ignore rules never apply retroactively to tracked files. A file that has already been staged or committed has to be removed from the index first, keeping the local copy:

```bash
git rm -r --cached <file>
```

## Conclusion

Which layer a rule belongs to depends on what it describes: this machine or this project. Rules that hold across machines and repositories go global; rules that must evolve with the code and serve the team go in the project. Files that may contain secrets, `.env` above all, always stay in the project-level file, because that contract is shared by everyone working in the repository.

## References

- [Untracking Files and Unlinking a Repository in Git](git-untrack-and-unlink.md): `git rm --cached` and the rest of repository cleanup
- [Git Basics: From Install to First Push](git-quickstart.md): installation, first repository and basic `.gitignore` rules
