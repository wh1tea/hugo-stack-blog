---
title: VS Code 中 Emmet 的 Tab 展开功能
slug: vscode-emmet-tab
date: 2025-06-18
description: Emmet 的 Trigger Expansion On Tab 开关做什么、怎么打开，以及按下 Tab 只插进一个缩进时的排查顺序（语言模式、简写是否合法、建议列表是否抢占）。
tags:
  - vscode
  - emmet
  - html
  - css
  - productivity
categories:
  - devtool
---

手写完整的 HTML 标签结构和 CSS 属性又慢又容易漏。[^1] Emmet 用简写语法把这件事压缩掉，而 VS Code 内置了 Emmet，不需要另装插件。

这里只讲一个开关：`Trigger Expansion On Tab`。它决定按 `Tab` 时简写会不会被展开，以及按下去没反应时该往哪查。

## 这个开关做什么

`Trigger Expansion On Tab` 开启后，输入 Emmet 简写（例如 `!` 或 `div.container`）再按 `Tab`，简写会直接展开成完整的 HTML 或 CSS 结构。[^2]

差别在于操作步数：默认要走「输入简写 → 在补全列表里选中 → 确认」三步，打开它之后剩「输入简写 → Tab」两步。

### 典型用法

- 在空的 `.html` 文件里输入 `!` 按 `Tab`，生成 HTML5 文档骨架。
- 输入 `div.container` 按 `Tab`，展开为 `<div class="container"></div>`。
- 输入 `ul>li.item*3` 按 `Tab`，得到含三个列表项的无序列表。
- 输入 `m10` 按 `Tab`，展开为 `margin: 10px;`（具体取决于你的 CSS 缩写配置）。

## 打开它

输入简写按 `Tab` 毫无反应，最可能就是这一项被关掉了。点左下角齿轮（管理）→ Settings，或用 `Ctrl + ,` / `Cmd + ,` 打开设置，搜索 `emmet`，找到 `Emmet: Trigger Expansion On Tab` 并勾选。

回到编辑器再试一次 `!` + `Tab`，能生成骨架就说明配置生效。

也可以直接改 `settings.json`：

```json
"emmet.triggerExpansionOnTab": true
```

这么写的好处是能随 Settings Sync 同步，或写进团队共享的配置里。

## 它和智能提示怎么共存

VS Code 的代码片段和智能提示同样会响应 `Tab`，两者不冲突，处理顺序是固定的：

- 补全列表里有高亮项时，`Tab` 采纳该建议。
- 没有活动建议、且光标前的内容匹配 Emmet 简写语法时，`Tab` 触发 Emmet 展开。[^3]

所以想用 Emmet 时先按 `Esc` 关掉建议列表。反过来说，如果你习惯用 `Enter` 接受智能提示、专留 `Tab` 给 Emmet，默认行为就已经支持，不用额外配置。

## 排查：按 Tab 只插进一个缩进

这是最常见的症状，按三步依次排除：

- `"emmet.triggerExpansionOnTab"` 是否为 `true`。
- 当前文件的语言模式是否为 HTML、CSS、JavaScript（React）、Vue 等支持 Emmet 的语言。纯文本（Plain Text）模式下 Emmet 不生效。
- 光标前的内容是否构成有效简写。单独一个字母 `a` 不算（除非自定义过缩写），`a` 后跟属性写成 `a[href]` 才算。

### 部分简写无效，比如 `!` 不出骨架

`!` 只在 HTML 模式下触发。确认扩展名是 `.html` 或语言模式已设为 HTML；在 `.jsx`、`.vue` 文件里需要额外配置 Emmet 对 JSX 的支持。判断方法很直接：把语言模式临时切到 HTML 再试，如果生效，说明缺的是语言映射。

### 展开后光标位置不理想

Emmet 展开后会预留若干可编辑位置（如 `title`、`src` 属性），按 `Tab` 可以在这些位置之间跳转。跳转不顺畅时在设置里搜 `emmet.` 逐个看。

## 另外两个常调的设置

| 设置项                   | 说明                                                                                             |
| :----------------------- | :----------------------------------------------------------------------------------------------- |
| `emmet.includeLanguages` | 把非 HTML 语言映射成 Emmet 支持的语言，例如 `"javascript": "html"` 可让 JSX 文件使用 HTML 简写。 |
| `emmet.syntaxProfiles`   | 自定义输出格式，例如设置 `"html": { "self_closing_tag": true }` 让空标签自动闭合。               |

全部可用选项在设置里搜 `emmet` 就能看到。

## 结语

`Trigger Expansion On Tab` 只是一个布尔开关，但没打开时它的表现和「Emmet 坏了」一模一样：按 `Tab` 静默插入一个缩进，不报错、不提示。排查顺序因此也很固定——先看开关，再看语言模式，最后看简写本身是否成立。

换新环境或远程开发容器时，这三项都不会跟着走，值得在动手写页面之前先确认一次。

## 延伸阅读

- [Bracket Pair 括号着色：是什么与不着色怎么修](vscode-bracket-pair/index.md)：同类开关问题的排查
- [VS Code 插件配置](vscode-extensions-config.md)：插件与设置清单

[^1]: [VS Code 官方文档 — Emmet](https://code.visualstudio.com/docs/editor/emmet) —— 介绍 VS Code 中 Emmet 的集成与配置

[^2]: [VS Code 设置 — Emmet 配置项列表](https://code.visualstudio.com/docs/getstarted/settings#_emmet) —— 所有与 Emmet 相关的可调参数

[^3]: [Emmet 官方文档 — Cheat Sheet](https://docs.emmet.io/cheat-sheet/) —— 完整的简写语法速查表
