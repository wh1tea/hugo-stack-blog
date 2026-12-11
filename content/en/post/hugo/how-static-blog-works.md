---
title: How <username>.github.io Works
slug: how-static-blog-works
date: 2026-08-03
description: "From writing Markdown to going live: the full stack and mechanics behind a zero-framework static blog, and what it takes to run one yourself."
tags:
  - github-pages
  - static-site
  - javascript
  - python
  - markdown
categories:
  - hugo
---

> A step-by-step look at how `<username>.github.io` is built: what happens at each hop between writing a post and a reader seeing it.[^1]

## What this is

A blog that needs **no server, no domain, and costs almost nothing**:

- Posts are written in Markdown, as easy as taking notes
- Hosted on GitHub Pages, for free
- Zero front-end framework — plain HTML, CSS and JavaScript
- Publishing is a `git push`, with an automated build[^2]

Sites like this are called **static sites**: every page is generated before anyone visits, and the server does nothing but hand the files to the browser exactly as they are.

## What happens on a page load

```text
Browser requests <username>.github.io
        │
        ▼
GitHub Pages returns index.html (the home page)
        │
        ▼
The browser loads assets/js/main.js
        │
        ▼
main.js fetches _data/posts.json with fetch (the post index)
        │
        ▼
JS renders the data into cards → a card is clicked → post.html?file=_posts/xxx.md
        │
        ▼
post.html fetches that .md file → marked.js turns it into HTML → it is displayed
```

The point that matters: **a browser cannot scan a directory**. It can only request explicit file paths. That is why the site needs a post index (`posts.json`) telling it which posts exist and where each one lives.

## The stack at a glance

| Layer               | Technology                          | Job                     |
| ------------------- | ----------------------------------- | ----------------------- |
| Hosting             | GitHub Pages                        | Free static hosting, deployed automatically |
| Front end           | Plain HTML / CSS / JS               | Zero framework, no build dependencies |
| Writing             | Markdown + YAML frontmatter         | Writing posts           |
| Build               | Python 3 script (`scripts/build.py`) | Scans posts, generates the data |
| Markdown rendering  | marked.js                           | Turns `.md` into HTML |
| Syntax highlighting | highlight.js                        | Colours code blocks     |
| Local storage       | localStorage                        | Theme, language, view count |
| Fonts               | Google Fonts                        | Space Grotesk + DM Sans |
| Automation          | GitHub Actions                      | Rebuilds automatically after a push |

## Writing a post: Markdown with front matter

Every post is a `.md` file, and the top of it carries a block of YAML front matter:

```yaml
---
title: Post title
date: 2026-08-03
tags:
  - javascript
  - tutorial
categories: tutorial
description: A one-line summary, used on cards and in search.
---
```

The body is ordinary Markdown. Front matter is what tags and categorises a post and fixes its date; the build script reads it to generate the index.[^3]

## Build: Python turns posts into data

`scripts/build.py` does four things:

1. Recursively scans every `.md` file under `_posts/`
2. Parses each file's front matter (title, date, tags, categories)
3. Sorts by date, newest first, and aggregates tags and categories
4. Writes `_data/posts.json` and `feed.xml` (RSS)

The generated posts.json looks like this (simplified):

```json
{
  "posts": [
    {
      "title": "Post title",
      "date": "2026-08-03",
      "tags": ["javascript", "tutorial"],
      "categories": "tutorial",
      "url": "/post.html?file=_posts/tutorial/xxx.md"
    }
  ]
}
```

This is the site's database: a single JSON file that any page can fetch.

## Render: the browser turns data into pages

The home page logic lives in `assets/js/main.js`, all of it plain JavaScript:

- `fetch('_data/posts.json')` pulls the index
- Filtering by category, tag or keyword renders the cards
- The post page fetches the matching `.md` and renders it to HTML with marked.js
- highlight.js colours the code blocks[^4]

**Search** has no back end: JavaScript compares title, description, tags and category one by one and filters live. With a modest number of posts that is entirely sufficient.

## Three key design decisions

### Why .nojekyll is required

GitHub Pages builds with Jekyll by default. Jekyll treats `_data/` as its own internal data directory and **does not serve it** — so `fetch('_data/posts.json')` returns 404 and the page sits on Loading forever.

An empty `.nojekyll` file in the repository root tells GitHub Pages "do not run Jekyll, serve these files as they are", and the problem is gone.

### Why post URLs carry ?file=

A purely static site has no back-end routing, so a tidy `/post/xxx` address cannot be mapped to a file. The workaround is a query parameter:

```text
/post.html?file=_posts/tutorial/how-static-blog-works.md
```

`post.html` reads the post path out of the parameter and fetches it to render. It is simple and direct, and the local dev server behaves exactly like production.

### Three small features built on localStorage

localStorage is the key-value store every browser ships with, a natural fit for preferences:

| Feature        | What is stored     | How it works                          |
| -------------- | ------------------ | ------------------------------------- |
| Dark mode      | `theme`            | Toggles the `data-theme` attribute on `<html>` |
| Language switch | `<username>_lang` | A translation dictionary plus `data-i18n` attributes replacing text |
| View count     | `<username>_views` | +1 when a post is opened; the home page puts a flame badge on the top 3 |

No server needed — the data lives in the visitor's own browser.

## GitHub Actions: automated builds

At first, every new post meant running the build script by hand and committing the generated files. Now `.github/workflows/build.yml` takes over:

```yaml
on:
  push:
    paths: ["_posts/**"]
```

Any push touching `_posts/` makes CI regenerate posts.json and feed.xml and commit them. Publishing a post reduces to: **write the `.md` → push → live**.

## Who this suits

Good for:

- Beginners who want a blog of their own without touching a server
- Content that is mostly text and code, with no comment section or login
- Anyone who likes "the file is the content" and wants to be able to move it out at any time

Not good for:

- Real-time interaction, user accounts, or sophisticated comments
- Very large numbers of posts (thousands); loading the whole JSON on the front end slows down

## Conclusion

Three layers are the whole architecture: Markdown holds the content, the build script compiles `.md` into JSON, and the front end fetches that JSON in the browser and renders it. Any one layer can be swapped without touching the other two — which is also why no framework is needed: skipping it saves dependencies and load time, and the price is writing search, tags and pagination by hand.

`.nojekyll` looks like an irrelevant empty file, but it is load-bearing: without it Pages applies Jekyll's rules, filters out directories starting with `_`, and `_data/` simply 404s.

To build one of these: create a `<username>.github.io` repository, write the first `.md`, push.[^5] The details are in [Setting up a GitHub Pages blog](setting-up-github-io-blog.md).

[^1]: [Project source](https://github.com/wh1tea/wh1tea.github.io) — this blog's repository

[^2]: [GitHub Pages documentation](https://docs.github.com/zh/pages) — hosting and custom domains

[^3]: [marked.js](https://marked.js.org/) — the Markdown parser

[^4]: [highlight.js](https://highlightjs.org/) — syntax highlighting

[^5]: [Markdown syntax guide](../tutorial/markdown-for-typora.md) — a post on this site
