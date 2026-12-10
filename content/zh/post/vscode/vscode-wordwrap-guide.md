---
title: VS Code 自动换行：四种模式与配置位置
slug: vscode-wordwrap-guide
date: 2026-08-18T08:00:00+08:00
description: VS Code 的 editor.wordWrap 有 off、on、wordWrapColumn、bounded 四种模式，区别在于换行位置由视口宽度还是固定列数决定；附按文件类型单独配置的写法。
tags:
  - vscode
  - word-wrap
  - configuration
  - ide
categories:
  - devtool
---

一行代码太长时底部会冒出横向滚动条，Markdown 文档每段都要左右拖才能读完。VS Code 里管这件事的是 `editor.wordWrap`。[^1]

## 什么是软换行

软换行指编辑器在显示时把长行折成多行以适配窗口宽度，文件里并没有真的插入换行符——这和按下 `Enter` 产生的硬换行不是一回事。[^2]

默认值是 `"off"`，也就是不换行。[^3]

## 三种配置方式

### 快捷键临时切换

`Alt + Z` 在 Windows / Linux / macOS 上通用，切换的是当前文件的换行状态，不动全局设置。适合临时看一段超长内容。

### 命令面板切换

按 `Ctrl + Shift + P`（macOS 为 `Cmd + Shift + P`），输入 `Toggle Word Wrap` 执行，效果与快捷键相同。

### 修改设置

要持久生效就得改设置。图形界面在 `文件` → `首选项` → `设置`（`Ctrl + ,`）里搜 `word wrap`，找到 `Editor: Word Wrap` 下拉框；也可以直接在 `settings.json` 里写 `"editor.wordWrap": "值"`。

## 四种模式

| 模式               | 行为                                                             | 适用场景                                                       |
| :----------------- | :--------------------------------------------------------------- | :------------------------------------------------------------- |
| `"off"`            | 从不换行。长行超出编辑器边界，需要横向滚动查看。                 | 默认值。适合对行长有严格要求、希望完全控制换行位置的场景。     |
| `"on"`             | 始终换行。所有行按视口宽度自动折行。                             | 窗口较小，或阅读 Markdown、日志这类长文本。                    |
| `"wordWrapColumn"` | 在 `editor.wordWrapColumn` 指定的列数处换行，忽略视口宽度。       | 团队规范要求每行不超过 80 或 120 字符时。                      |
| `"bounded"`        | 在视口宽度与指定列数中较小的一处换行。                           | 兼顾两者：既防止行超出视口，又在窗口够宽时守住列宽上限。       |

`editor.wordWrapColumn` 只在后两种模式下起作用。设 `"editor.wordWrapColumn": 80`，换行就发生在第 80 列。

## 按文件类型分别配置

`editor.wordWrap` 可以只对某种语言生效，所以在 `settings.json` 里给 Markdown 开换行、让代码文件保持默认是可行的：

```json
"[markdown]": {
    "editor.wordWrap": "on"
},
"[plaintext]": {
    "editor.wordWrap": "bounded"
}
```

代码文件用 `"bounded"` 再配一个 120 左右的列宽，既不溢出屏幕，窗口变宽时列宽也稳定；Markdown、纯文本这类以读写为主的文件用 `"on"`，宽度跟着窗口走。

## 结语

四种模式的差别其实只有一个问题：换行位置由谁决定。`"on"` 完全听视口，`"wordWrapColumn"` 完全听固定列数，`"bounded"` 取两者中较小的那个，`"off"` 干脆放弃换行、把问题交给横向滚动条。

反过来，选错的代价也很具体：代码用 `"on"`，缩进和对齐会随窗口大小漂移，`git diff` 看着一片乱；Markdown 用 `"wordWrapColumn"`，窗口一窄照样不折行。按文件类型分开配置，是同时避开这两种失败方式的做法。

## 延伸阅读

- [VS Code 美化](vscode-beautification.md)：外观设置的其他项
- [VS Code Profiles：当前配置全览](vscode-profiles.md)：不同场景用不同配置

[^1]: [VS Code 官方设置文档](https://code.visualstudio.com/docs/configure/settings)

[^2]: Stack Overflow: [How can I switch word wrap on and off in Visual Studio Code?](https://stackoverflow.com/questions/30037875/how-can-i-switch-word-wrap-on-and-off-in-visual-studio-code)

[^3]: It's FOSS: [Enable or Disable Word Wrap in VS Code](https://itsfoss.com/vs-code-word-wrap/)
