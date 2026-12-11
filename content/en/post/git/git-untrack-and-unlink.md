---
title: Untracking Files and Unlinking a Repository in Git
slug: git-untrack-and-unlink
date: 2025-09-04
description: git rm --cached to stop tracking, tracking only chosen files, removing a remote association, and deleting a whole repository.
tags:
  - git
  - cli
categories:
  - git
---

A config file, a key or `node_modules` committed by accident, or a wish to have Git track only certain kinds of file — three needs that often get lumped together as "untracking", when in fact they map to three entirely different commands with very different consequences. One merely stops tracking a file, one disconnects the remote, and the last deletes the whole version history.

## Stop tracking a file but keep it locally

To take a file out of version control while keeping it on disk, in two steps:

```bash
git rm --cached file.txt          # A single file
git rm -r --cached node_modules/  # A whole directory
git commit -m "Stop tracking file.txt"
git push
```

Write the `.gitignore` rule first and remove the file afterwards, so it does not get added back next time:

```text
file.txt
node_modules/
```

Collaborators have to delete their local copies by hand and then pull; the old version remains visible in the remote history.

## Track only specific files

To have Git track only `.cpp` and `.h` files and ignore everything else, use `*` to ignore all and `!` to take back the exceptions in `.gitignore`:

```text
*
!*.cpp
!*.h
!.gitignore
```

Ignore everything first, then reclaim the wanted types with `!` rules. Note that `!` cannot match files inside an already-ignored directory, so the rules have to sit at the right level.

## Removing the remote association

```bash
git remote -v                # Show the current remotes
git remote remove origin     # Remove the association
```

Removing the association leaves the local commit history intact, and `git remote add origin <url>` reconnects it whenever you want.

## Deleting the repository entirely

To stop version control and turn the project back into an ordinary directory, delete the `.git` directory:

```bash
rm -rf .git
git status    # Reports not a git repository
```

This is **irreversible**: every commit, branch and setting disappears with it, so confirm beforehand that you have a backup or no longer need the history.

## Conclusion

The destructive power of the three commands increases: `git rm --cached` is reversible (the file is still there, the history is still there, and a fresh `add` brings it back), `git remote remove` merely disconnects (`git remote add` reconnects at any time), and only `rm -rf .git` cannot be undone. So the question when choosing is which layer you want to disappear — the tracking of a single file, the remote association, or the entire repository.

## References

- [Undoing and Rewriting Commit History in Git](git-undo-and-rewrite.md): undoing and rewriting commits
- [Git Cheat Sheet: Common Commands by Task](git-cheat-sheet/index.md): the high-frequency commands at a glance
