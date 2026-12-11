---
title: Installing and Configuring Iosevka Nerd Font
slug: iosevka-font-guide
date: 2025-08-09T14:30:00+08:00
description: Download and install Iosevka Nerd Font on Windows, confirm its real family name, configure VS Code and Windows Terminal, fix broken glyphs in the terminal and turn on ligatures.
tags:
  - iosevka
  - font
  - nerd-font
  - vscode
categories:
  - devtool
---

Iosevka is one of the few programming fonts whose glyphs you can customise yourself, and the Nerd Font build fills in the terminal icons. Installing it on Windows from the official Nerd Fonts release is straightforward; the part worth care is one easily missed step: this font's family name is not what you expect, and the wrong value silently falls back. For the general approach to choosing a font, see [Choosing a Programming Font: From Monospace to Maple Mono](programming-font-choosing.md).

## Which two files to pick

Nerd Fonts ships Iosevka in two archives with different purposes:

| Purpose         | Font file                             | Characteristics                    |
| :-------------- | :------------------------------------ | ---------------------------------- |
| VS Code code area | `IosevkaNerdFontMono-SemiBold.ttf` | `Iosevka` is aimed at code areas   |
| Terminal (pwsh) | `IosevkaTermNerdFontMono-Regular.ttf` | `IosevkaTerm` is aimed at terminals, with slightly tighter glyphs |

Both carry the `Mono` suffix, so icons take a single character cell and terminal alignment stays intact.

## Uninstalling the old version

An old Iosevka living alongside the Nerd Font build leaves duplicate names in the font list. Run PowerShell as administrator:

```powershell
$files = 'SGr-IosevkaTerm-Regular.ttc', 'SGr-Iosevka-SemiBold.ttc'
foreach ($f in $files) { Remove-Item "$env:SystemRoot\Fonts\$f" -Force -ErrorAction SilentlyContinue }

$regPath = 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Fonts'
@('SGr Iosevka Term (TrueType)', 'SGr Iosevka SemiBold (TrueType)') | ForEach-Object {
    Remove-ItemProperty $regPath -Name $_ -Force -ErrorAction SilentlyContinue
}
```

## Downloading and installing

```powershell
cd 'D:\Downloads'
Invoke-WebRequest -Uri 'https://github.com/ryanoasis/nerd-fonts/releases/download/v3.4.0/IosevkaTerm.zip' -OutFile 'IosevkaTerm-NF.zip'
Invoke-WebRequest -Uri 'https://github.com/ryanoasis/nerd-fonts/releases/download/v3.4.0/Iosevka.zip' -OutFile 'Iosevka-NF.zip'

Expand-Archive 'IosevkaTerm-NF.zip' -Force
Expand-Archive 'Iosevka-NF.zip' -Force

@(
    '.\IosevkaTerm\IosevkaTermNerdFontMono-Regular.ttf'
    '.\Iosevka\IosevkaNerdFontMono-SemiBold.ttf'
) | ForEach-Object { Start-Process $_ -Verb InstallFont }
```

The `InstallFont` verb brings up the system install confirmation; approve each one. Once installed, the font files land in `%LOCALAPPDATA%\Microsoft\Windows\Fonts\` and the registry entries go under **HKCU**, not the system-wide `HKLM` — so check the right root when verifying:

```powershell
$keys = 'HKLM:', 'HKCU:' | ForEach-Object { "$_`\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Fonts" }
foreach ($k in $keys) {
    if (Test-Path $k) {
        (Get-ItemProperty $k).PSObject.Properties |
            Where-Object { $_.Name -like '*Iosevka*' } |
            Select-Object -ExpandProperty Name
    }
}
```

A per-user install writes only to `HKCU`; only a machine-wide install writes to `HKLM`. Checking a single root easily misleads you into thinking the install failed. Another form that does not work is `Where-Object { $_ -match 'Iosevka' }`: `Get-ItemProperty` returns a single object, `-match` does not compare property names one by one, and you must expand `.PSObject.Properties` and filter on `Name`.

## Confirming the real family name first

**This step is not optional.** Nerd Fonts font names carry both nameID 1 (the family name, the value applications actually match on) and nameID 16 (the designer's long name). The two differ, and the config must use nameID 1.

Reading them with `fontTools` shows the difference at once:

```python
from fontTools.ttLib import TTFont

f = TTFont(r"C:\Users\me\AppData\Local\Microsoft\Windows\Fonts\IosevkaTermNerdFontMono-Regular.ttf", lazy=True)
for rec in f["name"].names:
    if rec.platformID == 3 and rec.nameID in (1, 16):
        print(rec.nameID, rec.toUnicode())
```

The actual output for the two files on this machine:

```text
1  IosevkaTerm NFM
16 IosevkaTerm Nerd Font Mono
1  Iosevka NFM SemiBold
16 Iosevka Nerd Font Mono
```

nameID 1 is the value that works in the config, namely **`IosevkaTerm NFM`** and **`Iosevka NFM SemiBold`**. Writing the nameID 16 form `Iosevka Nerd Font Mono` gets treated as a font that does not exist and falls straight back to Courier New.

Without `fontTools` installed, you can list the available family names through the system API, and the output is exactly what you can type into the settings:

```powershell
Add-Type -AssemblyName System.Drawing
(New-Object System.Drawing.Text.InstalledFontCollection).Families |
    Where-Object { $_.Name -match 'Iosevka' } |
    ForEach-Object { $_.Name }
```

`NFM` is short for Nerd Font Mono. Different sources and different Iosevka builds may report different family names, so do not copy a name out of any tutorial — print it once with the method above and use that.

## Configuring VS Code

Press `Ctrl + ,` to open settings; all three items need changing:

| Setting                             | Value                               |
| :---------------------------------- | :---------------------------------- |
| Editor: Font Family                 | `'Iosevka NFM SemiBold', monospace` |
| Terminal › Integrated: Font Family  | `'IosevkaTerm NFM', monospace`      |
| Editor: Font Ligatures              | Check it on[^1]                     |

Keep only the target font plus `monospace`; do not list Consolas and Courier New as well — the longer the fallback list, the harder a wrong family name is to spot, and the editor quietly drops to the second entry.

If you use several VS Code profiles, note that a named profile **does not inherit the Default configuration**. Declaring these two settings in Default's `settings.json` makes them apply to every profile and saves you syncing each one:

```jsonc
"workbench.settings.applyToAllProfiles": [
  "editor.fontFamily",
  "terminal.integrated.fontFamily"
],
```

`terminal.integrated.fontFamily` is not in that list by default, and leaving it out gives you a working editor font while the integrated terminal keeps the old one.

## Configuring Windows Terminal

`Ctrl + ,` → select PowerShell on the left → Appearance → Font face, and enter `IosevkaTerm NFM`.

Windows Terminal's `profiles.defaults` affects every profile (cmd, Git Bash and so on). Changing only the PowerShell entry leaves other tabs on the old font, so set the global value in `defaults.font.face`.

## Verifying

After changing the config, verify what actually renders rather than what the settings say. Build a probe file that exposes the glyph characteristics:

```text
-> => != >= <= === :: www
Illl1 O0 rn m
中文宽度测试：中文 ab 中文 abc 等宽对齐
```

If the ligatures collapse into single symbols and the Chinese characters are exactly two English characters wide, the target font is in effect. Iosevka is a pure Latin monospace font, so Chinese falls back to the system Chinese font (Microsoft YaHei, for instance) and its width is not strictly 2× the Latin width — that is an inherent limitation, and strict CJK-Latin alignment means switching to a font that carries Chinese glyphs itself.

Then run an Oh My Posh preview to confirm the icons:

```powershell
oh-my-posh init pwsh --config "$env:POSH_THEMES_PATH\jandedobbeleer.omp.json" --preview
```

The right result is a Git branch showing ` main`, icons for directories, and no replacement boxes.

## Glossary

| Abbreviation | Meaning             | Example               |
| :----------- | :------------------ | :-------------------- |
| `mono`       | Monospace           | `IosevkaNerdFontMono` |
| `sans`       | Sans serif          | `Sarasa Gothic`       |
| `gothic`     | Sans serif (Japanese usage) | Sarasa Gothic |
| `SC`         | Simplified Chinese  | `Sarasa Term SC`      |
| `TC`         | Traditional Chinese | `Sarasa Term TC`      |
| `J`          | Japanese            | `Sarasa Gothic J`     |
| `NFM`        | Nerd Font Mono      | `IosevkaTerm NFM`     |
| `ligature`   | Ligature            | `=>` → `⇒`           |

## Conclusion

Installing Iosevka is just unzip plus `InstallFont`; the real pitfall is the family name. nameID 1 differs from nameID 16 and only the former works, so a wrong value falls back silently. Print the available family names once after installing, then fill in the settings — that saves a whole round of hunting for "I configured it and nothing changed".

[^1]: [VS Code docs · editor.fontLigatures](https://code.visualstudio.com/docs/getstarted/settings)
