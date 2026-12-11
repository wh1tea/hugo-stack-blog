---
title: Two Common LaTeX Errors
slug: latex-common-errors
date: 2024-03-15T21:09:00+08:00
description: The FandolSong fontspec warning under ctex and BibTeX's no citation commands error — what causes each one, whether to care, and how to handle it.
tags:
  - latex
  - texlive
  - troubleshooting
categories:
  - devtool
---

Both errors look like a broken font or a broken bibliography, and in fact one can be ignored while the other means the build sequence has to change.

## Error one: Font "FandolSong-Regular" does not contain requested Script "CJK"

When compiling with XeLaTeX and ctex, the log keeps repeating this line:

```text
Package fontspec Warning: Font "FandolSong-Regular" does not contain
requested (fontspec) Script "CJK".
```

fontspec checks whether a font declares support for the requested script. The Fandol family does not declare it, so the warning fires every time the font family is switched.

**It is a warning, not an error**: Chinese text in the PDF still comes out. Fandol is ctex's default Chinese font set and its glyph coverage is complete; this is a fontspec false positive[^1].

If the noise bothers you, silence fontspec's warnings — but `\PassOptionsToPackage` has to come before ctex is loaded, because fontspec is only pulled in by ctex internally:

```latex
\documentclass{article}
\PassOptionsToPackage{quiet}{fontspec}
\usepackage[UTF8]{ctex}
```

If Chinese **really is missing** from the output, that is not this warning but the font layer: on Windows you can have ctex use system fonts with `\usepackage[fontset=windows]{ctex}`, or switch to `fontset=fandol` and confirm Fandol is installed in your TeX distribution.

## Error two: I found no \citation commands

The moment BibTeX runs, it reports three lines:

```text
I found no \citation commands---while reading file document.aux
I found no \bibdata command---while reading file document.aux
I found no \bibstyle command---while reading file document.aux
(There were 3 error messages)
```

The `.aux` file carries no citation information at all, so BibTeX has nothing to work with. Three sources:

1. There is no `\cite` anywhere in the body, yet bibtex was run;
2. `\cite` is there but LaTeX was not recompiled, so `.aux` is still the previous version (or does not exist);
3. `\bibliography{refs}` was written without `\bibliographystyle{...}`, or the other way round, leaving the entries incomplete.

The fix: confirm the body contains `\cite{key}` and run `xelatex → bibtex → xelatex → xelatex` in that order; if the same error persists, delete `.aux` / `.bbl` / `.blg` and start over. With latexmk, one command replaces the whole chain:

```bash
latexmk -xelatex document.tex
```

## Conclusion

The first can be ignored (or silenced in the preamble), while the second means the compile order is wrong or `\cite` is missing — walking xelatex → bibtex → xelatex → xelatex fixes it.

## References

- [Pandoc Basics: Document Conversion in One Command](../tutorial/pandoc.md): a conversion route outside LaTeX
- [Markdown Syntax Reference: A Typora Guide](../tutorial/markdown-for-typora.md): a lighter writing format

[^1]: [fontspec issue #346: the Script option emits too many warnings since v2.6j](https://github.com/latex3/fontspec/issues/346)
