---
title: VS Code Beautification
slug: vscode-beautification
date: 2025-09-12T21:30:00+08:00
description: VS Code themes and fonts — how to open the theme picker, how the common themes compare, and the settings that style the editor and terminal fonts and ligatures.
tags:
  - vscode
  - font
  - configuration
categories:
  - devtool
---

The default colours and font in VS Code are not necessarily what you want to stare at all day. Only three things need changing: the theme, the editor font and the terminal font — the first two are a few clicks in the settings UI, and the terminal font has to be written into `settings.json`.

## Setting the theme

Press `Ctrl+K` then `Ctrl+T` to open the theme list, preview with the arrow keys and confirm with Enter. The command palette works too: `Ctrl+Shift+P` and type `Preferences: Color Theme`.

A few common themes[^1] to start with:

| Theme               | Characteristics                       |
| :------------------ | :------------------------------------ |
| Default Dark Modern | The built-in default, no colour cast  |
| One Dark Pro        | Atom styling, gentle contrast         |
| Dracula Official    | Saturated purple and pink, kind at night |
| GitHub Theme        | Matches the GitHub website            |

Once you pick one, VS Code writes it to the `workbench.colorTheme` field in `settings.json`; edit that entry directly to change it by hand.

## Setting the font

Open settings and search for `font family`, or edit `settings.json` straight away:

```json
{
  "editor.fontFamily": "'JetBrains Mono', 'Cascadia Code', Consolas, monospace",
  "editor.fontSize": 14,
  "editor.fontLigatures": true,
  "editor.lineHeight": 1.6
}
```

A few notes:

- `fontFamily` falls back in order: if an earlier font is not installed the next one is used, and the list must end with a `monospace` fallback.
- Only monospaced fonts suit code; JetBrains Mono, Cascadia Code and Fira Code all ship ligatures.
- With `fontLigatures` on, `!=`, `=>` and `===` render as ligature glyphs. Set it to `false` if that bothers you.
- `lineHeight` is a multiplier, and 1.5–1.8 reads most comfortably.

Fonts must be installed on the system first; VS Code never downloads them for you. Both the JetBrains Mono site and the Cascadia Code GitHub repository offer ready-made installers.

## Terminal font

The editor font settings do not reach the integrated terminal. To give the terminal the same typeface, add:

```json
{
  "terminal.integrated.fontFamily": "'JetBrains Mono', Consolas, monospace",
  "terminal.integrated.fontSize": 13,
  "terminal.integrated.fontLigatures": true
}
```

## Conclusion

A theme has one job: in a long stretch of code, can you tell comments, strings and keywords apart? A font has to be monospaced, and one with ligatures — JetBrains Mono or Cascadia Code — folds `!=` and `=>` into single glyphs along the way.

Save the file and the change takes effect immediately, no restart needed. These settings are worth syncing through Settings Sync: theme and font are the two things most easily left behind on a new machine or inside a container, and they are also the two that most affect how the editor feels.

## References

- [Choosing a programming font: from monospace to Maple Mono](../devtool/programming-font-choosing.md): how to pick a font for code
- [Iosevka Nerd Font: install and configure](../devtool/iosevka-font-guide.md): installing fonts and filling in the family names
- [VS Code extension setup](vscode-extensions-config.md): the extension inventory

[^1]: [vscode themes](https://vscodethemes.com/)
