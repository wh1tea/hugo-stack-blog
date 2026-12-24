---
title: 离线词典与本地翻译工具选型：从 Easydict 到 GoldenDict-ng
slug: offline-dictionary-translation-tools
date: 2026-12-24T21:45:00+08:00
description: 对比 Easydict、TransIME、Mindivy、GoldenDict-ng 与 Argos Translate 等工具，说明各自的断网边界，整理 GoldenDict-ng 挂载 ECDICT / CC-CEDICT 的步骤，并附 ECDICT MDX 压缩包文件名乱码的原因与修复。
tags:
  - dictionary
  - translation
  - goldendict
  - software
  - offline
categories:
  - devtool
---

查单词和翻译整句不是一回事：前者靠词典索引，后者常靠本地神经机器翻译（NMT）或云端 API。下面先按定位对比四款桌面工具，再补充几款纯离线或划词类选择，最后给出断网查词最快的 GoldenDict-ng 配置和 ECDICT MDX 文件名乱码的排查。

## 四款主力工具对比

| 对比维度 | Easydict | TransIME | Mindivy | GoldenDict-ng |
| :--- | :--- | :--- | :--- | :--- |
| 核心定位 | 聚合划词、OCR 与 AI 翻译 | 原生中文整句译英输入法 | AI 原生精读笔记本与词卡工具 | 专业本地多格式词典浏览器 |
| 平台支持 | macOS、Windows | Windows 10/11（64 位） | Windows 10/11 | Windows、macOS、Linux |
| 本地词库 | 支持导入 MDict（`.mdx`） | 内置离线神经翻译模型 | 内置 Wiktionary，可装 ECDICT | MDX、StarDict、DSL、BGL、Zim 等 |
| 翻译 / AI | 18–20+ 翻译源与本地 / 云端 LLM | 本地离线 NMT 整句翻译 | 一键 AI 解释、全文摘要与分类 | 主打词典，可配 HTTP 接口 / 网页 |
| 记忆 / 复习 | 无内置复习系统 | 无内置复习系统 | 内置 SM2 间隔重复提醒 | 支持联动 Anki 制卡 |
| 开源情况 | 开源（macOS 及 Win 移植版） | MIT 协议开源 | 微软商店分发（本地 SQLCipher 加密） | GPLv3+ 开源 |

一句话选型：日常综合翻译选 Easydict，打字直接中译英选 TransIME，精读英文文章加复习选 Mindivy，重度挂载多本离线大词典选 GoldenDict-ng。

### Easydict（最均衡的桌面翻译中枢）

原版面向 macOS，Windows 端有基于 .NET 和 WinUI 3 的移植版 Easydict for Windows。

- 强项：把划词弹窗、截图 OCR、语法纠错、长文档（PDF、纯文本、Markdown）双语翻译，以及 Google、DeepL、OpenAI、Gemini、DeepSeek、Ollama 等十余到二十余种服务收在一个界面里，同时能导入 `.mdx` 离线词典。
- 短板：偏向「查完即走」的即时翻译，没有内置生词本或间隔复习调度。

### TransIME（把翻译塞进输入法）

托管在 GitHub 的开源项目 [zkai243/TransIME](https://github.com/zkai243/TransIME)，用 C++20、.NET 8 和 Python 开发，MIT 协议。

- 强项：输出方向不同——打字时直接用本地离线神经翻译（NMT）把中文整句译成英文上屏，同时带全局双向划词翻译，适合写英文邮件、聊天或提 Issue 时少切窗口。
- 短板：项目很新（2026 年 12 月刚发布 v0.1.0），只支持 64 位 Windows 10/11，社区反馈过在部分浏览器地址栏输入时闪退的早期兼容问题。

### Mindivy（面向精读与知识沉淀）

微软商店分发的 Mindivy 在软件内打开英文文档边读边查，数据存在本地 SQLCipher 加密数据库。

- 强项：划选陌生单词即可弹出带音标、释义与词频 / 考试标签的解释卡片，自动关联原文；内置英文 Wiktionary，可加装 ECDICT 等开源词包；一键生成中 / 英文摘要与分类；用 SM2 算法安排复习。
- 短板：工作流围绕「把文档放进 Mindivy 里读」展开，不像 Easydict 或 TransIME 那样主打跨任意软件的全局快捷键翻译或打字上屏。

### GoldenDict-ng（离线大词库的终点站）

原版 GoldenDict 的现代维护分支 [xiaoyifang/goldendict-ng](https://github.com/xiaoyifang/goldendict-ng)，升级到了 Qt6 和 WebEngine 内核。

- 强项：词典格式兼容性最强——MDict `.mdx` / `.mdd`、StarDict、ABBYY Lingvo `.dsl`、Babylon `.bgl`、Zim、Slob、音频包等；支持超过 4GB 的超大词库、Xapian 全文检索、Hunspell 词形还原、繁简日汉字变体转换以及 Anki 联动。
- 短板：配置门槛相对最高，需要自己准备和整理词典文件；本质是词典查询器，不主打整段机器翻译或 AI 对话改写。

## 联网边界：断网时还能用什么

这四款都不强制绑定云端，但默认对联网的依赖不同：

| 工具 | 核心能否离线 | 需要联网的部分与离线替代 |
| :--- | :--- | :--- |
| Easydict | 最依赖联网，但可切本地 | 默认的 Google、DeepL、Bing、OpenAI、Gemini、DeepSeek 等十余到二十余种服务走外网或云端 API；手动导入 `.mdx` 离线词典，或把 AI 后端切到本机运行的 Ollama，断网也能查词和翻译 |
| TransIME | 核心完全离线 | 只有首次下载安装包、后续更新词库或模型时需要联网；主打的中文整句译英靠内置本地 NMT 模型推理 |
| Mindivy | 查词与复习离线 | 内置英文 Wiktionary 加装 ECDICT 后，音标、释义、词频标签与 SM2 间隔复习都在本机完成；调用云端大模型做一键 AI 语境解释、全文中英文摘要和自动分类时需要联网 |
| GoldenDict-ng | 核心完全离线 | 挂载本地词库与音频包后，查词、全文检索和发音全程断网可用；只有主动添加在线网页词典、在线 TTS 或外部 HTTP 翻译接口时才发网络请求 |

## 补充的离线翻译与划词工具

### 断网也能翻整句

- [Argos Translate](https://github.com/argosopentech/argos-translate)：基于 OpenNMT 和 CTranslate2 的开源离线神经翻译库（MIT / CC0 双协议），在 `argosopentech/argos-translate` 按语言方向单独下载 `.argosmodel` 模型包即可本地推理。默认走 CPU，可用环境变量 `ARGOS_DEVICE_TYPE=cuda` 或 `auto` 开启 GPU 加速。除了命令行与 Python 调用，还能装独立桌面界面（`pip install argostranslategui`）。
- TransLamp：微软商店的免费本地翻译应用（约 359 MB，无账号和广告），底层打包 Argos / OPUS-MT 模型，纯本机 CPU 推理，文本不上传云端。开箱带英文与繁体中文互译包，支持导入 `.tlpack` 扩展包；长文本翻译会保留段落顺序、缩进与换行，还会在数字、单位和代码标识符处给出质量提示。
- translateLocally：主打隐私保护的桌面端神经机器翻译工具，提供 Windows、macOS 和 Linux 预编译包，并配套 Chrome、Edge 等 Chromium 内核与 Firefox 扩展，把离线翻译延伸到网页浏览。

### 划词、OCR 与本地工作流

- [STranslate](https://github.com/STranslate/STranslate)：基于 WPF 的 MIT 开源划词与 OCR 工具（v2.0.12），支持便携模式解压即用、插件市场按需挂载翻译与 OCR 插件，还补上了优先使用 UI Automation 取词、敏感日志脱敏、翻译前文本替换规则与独立贴图等细节。
- [SlangBit](https://github.com/MemmolaLabs/slangbit)：Windows 本地 AI 翻译小工具，不走云端 API、免订阅免登录，依赖本机已安装的模型运行。选中文本复制后按 `Alt + Z`，结果直接插回当前正在编辑的应用，和 TransIME 一样主打少切窗口。

## 按场景组合

| 场景 | 推荐组合 |
| :--- | :--- |
| 轻量查词 + 多源 AI 对比 | Easydict，再挂一两本常用 `.mdx` 词典 |
| 深度啃权威英英 / 双解词典 | GoldenDict-ng，搭配 Anki 做卡片沉淀 |
| 集中精读英文文章并自动复习 | Mindivy 挂载 ECDICT，省去手工摘抄和关联上下文 |
| 高频英文打字沟通 | 关注或尝鲜 TransIME，先用便携版测试与常用软件的兼容性 |
| 完全断网翻中英整段、保留代码缩进 | TransLamp 开箱即用，或 Argos Translate（自由度高、可开 CUDA） |
| Windows 全局划词 + 截图 OCR | STranslate，再按需搭配本机已有的本地模型接口 |
| 写英文消息或改文档时复制即替换 | SlangBit 配合快捷键流转，比装整套输入法更不容易和浏览器地址栏打架 |

## 为什么断网查词最快选 GoldenDict-ng

如果需求是断网下主要查词、追求最快速度，直接选 GoldenDict-ng。查单词和用神经翻译模型翻整句不是一回事：TransIME 每次要跑本地推理，耗在算力上；GoldenDict-ng 直接读取建好索引的本地词典文件，输入后几乎瞬间出结果。

- 查词机制最快：本地词库走索引直读，不经过神经网络推理，也不等待任何网络超时。
- 不会把词义翻偏：词典同时给出词性、音标、常见义项、固定搭配和词形变化（内置 Hunspell 词形还原，查 `fasted`、`running` 这类变形也能直接命中原形），比整句翻译模型准得多。
- 越精简越快：只挂 1 到 2 本轻量词库（例如 ECDICT 的 MDX 或 StarDict 版本，再配一本常用英汉双解词典），触发划词弹窗基本没有延迟。

其余三款不排第一的原因：Easydict 虽能导入 `.mdx`，但忘了关默认在线翻译源时，断网查词会等接口超时或报错；Mindivy 查内置 Wiktionary 或 ECDICT 也快，但交互围绕「把文档放进软件里精读」；TransIME 强项是打字时整句译英，本地 NMT 推理比查本地词典索引慢，也不提供完整词典条目。

## 配置 GoldenDict-ng：一本英转中，一本中转英

### 下载两本核心词典

- 英转中 ECDICT：在 [skywind3000/ECDICT](https://github.com/skywind3000/ECDICT) 的 Releases 中优先选 `ecdict-stardict-28.zip`（轻量级纯文本 StarDict 格式，带音标，查词速度最快）；喜欢带样式排版就选 `ecdict-mdx-28.zip`（MDX 格式，带音标）。词条不够全时可换成词量更大的 [skywind3000/ECDICT-ultimate](https://github.com/skywind3000/ECDICT-ultimate) Releases：`ecdict-ultimate-stardict.zip`（99.9 MB）或 `ecdict-ultimate-mdx.zip`（133 MB）。
- 中转英 CC-CEDICT：在 [scillidan/share_cc-cedict](https://github.com/scillidan/share_cc-cedict) 的 Releases 下载 StarDict 格式压缩包，或从 [liamsaliba/cc-cedict-stardict](https://github.com/liamsaliba/cc-cedict-stardict) Releases 下载 `cedict.zip`（6.7 MB）。查中文词时繁简体都能兼容（GoldenDict-ng 支持繁简变体匹配），给出拼音与对应英文释义。

两本都开源免费、纯文本索引极快、不带臃肿图片音频，加起来不到几十 MB，建完索引后几乎零延迟。

### 导入与关闭在线源

1. 新建固定文件夹（例如 `D:\Dicts`），在里面建 `en-zh` 和 `zh-en` 两个子文件夹，把两个压缩包分别完全解压进去，确保能看到 `.ifo` / `.idx` / `.dict.dz` 或 `.mdx` 文件，不要直接放 `.zip`。
2. 在 GoldenDict-ng 里按 `F3`（或打开提示里的 Edit -> Dictionaries），切到 Sources -> Files，点击 Add 添加 `D:\Dicts`，勾选 Recursive 递归扫描子目录。
3. 切到 Sources -> Websites 与 Wikipedia 等在线标签页，取消勾选全部默认在线词典，避免断网查词时发请求等待超时。
4. 点击 Rescan now 等待首次建立索引完成（这两本词典体积小，几秒就能扫完），再点 OK 保存。
5. 想把英中、中英分开查，可在同一个窗口切到 Groups 标签页，分别建 `英中` 和 `中英` 两个组并拖入对应词典；平时双向混查就留在默认 All 组。

## ECDICT MDX 压缩包文件名乱码

### 现象与原因

在 `D:\Resources\GitHub\ECDICT` 目录下解压 `ecdict-mdx-28.zip` 后，文件名会显示成乱码：

```text
����Ӣ���ֵ���ǿ��.mdx
```

原因是该 zip 在中文 Windows 环境下打包，条目文件名用 GBK 编码保存，却没设置 UTF-8 标志位（ZIP 通用标志位第 11 位，`0x0800`）。解压工具按 UTF-8 去解读 GBK 字节，于是文件名变成乱码；文件内容本身没有损坏。

读取 zip 本地文件头里的原始文件名字节：

```text
BC-F2-C3-F7-D3-A2-BA-BA-D7-D6-B5-E4-D4-F6-C7-BF-B0-E6-2E-6D-64-78
```

按 GBK / GB18030 解码，得到正确文件名：

```text
简明英汉字典增强版.mdx
```

### 修复解压出的文件

把乱码文件重命名为 `简明英汉字典增强版.mdx` 即可，然后核对完整性：

- CRC32 与压缩包内记录一致：`2DBB7521`
- 文件大小：`97,786,525` 字节
- 文件头是标准 MDX v2 格式（`Dictionary Generated By Engine V2.0`），头部属性含 `Encoding="UTF-8"`、`Title="简明英汉字典增强版"`

### 重新打包为 UTF-8 文件名

MDX 文件本身不需要设置 UTF-8 标志位，头部已声明 `Encoding="UTF-8"`；需要设置的是 ZIP 条目的 UTF-8 标志位。原文件名是 GBK 字节（22 字节），同一文件名 UTF-8 编码为 31 字节，长度不同，不能只翻转标志位，需要用 UTF-8 文件名重新打包。

方法一：7-Zip 对非 ASCII 文件名会自动按 UTF-8 存储并置位 `0x0800`：

```powershell
cd D:\Resources\GitHub\ECDICT
7z a -tzip ecdict-mdx-28-utf8.zip "简明英汉字典增强版.mdx"
```

方法二：PowerShell + .NET 重写 ZIP：

```powershell
Add-Type -AssemblyName System.IO.Compression
Add-Type -AssemblyName System.IO.Compression.FileSystem

$src = 'D:\Resources\GitHub\ECDICT\简明英汉字典增强版.mdx'
$dst = 'D:\Resources\GitHub\ECDICT\ecdict-mdx-28-utf8.zip'

$zip = [System.IO.Compression.ZipFile]::Open($dst, 'Create')
[System.IO.Compression.ZipFileExtensions]::CreateEntryFromFile($zip, $src, '简明英汉字典增强版.mdx', 'Optimal') | Out-Null
$zip.Dispose()
```

方法三：Python：

```python
import zipfile

with zipfile.ZipFile("ecdict-mdx-28.zip") as zin, \
     zipfile.ZipFile("ecdict-mdx-28-utf8.zip", "w", zipfile.ZIP_DEFLATED) as zout:
    for info in zin.infolist():
        data = zin.read(info)
        new = zipfile.ZipInfo("简明英汉字典增强版.mdx")
        new.flag_bits |= 0x800          # UTF-8 标志位
        new.compress_type = zipfile.ZIP_DEFLATED
        zout.writestr(new, data)
```

验证标志位生效：

```powershell
$zip = [System.IO.Compression.ZipFile]::OpenRead('D:\Resources\GitHub\ECDICT\ecdict-mdx-28-utf8.zip')
$zip.Entries[0].FullName      # 应显示 简明英汉字典增强版.mdx
$zip.Dispose()
```

无法只修改旧 zip 的文件名并置位：文件名长度变化会连带改动本地文件头和中央目录中的偏移量，因此重新打包最稳妥。若重命名并导入 GoldenDict-ng 后释义仍显示乱码，那就是软件端解码问题，需要结合具体软件排查。
