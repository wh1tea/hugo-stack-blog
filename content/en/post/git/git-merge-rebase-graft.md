---
title: "Merging Two Repositories: Choosing Between merge, rebase and graft"
slug: git-merge-rebase-graft
date: 2026-10-14T14:57:00+08:00
description: Two repositories have to become one history, but the final tree may need to come from one side only. Do merge, rebase and graft change the parent pointer or the snapshot? Model it first, then choose.
tags:
  - git
  - merge
  - rebase
  - history-rewrite
categories:
  - git
---

Two repositories need to become one, histories included. Plenty of people find `--allow-unrelated-histories` and start running it, then discover that the old files are all still there — which is what happens when the real requirement is "keep only the new repository's files, with the old repository supplying nothing but history". The difference is not in the commands; it is whether each approach changes the **parent pointer** or the **file snapshot**.

## Build a model first

A commit has three parts: a complete snapshot of the files (the tree), one or more pointers to parent commits, and metadata such as author and date. The history relationship is decided by the parents alone; the file content is decided by the tree alone.

A branch is just a pointer to a commit, and `HEAD` says which branch you are standing on. `git diff` is not stored anywhere — it is computed on the spot from two snapshots.

So "merging histories" fundamentally does only two things: change parent pointers, and create new snapshots. Every difference between merge, rebase and graft comes down to which of those two each one touches.

## merge: add a commit with two parents

```bash
git merge --allow-unrelated-histories old/main
```

merge creates a new commit with two parents: the tip of the current branch and the tip of `old/main`. The snapshot is the merge of both sides' files, so conflicts are possible. The shape is two lines meeting at the top, not one line.

If you want only the current branch's files but want to keep the old history, use `-s ours`:

```bash
git merge --allow-unrelated-histories -s ours old/main -m "merge old history"
```

It still has two parents, but the snapshot uses only the current branch's tree, so there are no conflicts. Note that this is `-s ours` (a strategy that discards the other side's entire tree), not `-X ours` (which biases conflicts towards ours during a recursive merge).

## rebase: replay patches, not snapshots

```bash
git checkout -b old-linear old/main
git rebase main
git checkout main
git merge --ff-only old-linear
```

rebase replays the **changes** in each old commit onto the new base, producing a new chain of commits. The history is one line and every commit has a single parent.

What it does not do is replace the file tree. To Git, the old repository's root commit means "add these files", so replaying it onto the new repository leaves the new repository's files plus the old repository's files — both directory trees are present. This is where people who expect rebase to "keep only one side's files" get caught.

After a rebase every replayed commit's hash changes; author dates are kept and committer dates are updated. Read [undo and rewrite history](git-undo-and-rewrite.md) before rewriting history.

## graft: change the parent pointer only, leave the tree alone

If the final tree should contain only the new repository's files, with the old repository serving purely as a prequel, the file trees must not be merged — the new repository's **root commit's parent** just needs to point at the old repository's tip:

```bash
git replace --graft $(git rev-list --max-parents=0 HEAD) old/main
```

`git log` immediately reads as "old repository first, new repository after", and none of the new repository's commit hashes change. But `replace` is only a local sticky note written under `refs/replace/*`, and it is not propagated by clone or push by default; remove it and the history splits back into two.

To make it real history it has to be baked in:

```bash
git filter-repo --force --replace-refs delete-no-add
```

Or rebuild the commits one by one with `git commit-tree`, each taking the original tree and the new parent. Once baked in, every hash in the new repository changes, the old repository's hashes stay as they are, and the final file tree does not shift by a single byte. Merge commits that already exist inside the old repository are preserved as they are; "single line" here means no new merge commit appears between the two stretches of history. The full procedure and how to verify it are in [join unrelated histories](git-join-unrelated-histories.md).

## The comparison

| Approach | Parent pointer | Snapshot | History shape | Conflicts | Hashes |
| :-------------- | :------------------- | :------------------------ | :--------- | :--- | :--- |
| merge (ordinary) | New commit, 2 parents | Both sides merged | Fork then junction | Possible | Unchanged |
| merge `-s ours` | New commit, 2 parents | Current branch only | Fork then junction | None | Unchanged |
| rebase | Parent rewritten per commit, single parent | Base plus patches (usually a union) | One line | Possible | Rewritten |
| graft + bake-in | Only the root commit's parent changed, single parent | Untouched | One line | None | Rewritten |

One easily missed point: merge and rebase can end with identical file trees while the history structures are completely different, and `merge -s ours` and graft can also end with identical trees while one forks and the other stays a single line. "Same files" does not mean "same history".

## How to choose

Ask three questions in order:

1. **Whose files should the final working tree hold?** Both sides → merge or rebase; one side only → graft or `-s ours`.
2. **Should the history be one line?** Yes → rebase or graft; no → merge.
3. **Can the hashes be rewritten?** No → merge (including `-s ours`); yes → rebase or graft.

There is one more precondition: when both sides' commits are useful but only one side's files are the final shape, that is the graft scenario. If both sides' files have to survive, do not use graft, because it throws the old files away entirely.

## Conclusion

The three approaches differ in exactly one thing: whether they touch the parent pointers or the file snapshot. merge touches both (merging snapshots and adding a second parent), rebase replays patches by rewriting parents and still ends with a union, and only graft changes parents alone and leaves the tree untouched to the byte. Decide whose files the final working tree should hold, and the rest of the choice makes itself.[^1]

[^1]: [Pro Git: Git Internals](https://git-scm.com/book/en/v2/Git-Internals-Git-Objects)
