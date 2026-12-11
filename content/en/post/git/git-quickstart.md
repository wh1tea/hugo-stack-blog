---
title: "Git Basics: From Install to First Push"
slug: git-quickstart
date: 2025-09-01
description: Starting from nothing — install Git, set your identity, initialise a repository, commit code and push it to GitHub.
tags:
  - git
  - github
categories:
  - git
---

From a fresh Git install to the first project on GitHub there are only four steps: set your identity, initialise the repository, commit, and connect a remote. Each has a pitfall or two, so here they are in order.

## Install Git

On Windows, install through a package manager, or download the installer from the official site:

```bash
winget install Git.Git
git --version    # Verify the installation
```

Three options in the installer decide how the tool behaves from then on:

| Option | Recommended choice | Notes |
| ---------- | ------------------ | ------------------------------------- |
| SSH client | Bundled OpenSSH | Git ships the full toolset, works out of the box |
| HTTPS backend | Schannel | Uses system certificates, updates automatically, no upkeep |
| Line endings | CRLF on checkout, LF on commit | That is `core.autocrlf true`, the Windows recommendation |

## Set your user details

Git needs a user name and email on first use; both are written into every commit:

```bash
git config --global user.name "yourname"
git config --global user.email "youremail@example.com"
git config --global --list    # Verify the settings
```

## Initialise a repository

In the project root:

```bash
git init
git status          # Check file status
git add .           # Add every file to the staging area
git commit -m "Initial commit"
```

`git status` is the most frequently used command: it tells you which files are untracked, which are staged and which are modified.

## Writing .gitignore

`.gitignore` excludes files that should not be version-controlled, and the rules are simple: `node_modules/` ignores a directory, `*.log` ignores a class of files, `!keep.txt` negates an earlier rule and keeps the file. Write it before committing so caches, keys and dependency directories never reach the remote. When there is no template to hand, [github/gitignore](https://github.com/github/gitignore) has files split by language that can be copied directly.

## Connecting a remote

Create an empty repository on GitHub (do not tick "Add a README file"), then connect the local one:

```bash
git remote add origin https://github.com/your-username/your-repository.git
git push -u origin main
```

If the first push reports `Authentication failed`, it is because GitHub has disabled password authentication. Switching to password-free SSH pushes is the recommended route; the full procedure is in [Configuring GitHub SSH Authentication](git-github-ssh.md).

## Conclusion

Four steps and you are done, and day to day it really comes down to `git status` plus `git add` and `git commit`, with `push` happening once or twice a day. The three installer options (SSH client, HTTPS backend, line endings) are settled here and changing them later means editing `git config`, so when unsure follow the recommendations in the table above.
