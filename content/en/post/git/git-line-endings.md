---
title: "Git Line Endings: LF, CRLF and the Whole-file Diff Trap"
slug: git-line-endings
date: 2026-08-13T21:00:00+08:00
description: What separates LF from CRLF, where a whole-file diff comes from, and why core.autocrlf=true cannot actually unify line endings in the working tree — only .gitattributes can.
tags:
  - git
  - configuration
  - troubleshooting
categories:
  - git
---

The repository holds nothing but LF, yet the working tree is always CRLF. Change it to LF by hand and the next checkout puts it back, with `git diff` showing nothing at all. This is not a mistake in what you did — it is the Git for Windows default at work. `core.autocrlf=true` writes LF out as CRLF on checkout while the repository side stays LF, so the working tree can never settle on LF.

## LF and CRLF

There are two common ways to write a line ending:

| Type | Characters | Common systems |
| :--- | :---------------------- | :----------------- |
| LF | `\n` (ASCII 10) | Linux, Unix, macOS |
| CRLF | `\r\n` (ASCII 13 + 10) | Windows, DOS |

On early teletypes, CR returned the print head to the start of the line and LF advanced the paper by one row; only the two together moved to the beginning of the next line. Windows inherited the pair, and Unix later simplified to LF alone.

Opening a Windows file on Linux, you often see a `^M` at the end of each line — that is the `\r` inside CRLF.

## What a whole-file diff is

When Git compares files, a normal diff shows only the lines that changed:

```diff
 This is the first line
-This is the old content
+This is the new content
 This is the third line
```

A whole-file diff, by contrast, marks the entire file as deleted and re-added:

```diff
-This is the first line
-This is the old content
-This is the third line
+This is the first line
+This is the new content
+This is the third line
```

One line changed, yet Git thinks every line did. The most common cause is **inconsistent line endings**: the file was LF, saving it turned it into CRLF, and comparing line by line Git finds a different terminator on every one, so it declares the whole file changed. Other causes include a change of encoding (UTF-8 to UTF-8 with BOM), a change of file permissions, and an editor reformatting on save.

On a Hugo blog the typical symptom is fixing one typo and watching GitHub report "200 additions, 200 deletions" instead of "1 addition, 1 deletion".

## The trap: the working tree cannot be unified

Many people assume that if the repository blob is LF, changing the working tree to LF will make everything consistent. It does not work.

### The repository side is already LF

Git blobs are LF by default, and that part is fine.

### The working tree's CRLF comes from core.autocrlf=true

The Git for Windows installer ticks `core.autocrlf=true` by default. It lives in the system-level gitconfig, not in the repository, and it means:

| Direction | Behaviour |
| :---------------------- | :-------- |
| On commit (working tree → repository) | CRLF → LF |
| On checkout (repository → working tree) | LF → CRLF |

So the repository blob is always LF and the working tree is always CRLF.

### Manual normalisation is temporary

Convert a file in the working tree to LF and `git add` it: Git sees LF in the working tree, `autocrlf=true` wants to convert it to LF for storage, the result is the same, and there is **no change**. The blob never changed, so `git diff` shows nothing. The next `git checkout`, `git reset --hard` or fresh clone has Git converting LF to CRLF on the way out again, exactly as `autocrlf=true` dictates.

What makes it worse is the invisibility: because the blob has always been LF, Git considers nothing changed, so the normalisation is neither recorded nor preserved. The working tree never reaches LF unless the configuration changes or a `.gitattributes` is added.

## The only fix: .gitattributes

`.gitattributes` takes precedence **over** `core.autocrlf`. Create it in the repository root:

```gitattributes
*.md text eol=lf
```

That says `*.md` is a text file and, on both checkout and commit, the working tree and the repository use LF. Once the file is in the repository, anyone cloning on any system gets `*.md` written with LF, and `core.autocrlf` no longer applies to it.

A typical configuration:

```gitattributes
*.md   text eol=lf
*.txt  text eol=lf
*.yml  text eol=lf
*.yaml text eol=lf
*.toml text eol=lf
*.html text eol=lf
*.css  text eol=lf
*.js   text eol=lf

*.png  binary
*.jpg  binary
*.woff2 binary
```

The steps:

1. Create `.gitattributes` and commit it.
2. Run `git add --renormalize .`. If it reports a lot of modified files, the blobs previously held a mix of CRLF and are now unified to LF — commit them as usual. If it reports nothing, the repository side was already clean and the problem was only in the working tree.
3. Refresh the working tree: `git rm --cached -r . && git reset --hard`, or simply clone again. From then on `.md` files in the working tree are LF and `autocrlf` will not turn them back.

To affect only yourself, set `git config core.autocrlf false` in the repository, but `.gitattributes` affects everyone and is the more thorough fix.

## Conclusion

Line-ending trouble has its root in automatic conversion at checkout, not in the repository. Converting the working tree to LF by hand is temporary and `git diff` does not even show it; a `.gitattributes` declaring `*.md text eol=lf` is what locks the working tree and the repository at the same time. That precedence over `core.autocrlf` is precisely why it solves the problem.

## References

- [Configuring Git for Windows](git-for-windows.md): the autocrlf option in the installer
- [Git Cheat Sheet: Common Commands by Task](git-cheat-sheet/index.md): commands by scenario
