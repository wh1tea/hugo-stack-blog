---
title: Emmet's Tab Expansion in VS Code
slug: vscode-emmet-tab
date: 2025-06-18
description: What Emmet's Trigger Expansion On Tab switch does, how to turn it on, and the order to check when Tab inserts nothing but an indent — language mode, shorthand validity, a suggestion list stealing the keypress.
tags:
  - vscode
  - emmet
  - html
  - css
  - productivity
categories:
  - devtool
---

Typing out complete HTML tag structures and CSS properties by hand is slow and error-prone.[^1] Emmet compresses all of it into a shorthand syntax, and VS Code ships Emmet built in, so no extension is needed.

This post covers one switch only: `Trigger Expansion On Tab`. It decides whether `Tab` expands a shorthand, and where to look when the key does nothing.

## What the switch does

With `Trigger Expansion On Tab` on, type an Emmet shorthand (such as `!` or `div.container`) and press `Tab`, and the shorthand expands straight into a complete HTML or CSS structure.[^2]

The difference is the number of steps: by default it takes three — type the shorthand, pick from the completion list, confirm — and with the switch on it takes two.

### Typical uses

- Type `!` in an empty `.html` file and press `Tab` to generate the HTML5 document skeleton.
- Type `div.container` and press `Tab` to expand it to `<div class="container"></div>`.
- Type `ul>li.item*3` and press `Tab` to get an unordered list with three items.
- Type `m10` and press `Tab` to expand it to `margin: 10px;` (depending on your CSS abbreviation configuration).

## Turning it on

If typing a shorthand and pressing `Tab` does nothing at all, this switch being off is the most likely cause. Click the gear icon (Manage) in the bottom left → Settings, or press `Ctrl + ,` / `Cmd + ,` to open settings, search for `emmet`, find `Emmet: Trigger Expansion On Tab` and tick it.

Go back to the editor and try `!` + `Tab` again; if the skeleton appears, the configuration is live.

You can also edit `settings.json` directly:

```json
"emmet.triggerExpansionOnTab": true
```

The advantage of doing it that way is that it travels through Settings Sync, or ships in a team-shared configuration.

## Coexisting with IntelliSense

VS Code's snippets and IntelliSense also answer to `Tab`. The two do not conflict, and the order they are handled in is fixed:

- When the completion list has a highlighted item, `Tab` accepts that suggestion.
- When no suggestion is active and the text before the cursor matches Emmet shorthand syntax, `Tab` triggers Emmet expansion.[^3]

So press `Esc` to dismiss the suggestion list when you want Emmet. Conversely, if you are used to accepting IntelliSense with `Enter` and keeping `Tab` for Emmet, the default behaviour already supports that with no extra configuration.

## Troubleshooting: Tab inserts only an indent

This is the most common symptom, and three checks in order rule it out:

- Whether `"emmet.triggerExpansionOnTab"` is `true`.
- Whether the file's language mode is one Emmet supports — HTML, CSS, JavaScript (React), Vue and so on. Emmet does not work in Plain Text mode.
- Whether the text before the cursor forms a valid shorthand. A bare `a` does not count (unless you defined a custom abbreviation); `a` followed by an attribute, written `a[href]`, does.

### Some shorthands fail, such as `!` not producing a skeleton

`!` triggers only in HTML mode. Confirm the extension is `.html` or the language mode is set to HTML; in `.jsx` and `.vue` files, Emmet needs extra configuration for JSX support. The test is straightforward: switch the language mode to HTML temporarily and try again — if it works, the missing piece is the language mapping.

### The cursor lands in an awkward place after expansion

Emmet reserves several editable positions after expanding (such as the `title` and `src` attributes), and `Tab` jumps between them. When the jumps feel wrong, search for `emmet.` in settings and inspect them one by one.

## Two more settings worth adjusting

| Setting                  | Description                                                                                      |
| :----------------------- | :----------------------------------------------------------------------------------------------- |
| `emmet.includeLanguages` | Maps a non-HTML language to one Emmet supports; `"javascript": "html"` for instance lets JSX files use HTML shorthand. |
| `emmet.syntaxProfiles`   | Customises the output format; `"html": { "self_closing_tag": true }` for instance makes void tags self-close. |

Search for `emmet` in settings to see every available option.

## Conclusion

`Trigger Expansion On Tab` is only a boolean, but with it off its behaviour is indistinguishable from "Emmet is broken": `Tab` silently inserts an indent, with no error and no prompt. That makes the diagnostic order equally fixed — check the switch, then the language mode, then whether the shorthand itself is valid.

On a new machine or inside a remote development container none of the three travel with you, so they are worth confirming once before you start writing markup.

## References

- [Bracket Pair colorization: what it is and how to fix it when it stops colouring](vscode-bracket-pair/index.md): troubleshooting a switch of the same kind
- [VS Code extension setup](vscode-extensions-config.md): the extension and settings inventory

[^1]: [VS Code documentation — Emmet](https://code.visualstudio.com/docs/editor/emmet) — how Emmet is integrated and configured in VS Code

[^2]: [VS Code settings — Emmet configuration reference](https://code.visualstudio.com/docs/getstarted/settings#_emmet) — every adjustable Emmet parameter

[^3]: [Emmet documentation — Cheat Sheet](https://docs.emmet.io/cheat-sheet/) — the complete shorthand syntax reference
