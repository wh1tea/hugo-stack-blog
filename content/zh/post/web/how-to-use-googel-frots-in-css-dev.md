---
title: Google Fonts 引用方式与开源字体资源详解
slug: how-to-use-googel-frots-in-css-dev
date: 2026-07-24
description: 拆解 Google Fonts 引用代码里每个参数的作用，整理可替代它的开源字体来源，以及安全更换字体的步骤与授权注意点。
tags:
  - google-fonts
  - font
  - css
  - tutorial
categories:
  - web
---

Google Fonts 提供的开源字体可以免费用在网页上，但那段 `<link>` 标签经常是从官网整段复制过来的，很少有人知道每个参数在做什么。这件事可以按「代码含义 → 字体从哪找 → 怎么换掉」三步拆开。

## 代码逐行解析

标准的 Google Fonts 引用由两部分组成：预连接和样式请求。

### 预连接指令

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
```

这两行是**预连接**（preconnect）指令。它们告诉浏览器：“我即将去 `fonts.googleapis.com` 和 `fonts.gstatic.com` 这两个域名下载资源，请提前建立网络连接。” 这样做可以显著缩短字体文件的加载延迟，提升页面性能。

- 第一个 `preconnect` 针对字体样式表所在的域名。
- 第二个 `preconnect` 针对实际字体文件所在的 CDN 域名（`fonts.gstatic.com`），并加上 `crossorigin` 属性，因为跨域请求字体时需要携带该属性。

### 样式表请求

```html
<link
  href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,500;1,400;1,500&family=Inter:wght@400;500;600;700&display=swap"
  rel="stylesheet"
/>
```

这是真正的**字体样式请求**。浏览器访问该 URL 后，会返回一份 CSS 样式表，其中定义了 `@font-face` 规则，指示浏览器如何下载并渲染指定字体。

URL 参数的含义如下：

| 参数部分                             | 说明                                                                                                                                                        |
| :----------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `family=Playfair+Display`            | 请求的第一款字体名称，空格用 `+` 代替                                                                                                                       |
| `:ital,wght@0,400;0,500;1,400;1,500` | 指定需要的字体样式：`ital` 表示斜体（1 为斜体，0 为正常），`wght` 表示字重（400 常规，500 中等）。此处请求了常规 400、常规 500、斜体 400、斜体 500 四种组合 |
| `&family=Inter:wght@400;500;600;700` | 第二款字体 `Inter`，仅请求常规字重 400、500、600、700                                                                                                       |
| `&display=swap`                      | 控制字体加载期间的渲染行为，`swap` 表示先用系统回退字体显示，等自定义字体加载完成后替换，避免文字闪烁                                                       |

拿到样式表后，就可以在 CSS 中通过 `font-family: 'Playfair Display', serif;` 来使用这些字体。

## 开源字体查找途径

### Google Fonts 官网

最直接、最全面的资源库是 Google Fonts[^1]，目前收录近 2000 款开源字体。

主要功能：

- 浏览与筛选：按语言（如中文、拉丁文）、字体分类（衬线、无衬线、手写等）、字重、宽度等条件筛选。
- 实时预览：点击任意字体，可输入自定义文本预览效果。
- 生成嵌入代码：选定字体后，点击 “Get font” -> “Get embed code”，网站会自动生成 `<link>` 标签或 `@import` 语句，直接复制即可使用。

### 其他开源字体资源

Google 的服务在部分网络环境下不稳定，需要自托管或换来源时，常用的替代有这几个：

| 资源名称                 | 特点                                                                           | 适用场景                                                     |
| :----------------------- | :----------------------------------------------------------------------------- | :----------------------------------------------------------- |
| **Fontsource**[^2]       | 将 Google Fonts 打包为 NPM 包，可自行托管，不依赖 Google CDN，更注重隐私和性能 | 对性能、隐私要求高，或需要离线使用的项目                     |
| **文风字体 (Windfonts)**[^3] | 国内首个开源免费中文 Web 字体服务平台                                      | 主要面向中文用户，需要快速稳定加载中文网页字体的项目         |
| **Font Squirrel**[^4]    | 精选高质量免费商用字体，并提供 `@font-face` 工具包生成器                       | 寻找有保障的免费商用字体，或需要将字体文件下载到本地自托管时 |
| **Adobe Fonts**[^5]      | 与 Adobe 软件深度集成，字体库庞大                                              | 已是 Adobe 用户，希望在设计和开发中无缝使用同款字体          |
| **GitHub**               | 许多开源字体的源文件或项目主页托管于此                                         | 寻找特定开源字体的最新版本、源代码或进行贡献                 |

## 更换字体的步骤

若想将当前页面使用的字体更换为其他款式，按以下流程操作：

1. 访问 Google Fonts 官网：打开 [https://fonts.google.com/](https://fonts.google.com/)。
2. 挑选新字体：浏览或搜索喜欢的字体，例如 “Roboto” 或 “Open Sans”。
3. 获取嵌入代码：点击选中的字体卡片，在右侧面板选择所需的字重和样式（如常规 400、粗体 700 等），然后复制 “Embed code” 中生成的 `<link>` 标签代码。
4. 替换 HTML 中的引用：用新复制的 `<link>` 标签完全替换旧代码。
5. 更新 CSS：在样式表中，将 `font-family` 属性的值改为新字体名称，例如 `font-family: 'Roboto', sans-serif;`。

刷新页面就能看到新字体的效果。真正需要留意的是第四步和第五步要同时改：只换 `<link>` 不改 `font-family`，浏览器根本不会用到新下载的字体文件，白白多一次请求。

## 结语

那几行引用代码里，两行 `preconnect` 只是在提前建连接，真正决定字重和斜体组合的是 `css2?family=...` 里的参数——`wght` 少了哪个，CSS 里写了也渲染不出来。

授权是另一个容易忽略的点：Google Fonts 上多数是 OFL 或 Apache 许可，可以商用，但个别字体有附加条款，批量用在商业项目前值得翻一遍字体详情页里的 License 一节。

## 延伸阅读

- [编程字体怎么选：从等宽到 Maple Mono](../devtool/programming-font-choosing.md)：怎么挑一套编程字体
- [Iosevka Nerd Font 安装与配置](../devtool/iosevka-font-guide.md)：自己装字体时的族名坑

[^1]: [Google Fonts 官网](https://fonts.google.com/)

[^2]: [Fontsource 文档](https://fontsource.org/)

[^3]: [文风字体 (Windfonts)](https://www.windfonts.com/)

[^4]: [Font Squirrel](https://www.fontsquirrel.com/)

[^5]: [Adobe Fonts](https://fonts.adobe.com/)
