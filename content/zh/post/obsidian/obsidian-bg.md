---
title: 给 Obsidian 添加背景
slug: obsidian-bg
date: 2026-09-04
description: 纯插件方案，为 Obsidian 编辑器添加自定义背景图，无需手写 CSS
tags:
  - beautify
  - obsidian
categories:
  - devtool
---

Obsidian 本身不提供背景图设置，官方也无意加这个功能。社区里有两种做法：写一段 CSS 片段，或者装两个插件把这件事代劳。这里走第二条，改动全部落在插件设置里，换仓库时只需要再填一次图片地址。

## 方案

- `Background Image`：核心插件，负责应用背景图。它只认 http/https 链接，本地文件路径填不进去。
- `Local Bg Image Server`：辅助插件，在本地起一个 HTTP 服务，把本地图片目录映射成 `localhost` URL 供前者使用。

## 安装

1. 关闭安全模式（设置 → 第三方插件）。
2. 搜索并启用 `Background Image` 和 `Local Bg Image Server`。

## 配置

1. 启动图片服务。服务默认监听 `http://localhost:8989`，图片文件夹默认取仓库根目录下的 `.bg/`，把壁纸放进去即可。
2. 设置背景。进入 Background Image 设置页，在“Background Image URL”（浅色）或“Dark theme image URL”（深色）填入 `http://localhost:8989/wallpaper.jpg` 这类地址。透明度（Background opacity）和模糊（Image blur）按需调，应用范围也在这里选。

两个插件的分工决定了排查顺序：背景不显示时先看图片服务有没有起来——`8989` 端口没监听，Background Image 那边填什么地址都是空白。

## 延伸阅读

- [VS Code 美化](../vscode/vscode-beautification.md)：编辑器美化的同一思路
- [Markdown 语法参考：Typora 使用指南](../tutorial/markdown-for-typora.md)：Markdown 写作工具
