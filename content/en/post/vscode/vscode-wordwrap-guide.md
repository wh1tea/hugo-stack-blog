---
title: "VS Code Word Wrap: Four Modes and Where to Configure Them"
slug: vscode-wordwrap-guide
date: 2026-08-18T08:00:00+08:00
description: VS Code's editor.wordWrap has four modes — off, on, wordWrapColumn and bounded — differing in whether line breaks follow the viewport or a fixed column count, plus per-language configuration.
tags:
  - vscode
  - word-wrap
  - configuration
  - ide
categories:
  - devtool
---

When a line of code runs long, a horizontal scrollbar appears at the bottom, and every paragraph of a Markdown document has to be dragged left and right to read. In VS Code that behaviour belongs to `editor.wordWrap`.[^1]

## What soft wrap is

Soft wrap means the editor folds long lines into several visual rows to fit the window width; no newline character is actually inserted into the file. It is not the same as the hard wrap produced by pressing `Enter`.[^2]

The default is `"off"`, meaning no wrapping.[^3]

## Three ways to configure it

### Temporary toggle with a shortcut

`Alt + Z` works on Windows, Linux and macOS alike. It toggles wrapping for the current file only and leaves global settings alone, which suits a one-off look at some overlong content.

### Toggle from the command palette

Press `Ctrl + Shift + P` (`Cmd + Shift + P` on macOS), type `Toggle Word Wrap` and run it; the effect matches the shortcut.

### Change the setting

To make it stick, change the setting. In the GUI, go to `File` → `Preferences` → `Settings` (`Ctrl + ,`), search for `word wrap` and find the `Editor: Word Wrap` dropdown; or write `"editor.wordWrap": "value"` directly in `settings.json`.

## The four modes

| Mode               | Behaviour                                                        | When to use                                                    |
| :----------------- | :--------------------------------------------------------------- | :------------------------------------------------------------- |
| `"off"`            | Never wraps. Long lines run past the editor edge and need horizontal scrolling. | The default. Suits cases with strict line-length demands and full manual control. |
| `"on"`             | Always wraps. Every line folds to the viewport width.            | Small windows, or reading long text such as Markdown and logs.  |
| `"wordWrapColumn"` | Wraps at the column count set by `editor.wordWrapColumn`, ignoring viewport width. | A team standard capping lines at 80 or 120 characters.     |
| `"bounded"`        | Wraps at whichever is smaller: the viewport width or the configured column count. | Gets both: lines never exceed the viewport, and the column cap holds once the window is wide enough. |

`editor.wordWrapColumn` takes effect only in the last two modes. Set `"editor.wordWrapColumn": 80` and wrapping happens at column 80.

## Configuring per file type

`editor.wordWrap` can be scoped to a single language, so turning wrapping on for Markdown while leaving code files on the default is entirely doable in `settings.json`:

```json
"[markdown]": {
    "editor.wordWrap": "on"
},
"[plaintext]": {
    "editor.wordWrap": "bounded"
}
```

For code files, `"bounded"` with a column count around 120 neither overflows the screen nor drifts when the window widens; for Markdown and plain text — files you mostly read and write — `"on"` follows the window instead.

## Conclusion

The four modes differ along a single question: who decides where the line breaks. `"on"` obeys the viewport entirely, `"wordWrapColumn"` obeys a fixed column count entirely, `"bounded"` takes whichever is smaller, and `"off"` gives up on wrapping and hands the problem to the horizontal scrollbar.

Choosing wrongly has a concrete cost too: with `"on"` in code files, indentation and alignment drift with the window size and `git diff` turns into a mess; with `"wordWrapColumn"` in Markdown, a narrow window still does not fold. Configuring per file type is how both failure modes get avoided at once.

## References

- [VS Code beautification](vscode-beautification.md): other appearance settings
- [VS Code Profiles: the current configuration](vscode-profiles.md): a different configuration per scenario

[^1]: [VS Code settings documentation](https://code.visualstudio.com/docs/configure/settings)

[^2]: Stack Overflow: [How can I switch word wrap on and off in Visual Studio Code?](https://stackoverflow.com/questions/30037875/how-can-i-switch-word-wrap-on-and-off-in-visual-studio-code)

[^3]: It's FOSS: [Enable or Disable Word Wrap in VS Code](https://itsfoss.com/vs-code-word-wrap/)
