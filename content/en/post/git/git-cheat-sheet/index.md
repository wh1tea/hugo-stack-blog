---
title: "Git Cheat Sheet: Common Commands by Task"
slug: git-cheat-sheet
date: 2026-10-26
description: A working Git cheat sheet grouped by task — committing, undoing, branching, history and remotes — with notes on when switch, restore or reset each apply and where the command names come from.
tags:
  - cli
  - cheatsheet
  - troubleshooting
categories:
  - git
---

Translated and reorganised from the official git-scm cheat sheet[^1].

## Getting started

| Task | Command |
| ---------------- | ------------------ |
| Initialise a new repository | `git init` |
| Clone an existing repository | `git clone <repo>` |

## Preparing a commit

| Task | Command |
| -------------------------------- | --------------------------------------------------------- |
| Add untracked files or unstaged changes | `git add <file>` |
| Add all untracked files and unstaged changes | `git add .` |
| Choose which parts of a file to stage | `git add -p` |
| Move a file | `git mv <old> <new>` |
| Delete a file | `git rm <file>` |
| Make Git forget a file without deleting it | `git rm --cached <file>` |
| Unstage a file | `git reset <file>`<br>or<br>`git restore --staged <file>` |
| Unstage everything | `git reset`<br>or<br>`git restore --staged .` |
| Check what you have added | `git status` |

## Making a commit

| Task | Command |
| -------------------------------------------- | -------------------------- |
| Make a commit (opening the text editor for the message) | `git commit` |
| Make a commit | `git commit -m 'message'` |
| Commit all unstaged changes | `git commit -am 'message'` |

## Branch operations

| Task | Command |
| -------------------------- | ------------------------------------------------------------ |
| Create a branch | `git switch -c <branch>`<br>or<br>`git checkout -b <branch>` |
| List branches | `git branch` |
| List branches sorted by most recent commit | `git branch --sort=-committerdate` |
| Switch branches | `git switch <branch>`<br>or<br>`git checkout <branch>` |
| Delete a branch | `git branch -d <branch>` |
| Force-delete a branch | `git branch -D <branch>` |

## Comparing staged and unstaged changes

| Task | Command |
| ---------------------------- | ------------------- |
| Compare all staged and unstaged changes | `git diff HEAD` |
| Compare staged changes only | `git diff --staged` |
| Compare unstaged changes only | `git diff` |

## Comparing commits

| Task | Command |
| ------------------------------ | -------------------------------------- |
| Show the diff between a commit and its parent | `git show <commit>` |
| Compare two commits | `git diff <commit1> <commit2>` |
| Compare a file against a commit | `git diff <commit> <file>` |
| Show a diff summary | `git diff --stat`<br>`git show --stat` |

## Ways to refer to a commit

Wherever this sheet says `<commit>`, any of the following works:

| Reference | Example |
| ------------ | --------------------- |
| A branch | `main` |
| A tag | `v0.1` |
| A commit ID | `3e887ab` |
| A remote branch | `origin/main` |
| The current commit | `HEAD` |
| Three commits back | `HEAD^^^` or `HEAD~3` |

## Discarding your changes

| Task | Command |
| ------------------------------------ | ------------------------------------------------------------ |
| Discard unstaged changes in a file | `git restore <file>`<br>or<br>`git checkout <file>` |
| Discard all staged and unstaged changes in a file | `git restore --staged --worktree <file>`<br>or<br>`git checkout HEAD <file>` |
| Discard every staged and unstaged change | `git reset --hard`<br>or<br>`git restore --staged --worktree .` |
| Delete untracked files | `git clean` |
| Stash all staged and unstaged changes | `git stash` |

Both `reset` and `revert` undo a commit, and which one to pick depends on whether the commit has already been pushed. If it has not, `git reset` moves the pointer directly, and `reflog` can still recover the commit if you get it wrong.

Once it is pushed and someone else may have pulled it, use `git revert` to create an inverse commit and keep the history linear. Rewriting pushed history leaves only `git push --force-with-lease`, which checks the remote for commits you have not seen first and is safer than `--force`. For the detailed scenarios see [Undoing and Rewriting Commit History](git-undo-and-rewrite.md).

## Editing history

| Task | Command | Note |
| ------------------------------------ | ------------------------------------------------------------ | ------------------------ |
| Undo the latest commit (leaving the working tree alone) | `git reset HEAD^` | `git reset --soft HEAD^` |
| Squash the last 5 commits into one | `git rebase -i HEAD~5`<br>then change `pick` to `fixup` for the commits to fold into the previous one | |
| Undo the first commit | `git update-ref -d HEAD` | |
| Undo a failed rebase | `git reflog BRANCHNAME`<br>after finding the right commit ID in the reflog by hand, run:<br>`git reset --hard <commit>` | |
| Edit the commit message (or add a forgotten file) | `git commit --amend` | |

## Code archaeology

| Task | Command |
| -------------------------------------------- | --------------------------------------------------------------- |
| Show the history of a branch | `git log main`<br>`git log --graph main`<br>`git log --oneline` |
| Show every commit that touched a file | `git log <file>` |
| Show every commit that touched a file, including before renames | `git log --follow <file>` |
| Find every commit that added or removed some text | `git log -G banana` |
| Show who last changed each line of a file | `git blame <file>` |

## Everyday combinations

In day-to-day use it comes down to these few:

```bash
git log --oneline --graph --all   # Branch graph
git log -p                        # History with diffs
git diff HEAD                     # All uncommitted changes
git show HEAD                     # The latest commit
```

Create a temporary branch to review the previous version of the code, switch back to the main branch, then delete the temporary branch (use `git branch` if you forget the branch name):

```bash
git switch -c <new-branch> HEAD~1
# review code...
git switch - && git branch -d <new-branch>
# Git before 2.23
git checkout -b temp HEAD~1
git checkout - && git branch -d <new-branch>
```

*(Note: replace `HEAD~1` with a specific `Commit ID` to go back to any given historical version.)*

## Where the command names come from

Most Git subcommands are abbreviations or initials of English words; remembering the origin beats memorising the options:

| Command | Origin |
| ------------ | -------------------------------- |
| `git init` | **Init**ialize |
| `git rm` | **R**e**m**ove |
| `git mv` | **M**o**v**e |
| `git diff` | **Diff**erence |
| `git reflog` | **Ref**erence **Log** |
| `git config` | **Config**uration |

## Merging diverged branches

### Merging with rebase

| Task | Command |
| ---------------------------- | ---------------------------------------- |
| Rebase the banana branch onto main | `git switch banana`<br>`git rebase main` |

**Before:**

![Before rebase](git.svg)

**After:**

![After rebase](rebase.svg)

### Merging with merge

| Task | Command |
| ---------------------------- | --------------------------------------- |
| Merge the banana branch into main | `git switch main`<br>`git merge banana` |

**Before:**

![Before merge](git.svg)

**After:**

![After merge](merge.svg)

### Merging with squash merge

| Task | Command |
| -------------------------- | ---------------------------------------------------------------- |
| Squash-merge the banana branch and commit | `git switch main`<br>`git merge --squash banana`<br>`git commit` |

**Before:**

![Before squash merge](git.svg)

**After:**

![After squash merge](squash.svg)

### Keeping a branch up to date with another (fast-forward merge)

| Task | Command |
| ----------------------- | --------------------------------------- |
| Fast-forward banana into main | `git switch main`<br>`git merge banana` |

**Before:**

![Before fast-forward](fast-forward-before.svg)

**After:**

![After fast-forward](fast-forward-after.svg)

### Copying a commit onto the current branch

| Task | Command |
| ---------------------- | -------------------------- |
| Copy a single commit onto the current branch | `git cherry-pick <commit>` |

**Before:**

![Before copying the commit](cherry-pick-before.svg)

**After:**

![After copying the commit](cherry-pick-after.svg)

## Restoring an old file

| Task | Command |
| ------------------------ | --------------------------------------------------------------------------------- |
| Get a file's version from another commit | `git checkout <commit> -- <file>`<br>or<br>`git restore --source <commit> <file>` |

## Adding a remote

| Task | Command |
| ------------ | ----------------------------- |
| Add a remote | `git remote add <name> <url>` |

## Pushing your changes

| Task | Command |
| --------------------------------- | ----------------------------- |
| Push the `main` branch to the remote `origin` | `git push origin main` |
| Push the current branch to its remote tracking branch | `git push` |
| Push a branch that has never been pushed | `git push -u origin <branch>` |
| Force-push | `git push --force-with-lease` |
| Push tags | `git push --tags` |

On **1 October 2020** GitHub officially changed the default branch name for new repositories from `master` to `main`.

## Pulling changes

| Task | Command |
| ----------------------------------- | ------------------------------------------ |
| Fetch changes (without touching any local branch) | `git fetch origin main` |
| Fetch changes, then rebase the current branch | `git pull --rebase` |
| Fetch changes, then merge them into the current branch | `git pull origin main`<br>or<br>`git pull` |

## Configuring Git

| Task | Command |
| ---------------------- | ---------------------------------- |
| Set a config option | `git config user.name 'Your Name'` |
| Set an option globally | `git config --global ...` |
| Add an alias | `git config alias.st status` |
| Read every possible config option | `man git-config` |

## Important files

| File | Purpose |
| -------------- | ---------------- |
| `.git/config` | Local Git config |
| `~/.gitconfig` | Global Git config |
| `.gitignore` | List of files to ignore |

## References

The tables cover the commands themselves; the full workflows and longer troubleshooting scenarios are here:

- [Git Basics: From Install to First Push](git-quickstart.md)
- [Configuring GitHub SSH Authentication](git-github-ssh.md)
- [Undoing and Rewriting Commit History](git-undo-and-rewrite.md)
- [Untracking Files and Unlinking a Repository](git-untrack-and-unlink.md)
- [Pushing a Local Repository to an Existing Remote](git-push-existing-remote.md)

## Conclusion

A cheat sheet earns its keep by being fast to search, not by being memorised whole. Around eighty percent of daily work lands on seven commands — `status`, `add`, `commit`, `push`, `log`, `branch`, `switch` — and the rest can wait until they are needed. What genuinely gets confused is old and new commands that do the same job: `switch` against `checkout`, `restore` against `reset`. Every place in the tables above where a pair appears, the recommended one is marked.

[^1]: [Git cheat sheet](https://git-scm.com/cheat-sheet)
