---
title: "HTML Entities: Reserved Characters"
slug: html-entities
date: 2026-08-19
description: 'Why <, > and & have to be written as entities, when to reach for a named entity and when for a numeric one, and a cheat sheet of the ones used most often'
tags:
  - html
  - frontend
categories:
  - web
---

Type a bare `<` or `&` into HTML and the browser will not show it as an ordinary character — those symbols get parsed as part of the markup. Displaying them correctly takes **HTML entities**.

## What an HTML entity is

An HTML entity is a special text sequence that starts with `&` (ampersand) and ends with `;` (semicolon). Its job is to tell the browser: "read this sequence as the ordinary character it stands for, not as markup syntax."

The three that matter most — the ones that escape HTML syntax itself — are:

| Character | Named entity | Numeric (decimal) | Numeric (hexadecimal) | Meaning                       |
| :-------- | :----------- | :---------------- | :-------------------- | :---------------------------- |
| `<`        | `&lt;`      | `&#60;`          | `&#x3c;`            | Less-than sign, opens a tag   |
| `>`        | `&gt;`      | `&#62;`          | `&#x3e;`            | Greater-than sign, closes a tag |
| `&`        | `&amp;`     | `&#38;`          | `&#x26;`            | Ampersand, starts an entity or character reference |

Beyond those three life-savers, entities serve two more purposes:

- **Invisible characters**, such as the non-breaking space (`&nbsp;`).
- **Characters hard to type**, such as the copyright sign (`&copy;`), the em dash (`&mdash;`) or the euro sign (`&euro;`).

The root reason entities exist is that HTML is a markup language, so a handful of characters carry syntactic meaning. An entity turns such a character back from syntax into text.

## The two ways to write an entity

HTML entities come in two forms, and the choice depends on the situation.

### Named character references

These use an easy-to-remember English name, such as `&lt;`, `&gt;`, `&amp;` or `&copy;`. They read well and are simple to write, but the supply is finite — a couple of thousand or so — and obscure characters usually have no name at all.

### Numeric character references

These use a Unicode code point, written in decimal or hexadecimal:

- Decimal: `&#60;` (`<`), `&#62;` (`>`), `&#38;` (`&`)
- Hexadecimal: `&#x3c;` (`<`), `&#x3e;` (`>`), `&#x26;` (`&`)

Named entities only cover the common symbols, while numeric references can express any Unicode character. A heart `♥`, for instance, has no named entity but can be written `&#x2764;` (hexadecimal) or `&#9829;` (decimal). The cost is readability — and having to look the code point up first.

## Cheat sheet of common entities

The table below covers the entities used every day, giving both the named and the numeric (hexadecimal) form for comparison:

| Character | Named entity | Numeric (hexadecimal) | Meaning                              |
| :-------- | :----------- | :-------------------- | :----------------------------------- |
| `&`        | `&amp;`      | `&#x26;`             | Ampersand, starts a character reference |
| `<`        | `&lt;`       | `&#x3c;`             | Less-than sign, opens a tag           |
| `>`        | `&gt;`       | `&#x3e;`             | Greater-than sign, closes a tag       |
| `"`       | `&quot;`     | `&#x22;`             | Double quote, delimits an attribute value |
| `'`       | `&apos;`     | `&#x27;`             | Single quote (must be escaped inside some attribute values) |
| ` `        | `&nbsp;`     | `&#xa0;`             | Non-breaking space                    |
| `–`        | `&ndash;`    | `&#x2013;`           | En dash, roughly the width of an n     |
| `—`        | `&mdash;`    | `&#x2014;`           | Em dash, roughly the width of an m     |
| `©`        | `&copy;`     | `&#xa9;`             | Copyright sign                        |
| `®`        | `&reg;`      | `&#xae;`             | Registered trademark sign             |
| `™`        | `&trade;`    | `&#x2122;`           | Trademark sign (TM)                   |
| `≈`        | `&asymp;`    | `&#x2248;`           | Almost equal to                       |
| `≠`        | `&ne;`       | `&#x2260;`           | Not equal to                          |
| `£`        | `&pound;`    | `&#xa3;`             | Pound sign                            |
| `€`        | `&euro;`     | `&#x20ac;`           | Euro sign                             |
| `°`        | `&deg;`      | `&#xb0;`             | Degree sign                           |
| `±`        | `&plusmn;`   | `&#xb1;`             | Plus-minus sign                       |
| `×`        | `&times;`    | `&#xd7;`             | Multiplication sign                   |
| `÷`        | `&divide;`   | `&#xf7;`             | Division sign                         |

The complete list of named character references is in the HTML Standard: Named Character References[^1].

## Conclusion

Entities themselves are not hard; the hard part is remembering when to use one. Three rules cover nearly everything.

Whenever `<`, `>` or `&` has to appear as text, write the matching entity — do not expect the browser to guess.

When an attribute value has to contain a quote, use `&quot;` or `&apos;` — especially when a JavaScript string goes into an attribute such as `onclick`, where a raw quote cuts the attribute short.

For the rarer characters — copyright, trademark, currency, maths — look up the named entity first, and fall back to a numeric one when it is missing. Do not memorise code points.[^2]

## References

- [HTML cheat sheet](html-cheat-sheet.md): a quick reference to HTML elements
- [Getting started with SVG: formats, AI generation and VSCode preview](svg-guide.md): escaping and text in SVG

[^1]: [HTML Standard: Named Character References](https://html.spec.whatwg.org/multipage/named-characters.html#named-character-references)

[^2]: [Entity — MDN Web Docs glossary](https://developer.mozilla.org/zh-CN/docs/Glossary/Entity)
