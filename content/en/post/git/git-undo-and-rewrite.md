---
title: Undoing and Rewriting Commit History in Git
slug: git-undo-and-rewrite
date: 2025-09-03
description: reset, revert, amend and rebase -i laid out in full — the recovery options once a commit has gone wrong.
tags:
  - git
  - troubleshooting
categories:
  - git
---

A commit message with a typo, a commit with the wrong content, a problem spotted only after pushing — Git has a remedy for each, but picking the wrong command is expensive: objects discarded by `reset` can still be recovered through `reflog`, whereas rewriting pushed history affects every collaborator. The dividing line is whether the commit has been pushed, because the available options differ entirely on either side of it.

## Undoing an unpushed commit

Undo the commit and keep the changes, for reorganising commits:

```bash
git reset --soft HEAD~1
```

Undo the commit and discard the changes as well (the code rolls back and is **gone for good**):

```bash
git reset --hard HEAD~1
```

`HEAD~n` goes back n commits. When unsure, confirm the position first with `git log --oneline`.

## Editing the latest commit message

```bash
git commit --amend -m "Corrected commit message"
```

`--amend` also folds whatever is currently staged into the previous commit, so take care not to drag unrelated changes in.

## Undoing a pushed commit

A pushed commit affects other people, and there are two approaches:

- `git revert HEAD`: creates an inverse commit and keeps the original history — **the first choice for team work**
- `git reset --hard HEAD~1` plus `git push --force-with-lease`: erases the old commit and rewrites the remote history

Rewriting history must use `--force-with-lease` rather than `--force`: the former checks the remote for new commits you have not seen, which makes it safer.

## Editing the message of a historical commit

Use an interactive rebase to change the message of any commit in history:

```bash
git rebase -i HEAD~5
```

Change `pick` to `reword` at the start of the target line in the editor, save and exit, then edit the messages one at a time. A force-push is needed afterwards here too:

```bash
git push --force-with-lease
```

## Undoing several pushed commits

To undo the last five commits and fold them into one, the full sequence:

```bash
git log --oneline -5          # 1. Confirm the target commits
git reset --soft HEAD~5       # 2. Soft reset, keeping every change
git commit -m "New commit message"    # 3. Commit again
git push --force-with-lease origin main   # 4. Overwrite the remote
```

## Recovering from an interrupted rebase

When a rebase hits a conflict or stops unexpectedly, check the state with `git status` first, then pick one of three:

```bash
git rebase --continue    # Continue after resolving the conflict
git rebase --abort       # Abandon this rebase and return to the previous state
git rebase --skip        # Skip the commit that is causing trouble
```

`--abort` is the safest choice, since it returns you completely to how things were.

## Recovering from a mistake

Commits removed by reset do not vanish immediately; `reflog` records every movement of HEAD:

```bash
git reflog                       # Find the hash from before the reset
git reset --hard <hash>           # Restore the earlier state
```

## Purging old local commits completely

After rewriting history, VS Code's Source Control → Graph may still show the old commits — they linger in the local reflog and have not been garbage-collected yet. To clear them out:

```bash
git push --force-with-lease origin main   # 1. Make sure the remote is current

git gc --prune=now --aggressive           # 2. Delete dangling objects (the old commits removed by reset)

git reflog expire --expire=now --all      # 3. Expire every reflog entry
git gc --prune=now                        # 4. Clean up again
```

Refresh VS Code (`Git: Fetch` or a restart) and the old commits disappear from the graph. To verify:

```bash
git reflog | grep <first 7 characters of the old commit hash>    # No output means it is clean
```

When several people are collaborating, the others need to `git fetch` and then `git reset --hard origin/main` to catch up, otherwise they still see the old history locally.

## Conclusion

Which command to reach for comes down to one question: has this commit been pushed? If not, `reset` is free to use, and `reflog` is there if you break something. If it has, the choice is only between keeping the history (`revert`) and rewriting it (`reset` plus `--force-with-lease`), and the latter means talking to your collaborators first, or creating a backup branch with `git branch backup`.

The `git gc --prune=now` step is a different matter: it does not touch remote history but clears dangling objects left in the local reflog, and should only run once you are sure you will not need to roll back.

## References

- [Git Cheat Sheet: Common Commands by Task](git-cheat-sheet/index.md): reset and revert at a glance
- [Untracking Files and Unlinking a Repository](git-untrack-and-unlink.md): untracking is a separate matter
