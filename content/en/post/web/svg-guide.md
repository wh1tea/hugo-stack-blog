---
title: "Getting Started with SVG: Format Choices, AI Generation and VSCode Preview"
slug: svg-guide
date: 2026-08-20
description: How SVG and raster images differ as choices, three routes to AI-generated vector art, live preview in VSCode, and a measured case where Better SVG's SVGO optimisation silently broke dark mode.
tags:
  - svg
  - frontend
  - ai
  - vscode
categories:
  - web
---

SVG stores mathematical paths, not a grid of pixels. That difference is what gives it the edge in scaling, file size and editability, and it also draws the boundary: force a complex colour gradient or a photograph into vector form and the file grows rather than shrinks.

## What it is good at, and where it stops

SVG is a W3C standard XML markup language[^1]. In essence it stores a recipe for drawing rather than a pixel array, so it never shows jagged edges no matter how far you zoom in. Vector versus raster is roughly HTML versus plain text.

It brings four concrete advantages over raster images: a single file covers every size from favicon to billboard with no aliasing; it holds only a mathematical description, so a simple graphic is usually far smaller than the equivalent bitmap; being XML, its text can be edited and is indexable by search engines; and its elements live in the DOM, so CSS and JavaScript can drive them directly, which a bitmap cannot.

Its limits are just as clear: photographs with fine detail and complex colour transitions do not suit SVG, and forcing a conversion only inflates the file. Logos, icons, vector illustration and technical diagrams are where SVG belongs.

## Format comparison

| Aspect              |       **SVG**        |     **PNG**     |    **JPEG/JPG**    |     **WebP**     |
| :------------------ | :------------------- | :-------------- | :----------------- | :--------------- |
| Image type          | Vector (mathematical paths) | Raster (pixels) | Raster (pixels) | Raster (pixels) |
| Compression         | Lossless (vector)    | Lossless        | Lossy              | Lossy / lossless |
| Transparency        | Yes                  | Yes             | No                 | Yes              |
| Animation           | Yes (CSS / JS)       | No              | No                 | Yes              |
| Infinite scaling    | Yes                  | No              | No                 | No               |
| Editable text       | Yes                  | No              | No                 | No               |
| CSS / JS control    | Yes                  | No              | No                 | No               |
| File size           | Extremely small (simple graphics) | Larger | Smaller  | Smallest         |
| Best used for       | Brand marks, icons, illustration | UI elements, images with transparency | Photographs, colour-rich images | Modern websites, mobile |

## Three ways to generate SVG with AI

Generating SVG with AI really means getting a model to emit vector code that conforms to the W3C standard. Three approaches dominate today.

### Straight from text to code

The model writes native SVG from a text description, which is the most common pattern at present.

- **Recraft V4**: one of the few platforms that outputs native SVG directly. V4 Pro supports ratios such as 1:1 and 16:9, and the output imports into Figma or Adobe Illustrator as is.[^2]
- **QuiverAI (Arrow 1.1)**: accepts both text and image input, aimed at logos, icons, illustration and technical drawing.[^3]

### Vectorising an image

Convert an existing JPG, PNG sketch or design into editable SVG. Arrow 1.1 handles this too.

### Architecture diagrams from natural language

**fireworks-tech-graph** targets technical documentation: describe a system architecture in plain language and it produces SVG and PNG. It ships with seven visual styles and one AI hand-drawn style, and supports 14 UML diagram types.[^4]

Other tools worth knowing: **Nakkas** (an MCP server that lets assistants such as Claude generate animated SVG through declarative JSON), **sh-icon-genie** (an interactive CLI that turns a description into Phosphor-style icons), and **LottieFiles Prompt to Vector** (generates layered SVG assets inside LottieFiles Creator).

## Live preview in VSCode

SVG is text at bottom, so the [SVG](https://marketplace.visualstudio.com/items?itemName=jock.svg) extension gives you what-you-see-is-what-you-edit. Once it is installed, open an SVG file and the preview is available, or invoke the preview command from the command palette.

## Bug: the SVGO trap in Better SVG

Better SVG bundles one-click optimisation through SVGO, and on SVG that contains `<style>` and media queries it can mangle the result. Take `test-bug.svg`; before optimisation:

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

After optimisation it becomes:

```html
<svg xmlns="http://www.w3.org/2000/svg" width="200" height="200" viewBox="0 0 200 200"><title>inline style bug test</title><style>@media (prefers-color-scheme:dark){circle{fill:#e0e0e0}}</style><circle cx="100" cy="100" r="80" stroke="#ff6b35" stroke-width="5" style="fill:#121212"/></svg>
```

Formatted:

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

The problem is that SVGO promotes the base rule `circle { fill: #121212; }` into an inline `style="fill:#121212"` on the `circle` element.

An inline style outranks an ordinary selector inside `<style>`, so `circle { fill:#e0e0e0; }` under `@media (prefers-color-scheme: dark)` can no longer override it. In dark mode the circle stays `#121212`: the theme adaptation fails silently, without raising a single error.

So for any SVG containing `<style>`, media queries or theme-switching colours, skip Better SVG's SVGO optimisation. Use a read-only preview extension such as SVG Preview for everyday viewing; if you really do need optimisation, back the file up first and afterwards check whether a `fill` has been inlined into an element's `style` attribute.

## Conclusion

The rule for picking a format is plain: geometric shapes, icons and logos take SVG, photographs take JPEG, and when you need both and care about file size, take WebP.

On the AI vector route, the division of labour is easy to remember too: text-to-code suits logos and icons, vectorising an image suits turning an existing sketch into editable code, and natural-language diagram generation suits technical documentation. With VSCode's live preview the path from description to finished asset is far shorter than drawing it by hand — at the cost of output that is usually redundant and needs a pass of optimisation, and that pass is precisely where problems like `test-bug.svg` come from.

## References

- [Choosing an image format: WebP, PNG and JPEG](../tutorial/image-format-guide.md): format selection
- [Getting an SVG avatar](../devtool/get-svg-avatar.md): an SVG from a single URL

[^1]: [SVG — MDN](https://developer.mozilla.org/zh-CN/docs/Web/SVG)
[^2]: [Introducing Recraft V4 Pro Text To Vector — WaveSpeedAI](https://wavespeed.ai/blog/posts/introducing-recraft-ai-recraft-v4-pro-text-to-vector-on-wavespeedai/#1)
[^3]: [Introducing Arrow 1.1 — QuiverAI](https://quiver.ai/blog/introducing-arrow-1-1)
[^4]: [Introducing the fireworks-tech-graph project](https://github.com/ninehills/fireworks-tech-graph)
