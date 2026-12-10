---
title: GitHub 开源许可证怎么选
slug: github-license
date: 2025-12-07
description: 个人项目防商用：CC、GPL、MIT 许可证对比，附 LICENSE 文件快速模板
tags:
  - github
  - open-source
categories:
  - git
---

给个人练习项目加 License，最常见的诉求是「不允许别人拿去商用」。但 GitHub 上常见的几款许可证在这个问题上分成了两派：NC 系列明确禁止商用，GPL 系列允许商用却用传染性让公司不敢用，MIT / Apache 则完全不拦。选哪款取决于你想要的是「法律禁止」还是「事实劝退」。

## 许可证对比

| 许可证           | 能否商用    | 能否修改 | 分发要求         | 说明                                 |
| ---------------- | ----------- | -------- | ---------------- | ------------------------------------ |
| CC-BY-NC-4.0     | 禁止        | 可以     | 保留版权声明     | 最明确禁商用，连 AI 训练抓取都会过滤 |
| GPL v3           | 允许但极难  | 可以     | 必须开源         | 传染性强，商用必须开源全部衍生代码   |
| AGPL v3          | 同 GPL 更狠 | 可以     | 连网络服务也开源 | 连 SaaS 使用都要求开源               |
| CC-BY-NC-SA-4.0  | 禁止        | 可以     | 必须同许可       | 别人改了也只能非商业用               |
| MIT / Apache 2.0 | 完全允许    | 可以     | 保留版权声明     | 最宽松，无法阻止商用                 |

## 个人项目推荐

**想直白禁止商用** → 选 `CC-BY-NC-4.0`：全世界都认 NC 标签，法律含义清晰，几乎没有公司敢碰。

**想保留转正可能** → 选 `GPL v3`：大公司看到 GPL 就放弃商用（必须开源全部代码），实际效果接近禁商用；版权在你手里，以后想改成更宽松的许可随时可以。

## LICENSE 文件模板

选 CC-BY-NC-4.0 的最简方式：项目根目录新建 `LICENSE` 文件，粘贴以下内容：

```text
Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)
https://creativecommons.org/licenses/by-nc/4.0/

This work is licensed under a Creative Commons Attribution-NonCommercial
4.0 International License.

You are free to share and adapt the material for non-commercial purposes only.
```

选 GPL v3 则直接在 GitHub 新建仓库时选择 GPL v3 模板，或复制[官方全文](https://www.gnu.org/licenses/gpl-3.0.html)。

## 结语

不想被白嫖就用 `CC-BY-NC-4.0`，NC 标签是唯一在法律上直接禁止商用的选项；想让项目还有转正开源的可能就用 `GPL v3`——它不禁止商用，但强制衍生代码开源，实际效果接近劝退。这两条的差别不在「能不能防」，而在「防的是法律还是意愿」。放一个 LICENSE 文件成本几乎为零，选错了改起来成本却很高。[^1]

## 延伸阅读

- [用 GitHub Pages 搭一个博客：最小可用的起步流程](../hugo/setting-up-github-io-blog.md)：公开仓库从零起步
- [Git 常用命令速查表](git-cheat-sheet/index.md)：仓库日常操作速查

[^1]: [为仓库颁发许可证](https://docs.github.com/zh/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)
