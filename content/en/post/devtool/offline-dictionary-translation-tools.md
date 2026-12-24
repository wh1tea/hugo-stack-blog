---
title: Offline Dictionary and Local Translation Tools from Easydict to GoldenDict-ng
slug: offline-dictionary-translation-tools
date: 2026-12-24T21:45:00+08:00
description: Compare Easydict, TransIME, Mindivy, GoldenDict-ng and Argos Translate, see which features need the internet, set up GoldenDict-ng with ECDICT and CC-CEDICT, and fix the garbled ECDICT MDX filename.
tags:
  - dictionary
  - translation
  - goldendict
  - software
  - offline
categories:
  - devtool
---

Looking up a word and translating a whole sentence are different jobs: lookup relies on a dictionary index, while sentence translation often relies on local neural machine translation (NMT) or a cloud API. This guide first compares four desktop tools by role, then covers a few fully offline or selection-based options, and finally gives the fastest GoldenDict-ng setup for offline lookup plus a troubleshooting note for a garbled ECDICT MDX filename.

## Comparing the Four Main Tools

| Aspect | Easydict | TransIME | Mindivy | GoldenDict-ng |
| :--- | :--- | :--- | :--- | :--- |
| Core role | Aggregates selection translation, OCR and AI translation | Native Chinese-to-English sentence translation input method | AI-first close-reading notebook and word-card tool | Professional multi-format offline dictionary browser |
| Platforms | macOS, Windows | Windows 10/11 (64-bit) | Windows 10/11 | Windows, macOS, Linux |
| Local dictionaries | Can import MDict (`.mdx`) | Built-in offline neural translation model | Built-in Wiktionary; ECDICT can be added | MDX, StarDict, DSL, BGL, Zim and more |
| Translation / AI | 18–20+ translation sources plus local or cloud LLM | Local offline NMT for whole sentences | One-click AI explanation, full-text summaries and classification | Primarily a dictionary; can use HTTP endpoints or web pages |
| Memory / review | No built-in review system | No built-in review system | Built-in SM2 spaced repetition | Anki integration for card creation |
| Open source | Open source (macOS and Windows port) | Open source under MIT | Distributed via Microsoft Store (local SQLCipher-encrypted database) | Open source under GPLv3+ |

One-line picks: Easydict for everyday all-round translation, TransIME when typing Chinese straight into English, Mindivy for close English reading with review, and GoldenDict-ng when you need to mount many large offline dictionaries.

### Easydict (the most balanced desktop translation hub)

The original is for macOS, while the Windows port Easydict for Windows is built on .NET and WinUI 3.

- Strengths: brings selection popups, screenshot OCR, grammar correction, bilingual translation of long documents (PDF, plain text, Markdown), and more than a dozen to over 20 services including Google, DeepL, OpenAI, Gemini, DeepSeek and Ollama into one interface. It can also import offline `.mdx` dictionaries.
- Weaknesses: oriented toward instant "look it up and move on" translation, with no built-in vocabulary book or spaced-repetition scheduling.

### TransIME (translation built into the input method)

The open-source project [zkai243/TransIME](https://github.com/zkai243/TransIME) on GitHub is written in C++20, .NET 8 and Python under the MIT license.

- Strengths: a different output direction—as you type, it uses local offline neural machine translation (NMT) to turn a whole Chinese sentence directly into English in the input method, and it also provides global bidirectional selection translation. Useful for writing English emails, chatting or filing issues with fewer window switches.
- Weaknesses: the project is very new (v0.1.0 was just released in December 2026) and supports only 64-bit Windows 10/11. Users have reported early compatibility crashes when typing in some browser address bars.

### Mindivy (for close reading and knowledge capture)

Mindivy, distributed through the Microsoft Store, lets you open English documents and look up words while reading; data is stored in a local SQLCipher-encrypted database.

- Strengths: selecting an unfamiliar word pops up an explanation card with phonetics, definitions and frequency or exam tags, automatically linked to the passage. It includes English Wiktionary, can add ECDICT and other open-source dictionary packs, generates Chinese or English summaries and classifications in one click, and schedules review with the SM2 algorithm.
- Weaknesses: the workflow revolves around reading documents inside Mindivy, unlike Easydict or TransIME, which focus on a global hotkey across any application or on typing output directly.

### GoldenDict-ng (the destination for large offline dictionaries)

The modern maintained fork [xiaoyifang/goldendict-ng](https://github.com/xiaoyifang/goldendict-ng) of the original GoldenDict runs on Qt6 and a WebEngine core.

- Strengths: the broadest dictionary format support—MDict `.mdx` / `.mdd`, StarDict, ABBYY Lingvo `.dsl`, Babylon `.bgl`, Zim, Slob, audio packs and more. It supports dictionary collections over 4 GB, Xapian full-text search, Hunspell lemmatization, traditional/simplified/Japanese kanji variant conversion, and Anki integration.
- Weaknesses: relatively high setup effort because you have to source and organize dictionary files yourself. At its core it is a dictionary look-up tool, not a whole-paragraph machine translator or AI rewriter.

## Connectivity Boundaries: What Still Works Offline

None of the four forces a cloud account, but their default dependence on the internet differs:

| Tool | Can the core run offline? | Parts that need the internet and offline alternatives |
| :--- | :--- | :--- |
| Easydict | Most internet-dependent by default, but can switch local | Default Google, DeepL, Bing, OpenAI, Gemini, DeepSeek and other (more than a dozen to 20+) services use the internet or cloud APIs. Manually import `.mdx` offline dictionaries, or switch the AI backend to a locally running Ollama, to look up words and translate offline |
| TransIME | Core is fully offline | Only the initial installer download and later dictionary or model updates need the internet; its main Chinese-to-English whole-sentence translation runs local NMT inference |
| Mindivy | Lookup and review are offline | Built-in English Wiktionary plus ECDICT provides phonetics, definitions, frequency tags and SM2 spaced repetition locally; one-click AI contextual explanation via a cloud LLM, full-text Chinese/English summaries and automatic classification need the internet |
| GoldenDict-ng | Core is fully offline | With local dictionary and audio packs mounted, lookup, full-text search and pronunciation work offline; network requests occur only when you enable online web dictionaries, online TTS or external HTTP translation APIs |

## Additional Offline Translation and Selection Tools

### Translating Whole Sentences Without a Connection

- [Argos Translate](https://github.com/argosopentech/argos-translate): an open-source offline neural machine translation library based on OpenNMT and CTranslate2, dual-licensed MIT / CC0. Download a `.argosmodel` pack for each language direction from `argosopentech/argos-translate` for local inference. It uses CPU by default; set the environment variable `ARGOS_DEVICE_TYPE=cuda` or `auto` to enable GPU acceleration. Besides the CLI and Python API, you can install a standalone desktop GUI with `pip install argostranslategui`.
- TransLamp: a free local translation app on the Microsoft Store (about 359 MB, no account and no ads) that bundles Argos / OPUS-MT models, runs purely on local CPU inference and never uploads your text. It ships with English and Traditional Chinese translation packs out of the box and supports importing `.tlpack` packs. Long-text translation preserves paragraph order, indentation and line breaks, and it shows quality hints around numbers, units and code identifiers.
- translateLocally: a privacy-focused desktop neural machine translation tool with prebuilt binaries for Windows, macOS and Linux, plus extensions for Chromium-based Chrome and Edge as well as Firefox, bringing offline translation to web browsing.

### Selection, OCR and Local Workflows

- [STranslate](https://github.com/STranslate/STranslate): an MIT open-source selection and OCR tool built on WPF (v2.0.12). It runs in portable mode without installation, offers a plugin marketplace for translation and OCR plugins, and adds details such as UI Automation-first word capture, sensitive log redaction, pre-translation text replacement rules and standalone pinned screenshots.
- [SlangBit](https://github.com/MemmolaLabs/slangbit): a small Windows local AI translation utility that avoids cloud APIs, subscriptions and logins, and runs on models already installed on your machine. Select and copy text, press `Alt + Z`, and the result is inserted straight back into the application you are editing—like TransIME, it aims to cut down on window switching.

## Choosing a Combination by Scenario

| Scenario | Recommended combination |
| :--- | :--- |
| Lightweight word lookup plus multi-source AI comparison | Easydict with one or two frequently used `.mdx` dictionaries |
| Deep work with authoritative English-English or bilingual dictionaries | GoldenDict-ng, with Anki for retention cards |
| Intensive English reading with automatic review | Mindivy with ECDICT, saving manual note-taking and context linking |
| High-frequency English typing | Try TransIME, testing the portable build first for compatibility with your usual software |
| Fully offline translation of whole paragraphs while keeping code indentation | TransLamp out of the box, or Argos Translate (more flexible, with a CUDA option) |
| Windows global selection plus screenshot OCR | STranslate, optionally paired with local model endpoints you already run |
| Writing English messages or editing documents with copy-and-replace | SlangBit with its hotkey, less likely to clash with browser address bars than installing a full input method |

## Why GoldenDict-ng Is the Fastest for Offline Lookup

If your main need is fast offline word lookup, choose GoldenDict-ng. Looking up a word and running a neural translation model on a whole sentence are not the same task: TransIME spends compute on local inference for each sentence, while GoldenDict-ng reads already-indexed local dictionary files directly and shows results almost instantly.

- Fastest lookup mechanism: index-based local dictionary reads with no neural inference and no waiting on network timeouts.
- Definitions are not distorted by sentence translation: dictionaries give part of speech, phonetics, common senses, fixed collocations and inflections (built-in Hunspell lemmatization resolves inflected forms such as `fasted` and `running` to their base forms), which is far more accurate than a whole-sentence translation model.
- Fewer dictionaries is faster: mount only one or two lightweight dictionaries (for example ECDICT's MDX or StarDict build plus a common English-Chinese bilingual dictionary), and the Scan Popup appears with practically no delay.

Why not the other three first: although Easydict can import `.mdx`, if you forget to disable the default online translation sources, offline lookups wait for API timeouts or errors. Mindivy is also fast with its built-in Wiktionary or ECDICT, but its interaction revolves around reading documents inside the app. TransIME's strength is whole-sentence Chinese-to-English translation while typing; local NMT inference is slower than reading a local dictionary index, and it does not provide full dictionary entries.

## Configuring GoldenDict-ng with ECDICT and CC-CEDICT

### Downloading the Two Core Dictionaries

- English-to-Chinese ECDICT: in the Releases of [skywind3000/ECDICT](https://github.com/skywind3000/ECDICT), prefer `ecdict-stardict-28.zip` (lightweight plain-text StarDict format with phonetics and the fastest lookup); if you prefer a styled layout, choose `ecdict-mdx-28.zip` (MDX format with phonetics). When you need broader coverage, switch to the larger [skywind3000/ECDICT-ultimate](https://github.com/skywind3000/ECDICT-ultimate) Releases: `ecdict-ultimate-stardict.zip` (99.9 MB) or `ecdict-ultimate-mdx.zip` (133 MB).
- Chinese-to-English CC-CEDICT: download the StarDict archive from the Releases of [scillidan/share_cc-cedict](https://github.com/scillidan/share_cc-cedict), or `cedict.zip` (6.7 MB) from the Releases of [liamsaliba/cc-cedict-stardict](https://github.com/liamsaliba/cc-cedict-stardict). Both traditional and simplified Chinese lookups work (GoldenDict-ng supports variant matching) and entries give pinyin and English definitions.

Both are open source and free, plain text and extremely fast to index, without bulky images or audio. Together they take well under a few dozen MB, and once indexed the response is almost instant.

### Importing and Turning Off Online Sources

1. Create a fixed folder (for example `D:\Dicts`) and make `en-zh` and `zh-en` subfolders inside it. Fully extract the two archives into their respective subfolders and make sure you can see `.ifo` / `.idx` / `.dict.dz` or `.mdx` files; do not drop `.zip` files in directly.
2. In GoldenDict-ng press `F3` (or follow Edit -> Dictionaries from the prompt), switch to Sources -> Files, click Add to add `D:\Dicts`, and check Recursive to scan subfolders.
3. Go to the Sources -> Websites and Wikipedia tabs and clear all the default online dictionaries, so offline lookups do not send requests and wait for timeouts.
4. Click Rescan now and wait for the first index build to finish (these two dictionaries are small and scan in seconds), then click OK to save.
5. To look up English-Chinese and Chinese-English separately, switch to the Groups tab in the same window, create `英中` and `中英` groups and drag each dictionary into its group. For everyday mixed bidirectional lookup, stay in the default All group.

## Garbled ECDICT MDX Filename in the Zip Archive

### Symptom and Cause

After extracting `ecdict-mdx-28.zip` in `D:\Resources\GitHub\ECDICT`, the filename shows up as garbled text:

```text
����Ӣ���ֵ���ǿ��.mdx
```

The cause is that the zip was packed on Chinese Windows: entry filenames were stored using GBK encoding without setting the UTF-8 flag (ZIP general purpose bit 11, `0x0800`). Extraction tools interpret those GBK bytes as UTF-8, so the filename turns into mojibake; the file contents are not damaged.

Reading the raw filename bytes from the zip local file header:

```text
BC-F2-C3-F7-D3-A2-BA-BA-D7-D6-B5-E4-D4-F6-C7-BF-B0-E6-2E-6D-64-78
```

Decoded as GBK / GB18030, they give the correct filename:

```text
简明英汉字典增强版.mdx
```

### Fixing the Extracted File

Rename the garbled file to `简明英汉字典增强版.mdx` and verify its integrity:

- CRC32 matches the value recorded in the archive: `2DBB7521`
- File size: `97,786,525` bytes
- The header is standard MDX v2 (`Dictionary Generated By Engine V2.0`) and the header attributes include `Encoding="UTF-8"` and `Title="简明英汉字典增强版"`

### Repacking with a UTF-8 Filename

The MDX file itself does not need a UTF-8 flag set—its header already declares `Encoding="UTF-8"`. It is the zip entry that needs the UTF-8 flag. The original filename is 22 bytes in GBK, while the same filename is 31 bytes in UTF-8. Because the length differs, you cannot simply flip the flag; repack with the UTF-8 filename.

Method 1: 7-Zip automatically stores non-ASCII filenames as UTF-8 and sets `0x0800`:

```powershell
cd D:\Resources\GitHub\ECDICT
7z a -tzip ecdict-mdx-28-utf8.zip "简明英汉字典增强版.mdx"
```

Method 2: rewrite the zip with PowerShell and .NET:

```powershell
Add-Type -AssemblyName System.IO.Compression
Add-Type -AssemblyName System.IO.Compression.FileSystem

$src = 'D:\Resources\GitHub\ECDICT\简明英汉字典增强版.mdx'
$dst = 'D:\Resources\GitHub\ECDICT\ecdict-mdx-28-utf8.zip'

$zip = [System.IO.Compression.ZipFile]::Open($dst, 'Create')
[System.IO.Compression.ZipFileExtensions]::CreateEntryFromFile($zip, $src, '简明英汉字典增强版.mdx', 'Optimal') | Out-Null
$zip.Dispose()
```

Method 3: Python:

```python
import zipfile

with zipfile.ZipFile("ecdict-mdx-28.zip") as zin, \
     zipfile.ZipFile("ecdict-mdx-28-utf8.zip", "w", zipfile.ZIP_DEFLATED) as zout:
    for info in zin.infolist():
        data = zin.read(info)
        new = zipfile.ZipInfo("简明英汉字典增强版.mdx")
        new.flag_bits |= 0x800          # UTF-8 flag
        new.compress_type = zipfile.ZIP_DEFLATED
        zout.writestr(new, data)
```

Verify the flag took effect:

```powershell
$zip = [System.IO.Compression.ZipFile]::OpenRead('D:\Resources\GitHub\ECDICT\ecdict-mdx-28-utf8.zip')
$zip.Entries[0].FullName      # should show 简明英汉字典增强版.mdx
$zip.Dispose()
```

You cannot just patch the filename and set the flag inside the old zip: changing the filename length shifts offsets in both the local file headers and the central directory, so repacking is the safest route. If the definitions still appear garbled after renaming the file and importing it into GoldenDict-ng, the problem lies on the software's decoding side and needs to be investigated in that specific application.
