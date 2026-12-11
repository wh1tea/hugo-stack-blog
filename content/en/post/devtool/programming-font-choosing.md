---
title: "Choosing a Programming Font: From Monospace to Maple Mono"
slug: programming-font-choosing
date: 2026-09-22T12:00:00+08:00
description: Font categories and the hard criteria for a programming font, then a full walkthrough with Maple Mono NF CN — installing on Windows, confirming the family name, configuring VS Code and the terminal, and diagnosing the silent fallback a wrong family name causes.
tags:
  - font
  - vscode
  - windows
  - pwsh
  - configuration
categories:
  - devtool
---

An editor's default font renders `I` `l` `1` as nearly identical vertical strokes, and one missing word in a font name drops the whole thing back to Courier New. The two problems have different causes: the first is font choice, the second is configuration. This starts with the selection criteria, then walks the full chain with Maple Mono NF CN — install, confirm the family name, configure the editor.

## The parts of font taxonomy that matter for code

Fonts divide into a few families by glyph structure, and only two of them are directly relevant to writing code.

**Serif** faces carry decorative strokes at the ends of strokes, such as Times New Roman and SimSun. **Sans-serif** faces do without them, such as Arial and Microsoft YaHei. Serif decoration blurs into a smear at small sizes on high-density screens, so code editors use sans-serif almost exclusively.

Classified by whether character widths agree, fonts are **monospace** or **proportional**. In a proportional font `i` is far narrower than `W`, and indented code never lines up column to column; a monospace font gives every character the same horizontal width, which is what makes indentation and alignment mean anything. That is the fundamental reason a programming font has to be monospace.

Beyond those two oppositions there are two common suffixes:

| Suffix             | Meaning             | Effect                                  |
| :----------------- | :------------------ | :-------------------------------------- |
| `Mono`             | Monospace           | Icons render in a single character cell, so terminal alignment survives |
| `NF` / `Nerd Font` | Nerd Font patched  | Private-use icons built in, so terminal prompts stop showing boxes |

## Selection criteria for a programming font

On top of that taxonomy, a font suitable for programming has to meet several verifiable criteria.

Character distinguishability: `I` `l` `1`, `O` `0`, and `rn` versus `m` must be separable at a glance. This is the core criterion — it directly decides whether you misread a variable name.

Ligatures: multi-character operators such as `=>`, `!=`, `>=` are merged into a single glyph. This is an optional preference, at the cost of having to be enabled explicitly in the editor and only existing in fonts that support it.

Chinese width: a Chinese character should be two Latin characters wide. In most Latin monospace fonts, Chinese is rendered by the system fallback and the width does not line up exactly, so tables and comments drift when the two are mixed. Strict alignment means picking a font that ships Chinese glyphs itself.

Nerd Font patching: terminal prompts (Oh My Posh, for instance) rely on private-use glyphs and render boxes without the patch.

Complete weights: at least Regular and Bold, or bold keywords in syntax highlighting fall back to synthetic bold with fuzzy edges.

No set of criteria beats looking at the glyphs. [programmingfonts.org](https://www.programmingfonts.org/) gathers common programming fonts in one place where you can switch previews, size, line height and theme[^1]; [Google Fonts](https://fonts.google.com/) covers open-source fonts more broadly, including the Noto and Source families, so you can preview online before deciding to download[^2].

## Common candidates

Consolas and Courier New ship with Windows but have neither ligatures nor Nerd Font icons. Cascadia Code has ligatures built in, though icons still need a separate patch. The Iosevka family is the most customisable, but by default it carries no Chinese, and after fallback the widths do not line up (see [Installing and Configuring Iosevka Nerd Font](iosevka-font-guide.md) for installation). Sarasa Gothic ships Chinese with matching widths, at the cost of rounder glyph shapes and few ligatures.

Maple Mono NF CN meets every criterion above at once: monospace, ligatures, Nerd Font icons built in, and the `CN` build carries Chinese glyphs with a strict 2:1 width ratio between Chinese and Latin. The price is size — about 20 MB per weight, roughly 330 MB across 16 weights, plus a one-off font cache cost on first load.

### For reading Chinese: monospace is not optimal

Every criterion above points at monospace, but monospace Chinese fonts carry an unavoidable cost: to keep indentation and tables aligned, a Chinese glyph has to occupy **2×** the Latin width. At the same point size, a line therefore holds far fewer Chinese characters. Glyph shape matters too: the Latin letters in monospace fonts are themselves wide, so a stretch of pure English also takes more horizontal room than in a proportional font.

When you do not want to be bound by that constraint, choose a proportional Chinese font. Noto Sans SC is the typical pick — it is Google's release name for [Source Han Sans](https://en.wikipedia.org/wiki/Source_Han_Sans), designed jointly by Adobe and Google: one design under two release names, and the Simplified Chinese subset is called Noto Sans SC on Google Fonts[^2].

Measured Han-to-Latin width ratio (width of one Han character ÷ width of `m`):

| Font             | CJK/Latin ratio | Glyph character    | Suits                |
| :--------------- | ------------: | :----------------- | :------------------- |
| Noto Serif SC    |          1.04 | Serif              | Paper-like reading   |
| Microsoft YaHei  |          1.07 | Sans, ships with Windows | General reading |
| Noto Sans SC     |          1.13 | Sans               | On-screen reading, mixed CJK/Latin |
| LXGW WenKai Mono |          2.00 | Kai (brush-style)  | Comfortable over long text, but not space-efficient |
| Maple Mono NF CN |          2.00 | Monospace, with ligatures | Code alignment  |

The last two rows are both monospace with a 2.00 ratio, and **switching to them does not raise information density** — only the look of the glyphs differs: LXGW WenKai has a Kai skeleton while Maple Mono is a geometric sans with ligatures. What wins on density is the three proportional rows.

A proportional font fits roughly 40% more Chinese characters per line, at the cost of indentation, tables and code columns all going crooked, plus no ligatures. My own preference is **monospace for code, proportional for long Chinese prose**: in VS Code a profile's `[markdown]` block can override the font on its own, so only Markdown goes proportional and other language files are untouched. Keep the terminal on the same monospace as the code — misaligned Chinese in a terminal does not get in the way.

If you only need a Latin environment, `Maple Mono NF` (without `CN`) is the same font's Latin build, and a much smaller file.

## Installing with Scoop

Scoop is a command-line package manager for Windows. Installing a font through it is less fuss than downloading and unzipping by hand, and uninstalling also cleans up the registry entries. Install Scoop first:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
```

The official nerd-fonts bucket may fail to connect from a network in China:

```text
ERROR 'https://github.com/matthewjberger/scoop-nerd-fonts' doesn't look like a valid git repository
fatal: unable to access '...': Recv failure: Connection was reset
```

Switch to a domestic mirror bucket, then install the font:

```powershell
scoop bucket add cn https://gh-proxy.org/https://github.com/lvyuemeng/scoop-cn
scoop install Maple-Mono-NF-CN
```

## Confirming the font really installed

Scoop installs fonts per **current user** by default (supported since Windows 10 1809), so the files land in `%LOCALAPPDATA%\Microsoft\Windows\Fonts\` and the registry entries go under **HKCU** rather than the system-wide `HKLM`. Checking only `HKLM` returns nothing and leaves you thinking the install failed:

```powershell
$keys = 'HKLM:', 'HKCU:' | ForEach-Object { "$_`\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Fonts" }
foreach ($k in $keys) {
    if (Test-Path $k) {
        (Get-ItemProperty $k).PSObject.Properties |
            Where-Object { $_.Name -like '*Maple*' } |
            Select-Object -ExpandProperty Name
    }
}
```

Sixteen lines of output (one per weight) mean the registration worked. Both roots have to be checked because a machine-wide install (`scoop install -g`) writes `HKLM` while a per-user install writes `HKCU`.

Note that `Where-Object { $_ -match 'Maple' }` **does not work** here: `Get-ItemProperty` returns a single object, and handing that to `-match` does not compare property names one by one. You have to expand `.PSObject.Properties` explicitly and filter on `Name`.

## Getting the family name right

**A font file name and a font family name are two different things**, and the config takes the family name. A wrong value raises no error — the editor silently falls back to the next available font in the list, which shows up as "I set it and nothing changed".

Taking the font installed on this machine, the mapping from files to the real family name is:

| File name                        | Real family name   |
| :------------------------------- | :----------------- |
| `MapleMono-NF-CN-Regular.ttf`    | `Maple Mono NF CN` |
| `MapleMono-NF-CN-Bold.ttf`       | `Maple Mono NF CN` |
| `MapleMono-NF-CN-Italic.ttf`     | `Maple Mono NF CN` |
| `MapleMono-NF-CN-ExtraLight.ttf` | `Maple Mono NF CN` |

Weight and italic are not part of the family name; settings such as `editor.fontWeight` select them, which is why 16 files map to a single family name. By the same token, `Maple Mono NF` (one `CN` short) is not a valid name.

The reliable way to confirm the family name is to have GDI resolve it once and see whether it comes back unchanged. A different name back means a fallback happened:

```powershell
Add-Type -AssemblyName System.Drawing
(New-Object System.Drawing.Text.InstalledFontCollection).Families |
    Where-Object { $_.Name -match 'Maple' } |
    ForEach-Object { $_.Name }
```

Whatever name appears in the output is what you can paste into the config. Swap `Maple` for `Iosevka`, `Sarasa` or another keyword and the same method works for any font.

## Configuring VS Code

Press `Ctrl + ,` to open settings and change both font entries to the family name plus `monospace` as a fallback:

| Setting                            | Value                           |
| :--------------------------------- | :------------------------------ |
| Editor: Font Family                | `'Maple Mono NF CN', monospace` |
| Terminal › Integrated: Font Family | `'Maple Mono NF CN', monospace` |

Keep only the target font plus `monospace`; do not list Consolas and Courier New as well. The longer the fallback list, the harder a wrong font name is to notice — it quietly drops to the second entry and looks like the configuration took effect.

Ligatures have to be enabled separately in the editor. VS Code does not enable them by default, so this is an explicit setting[^3].

```jsonc
"editor.fontLigatures": true,
```

Some fonts compile ligatures into the glyphs (Maple Mono sets `ligature: true` in its `config.json`), so a few ligatures appear even with the option off — but relying on default behaviour is less dependable than turning it on.

### Where to change things when you have several profiles

VS Code's named profiles (Python, Java, Markdown and so on) **do not inherit the Default configuration**, so changing the font only in Default stops applying the moment you switch profile. Retelling each profile is easy to slip up on, which is what `workbench.settings.applyToAllProfiles` is for — it **forces the settings listed in Default onto every profile**[^4].

```jsonc
"workbench.settings.applyToAllProfiles": [
  "editor.fontFamily",
  "terminal.integrated.fontFamily"
],
```

That list is double-edged. While it contains `editor.fontFamily`, **no profile can have its own editor font**: set Noto Sans SC in Default and even a profile whose `settings.json` says Maple Mono shows Noto Sans SC after switching. It looks like "one profile changed its font and it has no effect at all", easily mistaken for unsaved settings or a profile that did not apply.

To give profiles different fonts, remove `editor.fontFamily` from the list and keep only the terminal font:

```jsonc
"workbench.settings.applyToAllProfiles": [
  "terminal.integrated.fontFamily"
],
```

After that the division of labour is free: Default and the code profiles use `'Maple Mono NF CN', monospace`, and the Markdown profile overrides it in its own `[markdown]` block with `'Noto Sans SC', monospace`:

```jsonc
// settings.json of the Markdown profile
"[markdown]": {
  "editor.fontFamily": "'Noto Sans SC', monospace"
},
```

Markdown documents then go proportional for maximum information density, while every other language file and the terminal keep monospace alignment. The terminal font stays in `applyToAllProfiles` and stays monospace — a terminal wants column alignment, not a proportional Chinese font.

`applyToAllProfiles` only affects settings with **exactly the same key name**. `[markdown].editor.fontFamily` is a separate key in the `[markdown]` scope, not `editor.fontFamily`, so the list does not control it and a single profile can override it freely.

## Configuring Windows Terminal

`Ctrl + ,` → select PowerShell on the left → Appearance → Font face, and enter `Maple Mono NF CN`.

Windows Terminal's `profiles.defaults` also affects other profiles (cmd, Git Bash and so on). Change only the PowerShell entry and other tabs keep the old font, so set the global default in `defaults.font.face` as needed.

## Verifying the font is in effect

What you verify after changing the config is which font actually renders, not what the settings say. The most direct method is a probe file that exposes the glyph characteristics:

```text
-> => != >= <= === :: www
Illl1 O0 rn m
中文宽度测试：中文 ab 中文 abc 等宽对齐
```

Open it in the editor and check two things: whether the ligatures merge into single glyphs (`=>` taking the form of `⇒`), and whether Chinese characters are exactly two Latin characters wide. If both hold, the target font is active; if `->` is two separate characters and the Chinese width is not 2:1, the config fell back to a different font — go back and cross-check the family name with the `InstalledFontCollection` method above.

Running an Oh My Posh preview confirms the icons:

```powershell
oh-my-posh init pwsh --config "$env:POSH_THEMES_PATH\jandedobbeleer.omp.json" --preview
```

Once the Git branch and folder icons display correctly with no boxes, the font configuration is done.

## Conclusion

The time you can save at the selection stage is limited — once monospace, distinguishability and Chinese width have filtered the field, the remaining candidates differ only in how the glyphs look. The stage that really wastes time comes after installation: a wrong family name throws no error, the font silently falls back, and it looks exactly like "the setting had no effect".

So print the real family names with `InstalledFontCollection` once after installing and then fill in the settings; that step is far cheaper than trying fonts one by one. With multiple profiles, put `terminal.integrated.fontFamily` into `applyToAllProfiles` too, or every named profile has to be synced separately.

[^1]: [Programming Fonts · Test Drive](https://www.programmingfonts.org/)
[^2]: [Google Fonts](https://fonts.google.com/)
[^3]: [VS Code docs · editor.fontLigatures](https://code.visualstudio.com/docs/getstarted/settings)
[^4]: [VS Code docs · workbench.settings.applyToAllProfiles](https://code.visualstudio.com/docs/configure/settings#_settings-precedence)
