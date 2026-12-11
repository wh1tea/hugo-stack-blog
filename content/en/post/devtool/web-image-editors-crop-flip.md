---
title: "Open-Source Web Image Editors: Pixel Cropping and Flipping"
slug: web-image-editors-crop-flip
date: 2025-09-09T20:00:00+08:00
description: A roundup of open-source browser image editors with exact pixel cropping and mirror flipping, covering batch processing, React integration and desktop or command-line fallbacks.
tags:
  - image
  - open-source
  - web
categories:
  - devtool
---

Preparing an asset at an exact size for a browser extension, or cropping a batch of screenshots to one size, does not justify installing a desktop application — a browser editor is enough. These tools all do pixel-exact cropping and mirror flipping, and all processing happens locally.

## Tools at a glance

| Tool               | Pixel-exact crop | Highlights                              |
| :----------------- | :--------------: | :-------------------------------------- |
| webimg             | Yes              | Batch processing, format conversion, runs locally, mirror flip |
| EXTPIXEL           | Yes              | Manual plus automatic cropping, preset sizes, batch export |
| Pine Crop          | Yes              | Batch-crops PNGs, pixel-precise positioning |
| React Image Editor | Yes              | React component, crop + flip + filters + AI assistant |
| Pixra              | Basic cropping   | Extensible plugin system, multiple tabs |
| Painterro          | Region-based crop | JS drawing plugin, embeddable in a page |

## The tools that matter

### webimg

A fully browser-side image editor supporting crop, resize, rotate, flip and format conversion[^1]. Cropping takes exact pixel dimensions and can lock the aspect ratio, flipping works both horizontally and vertically, and batch results export as a ZIP. Everything runs locally through the Canvas API, images are never uploaded, and the project is MIT licensed.

### EXTPIXEL

A pure client-side image scaling tool that also offers manual cropping, automatic cropping and preset sizes, with batch export[^2]. All image processing happens inside the browser through the HTML5 Canvas API, with no server involved.

### Pine Crop

A browser tool built on Alpine.js, designed specifically for cropping several PNGs to the same size[^3]. Its four numeric inputs for X, Y, width and height give pixel-level positioning, and dragging the crop box on the preview updates the numbers in step; load several images at once and the same parameters apply to all. Good for processing screenshots, trimming borders, or extracting the same region from a set of images.

### React Image Editor

`@unlayer/react-image-editor` wraps Unlayer Image Editor and is meant to be integrated into a React project[^4]. Features include crop, resize, drawing, text, shapes, stickers, filters and an optional AI assistant. The crop tool supports 90° rotation steps, flipping and a straighten slider.

### Pixra

A browser-based image editor built on an extensible plugin system, able to open several images in several tabs[^5]. Its cropping is basic, which suits scenarios that put editing, annotation and light processing in one interface; for tasks with strict pixel positioning, Pine Crop or webimg is still the better answer.

### Painterro

Shipped as a JavaScript drawing plugin that can be embedded in a page or used as a WordPress plugin[^6]. What it offers is region-based editing rather than a pixel-exact crop box. If you need a lightweight drawing entry point inside your own page, it hangs directly off existing front-end code and users never have to jump to another site.

## Desktop and command-line fallbacks

For scenarios the browser cannot cover, these open-source options fill in:

| Tool            | Type              | Notes                                               |
| :-------------- | :---------------- | :-------------------------------------------------- |
| **GIMP**        | Desktop app       | Open-source image processor whose crop tool takes fixed pixel dimensions |
| **Krita**       | Desktop app       | Digital painting app whose crop tool accepts width and height in pixels |
| **ImageMagick** | Command line      | Crops to exact pixel dimensions and offsets with the `convert` command |
| **SoloPic**     | Desktop / CLI     | Open-source offline batch tool that crops by pixel count from any edge |

## Choosing by scenario

- Flipping plus format conversion: webimg, which handles a whole batch at once and exports a ZIP.
- Cropping several PNGs to one size: Pine Crop, with four number fields synced to dragging.
- Exact-size assets for a browser extension: EXTPIXEL, with preset sizes applied directly.
- Embedding an editor in a React project: React Image Editor, one component install.
- Several images in tabs plus plugin extensibility: Pixra.
- Just a drawing entry point inside your own page: Painterro.
- Layer and mask features of desktop grade: GIMP or Krita.

## Conclusion

The capability boundary across these tools is remarkably tidy: a pixel-exact crop box is the hard requirement, and only Pixra and Painterro miss it out of the six; the differentiators — batch processing, format conversion, React integration — split the use cases into a few lines that do not overlap.

So there is no need to try them one by one: filter first on "do I need pixel-level cropping", then choose between batch and integration. Scenarios that genuinely need layers and masks are not something the browser covers yet, and they go back to GIMP or Krita.

## References

- [Image Format Guide: WebP, PNG and JPEG](../tutorial/image-format-guide.md): which format to save as on export
- [SVG Basics: Format Choice, AI Generation and VS Code Preview](../web/svg-guide.md): how vector and bitmap divide the work

[^1]: [webimg](https://webimg.app/) and the [webimg GitHub repository](https://github.com/gytisrepecka/webimg)
[^2]: [EXTPIXEL](https://extpixel.vercel.app/) and the [EXTPIXEL GitHub repository](https://github.com/NubPlayz/EXTPIXEL)
[^3]: [Pine Crop GitHub repository](https://github.com/wclaytor/pine-crop)
[^4]: [React Image Editor GitHub repository](https://github.com/unlayer/react-image-editor)
[^5]: [Pixra GitHub repository](https://github.com/rxliuli/pixra)
[^6]: [Painterro WordPress plugin page](https://am.wordpress.org/plugins/painterro/)
