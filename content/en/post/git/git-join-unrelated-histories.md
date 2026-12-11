---
title: Joining Two Unrelated Git Histories into One Line
slug: git-join-unrelated-histories
date: 2026-10-04T14:16:00+08:00
description: Two repositories with no common ancestor, yet the old history has to come first, the new repository's history after it, and the new working tree must not change at all. Neither merge nor rebase can do it; only the root commit's parent gets rewritten.
tags:
  - git
  - history-rewrite
  - migration
categories:
  - git
---

An old repository is being retired and the new one is its post-refactor replacement. Both have their own independent commits, yet the final history has to read "every old commit first, every new commit after", with not one file in the new working tree changed. Neither `git merge` nor `git rebase` satisfies both conditions, so the commits have to be rebuilt with only the parent pointer changed.

## Why neither merge nor rebase works

`git merge --allow-unrelated-histories` produces a merge commit with two parents: the history turns from a single line into a junction of two, and conflicts still have to be resolved by hand.

`git rebase --onto old/main --root main` looks closer, but it replays **patches**, not snapshots. To Git, the new repository's root commit means "add these files", not "replace the whole tree with these files"; once the replay finishes, the old repository's files are still sitting in the working tree, and the result is the union of both directory trees. The basics of undoing and rewriting are in [undo and rewrite history](git-undo-and-rewrite.md).

## Change the parent, not the tree

A commit has three parts: a file tree, a parent commit and metadata. The history relationship is decided by the parent alone; the file content is decided by the tree alone.

So pointing the new repository's **root commit** at the old repository's tip, while leaving every new commit's tree exactly as it is, yields a single-line "old repo → new repo" history and a final working tree that is completely unchanged. There are two costs:

- Every commit hash in the new repository changes (the parent changed, so the hash must change too);
- The diff at the join commit is enormous: the old structure is deleted wholesale and the new one added wholesale. That is not a rebuild going wrong, but the honest snapshot of two directory layouts that were never compatible.

Merge commits that already exist inside the old repository are preserved as they are; "linear" here means no new merge commit is created between the two stretches of history.

## Procedure

### Back up

```bash
git branch backup/pre-merge
```

### Bring in the old repository's history

```bash
git fetch D:/path/to/old-repo main
base=$(git rev-parse FETCH_HEAD)
old=$(git rev-parse main)
N=$(git rev-list --count main)
```

When the old repository is a local directory, fetching the path directly is enough; no remote needs to be configured.

### Rebuild the commits with the original trees and new parents

```bash
new=$base
for c in $(git rev-list --reverse main); do
  tree=$(git show -s --format=%T "$c")
  msg=$(mktemp)
  git show -s --format=%B "$c" > "$msg"
  export GIT_AUTHOR_NAME=$(git show -s --format=%an "$c")
  export GIT_AUTHOR_EMAIL=$(git show -s --format=%ae "$c")
  export GIT_AUTHOR_DATE=$(git show -s --format=%aI "$c")
  export GIT_COMMITTER_NAME=$(git show -s --format=%cn "$c")
  export GIT_COMMITTER_EMAIL=$(git show -s --format=%ce "$c")
  export GIT_COMMITTER_DATE=$(git show -s --format=%cI "$c")
  new=$(git commit-tree "$tree" -p "$new" -F "$msg")
  rm -f "$msg"
done
```

`commit-tree` takes three inputs: the original tree, the new parent and the original commit message. Author and committer details are read from the original commit and passed in through the `GIT_*` environment variables, so neither timestamps nor identities change.

### Verify

```bash
git diff --quiet "$old" "$new" && echo OK   # The final tree must match the original main exactly
git rev-parse "$new~$N"                     # Must equal $base
git rev-list --count "$new"                 # Must equal the old commit count + N
```

Only move on once all three pass.

### Move the branch

```bash
git update-ref refs/heads/main "$new" "$old"
```

`update-ref` only moves the ref pointer; it touches neither the index nor the working tree, and uncommitted changes are not cleared. `git reset --soft "$new"` has the same effect, but `update-ref`'s third argument checks the old value, so a wrong pointer fails loudly instead of overwriting silently.

### Attach the remote

```bash
git remote add origin git@github.com:you/notes.git
git fetch origin
git branch -u origin/main
```

When the remote tip is the old repository's tip or an ancestor of it, `git push` is a fast-forward; otherwise it needs `git push --force-with-lease`. If the two histories are entirely unrelated, start with [pushing to an existing remote](git-push-existing-remote.md).

## Pitfalls

- `git replace --graft` performs the same graft in one line, but `refs/replace/*` is not pushed by default, so anyone who clones still sees two histories. To rewrite for real, the commits have to be rebuilt with `commit-tree`.
- Timestamps are carried over unchanged, so a parent commit appearing newer than its child is entirely normal after the join; read the structure with `git log --graph` rather than inferring order from dates.
- The join is a whole-tree replacement, and `git log --follow` depends on rename detection, so it may not carry the original file history across the join.
- The script assumes the new repository has linear history (only then does `git rev-list --reverse` guarantee parents come first); if it contains merges, generate the list in topological order first, or flatten it before joining.
- Do not delete the backup branch until the remote and the history both check out; `git reflog` only works locally.

## Conclusion

This requirement really has only two constraints: the history must connect, and the tree must not change. Merge breaks the first (it adds a second parent), rebase breaks the second (old files get replayed into the new tree). `commit-tree` is the only way out because it splits "tree" and "parent" into two independent arguments — exactly matching those two constraints. The dangerous part of the whole procedure is not the rebuild but moving the branch before running those three checks, so do not skip the verification step.[^1]

[^1]: [git-commit-tree manual](https://git-scm.com/docs/git-commit-tree)
