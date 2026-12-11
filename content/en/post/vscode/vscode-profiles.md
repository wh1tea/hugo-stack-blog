---
title: "VS Code Profiles: The Current Configuration"
slug: vscode-profiles
date: 2026-07-18T01:06:27+08:00
description: Using VS Code Profiles to isolate extension environments per project — 20 general global extensions plus 6 language-specific profiles, each extension explained, with workspace associations and a note on the ones worth skipping.
tags:
  - extension
  - ide
  - profile
  - vscode
  - personal
categories:
  - devtool
---

A snapshot of the VS Code Profiles configuration as it stands (August 2026): six named profiles besides the built-in Default, with one line per extension on what it does. The previous post, [VS Code extension setup](vscode-extensions-config.md), is the full archive of 82 extensions; this one covers only what is actually in use and puts the marginal ones into a note of their own.[^1]

## Current structure

| Profile              | Role                                         |
| -------------------- | -------------------------------------------- |
| Global (Apply to All) | Language-agnostic general tooling           |
| Default              | Personal main profile (default for new windows, Notes/Obsidian) |
| Java-Spring          | Java / Maven / Gradle / Spring Boot          |
| Web-Frontend         | Front end / Flutter / blog                   |
| Python               | Python development                           |
| C/C++                | C/C++ / CMake                                |
| SQL                  | Databases                                    |
| Remote-Dev           | Remote / containers                          |

## Global extensions

| Extension          | Role                                        |
| ------------------ | ------------------------------------------- |
| Dracula Theme      | Dark theme                                  |
| Chinese language pack | Chinese interface                        |
| GitLens            | Git history, authorship annotations, file comparison |
| Git Graph          | Visualisation of the commit graph           |
| GitHub Actions     | Syntax highlighting and validation for Actions workflows |
| EditorConfig       | One coding style across editors             |
| Prettier           | General formatter (default for html/json/css/yaml) |
| YAML               | YAML highlighting, validation, completion   |
| markdownlint       | Markdown syntax and style checking, formatter |
| Code Runner        | Runs code snippets in one click             |
| Better Comments    | Comment colouring by TODO/FIXME class       |
| dotenv             | `.env` file syntax highlighting            |
| indent-rainbow     | Colour-coded indentation levels             |
| Project Manager    | Fast project switching                      |
| Comment Translate  | Translate the selected comment (English → Chinese) |
| Code Spell Checker | Spell checking                              |
| SonarLint          | Static code quality analysis                |
| LeetCode           | LeetCode practice                           |

Prettier and YAML must stay in All: the default formatters for html / json / jsonc / dockercompose / yaml in settings point at them. Prettier uses `_` rather than `*` for italic syntax, so markdownlint took over as the md formatter.

## Per-profile extensions

### Java-Spring (13)

| Extension                                | Role                       |
| ---------------------------------------- | -------------------------- |
| Java Extension Pack                      | Aggregate launcher         |
| Language Support for Java (redhat.java)  | Java language server, formatter |
| Debugger for Java                        | Java debugging (F5)        |
| Test Runner for Java                     | JUnit test runs            |
| Project Manager for Java                 | Dependencies and project view |
| Maven for Java                           | Maven build support        |
| Gradle for Java                          | Gradle build support       |
| Spring Boot Extension Pack               | Aggregate launcher         |
| Spring Boot Tools                        | Config hints, navigation   |
| Spring Boot Dashboard                    | Start, stop and monitor Boot apps |
| Spring Initializr                        | Spring project creation wizard |
| XML                                      | XML support for pom.xml and the like |
| Rainbow CSV                              | CSV column colouring       |

Trimmed already: pleiades (overlaps the pack), Live Server (a front-end tool that wandered in), Trailing Spaces (the native `files.trimTrailingWhitespace` replaces it), Code Spell Checker (promoted to global).[^2]

### Web-Frontend (9)

| Extension               | Role                                                  |
| ----------------------- | ----------------------------------------------------- |
| Vue - Official (Volar)  | Vue 3 language tooling                                |
| ESLint                  | JS/TS linting                                         |
| Auto Close Tag          | Automatic tag closing for HTML/JSX                    |
| Auto Rename Tag         | Renames the matching tag in sync                      |
| Live Server             | Local server plus auto refresh (shortcut `Alt+B`)     |
| npm Intellisense        | npm package name completion                           |
| Dart                    | Dart language support (folded in)                     |
| Flutter                 | Flutter framework support (folded in)                 |
| Front Matter CMS        | Blog front matter management, enabled in the hugo-stack-blog workspace only |

### Python (5)

| Extension                  | Role                                  |
| -------------------------- | ------------------------------------- |
| Python                     | Core support: completion, debugging, environments |
| Pylance                    | Language server (Pyright)             |
| debugpy                    | Python debugger                       |
| Python Environment Manager | Visual environment management         |
| Black Formatter            | Black formatting (default formatter for [python]) |

### C/C++ (5)

| Extension            | Role                           |
| -------------------- | ------------------------------ |
| C/C++ Extension Pack | Aggregate launcher             |
| C/C++                | Language server, debugging, IntelliSense |
| CMake Tools          | CMake builds                   |
| C/C++ Themes         | Syntax colouring               |
| C/C++ DevTools       | Developer tooling enhancements |

### SQL (7)

| Extension             | Role                       |
| --------------------- | -------------------------- |
| mssql                 | SQL Server connections and queries |
| SQL Data Workspace    | SQL data workspace         |
| SQL Bindings          | Azure SQL Bindings         |
| SQL Database Projects | SQL database project management |
| SQLTools              | General database client (multiple drivers) |
| Prettier SQL          | Formatter for SQL specifically |
| .NET Runtime          | The runtime mssql depends on |

### Remote-Dev (8)

| Extension                  | Role                |
| -------------------------- | ------------------- |
| Remote Development (bundle) | Remote development extension pack |
| Remote - Containers        | Attach to containers |
| Remote - SSH               | SSH remote development |
| Remote - WSL               | WSL remote development |
| Remote Explorer            | Remote resource view |
| Remote Server              | Remote server support |
| hadolint                   | Dockerfile static analysis |

### Default

The personal main profile, taking only the global extensions; `window.newWindowProfile` points at it, so new windows open with it. It is associated with document directories such as Notes and Obsidian and carries no language tooling at all.

## Workspace associations

Opening a folder applies the associated profile automatically, with no manual switching. The associations live in `profileAssociations.workspaces` in `User\globalStorage\storage.json`, and can also be changed through Profiles: Manage in the command palette.

## Manual setup (short version)

1. Extensions view `Ctrl+Shift+X` → right-click → Apply to All Profiles to mark a general extension
2. Command palette → Profiles: Create Profile → Duplicate Current Profile to inherit settings
3. Switch to the new profile and disable the extensions that do not belong to it (or run Extensions: Disable All Installed Extensions and enable them one by one)
4. Open the target folder → command palette, Profiles: Manage → associate it with the matching profile

## Where the files live

- `AppData\Roaming\Code\User\profiles\<hash>\settings.json`: per-profile settings
- `profiles\<hash>\extensions.json`: that profile's extension registry
- `AppData\Roaming\Code\User\globalStorage\storage.json`: profile metadata and workspace associations
- `C:\Users\<username>\.vscode\extensions\`: the extension files themselves (one copy shared by every profile)

Profile metadata such as names is stored in SQLite (`state.vscdb`), so naming and ticking can only be done through the UI.

## Extension notes (kept in reserve, not installed)

Search for and install these when the need arises; what they do:

| Extension           | Role                     | When to use               |
| ------------------- | ------------------------ | ------------------------- |
| Project Tree        | Generates a project directory tree diagram | When a document needs a structure diagram |
| Power Mode          | Particle and shake effects while typing | For fun, do not leave it on |
| Format Context Menu | Right-click formatting menu | Already covered by `Shift+Alt+F` |
| Markdown All in One | Table of contents, tables, maths enhancements | When writing long Markdown |
| Marp for VS Code    | Markdown to PPT          | When building slide decks |
| Blockman            | Nested code block highlighting | When reading deeply nested code |
| Bookmarks           | Line bookmark jumps      | When marking many places in a large file |
| Kubernetes          | K8s cluster management   | When doing k8s or cloud-native work |
| Vim                 | Vim-like experience      | For proficient or heavy Vim users |
| Todo Tree           | Tree view of TODO/FIXME markers | When a lot of TODOs need managing |

Detailed extension IDs are in [VS Code extension setup](vscode-extensions-config.md).[^3]

## Conclusion

Configure once, switch automatically by folder: a Java project no longer carries Python extensions, and a front-end project has no C++ language server. This round of tidying also fixed two formatter targets ([java] → redhat.java, and installing Black for Python) and cleared leftover settings for extensions that are not installed. When adding a new extension from now on, decide where it belongs first: language-agnostic → All, language-specific → the matching profile, occasionally used → waiting in the notes.

[^1]: [VS Code Profiles documentation](https://code.visualstudio.com/docs/editor/profiles)

[^2]: [Front Matter CMS: managing a Hugo blog inside VS Code](front-matter-cms.md)

[^3]: [VS Code extension setup](vscode-extensions-config.md)
