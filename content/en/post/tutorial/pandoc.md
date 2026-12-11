---
title: "Pandoc Basics: Document Conversion in One Command"
slug: pandoc
date: 2024-03-21T19:39:00+08:00
description: Core usage and high-value tricks for the Pandoc command-line converter, including East Asian line breaks, heading level shifts, media extraction and smart quotes.
tags:
  - pandoc
  - cli
  - markdown
categories:
  - tutorial
---

`pandoc` is an open-source command-line document converter that reads and writes dozens of formats. One of the most common day-to-day uses is turning a Word document into LaTeX.[^1]

```bash
pandoc -s input.docx -o output.tex
```

Here `input.docx` is the Word document to convert and `output.tex` is the LaTeX file produced.

This guide is aimed at developers who are comfortable on the command line and want to handle document conversion there. The converted LaTeX usually still needs editing and formatting before it meets any real typesetting requirement.

## Install and basic usage

Every platform's package manager can install it:

```bash
# Windows (Chocolatey)
choco install pandoc

# macOS (Homebrew)
brew install pandoc

# Linux (APT)
sudo apt-get install pandoc
```

Verify the install with `pandoc --version`.

The general call format:

```bash
pandoc [options] [input-file]...
```

For example, converting TXT to HTML:

```bash
pandoc -f markdown input.txt -t html -o output.html
```

`-f` sets the input format (also `--from` or `-r`), `-t` sets the output format (also `--to` or `-w`), and `-o` sets the output file (also `--output`). The formats can usually be omitted because Pandoc infers them from the extension: `.txt`, `.md` and `.markdown` are treated as Markdown, `.html` as HTML. The command above therefore shortens to:

```bash
pandoc input.txt -o output.html
```

## Input and output are not limited to files

With no input file, Pandoc reads from stdin; with no output file, it writes to stdout. That makes it a natural fit in a pipeline:

```bash
echo 'hello world' | pandoc
```

Output:

```html
<p>hello world</p>
```

One practical combination handles files that are not UTF-8:

```bash
iconv -t utf-8 input.txt | pandoc | iconv -f utf-8
```

## Handle East Asian line breaks

A single newline in Markdown renders as a space, which makes the "one sentence per line" writing style painful. The `east_asian_line_breaks` extension tells Pandoc to ignore single newlines between East Asian characters:

```bash
echo '忽略\n\n中文段落里\n单个换行符。ignore the newline\n within\n\na paragraph' \
  | pandoc --from markdown+east_asian_line_breaks --to html
```

Output:

```html
<p>忽略</p>
<p>中文段落里单个换行符。ignore the newline within</p>
<p>a paragraph</p>
```

Without the extension, each single newline becomes a space. Pandoc also has a similar `ignore_line_breaks` extension, but `east_asian_line_breaks` accounts for mixed Chinese and English text, which makes it the better choice.

## Shift heading levels

`--shift-heading-level-by=NUMBER` raises or lowers every heading by the given amount. A value of 1 demotes a level-1 heading to level 2, and -1 promotes a level-2 heading to level 1:

```bash
echo '## 二级标题变成一级标题\n\n### 三级标题变成二级标题\n\n开始正文' \
  | pandoc --shift-heading-level-by=-1 --to html
```

Output:

```html
<h1 id="二级标题变成一级标题">二级标题变成一级标题</h1>
<h2 id="三级标题变成二级标题">三级标题变成二级标题</h2>
<p>开始正文</p>
```

Markdown's `##` becomes HTML `h1`, and `###` becomes `h2`.

## Extract media files

`--extract-media=DIR` pulls images and other media out of the conversion. Converting Word to Markdown, for instance:

```bash
pandoc test.docx --extract-media=. -o test.md
```

You get `test.md` plus a `media` folder holding every image from the Word document.

The same option can replace remote image links in Markdown with local files:

```bash
pandoc --wrap=preserve -f markdown input.md --extract-media=media -t markdown -o output.md
```

Pandoc downloads the remote images into the `media` folder, rewrites the links in `output.md`, and names each file after the SHA1 hash of its contents. Compared with downloading through `curl` or `wget` and patching the links with a regular expression, this is a single command.

## Straight quotes to curly quotes

Formal English writing calls for curly quotes, and Pandoc's `smart` extension (on by default) converts them automatically:

```bash
echo I\'m a sentence with \'single quotes\', \"double quotes\". \
  | pandoc --wrap=preserve --to markdown-smart
```

Output:

```text
I’m a sentence with ‘single quotes’, “double quotes”.
```

The `\'` and \"\" above are shell escaping; you do not need the backslashes in normal writing. When the output format is Markdown, `smart` has the opposite effect — it turns curly quotes back into straight ones — so `--to markdown-smart` disables it. Besides quotes, `smart` converts `--` to an en dash, `---` to an em dash and `...` to an ellipsis.

## Conclusion

Pandoc has a great many options; when something does not work, the Pandoc user manual[^2] is the first place to look. The advice from R Markdown's author Yihui Xie is worth taking: read the manual through at least once, and you will understand what Pandoc's Markdown can really do.

## References

- [Markdown Syntax Reference: A Typora Guide](markdown-for-typora.md): how to write Markdown
- [Mermaid Diagram Syntax Basics](mermaid-intro.md): diagrams inside documents

[^1]:[Pandoc, from beginner to expert: one text conversion tool you can master - SSPAI](https://sspai.com/post/77206)
[^2]:[Pandoc manual](https://pandoc.cn/)
