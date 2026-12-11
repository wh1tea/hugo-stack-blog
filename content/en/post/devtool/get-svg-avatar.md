---
title: Getting an SVG Avatar
slug: get-svg-avatar
date: 2026-11-08T10:09:23+08:00
description: Pull a scalable, recolourable SVG avatar straight from DiceBear's HTTP API, then shrink the file with SVGO.
tags:
  - svg
  - avatar
  - cli
categories:
  - devtool
---

An SVG avatar is less trouble than a photo on a technical blog: the file is small, it stays sharp at any size, and colours and shapes can be edited directly. The least-effort route is to have DiceBear generate one from a fixed seed and then change two colours to match the site palette. Only when you need specific tech imagery is it worth opening a web generator.

## DiceBear: an SVG from one URL

DiceBear's HTTP API needs no authentication — just put this address into the avatar URL[^1].

```text
https://api.dicebear.com/10.x/<styleName>/svg?seed=<your-id>
```

Replace `styleName` with a style name and `seed` with a stable identifier (a username or site name both work). The same seed returns the same image every time; if the seed contains spaces or special characters, URL-encode it first.

Taking `rings` as an example, download it straight to a file:

```bash
curl "https://api.dicebear.com/10.x/rings/svg?seed=your-blog-name" -o avatar.svg
```

Open `avatar.svg` and the file starts with `<svg ...>`, which tells you it is a real vector image and not a bitmap with a renamed extension.

## Choosing a geometric style

DiceBear has plenty of styles. These are the geometric, abstract ones that suit a technical blog sidebar:

- `rings`: segmented concentric rings and arcs, single colour on a transparent background, like markings on an engineering drawing.
- `squircles`: layered rounded rectangles with a slight offset.
- `blobs`: organic shapes in the same hue, stepping lighter layer by layer.
- `waves`: stacked bands of ripples in one colour.

All of these can be used as an image source directly — drop the API address into the page or the theme config:

```html
<img src="https://api.dicebear.com/10.x/rings/svg?seed=your-blog-name" alt="avatar" />
```

## Changing colours: presets and query parameters

`rings` ships with 8 presets, and `Duotone` is the most restrained: a pale grey-blue background with deep indigo rings. Writing the two colours into the query string reproduces it exactly; hex values go without the `#`[^2].

```text
https://api.dicebear.com/10.x/rings/svg?seed=your-blog-name&backgroundColor=dfe3f5&ringColor=3d4272
```

When you need several colours, the colour parameters accept a comma-separated array: `ringColor=3d4272,8a6a48` distributes the colours across the rings. `ringColorFill` can also be set to `linear` or `radial`, with `ringColorAngle` adjusting the angle.

The version number is part of the URL. `10.x` is the current major version and `9.x` is still served; `5.x` through `8.x` are marked deprecated, and the official plan is to shut down the HTTP API for those versions on 2028-04-30[^1].

## Online tools that only give you PNG

Two often-mentioned generators are handy for pinning down a style quickly, but neither returns SVG:

- **Profile Icon Generator**: generates a pattern in the browser from a username, with a batch of abstract styles such as Geometric, Circuit, Tech Grid, Blueprint and Monogram. You can change colours and overlay initials, and the download is a 256×256 PNG[^3]. Use it to pick a composition, then reproduce it in DiceBear or a vector tool — that survives scaling far better than using the PNG as the avatar. Try the [online version](https://henrylok0.github.io/profile-icon-generator/).
- **Gopherize.me**: a Gopher builder for Go blogs. Pick the parts and save, and it also comes out as PNG (artwork by Ashley McNamara, after Renee French's original Gopher)[^4]. It is an online app and outputs bitmaps only.

## Trimming the fat with SVGO

An SVG exported from an API or an editor usually carries metadata, comments and redundant paths. SVGO is an SVG optimiser written in Node.js and runs straight from the command line[^5].

```bash
npm install -g svgo
svgo --multipass avatar.svg
```

`--multipass` keeps optimising until the result stops changing; to keep the original file, name the output with `-o`:

```bash
svgo --multipass avatar.svg -o avatar.min.svg
```

When the command finishes it prints the size before and after plus the percentage. If the size dropped and the image still renders correctly in a browser, nothing was broken.

## Conclusion

Start by putting `rings` with `Duotone` on the page, then nudge those two hex values towards the site palette. To change the style later, swap the style name in the URL and download a fresh one.

## References

- [SVG Basics: Format Choice, AI Generation and VS Code Preview](../web/svg-guide.md): choosing a format and optimising SVG size
- [Open-Source Web Image Editors: Cropping and Flipping Pixels](web-image-editors-crop-flip.md): how to crop when you do need a bitmap

[^1]: [DiceBear HTTP API](https://www.dicebear.com/integrations/http-api/)
[^2]: [Rings presets](https://www.dicebear.com/styles/rings/presets/)
[^3]: [Profile Icon Generator](https://github.com/HenryLok0/profile-icon-generator)
[^4]: [Gopherize.me](https://gopherize.me/)
[^5]: [SVGO](https://github.com/svg/svgo)
