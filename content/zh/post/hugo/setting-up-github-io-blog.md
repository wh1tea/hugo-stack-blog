---
title: 用 GitHub Pages 搭一个博客：最小可用的起步流程
slug: setting-up-github-io-blog
date: 2026-05-15
description: 从建仓库到第一次上线，GitHub Pages 的最小流程：仓库命名、本地克隆、两种内容方案（纯 HTML 或 Jekyll）、推送后站点如何生效。
tags:
  - github-pages
  - blog
  - getting-started
categories:
  - hugo
---

GitHub Pages 把仓库直接变成网站：不需要服务器、不需要数据库、不花钱。代价是它只发静态文件——仓库里是什么，访问者就拿到什么。[^1]

## 建仓库

1. 登录 [GitHub](https://github.com)。
2. 点右上角的 `+` → **New repository**。
3. 仓库名必须正好是 `<你的用户名>.github.io`，例如 `wh1tea.github.io`。这一条没有例外：Pages 靠这个名字识别用户站点，换个名字就变成普通项目页，路径里会多出一层。
4. 可见性选 **Public**。免费账号的 Pages 只对公开仓库开放。
5. 点 **Create repository**。

推送内容后，站点立刻在 `https://<你的用户名>.github.io` 上线。[^2]

## 克隆到本地

```bash
git clone https://github.com/<用户名>/<用户名>.github.io.git
cd <用户名>.github.io
```

## 放内容

两条路，选一条。

### 方案 A：手写 HTML（不用 Jekyll）

在仓库根目录建一个 `index.html`：

```html
<!DOCTYPE html>
<html lang="zh-CN">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>我的博客</title>
  </head>
  <body>
    <h1>Hello, World!</h1>
    <p>这是我的 GitHub Pages 站点。</p>
  </body>
</html>
```

再放一个空的 `.nojekyll` 文件关闭 Jekyll 预处理：

```bash
touch .nojekyll
```

这个文件本身没有内容，作用是阻止 Pages 用 Jekyll 的规则过滤目录——以 `_` 或 `.` 开头的文件夹默认会被跳过，加了这个文件就原样发布。

### 方案 B：用 Jekyll（自带主题）

GitHub Pages 原生支持 Jekyll，只要在仓库里放一份 `_config.yml`：

```yaml
title: 我的博客
theme: jekyll-theme-minimal
```

之后写 `.md` 文件，Pages 会在构建时自动渲染。适合想要现成主题、不想自己写 HTML 的情况。

## 上线

```bash
git add .
git commit -m "Initial commit"
git push origin main
```

推送后几分钟内站点就能访问。第一次部署偶尔要等更久，Pages 需要先创建站点环境。

## 接下来

- 绑自定义域名：Settings → Pages → Custom domain。域名要在 DNS 里配一条 CNAME 指向 `<用户名>.github.io`。
- 换成静态站点生成器写 [Markdown](../tutorial/markdown-for-typora.md)：文章多了以后手写 HTML 会失控，Hugo、Jekyll、Hexo 都能直接产出 Pages 可用的静态文件。
- 用 GitHub Actions 自动构建：源码放 `main`，产物推到 `gh-pages` 分支，Pages 只负责发布。本站就是这么做的，过程记在 [用 Hugo + Stack 搭中英双语博客](hugo-stack-github-pages/index.md)。
- 开 HTTPS：绑定的自定义域名可以直接勾选，Pages 会自动签发证书。[^3]

[^1]: [Quickstart for GitHub Pages](https://docs.github.com/en/pages/quickstart)

[^2]: [Adding content to your GitHub Pages site using Jekyll](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/adding-content-to-your-github-pages-site-using-jekyll)

[^3]: [Custom domains on GitHub Pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)
