---
title: HTML Cheat Sheet
slug: html-cheat-sheet
date: 2026-07-27
description: A minimal HTML reference for common tags, attributes and easy-to-miss details, grouped by text, lists, tables, media, forms and semantic structure.
tags:
  - html
  - cheatsheet
  - frontend
categories:
  - web
---

Tag definitions follow MDN[^1], with some phrasing borrowed from Coddy[^2].

## Document skeleton

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="description" content="Page description" />
    <title>Page title</title>
    <link rel="icon" href="favicon.ico" />
    <link rel="stylesheet" href="styles.css" />
    <script src="app.js" defer></script>
  </head>
  <body>
    <!-- Page content -->
  </body>
</html>
```

- `<!DOCTYPE html>`: declares the document as HTML5 and sits on the first line; it is case-insensitive.
- `lang`: set on `<html>`; it affects translation, screen readers and font fallback.
- `charset`: UTF-8, placed first inside `<head>` so that non-ASCII content later in the document decodes correctly.
- `viewport`: required for mobile layout.
- `description`: the summary shown in search results; `keywords` is ignored by the major search engines and can be dropped.
- `title`: the tab label and the search-result headline, unique per page.
- The favicon uses `rel="icon"`; give scripts `defer` so they do not block parsing and run in order once the DOM is ready.

## Text

### Headings

One `h1` per page; `h2`–`h6` step down without skipping levels. Headings carry structure, and font size belongs to CSS.

### Inline semantics

| Element           | Purpose                                    | Example                           |
| :---------------- | :----------------------------------------- | :-------------------------------- |
| `<strong>`        | Importance                                 | `<strong>Important</strong>`          |
| `<em>`            | Emphasis                                   | `<em>Emphasis</em>`                   |
| `<b>`             | Draw attention, no extra meaning           | `<b>Bold</b>`                         |
| `<i>`             | Idiomatic text or a term, no emphasis      | `<i>Italic</i>`                       |
| `<mark>`          | Highlight                                  | `<mark>Highlighted</mark>`            |
| `<s>`             | No longer accurate or relevant             | `<s>Old price</s>`                    |
| `<del>`           | Deleted                                    | `<del>Deleted</del>`                  |
| `<ins>`           | Inserted                                   | `<ins>Inserted</ins>`                 |
| `<u>`             | Annotation (proper nouns, spelling errors) | `<u>Underlined</u>`                   |
| `<small>`         | Fine print such as side notes or disclaimers | `<small>Fine print</small>`         |
| `<sup>` / `<sub>` | Superscript / subscript            | `x<sup>2</sup>`, `H<sub>2</sub>O` |
| `<kbd>`           | Keyboard input                             | `<kbd>Ctrl</kbd>`                     |
| `<samp>`          | Program output                             | `<samp>OK</samp>`                     |
| `<var>`           | Variable name                              | `<var>x</var>`                        |
| `<code>`          | Inline code                                | `<code>npm i</code>`                  |
| `<pre>`           | Preformatted text                          | `<pre><code>…</code></pre>`      |

### Quotes and contact details

```html
<blockquote cite="https://example.com/source">
  <p>A block quote.</p>
</blockquote>

<p>He said: <q cite="https://example.com/source">an inline quote</q>.</p>

<p>See <cite>HTML Living Standard</cite>.</p>

<address>67 Main Street</address>
```

`q` adds quotation marks automatically; the `cite` attribute on `blockquote` and `q` only records the source URL and is never displayed; only the `<cite>` element renders a work title; `address` marks contact information, not ordinary address formatting.

### Code

```html
<p>Inline: <code>const x = 1;</code></p>

<pre><code>function greet(name) {
  return `Hello, ${name}`;
}</code></pre>
```

`pre` preserves spaces and line breaks and usually wraps `code`; inside code, `<` and `&` are written as `&lt;` and `&amp;`.

### Time, data and the rest

```html
<time datetime="2026-08-01T10:30:00+08:00">1 August 2026</time>
<data value="P-1024">P-1024</data>
<ruby>汉<rp>(</rp><rt>hàn</rt><rp>)</rp></ruby>
<bdo dir="rtl">right to left</bdo>
Supercalifragilistic<wbr />expialidocious
<abbr title="HyperText Markup Language">HTML</abbr>
<dfn title="HyperText Markup Language">markup language</dfn>
```

- `wbr` only offers the browser a place to break a line; it does not force one.
- `rp` holds the fallback parentheses for browsers that do not support `ruby`.
- `bdo dir="rtl"` overrides the text direction.
- `datetime` on `time` and `value` on `data` are both machine-readable values.
- `abbr` gives the full form in `title`; `dfn` marks the defining instance of a term, with the definition itself in the nearest ancestor element.

### Line breaks and separators

`br` is only for forced breaks such as poetry or postal addresses — spacing belongs to CSS; `hr` marks a thematic break between paragraphs.

## Lists

```html
<ul>
  <li>Unordered</li>
</ul>

<ol type="1">
  <li>Ordered</li>
</ol>

<dl>
  <dt>Term</dt>
  <dd>Definition</dd>
</dl>

<menu>
  <li><button type="button">Command</button></li>
</menu>
```

- `type` on `ol` takes `1`, `a`, `A`, `i` or `I`; `start` sets the first number and `reversed` counts down.
- `menu` is a list of commands, structured like `ul`.

## Tables

```html
<table>
  <caption>Student grades</caption>
  <colgroup>
    <col />
    <col span="3" />
    <col />
  </colgroup>
  <thead>
    <tr>
      <th scope="col">Name</th>
      <th scope="col">Chinese</th>
      <th scope="col">Maths</th>
      <th scope="col">English</th>
      <th scope="col">Total</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Alice</th>
      <td>85</td>
      <td>92</td>
      <td>78</td>
      <td>255</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <td colspan="4">Average</td>
      <td>255</td>
    </tr>
  </tfoot>
</table>
```

- `caption` is the first child; `colgroup` follows it, before `thead`.
- Give `th` either `scope="col"` or `scope="row"`.
- `colspan` merges columns, `rowspan` merges rows.
- The `border` attribute is obsolete; borders belong to CSS. Tables are for data only — never use one for layout.

## Links

```html
<a href="https://example.org">External link</a>
<a href="https://example.org" target="_blank" rel="noopener noreferrer">New tab</a>
<a href="mailto:hi@example.com?subject=Hello">Email</a>
<a href="tel:+8613800000000">Phone</a>
<a href="#forms">In-page anchor</a>
```

`target="_blank"` goes with `rel="noopener noreferrer"` (at minimum `noopener`); link text names the destination rather than reading "click here".

## Images

```html
<img src="beast.png" alt="Description" width="640" height="360" loading="lazy" decoding="async" />

<figure>
  <img src="beast.png" alt="Description" width="640" height="360" loading="lazy" />
  <figcaption>Caption</figcaption>
</figure>

<picture>
  <source media="(min-width: 720px)" srcset="wide.webp" />
  <source media="(min-width: 480px)" srcset="mid.webp" />
  <img src="small.webp" alt="Description" width="640" height="360" loading="lazy" />
</picture>
```

- `alt` is mandatory; decorative images use `alt=""`. `title` is only an extra hint.
- `width` / `height` reserve the aspect ratio and prevent layout shift.
- `source` entries are matched top to bottom on `media` and `type`; the final `img` is the fallback and carries the `alt` and the dimensions.
- A single `img` uses `srcset` plus `sizes` to pick by DPR or viewport; do not put `loading="lazy"` on a large above-the-fold image.

## Audio, video and embeds

```html
<audio controls preload="metadata">
  <source src="audio.ogg" type="audio/ogg" />
  <source src="audio.mp3" type="audio/mpeg" />
  Your browser does not support audio.
</audio>

<video controls preload="metadata" width="640">
  <source src="video.mp4" type="video/mp4" />
  Your browser does not support video.
</video>

<iframe
  src="https://example.org"
  title="Description of the embedded content"
  width="640"
  height="360"
  loading="lazy"
></iframe>
```

- `source` entries are tried in order and the first supported `type` wins; `ogg` avoids patents, `mp3` has wider support.
- The fallback text goes where it will be seen by browsers that cannot play the element.
- An `iframe` needs a descriptive `title`, a `sandbox` where permissions must be limited, and `loading="lazy"` to defer loading.
- `preload="metadata"` fetches only metadata, while `auto` preloads everything; autoplay only works alongside `muted`.

Image maps:

```html
<img src="workplace.png" alt="Desk: computer, coffee, phone" usemap="#workmap" width="480" height="320" />
<map name="workmap">
  <area shape="rect" coords="20,40,250,280" alt="Computer" href="https://example.com/pc" />
  <area shape="circle" coords="350,110,60" alt="Coffee" href="https://example.com/coffee" />
</map>
```

`shape` takes `rect`, `circle` or `poly`; `coords` are pixel coordinates; every `area` needs `alt` as well.

## Forms

### Basic structure

```html
<form action="/submit" method="post">
  <fieldset>
    <legend>Account</legend>
    <label for="username">Username</label>
    <input
      type="text"
      id="username"
      name="username"
      autocomplete="username"
      required
    />
  </fieldset>
</form>
```

- `action` is the submission URL and `method` is `get` or `post`.
- `label`'s `for` matches the control's `id`; wrapping the control inside the `label` also works. `name` is the key in the submitted data, and a control without one is not submitted at all.
- On a demo page, `preventDefault()` in JavaScript can intercept the submission.

### Input types

| `type`                    | Purpose            | Key attributes                                    |
| :---------------------------- | :----------------- | :------------------------------------------------ |
| `text`                    | Single-line text   | `placeholder`, `required`, `minlength`          |
| `email`                   | Email address      | The browser validates the format                   |
| `password`                | Password           | Input is masked                                    |
| `number`                  | Number             | `min`, `max`, `step`                            |
| `radio`                   | One of several     | Same `name` across the group                       |
| `checkbox`                | Several            | Same `name` across the group                       |
| `file`                    | File upload        | `accept`                                        |
| `color`                   | Colour             | The value is hexadecimal                           |
| `range`                   | Slider             | `min`, `max`, `value`                           |
| `date`                    | Date               | —                                                  |
| `datetime-local`          | Local date and time | —                                                 |
| `hidden`                  | Hidden field       | Submitted with the form                            |
| `submit` / `reset` / `button` | Buttons   | `value` is the label (a `<button>` takes its text between the tags) |

A `button` defaults to `type="submit"`, so a plain button must say `type="button"`; a `button` can contain elements and an `input` cannot. `disabled` fields are not submitted, while `readonly` fields are.

### Selects, text areas and suggestions

```html
<label for="country">Country</label>
<select id="country" name="country">
  <option value="cn" selected>China</option>
  <option value="us">United States</option>
</select>

<label for="bio">Bio</label>
<textarea id="bio" name="bio" rows="4" cols="40"></textarea>

<label for="browser">Browser</label>
<input list="browsers" id="browser" name="browser" />
<datalist id="browsers">
  <option value="Chrome"></option>
  <option value="Firefox"></option>
</datalist>
```

- `selected` marks the default option and `multiple` allows more than one.
- `textarea` is sized with `rows` / `cols`, and its default value sits between the tags — there is no `value` attribute.
- `datalist` offers suggestions without restricting what can be typed.

### Calculations and buttons

```html
<form id="calc">
  <input type="range" id="a" name="a" min="0" max="100" value="40" />
  <input type="number" id="b" name="b" min="0" max="100" value="60" />
  <output name="sum" for="a b">100</output>
</form>

<button type="submit">Submit</button>
<button type="reset">Reset</button>
<button type="button">Plain button</button>
```

`output` only displays a value; JavaScript writes it with `parseInt` or `Number`, and `for` lists the `id`s of the controls taking part.

## Semantic structure

| Tag            | Purpose                            |
| :------------- | :--------------------------------- |
| `<header>`     | Page or section header             |
| `<nav>`        | Navigation links                   |
| `<main>`       | The page's main content            |
| `<article>`    | A self-contained, complete block   |
| `<section>`    | A section of the document          |
| `<aside>`      | Sidebar or supplementary content   |
| `<footer>`     | Page or section footer             |
| `<figure>`     | Standalone content such as artwork or a chart |
| `<figcaption>` | The caption for a `<figure>`      |

```html
<header>
  <h1>Site title</h1>
  <nav aria-label="Main navigation">Navigation</nav>
</header>

<main>
  <article>
    <header>Article header</header>
    <p>Body text</p>
    <aside>Side note</aside>
    <footer>Article footer</footer>
  </article>
</main>

<footer>Copyright</footer>
```

- One `main` per page, and never inside `article`, `aside`, `header`, `footer` or `nav`.
- `aria-label` / `aria-labelledby` name a region that has no visible heading; prefer the native semantic elements first.
- `article` can nest: a list, then a single post, then its comments.
- For containers with no meaning, `div` is block-level and `span` inline; reach for the semantic tags first.
- `noscript` shows a message when JavaScript is disabled.

### Heading groups and disclosure

```html
<hgroup>
  <h2>Semantic HTML</h2>
  <p>Structure and meaning agree</p>
</hgroup>

<details>
  <summary>Expand</summary>
  <p>The hidden content.</p>
</details>
```

`hgroup` keeps only the highest-level heading in the outline; `details` opens by default with the `open` attribute.

### Dialogs

```html
<dialog id="dialog" aria-labelledby="dialog-title">
  <h2 id="dialog-title">Title</h2>
  <p>Content.</p>
  <button type="button" data-close>Close</button>
</dialog>
```

```js
const dialog = document.querySelector("#dialog");
dialog.showModal(); // Modal; show() is non-modal
dialog.close();
```

The `open` attribute opens it by default; Escape closes it; `::backdrop` restyles the overlay.

### Progress and templates

```html
<progress value="70" max="100">70%</progress>
<meter value="0.65" min="0" max="1" low="0.3" high="0.8" optimum="0.5">65%</meter>

<template id="card">
  <article><h3>Title</h3></article>
</template>
```

`progress` reports task progress; `meter` reports a measurement within a known range; `template` is neither rendered nor executed, and is inserted after `content.cloneNode(true)`.

## Global attributes and entities

| Attribute  | Effect                                    |
| :--------- | :---------------------------------------- |
| `id`       | Unique identifier, used by anchors and `label for` |
| `class`    | Reusable class names                      |
| `style`    | Inline styles — use sparingly             |
| `title`    | Tooltip on hover                          |
| `lang`     | The element's language                    |
| `dir`      | Text direction, `ltr` / `rtl`         |
| `hidden`   | Hides the element                         |
| `tabindex` | Tab order; `0` / `-1` are the common values, avoid positives |
| `data-*`   | Custom data, read in JavaScript via `dataset` |
| `aria-*`   | Accessible names and states               |

`data-user-id` maps to `dataset.userId` (hyphens become camel case).

| Entity   | Renders  | Meaning     |
| :------- | :------- | :---------- |
| `&lt;`   | `<`      | Less than   |
| `&gt;`   | `>`      | Greater than |
| `&amp;`  | `&`      | Ampersand   |
| `&quot;` | `"`      | Double quote |
| `&copy;` | `©`      | Copyright sign |
| `&nbsp;` | (space)  | Non-breaking space |

The full list is in the [HTML entity table](html-entities.md).

## Pitfalls at a glance

- Void elements (`<br>` `<hr>` `<img>` `<input>` `<meta>` `<link>` `<source>` `<wbr>` `<area>` `<col>`) have no closing tag, and the trailing slash can be omitted.
- A boolean attribute takes effect by its name alone (`required`, `disabled`, `hidden`, `checked`, `selected`); do not write `="true"`.
- Tag and attribute names are case-insensitive; use lowercase throughout, and always quote attribute values.
- `p` cannot contain block-level elements (the browser closes it early); `a` cannot nest inside `a`; a `ul` / `ol` should have only `li` children; `form` cannot nest inside `form`.
- `textarea` takes its default value between the tags and has no `value` attribute; an `input` without `name` is never submitted.
- A `button` inside a form submits by default, so a plain button needs `type="button"`.
- `autoplay` requires `muted`; keep `loading="lazy"` off above-the-fold images.
- `hidden` can be overridden by CSS `display`; keep `tabindex` values non-positive.
- HTML comments (`<!-- -->`) do not nest and cannot contain `--`.

[^1]: [MDN HTML element reference](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements)
[^2]: [Coddy cheat sheets](https://coddy.tech/cheat-sheets/html)
