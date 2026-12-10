---
title: SVG 入门：格式选型、AI 生成与 VSCode 预览
slug: svg-guide
date: 2026-08-20
description: SVG 与位图的选型依据、AI 生成矢量图的三条路径、VSCode 实时预览配置，以及 Better SVG 的 SVGO 优化导致暗色模式失效的实测记录。
tags:
  - svg
  - frontend
  - ai
  - vscode
categories:
  - web
---

SVG 存的是数学路径，不是像素阵列。这个区别决定了它在缩放、体积和可编辑性上的优势，也划定了它的适用边界——复杂色彩过渡和照片类图像硬转成矢量，文件反而会膨胀。

## 核心特点与适用边界

SVG 是 W3C 标准的 XML 标记语言[^1]，本质是存储“绘制方法”而非“像素阵列”，因此放大多少倍都不会出现锯齿。它相对于位图，类似 HTML 相对于纯文本。

它相对位图有四项实打实的好处：单一文件能适配从图标到广告牌的所有尺寸，不会出现锯齿；只存数学描述，简单图形的体积通常远小于等效位图；作为 XML，里面的文字能改也能被搜索引擎索引；元素内嵌在 DOM 里，因此能被 CSS 和 JS 直接控制，位图做不到这一点。

它的局限同样明确：色彩过渡复杂、细节丰富的摄影图像不适合 SVG，强行转换会让文件膨胀。SVG 最擅长的领域是 Logo、图标、矢量插画和技术图表。

## 格式横向对比

| 维度          |       **SVG**        |     **PNG**     |    **JPEG/JPG**    |     **WebP**     |
| :------------ | :------------------- | :-------------- | :----------------- | :--------------- |
| 图像类型      | 矢量（数学路径）     | 栅格（像素）    | 栅格（像素）       | 栅格（像素）     |
| 压缩方式      | 无损（矢量）         | 无损            | 有损               | 有损 / 无损      |
| 支持透明背景  | 支持                 | 支持            | 不支持             | 支持             |
| 支持动画      | 支持（CSS / JS）     | 不支持          | 不支持             | 支持             |
| 无限缩放      | 支持                 | 不支持          | 不支持             | 不支持           |
| 文本可编辑    | 支持                 | 不支持          | 不支持             | 不支持           |
| CSS / JS 控制 | 支持                 | 不支持          | 不支持             | 不支持           |
| 文件大小      | 极小（简单图形）     | 较大            | 较小               | 最小             |
| 最佳应用场景  | 品牌标识、图标、插画 | UI 元素、透明图 | 照片、色彩丰富图像 | 现代网页、移动端 |

## AI 生成 SVG 的三条路径

AI 生成 SVG 的实质，是让模型输出符合 W3C 标准的矢量代码。目前主要有三类方式。

### 文本直接生成代码

模型根据文本描述输出原生 SVG，这是当前最主流的模式。

- **Recraft V4**：少数能直接生成原生 SVG 的平台之一。V4 Pro 支持 1:1、16:9 等比例，输出可直接导入 Figma、Adobe Illustrator。[^2]
- **QuiverAI（Arrow 1.1）**：支持文本和图像双模态输入，适用于 Logo、图标、插画及技术绘图。[^3]

### 图片矢量化

把现有的 JPG、PNG 草稿或设计图转换为可编辑的 SVG。Arrow 1.1 同样支持这种方式。

### 自然语言生成技术架构图

**fireworks-tech-graph** 面向技术文档，用自然语言描述系统架构即可生成 SVG 和 PNG。它内置 7 种视觉风格和 1 种 AI 手绘风格，支持 14 种 UML 图类型。[^4]

其他工具还包括：**Nakkas**（MCP 服务器，通过声明式 JSON 让 Claude 等助手生成带动画的 SVG）、**sh-icon-genie**（交互式 CLI，把描述转为 Phosphor 风格图标）、**LottieFiles Prompt to Vector**（在 LottieFiles Creator 中生成分层 SVG 素材）。

## VSCode 实时预览

SVG 本质上是文本代码，搭配 [SVG](https://marketplace.visualstudio.com/items?itemName=jock.svg) 扩展可以做到编码即所见。安装扩展后，打开 SVG 文件即可使用预览功能，也可以通过命令面板调用预览命令。

## Bug：Better SVG 的 SVGO 优化陷阱

Better SVG 集成了 SVGO 一键优化，但它对含 `<style>` 和媒体查询的 SVG 可能改出问题。以 `test-bug.svg` 为例，优化前：

```html
<svg xmlns="http://www.w3.org/2000/svg" width="200" height="200" viewBox="0 0 200 200">
  <title>inline style bug test</title>
  <style>
    circle {
      fill: #121212;
    }
    @media (prefers-color-scheme: dark) {
      circle {
        fill: #e0e0e0;
      }
    }
  </style>
  <circle cx="100" cy="100" r="80" stroke="#FF6B35" stroke-width="5" />
</svg>
```

优化后变成：

```html
<svg xmlns="http://www.w3.org/2000/svg" width="200" height="200" viewBox="0 0 200 200"><title>inline style bug test</title><style>@media (prefers-color-scheme:dark){circle{fill:#e0e0e0}}</style><circle cx="100" cy="100" r="80" stroke="#ff6b35" stroke-width="5" style="fill:#121212"/></svg>
```

格式化后：

```html
<svg xmlns="http://www.w3.org/2000/svg" width="200" height="200" viewBox="0 0 200 200">
  <title>inline style bug test</title>
  <style>
    @media (prefers-color-scheme:dark) {
      circle {
        fill: #e0e0e0
      }
    }
  </style>
  <circle cx="100" cy="100" r="80" stroke="#ff6b35" stroke-width="5" style="fill:#121212" />
</svg>
```

问题出在 SVGO 把基础规则 `circle { fill: #121212; }` 提成了 `circle` 元素的内联 `style="fill:#121212"`。

内联样式优先级高于 `<style>` 里的普通选择器，于是 `@media (prefers-color-scheme: dark)` 中的 `circle { fill:#e0e0e0; }` 覆盖不了它——暗色模式下圆圈仍然是 `#121212`，主题自适应静默失效，还不会报任何错。

所以含 `<style>`、媒体查询或主题色切换的 SVG，不要用 Better SVG 的 SVGO 优化。日常预览用 SVG Preview 这类只读不改写的插件；确实需要优化就先备份，优化后检查 `fill` 有没有被内联进元素的 `style` 属性。

## 结语

选格式的规则很朴素：几何图形、图标、Logo 用 SVG，照片用 JPEG，两者都要、又在意体积就用 WebP。

AI 生成矢量图这条路上，三条路径的分工也不难记：文本直接生成适合 Logo 和图标，图片矢量化适合把已有草稿转成可编辑代码，自然语言生成架构图适合技术文档。配上 VSCode 的实时预览，从描述到成品比手写路径短得多——代价是生成的代码通常冗余，需要再过一遍优化，而优化这一步恰恰是 `test-bug.svg` 那类问题的来源。

## 延伸阅读

- [图片格式选择指南：WebP、PNG 与 JPEG](../tutorial/image-format-guide.md)：格式选型
- [获取 SVG 头像](../devtool/get-svg-avatar.md)：一条 URL 出 SVG

[^1]: [SVG 指南 - MDN](https://developer.mozilla.org/zh-CN/docs/Web/SVG)
[^2]: [Introducing Recraft V4 Pro Text To Vector - WaveSpeedAI](https://wavespeed.ai/blog/posts/introducing-recraft-ai-recraft-v4-pro-text-to-vector-on-wavespeedai/#1)
[^3]: [Introducing Arrow 1.1 - QuiverAI](https://quiver.ai/blog/introducing-arrow-1-1)
[^4]: [fireworks-tech-graph 项目介绍](https://github.com/ninehills/fireworks-tech-graph)
