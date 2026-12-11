---
title: "Setting up a GitHub Pages blog: the minimum viable path"
slug: setting-up-github-io-blog
date: 2026-05-15
description: "From creating the repository to the first deploy: the minimum GitHub Pages workflow — naming the repo, cloning it locally, the two content options (plain HTML or Jekyll), and how the site goes live after a push."
tags:
  - github-pages
  - blog
  - getting-started
categories:
  - hugo
---

GitHub Pages turns a repository straight into a website: no server, no database, no cost. The price is that it only serves static files — whatever is in the repository is exactly what visitors get.[^1]

## Create the repository

1. Sign in to [GitHub](https://github.com).
2. Click `+` in the top right → **New repository**.
3. The repository name must be exactly `<your-username>.github.io`, for example `wh1tea.github.io`. There are no exceptions: Pages identifies user sites by that name, and anything else becomes an ordinary project page with an extra path segment.
4. Set visibility to **Public**. On free accounts Pages is only available for public repositories.
5. Click **Create repository**.

As soon as content is pushed, the site is live at `https://<your-username>.github.io`.[^2]

## Clone it locally

```bash
git clone https://github.com/<your-username>/<your-username>.github.io.git
cd <your-username>.github.io
```

## Put content in it

Two options; pick one.

### Option A: hand-written HTML (no Jekyll)

Create an `index.html` in the repository root:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My Blog</title>
  </head>
  <body>
    <h1>Hello, World!</h1>
    <p>This is my GitHub Pages site.</p>
  </body>
</html>
```

Then add an empty `.nojekyll` file to switch off Jekyll preprocessing:

```bash
touch .nojekyll
```

The file has no content of its own; its job is to stop Pages from filtering directories by Jekyll's rules — folders starting with `_` or `.` are skipped by default, and with this file present they are published as they are.

### Option B: Jekyll (brings its own theme)

GitHub Pages supports Jekyll natively; drop a `_config.yml` into the repository:

```yaml
title: My Blog
theme: jekyll-theme-minimal
```

From then on `.md` files are rendered during the build. This suits anyone who wants a ready-made theme and does not want to write HTML.

## Go live

```bash
git add .
git commit -m "Initial commit"
git push origin main
```

The site is reachable within minutes of the push. The very first deployment occasionally takes longer, because Pages has to create the site environment first.

## Next steps

- Bind a custom domain: Settings → Pages → Custom domain. The domain needs a CNAME record in DNS pointing at `<your-username>.github.io`.
- Switch to a static site generator and write [Markdown](../tutorial/markdown-for-typora.md): hand-written HTML gets out of hand once posts pile up, and Hugo, Jekyll and Hexo all produce static files Pages can serve directly.
- Automate the build with GitHub Actions: keep sources on `main`, push the output to the `gh-pages` branch, and let Pages only publish. That is how this site does it, recorded in [Building a bilingual blog with Hugo + Stack](hugo-stack-github-pages/index.md).
- Turn on HTTPS: a bound custom domain can simply be ticked, and Pages issues the certificate automatically.[^3]

[^1]: [Quickstart for GitHub Pages](https://docs.github.com/en/pages/quickstart)

[^2]: [Adding content to your GitHub Pages site using Jekyll](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/adding-content-to-your-github-pages-site-using-jekyll)

[^3]: [Custom domains on GitHub Pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)
