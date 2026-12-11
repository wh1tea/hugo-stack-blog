---
title: Pushing a Local Project to an Existing GitHub Remote
slug: git-push-existing-remote
date: 2025-09-02
description: Getting past refusing to merge unrelated histories — the complete route for joining a local repository to a remote one that already has commits.
tags:
  - git
  - github
categories:
  - git
---

Pushing a project created locally with `git init` to a repository that already exists on GitHub usually runs into two walls in a row: authentication fails first, and after switching to SSH it is `refusing to merge unrelated histories`. The two errors have entirely different causes and need to be handled separately.

## The full failure path

A first push commonly goes wrong in three steps:

```bash
git remote add origin https://github.com/your-username/your-repository.git
git push -u origin main
```

1. `Invalid username or token`: GitHub has disabled password authentication, so HTTPS needs a token or a switch to SSH.
2. After switching to SSH, the push reports `rejected (non-fast-forward)`: the remote repository is not empty and the two histories share no ancestor.
3. A plain `git pull` then reports `fatal: refusing to merge unrelated histories`.

SSH setup is covered in [Configuring GitHub SSH Authentication](git-github-ssh.md); the commands below assume the remote has already been switched to an SSH address.

## Option 1: merge both histories (recommended)

Keep the local and remote commits and force a merge with `--allow-unrelated-histories`:

```bash
git pull origin main --allow-unrelated-histories
```

Resolve any conflicts by hand (both sides having a README, for example), then:

```bash
git add .
git commit
git push origin main
```

This suits anyone who wants to keep the remote README or LICENSE while keeping every local commit.

## Option 2: force-push over the remote

If the remote contents do not matter (they are just the default files generated at creation), overwrite them:

```bash
git push -f origin main
```

**Warning**: this deletes the entire remote history and must never be used when others are collaborating.

## Option 3: reset the local repository to follow the remote

To start again on top of the remote contents:

```bash
git fetch origin
git reset --hard origin/main
git add .
git commit -m "Add local files"
git push origin main
```

## Preventing it

- Do not tick initialisation options such as "Add a README file" when creating the repository; an empty repository can always be pushed to without conflict.
- Run `git pull origin main` before pushing to stay in sync.
- Push everyday branches directly, and open a feature branch when several people are collaborating.

## Conclusion

`refusing to merge unrelated histories` simply means the local and remote sides share no ancestor, so any approach that turns the two into one history works — the only question is whether the remote contents should survive. Keep the remote README or LICENSE and merge; do not care and force-push; want the local repository to follow the remote and reset. The genuinely easy fix comes beforehand: create the repository without ticking any initialisation file, and pushing to an empty repository never hits this conflict.
