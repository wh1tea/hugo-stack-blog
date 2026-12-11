---
title: "Bracket Pair Colorization: What It Is and How to Fix It When It Stops Colouring"
slug: vscode-bracket-pair
date: 2026-09-02T10:00:00+08:00
description: How to turn on VS Code's built-in bracket pair colorization, and the three reasons it can be enabled yet do nothing — empty arrays in settings.json, a wrong language mode, or an old extension fighting it.
tags:
  - bracket-pair
  - vscode
  - configuration
  - troubleshooting
categories:
  - devtool
---

In JSON or JavaScript nested three levels deep, counting brackets by indentation alone is hard on the eyes. VS Code's built-in bracket pair colorization paints an opening bracket and its partner in the same colour, and each deeper level gets a different one.

## What it does

Bracket pair colorization is a built-in editor feature: it assigns a colour to each nesting depth for paired parentheses, square brackets and braces, so an opening symbol and its closing partner line up at a glance.

## Turning it on

Press `Ctrl + ,` to open settings and search for bracket pair:

![Bracket pair setting](./bracket-pair-setting.webp)

Or write it in `settings.json`:

```json
{
  "editor.bracketPairColorization.enabled": true,
  "editor.bracketPairColorization.independentColors": true,
  "editor.guides.bracketPairs": "active"
}
```

`editor.guides.bracketPairs` accepts `"active"` (guide lines only on the pair holding the cursor) or `"all"` (guide lines at every nesting level).

## Enabled, but no colours

If all of the above is set and brackets still come out colourless, first check `settings.json` for these two lines:

```json
"editor.language.brackets": [],
"editor.language.colorizedBracketPairs": []
```

Delete or comment them out. An empty array is not "not set" — it **explicitly overrides to empty**:

- `editor.language.brackets: []` wipes the default bracket pair definitions (normally `[["[", "]"], ["(", ")"], ["{", "}"]]`), so bracket pairing itself stops being recognised.
- `editor.language.colorizedBracketPairs: []` overrides the default colourised pair list, so even with `enabled: true` no bracket receives a colour.

Restart VS Code for the change to take effect.

## Three other causes

1. Wrong language mode. When the bottom right corner says Plain Text, brackets are not recognised; click it and switch to the right language.
2. An old extension conflict. Extensions such as Bracket Pair Colorizer implement the same thing and interfere with the native feature when both are active; remove them outright.
3. The theme does not support it. Some lightweight themes do not declare bracket rendering support; switch to Dark+ to tell the two apart.

## Conclusion

The diagnostic order maps tightly onto the symptoms: with no colouring at all, check `editor.bracketPairColorization.enabled` first; if it is set and there is still no colour, look for those two empty arrays in `settings.json`; if only the brackets near the cursor are coloured, `editor.guides.bracketPairs` is stuck on `"active"`.

The empty-array item is the easiest to miss — it is not an absent configuration but a deliberate clearing of the default, and searching for `editor.language` is the only way to stumble on it.

## References

- [VS Code beautification](../vscode-beautification.md): the rest of the editor's appearance settings
- [Emmet's Tab expansion in VS Code](../vscode-emmet-tab.md): another switch that is easily mistaken for broken
