---
title: Adding a Background Image to Obsidian
slug: obsidian-bg
date: 2026-09-04
description: A plugin-only way to give the Obsidian editor a custom background image, without writing any CSS.
tags:
  - beautify
  - obsidian
categories:
  - devtool
---

Obsidian has no background image setting, and the developers show no interest in adding one. The community has two approaches: write a CSS snippet, or install two plugins that do the work for you. This post takes the second route — every change lives in plugin settings, and moving to another vault means filling in the image URL once more.

## The pieces

- `Background Image`: the core plugin that applies the background. It accepts only http/https URLs, so a local file path will not work.
- `Local Bg Image Server`: a helper that runs an HTTP server on your machine and maps a local image folder to a `localhost` URL the first plugin can consume.

## Install

1. Turn off safe mode (Settings → Community plugins).
2. Search for and enable `Background Image` and `Local Bg Image Server`.

## Configure

1. Start the image server. It listens on `http://localhost:8989` by default and serves the `.bg/` folder at the vault root, so drop your wallpaper in there.
2. Set the background. Open the Background Image settings and put a URL such as `http://localhost:8989/wallpaper.jpg` into "Background Image URL" (light theme) or "Dark theme image URL" (dark theme). Adjust Background opacity and Image blur as you like, and choose the scope of application on the same page.

The split of duties between the two plugins decides the troubleshooting order: when the background does not show, check the image server first. With nothing listening on port `8989`, whatever URL you type into Background Image renders blank.

## References

- [VS Code theming](../vscode/vscode-beautification.md): the same approach applied to another editor
- [Markdown syntax reference: a Typora guide](../tutorial/markdown-for-typora.md): another Markdown writing tool
