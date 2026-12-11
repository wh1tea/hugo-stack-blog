---
title: Before You Start Programming
slug: before-programming
date: 2025-03-16
description: A tour of my development toolchain — terminal, WSL2, VS Code, Git, Docker and AI assistance — and a pre-flight map for anyone starting out.
tags:
  - windows
  - wsl
  - vscode
  - git
  - ai
categories:
  - tutorial
---

This is a Windows development environment inventory, listing layer by layer what is installed and why, from the operating system up to AI assistance.[^1]

## The environment at a glance

Here is the whole stack as it stands (written in August 2026):

| Layer           | Tool                                    | Purpose                     |
| :-------------- | :-------------------------------------- | :-------------------------- |
| Operating system | Windows 11 + WSL2 (Ubuntu 26.04)       | Daily use and main development work |
| Terminal        | Windows Terminal + PowerShell 7         | The command-line entry point |
| Terminal styling | Oh My Bash                             |                             |
|                 | x-cmd                                   |                             |
| Editor          | VS Code (Cursor as a backup)            | Writing code                |
| Version control | Git + GitHub                            | Code management and collaboration |
| Containers      | Docker Desktop                          | Environment isolation       |
| Language runtimes | Node.js, Python, Go, JDK 21           | Programs in different languages |
| AI assistance   | DeepSeek web + a CLI agent (WSL2)       | Questions and automation    |

## Terminals: cmd, PowerShell and package managers

The first thing a beginner meets is that black window. Windows has three generations of command line:

- `cmd`: a leftover from the DOS era. It runs simple commands and has no modern scripting.
- `PowerShell 5.1`: built into Windows, based on an object pipeline, a generation ahead of cmd.
- `PowerShell 7` (`pwsh`): the cross-platform successor, and the one to use day to day.

The rule of thumb is simple: if `pwsh` can do it, do not use `cmd`. The everyday commands are much the same on both — `cd`, `ls` and `mkdir` all work — but `pwsh` adds modern capabilities such as `Get-Process` and objects travelling through the pipeline.

More important than the commands is how software gets installed. There are three routes on Windows:

- Download the installer from the vendor's site and click Next all the way through — the most primitive route, and the one that leaves the most junk behind.
- **Winget**: Microsoft's official package manager, bundled with Windows 11.
- **Scoop**: a community package manager that installs into your user directory and prizes portability and cleanliness.[^2]

Winget installs and upgrades software in one command each:

```bash
winget install Microsoft.PowerShell
winget install Microsoft.VisualStudioCode
winget upgrade --all
```

Scoop's philosophy is "portable, and no registry writes", which makes it very clean for development tools such as Python and Node; its weakness is a repository that updates a little slowly. My main tool is Winget today, and it manages PowerShell 7, Docker Desktop, DBeaver and the rest.[^3]

> **Tip:** Install software through a package manager. Uninstalls are clean and versions stay under control, so skip the vendor installers.

## WSL2: Linux on Windows

The real development environment lives on Linux. WSL2 is Microsoft's official embedded Linux kernel for Windows, and mine runs Ubuntu 26.04.

Why WSL2:

- The command line matches your production servers, so what works locally deploys without surprises.
- Software installs through `apt`, and dependencies resolve in one command.
- AI tooling and Docker run natively inside Linux.

Typing `wsl` in a Windows terminal drops you into Linux. The two systems share a filesystem: the Windows C drive is mounted as `/mnt/c/` inside WSL, and the D drive as `/mnt/d/`.

My habit: code and blog projects live on the Windows side (`D:\Projects`), and the toolchain inside WSL operates on them — the editor is Windows VS Code connected into WSL, while builds, Git and AI tasks run inside WSL.[^4]

## The editor: VS Code and the extensions worth installing

VS Code is the choice: free, the largest extension ecosystem, and maintained by Microsoft for the long haul. Cursor, the AI editor, is essentially VS Code plus AI, so extension knowledge carries over completely.

The must-have extensions, grouped by purpose:

| Group    | Extensions                                |
| :------- | :---------------------------------------- |
| Chinese  | Chinese Language Pack                     |
| Python   | Python + Pylance + Black Formatter        |
| Front end | ESLint + Prettier                        |
| Git      | GitLens + Git Graph                       |
| Containers | Docker + Remote - Containers            |
| Remote   | Remote - WSL (the most important one)     |
| Markdown | Markdown All in One + markdownlint        |
| Productivity | Todo Tree + Code Runner + Project Manager |

`Remote - WSL` is the core piece: with it installed, VS Code connects straight into WSL for development, extensions install on the Linux side, and code, commands and debugging all happen in a Linux environment while the window still belongs to Windows.

Two configuration steps are worth taking: install Prettier and turn on format-on-save, and add EditorConfig so a team shares one style.

## Git and GitHub: version control

Writing code demands version control. Git is the de facto standard and GitHub the most common host.

The core loop is three commands:

```bash
git add .
git commit -m "feat: add new feature"
git push
```

My setup: run Git inside WSL against the code, and let Windows-side Git Credential Manager hold the credentials, so one login lasts. Beginners can also start with a GUI such as GitHub Desktop to grasp what committing and pushing mean, then move to the command line.

## Docker: environments in one command

Every project wants a different dependency set (Python 3.12 or 3.14? MySQL 8 or 5.7?), and installing them all on one machine turns into a mess. Docker isolates each environment in a container that behaves like a lightweight virtual machine, so one image pull is all it takes:

```bash
docker run -d -p 3306:3306 mysql:8.0
```

Docker Desktop integrates with WSL2 directly, running containers on the Linux side at nearly native speed. My local MySQL and Redis both run as containers, and deleting one leaves nothing behind.

## AI assistance: two layers of use

Writing code without AI is hard to imagine now. My usage splits into two layers, each with its own job.

### The web app for everyday questions

A concept you do not understand, an error message you cannot read, code you do not know how to start — for questions with an answer behind one prompt, open the DeepSeek web app, start a new conversation and ask. No setup, no cost.

### A CLI agent for the heavy lifting

The genuinely heavy work goes to a CLI agent running inside WSL2: [DeepSeek Harness](../dsh/dsh-guide.md). It does more than chat — it runs commands, reads and writes files, and drives Git.

The typical workflow is to start a session in the project directory and describe the task in plain language:

```text
Inspect this project's structure, then write a new blog post following the README conventions, and finally build and preview it
```

It reads the project documentation, writes the Markdown, runs the build script and starts a local server. This very post, "Before You Start Programming", came out of it after it inventoried the machine — every tool version quoted here was looked up at the time, not recalled from memory.

This workflow originally ran on Hermes Agent, a project that is no longer actively maintained; the migration is documented in [Migrating from Hermes to DSH](../dsh/hermes-to-dsh-migration.md).

The division of labour: questions answerable in one sentence go to the web app; tasks that touch files, run commands and span several steps go to the CLI agent.

## Conclusion

The division across this stack compresses into one sentence: Windows handles daily use, WSL2 handles development, VS Code writes the code, Git tracks versions, Docker isolates environments, and AI assists. Each layer solves only its own slice of the problem, and cross-layer traffic stays minimal — which is exactly why starting a database in Docker and writing code through Remote-WSL are the two things worth doing first.

Two pieces of advice for beginners: install software with Winget instead of downloading vendor installers, and set up your Git identity and VS Code's Remote-WSL the moment the environment is in place; fill in the rest as needed.

Tools are only scaffolding. Build the environment once, properly, and your attention stays on the code itself.[^5]

[^1]: [WSL documentation](https://learn.microsoft.com/en-us/windows/wsl/)

[^2]: [Winget documentation](https://learn.microsoft.com/en-us/windows/package-manager/)

[^3]: [Docker documentation](https://docs.docker.com/)

[^4]: [VS Code documentation](https://code.visualstudio.com/docs)

[^5]: [Git documentation](https://git-scm.com/doc)
