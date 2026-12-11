---
title: "Google Fonts: What the Embed Code Does and Where to Find Open-Source Fonts"
slug: how-to-use-googel-frots-in-css-dev
date: 2026-07-24
description: A line-by-line breakdown of the parameters in a Google Fonts embed, plus alternative open-source font sources, the steps for swapping fonts safely, and the licensing points to watch.
tags:
  - google-fonts
  - font
  - css
  - tutorial
categories:
  - web
---

The open-source fonts Google Fonts serves are free to use on a web page, but that `<link>` tag is usually pasted in wholesale from the site's embed panel, and few people know what each parameter is doing. The subject splits cleanly into three steps: what the code means, where to find fonts, and how to swap one out.

## Reading the code line by line

A standard Google Fonts embed has two parts: the preconnect hints and the stylesheet request.

### The preconnect hints

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
```

These two lines are **preconnect** hints. They tell the browser: "I am about to download resources from `fonts.googleapis.com` and `fonts.gstatic.com`, so open the connections now." Doing this cuts the latency of the font files noticeably and improves page performance.

- The first `preconnect` covers the domain that serves the font stylesheet.
- The second covers the CDN domain that serves the actual font files (`fonts.gstatic.com`), and carries the `crossorigin` attribute, which a cross-origin font request requires.

### The stylesheet request

```html
<link
  href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,500;1,400;1,500&family=Inter:wght@400;500;600;700&display=swap"
  rel="stylesheet"
/>
```

This is the actual **font stylesheet request**. The browser fetches that URL and gets back a CSS stylesheet containing `@font-face` rules that tell it how to download and render the fonts in question.

The URL parameters mean the following:

| Part of the URL                      | Meaning                                                                                                                                                     |
| :----------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `family=Playfair+Display`            | The first font requested, with `+` standing in for spaces                                                                                                   |
| `:ital,wght@0,400;0,500;1,400;1,500` | The styles requested: `ital` is italic (1 for italic, 0 for upright), `wght` is weight (400 regular, 500 medium). This asks for four combinations: upright 400, upright 500, italic 400 and italic 500 |
| `&family=Inter:wght@400;500;600;700` | A second font, `Inter`, requesting only the upright weights 400, 500, 600 and 700                                                                          |
| `&display=swap`                      | Controls rendering while the font loads; `swap` shows the system fallback first and replaces it once the custom font arrives, which avoids invisible or flashing text |

Once the stylesheet is in hand, the fonts are available in CSS through `font-family: 'Playfair Display', serif;`.

## Where to find open-source fonts

### The Google Fonts site

The most direct and most complete library is Google Fonts itself[^1], which currently lists close to 2,000 open-source fonts.

What it offers:

- Browsing and filtering: by language (Chinese, Latin and so on), category (serif, sans-serif, handwriting and so on), weight and width.
- Live preview: open any font and type your own text to see it rendered.
- Embed code generation: pick a font, click "Get font" then "Get embed code", and the site writes the `<link>` tag or `@import` statement for you to copy.

### Other open-source font sources

Google's service is unreliable on some networks, so when you need to self-host or switch sources, these are the usual alternatives:

| Source                   | What it is                                                                     | Where it fits                                                |
| :----------------------- | :----------------------------------------------------------------------------- | :----------------------------------------------------------- |
| **Fontsource**[^2]       | Repackages Google Fonts as npm packages you host yourself, with no dependency on Google's CDN and a focus on privacy and performance | Projects with strict performance or privacy requirements, or that need to work offline |
| **Windfonts**[^3]       | The first open-source, free Chinese web font platform in China             | Projects aimed at Chinese users that need Chinese web fonts to load quickly and reliably |
| **Font Squirrel**[^4]    | A curated set of high-quality free commercial-use fonts, plus a `@font-face` kit generator | Finding free commercial-use fonts with clear terms, or downloading font files for local self-hosting |
| **Adobe Fonts**[^5]      | Deep integration with Adobe software and a very large library                 | Existing Adobe users who want the same typefaces across design and development |
| **GitHub**               | Home to the source files and project repositories of many open-source fonts  | Finding the latest release or source of a specific open-source font, or contributing to one |

## Steps for swapping a font

To move a page from its current typeface to a different one, work through this sequence:

1. Open the Google Fonts site: go to [https://fonts.google.com/](https://fonts.google.com/).
2. Pick a new font: browse or search for one you like, "Roboto" or "Open Sans" for example.
3. Get the embed code: click the font card, choose the weights and styles you need in the right-hand panel (regular 400, bold 700 and so on), then copy the `<link>` tag it generates under "Embed code".
4. Replace the reference in the HTML: swap the old code out for the new `<link>` tag entirely.
5. Update the CSS: change the value of the `font-family` property to the new font name, for example `font-family: 'Roboto', sans-serif;`.

Refresh the page and the new font shows up. The part that actually deserves attention is that steps four and five have to happen together: change the `<link>` and leave `font-family` alone, and the browser never touches the downloaded font files at all — the request was simply wasted.

## Conclusion

Of those few lines of embed code, the two `preconnect` hints only open connections early; what really decides the weight and italic combinations is the parameters after `css2?family=` — drop one `wght` entry there and no amount of CSS will render it.

Licensing is the other easily overlooked point: most of what Google Fonts serves is under the OFL or Apache licence and is fine for commercial use, but a few fonts carry extra terms, so before using a batch on a commercial project it is worth reading the License section on each font's detail page.

## References

- [Choosing a programming font: from monospace to Maple Mono](../devtool/programming-font-choosing.md): how to pick a typeface for code
- [Installing and configuring Iosevka Nerd Font](../devtool/iosevka-font-guide.md): the family-name pitfalls when you install a font yourself

[^1]: [Google Fonts](https://fonts.google.com/)

[^2]: [Fontsource documentation](https://fontsource.org/)

[^3]: [Windfonts](https://www.windfonts.com/)

[^4]: [Font Squirrel](https://www.fontsquirrel.com/)

[^5]: [Adobe Fonts](https://fonts.adobe.com/)
