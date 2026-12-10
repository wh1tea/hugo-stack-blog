---
title: Bracket Pair 括号着色：是什么与不着色怎么修
slug: vscode-bracket-pair
date: 2026-09-02T10:00:00+08:00
description: VS Code 内置的括号配对着色怎么开启，以及开着却不生效时的三个原因：settings.json 里的空数组覆盖、语言模式不对、旧插件冲突。
tags:
  - bracket-pair
  - vscode
  - configuration
  - troubleshooting
categories:
  - devtool
---

嵌套三层以上的 JSON 或 JavaScript 里，光靠缩进数括号对已经很费眼。VS Code 内置的括号配对着色会把同一层的左右括号染成同一颜色，层级越深颜色越不同。

## 它做什么

括号配对着色（bracket pair colorization）是编辑器的内置功能：按嵌套深度给成对的圆括号、方括号、花括号分配不同颜色，让开始和结束的那个符号一眼能对上。

## 开启

`Ctrl + ,` 打开设置，搜索 bracket pair：

![Bracket Pair Setting](./bracket-pair-setting.webp)

或在 `settings.json` 里写：

```json
{
  "editor.bracketPairColorization.enabled": true,
  "editor.bracketPairColorization.independentColors": true,
  "editor.guides.bracketPairs": "active"
}
```

`editor.guides.bracketPairs` 可选 `"active"`（只给光标所在的括号对画连线）或 `"all"`（所有嵌套层级都画）。

## 开着却不着色

如果上面几项都设了，括号仍然没有颜色，先查 `settings.json` 里有没有这两行：

```json
"editor.language.brackets": [],
"editor.language.colorizedBracketPairs": []
```

删掉或注释掉它们即可。空数组不是「不设置」，而是**明确覆盖成空**：

- `editor.language.brackets: []` 清空了默认的括号配对定义（原本是 `[["[", "]"], ["(", ")"], ["{", "}"]]`），括号配对本身就不再被识别。
- `editor.language.colorizedBracketPairs: []` 覆盖了默认的着色配对列表，于是即使 `enabled: true` 也没有任何括号被着色。

改完重启 VS Code 生效。

## 另外三个原因

1. 语言模式不对。右下角显示 Plain Text 时括号不会被识别，点一下切换成正确语言。
2. 旧插件冲突。Bracket Pair Colorizer 这类插件实现的是同一件事，与原生功能共存时会互相干扰，直接删掉。
3. 主题不支持。部分轻量主题未声明括号渲染能力，切换到 Dark+ 试一下即可区分。

## 结语

排查顺序和症状的对应关系很紧：完全不着色，先看 `editor.bracketPairColorization.enabled`；设了还是不着色，看 `settings.json` 里那两个空数组；只有光标附近着色、其余没有，是 `editor.guides.bracketPairs` 停在了 `"active"`。

空数组那一项最容易被忽略——它不是没配置，而是把默认值主动清空了，搜索 `editor.language` 才能翻到。

## 延伸阅读

- [VS Code 美化](../vscode-beautification.md)：编辑器外观的其他设置
- [VS Code 中 Emmet 的 Tab 展开功能](../vscode-emmet-tab.md)：另一个容易被误判为坏掉的开关
