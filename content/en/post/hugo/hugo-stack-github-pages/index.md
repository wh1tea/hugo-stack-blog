---
title: Building a blog with Hugo + the Stack theme + GitHub Pages
slug: hugo-stack-github-pages
date: 2026-08-12
description: "From template to live site: a complete record of building a bilingual blog, with a full walkthrough of the project structure."
tags:
  - stack
  - github-pages
  - blog
categories:
  - hugo
image: cover-en.svg
---

This blog is the result. Here is how I built a Chinese/English static blog from scratch with Hugo, the Stack theme and GitHub Pages.[^1]

## Choosing the stack

| Component    | Why it was chosen                                                                 |
| ------------ | --------------------------------------------------------------------------------- |
| Hugo         | Single binary, no dependencies, builds in milliseconds; native multilingual (i18n) support |
| Stack theme  | The card design is clean and holds up; dark mode, search, archives and a tag cloud come built in; the Chinese UI strings are maintained officially |
| GitHub Pages | Free hosting, deployed on push via GitHub Actions, zero server cost         |

For a developer who cares about the cost of tinkering, this is an unusually smooth path: **write Markdown locally → push → built and deployed automatically**.

## Prerequisites

| Tool          | Purpose                                    | Install                             |
| ------------- | ------------------------------------------ | ----------------------------------- |
| Git           | Version control                            | `winget install Git.Git`            |
| Go            | Hugo Modules (fetching the theme)          | `winget install GoLang.Go`          |
| Hugo Extended | Builds the site; only the extended edition compiles SCSS | `winget install Hugo.Hugo.Extended` |

Check the environment:

```bash
hugo version    # must show +extended
go version
```

## The theme: creating the repository from a template

Stack ships an official starter (`CaiJimmy/hugo-theme-stack-starter`) that skips the work of wiring the theme in by hand:[^2]

1. On GitHub, click **Use this template** and name the repository whatever you like (`hugo-stack-blog` here)
2. In the repository, go to **Settings → Pages** and set Build and deployment → Source to **GitHub Actions**
3. Clone it locally and change `baseurl` in `config/_default/config.toml` to your own address:[^3]

```toml
baseurl = "https://<username>.github.io/hugo-stack-blog/"
```

The template pulls the theme in through Hugo Modules rather than a git submodule: `go.mod` and `config/_default/module.toml` take care of it, and the first build after cloning downloads the theme automatically.

## Local development

```bash
hugo server     # http://localhost:1313 by default, with live reload
hugo            # build into public/
```

## Chinese/English switching

This is the part of the blog most worth writing about. Hugo treats multilingual sites as a **first-class citizen**; no plugin is involved.

### Define the languages (config/\_default/languages.toml)

```toml
[zh]
    weight     = 1
    label      = "简体中文"
    title      = "你的博客"
    contentDir = "content/zh"
    locale     = "zh-cn"

    [zh.params.sidebar]
        subtitle = "代码 · 随笔 · 生活"

[en]
    weight     = 2
    label      = "English"
    title      = "Your Blog"
    contentDir = "content/en"
    locale     = "en-us"

    [en.params.sidebar]
        subtitle = "Code · Blog · Life"
```

### Set the default language (config/\_default/config.toml)

```toml
defaultContentLanguage = "zh"
defaultContentLanguageInSubdir = false   # Chinese at the root path, English under /en/
hasCJKLanguage = true                    # keeps Chinese word counts / reading time correct
```

### One content directory per language

```text
content/
├── zh/   # Chinese: _index.md, page/, post/
└── en/   # English: mirrors the Chinese structure
```

Each language's version of an article simply lives in its own directory, and titles and tags may differ.

### Language switcher and UI strings

The switcher needs **no configuration at all**: once the theme sees a multilingual site, it renders a dropdown in the sidebar, iterating `AllTranslations` to build the options (showing the `label` from languages.toml).

The UI strings (archives, search, reading time, 404 and so on) come from the theme's `i18n/zh.toml`; Simplified Chinese works out of the box, with nothing to translate yourself.

## Writing a post

Posts live at `content/<language>/post/<topic>/<slug>.md`, with images in that topic folder's `assets/` directory:

```markdown
---
title: "Post title"
description: "One-line summary, shown on the home page card"
slug: "article-slug"
date: 2026-08-12T16:00:00+08:00
tags:
  - hugo
categories:
  - hugo
image: /hugo-stack-blog/post/hugo/assets/cover.svg
---

The body is written in plain Markdown.
```

## Deploying to GitHub Pages

The template ships `.github/workflows/deploy.yml`, and a push to `main` deploys automatically. Roughly:

1. Install Go / Node / Dart Sass / Hugo Extended
2. Build with `hugo --gc --minify`
3. Upload the output → `actions/deploy-pages` publishes it

Which means **the public/ directory never needs to be committed** (the template's .gitignore already excludes it): finish an article, push, and it is live.

## Project structure

```text
hugo-stack-blog/
├── .github/workflows/
│   ├── deploy.yml          # deploy to GitHub Pages on push
│   └── update-theme.yml    # scheduled daily theme update
├── assets/
│   ├── img/                # avatar, favicon
│   ├── icons/              # custom SVG icons (social links etc., see below)
│   └── scss/custom.scss    # custom style overrides
├── config/_default/
│   ├── config.toml         # global config (baseurl, default language)
│   ├── languages.toml      # language definitions (zh/en)
│   ├── params.toml         # theme params (sidebar, widgets, comments)
│   ├── menu.zh.toml        # Chinese social menu
│   ├── menu.en.toml        # English social menu
│   ├── markup.toml         # Markdown rendering settings
│   ├── module.toml         # Hugo module: imports the Stack theme
│   ├── permalinks.toml     # URL structure
│   └── related.toml        # related-post recommendations
├── content/
│   ├── zh/                 # Chinese content (default language, at the root path)
│   │   ├── _index.md
│   │   ├── page/           # archives / search / links
│   │   └── post/           # articles
│   └── en/                 # English content (under /en/)
├── go.mod / go.sum         # theme module dependencies
└── .gitignore
```

## Custom social icons (CodePen as an example)

The `icon` value of a sidebar social link is not a built-in enum but a **file name lookup** for `assets/icons/<name>.svg`: the theme's `helper/icon.html` matches with `resources.GetMatch` and aborts the build with an error if it finds nothing. The theme module only bundles two brand icons from the tabler set, `brand-github.svg` and `brand-twitter.svg`.

I wanted to add CodePen to the social menu, and the investigation turned up that the tabler icon set has no CodePen brand icon, so the SVG had to be supplied by hand.

The fix has two steps.

**Step one: add `assets/icons/brand-codepen.svg`** — the path data comes from [Tabler Icons](https://tabler.io/icons) (search CodePen and copy it):

Note: [Tablericons](https://tablericons.com/) also has related icons, and so does [Simple Icons](https://simpleicons.org)

```xml
<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="icon icon-tabler icons-tabler-outline icon-tabler-brand-codepen">
 <path stroke="none" d="M0 0h24v24H0z" fill="none" />
 <path d="M3 15l9 6l9 -6l-9 -6l-9 6" />
 <path d="M3 9l9 6l9 -6l-9 -6l-9 6" />
 <path d="M3 9l0 6" />
 <path d="M21 9l0 6" />
 <path d="M12 3l0 6" />
 <path d="M12 15l0 6" />
</svg>
```

[Backup: CodePen Badge Logo](https://codepen.io/wh1tea/pen/bNqpBKQ) / [Backup: CodePen Logo as Inline SVG](https://codepen.io/team/codepen/pen/RaqmEW)

**Step two: change the icon name in `config/_default/menu.zh.toml`:**

```toml
[[social]]
    identifier = "codepen"
    name       = "CodePen"
    url        = "https://codepen.io/username"
    [social.params]
        icon = "brand-codepen"
```

Verifying is easy: a misspelled icon name makes the build fail outright with `icon 'xxx.svg' is not found under 'assets/icons' folder`, so a successful build is close to proof the icon is in place; then right-click and inspect the element on the preview page to confirm the CodePen link carries the CodePen logo. The project's own `assets/icons/` overrides a file of the same name in the theme module, and the same holds for any other brand: download the SVG → drop it into `assets/icons/` → point the menu at it.

## Cleaning the public build output

`public/` is purely a local build artefact: it is already excluded by `.gitignore`, and the live deployment goes through GitHub Actions with **a fresh build every time**, so however dirty the local `public/` is, production is unaffected. It will, however, mislead local preview and any inspection of the output, for this reason:

> A Hugo rebuild **does not clear** `public/`. `hugo --gc` only clears the cache; it does not touch the output directory.

After renaming content, deleting a post, moving a resource, or changing `permalinks` or `baseurl`, files at the old paths stay behind exactly as they were (an old post's `cover.svg`, or a whole section left over from a misspelled directory name), and the results of `find public` or any page check are stale.

**When to clean**: after any structural change, and before verifying the output. The commands:

```bash
rm -rf public          # wipe the output
hugo                   # full rebuild

# all in one go (same flags as CI):
rm -rf public resources && hugo --gc --minify
```

`resources/` is Hugo's processing cache (resized images, compiled SCSS); deleting it only makes the next build a little slower, with no side effects. And one more to remember: `public/` should never be committed to Git.

## Hugo command cheat sheet

| Command                                                    | Purpose                                          |
| ---------------------------------------------------------- | ------------------------------------------------ |
| `hugo server`                                              | Local preview at <http://localhost:1313>, hot reload on file changes |
| `hugo server --buildDrafts`                                | Preview unpublished posts with `draft: true`      |
| `hugo`                                                     | Build into `public/`                             |
| `hugo --gc --minify`                                       | Clear the cache and compress the output (the CI flags) |
| `hugo new content <path>`                                  | Create a content page from an archetype          |
| `hugo list all`                                            | List every page (diagnose duplicate rendering and language mount problems) |
| `hugo config`                                              | Print the merged configuration (module mounts and languages included) |
| `hugo mod get -u github.com/CaiJimmy/hugo-theme-stack/v4`  | Update the theme (remember `hugo mod tidy`)       |
| `hugo env`                                                 | Show versions and build features (confirm `+extended`) |

Day to day it comes down to two commands — `hugo server` while writing and `rm -rf public && hugo` for a clean verification; the rest are mostly diagnostic. The other route to a theme update is the repository's own `update-theme.yml` scheduled job, see the FAQ below.

## FAQ

### All the styles are broken and assets 404

Most likely `baseurl` was never changed, or the site is not deployed under the Pages subpath. A project page's path carries the repository name, and with that segment missing from `baseurl` every CSS and image request lands at the root instead.

### How to update the theme

The template brings a daily auto-update (`update-theme.yml`), and it can also be done by hand:

```bash
hugo mod get -u github.com/CaiJimmy/hugo-theme-stack/v4
hugo mod tidy
```

### Chinese reading time is wrong

Check that `hasCJKLanguage = true` is set. Without it Hugo computes word count over a speed as it does for English, and Chinese has no spaces to split on, so the result comes out as a few seconds.

### Dart Sass errors locally

The theme's SCSS needs Dart Sass (not libsass), so confirm it is installed and on PATH. The migration and its pitfalls are written up in [Switching Hugo to Dart Sass](../hugo-dart-sass-migration.md).

## Conclusion

The heaviest part of this whole workflow is writing the posts; the toolchain itself takes half an hour to get running. The real maintenance cost is not the build but two pieces of configuration: `baseurl`, which breaks every style on the site when it is wrong, and the theme version, which has to track Stack's major releases or template changes quietly drift out of place.

The advantage of static blog + Markdown + Git is that everything rolls back: when something breaks, `git checkout` to the previous commit and rebuild.

[^1]: [HUGO](https://gohugo.io/)

[^2]: [Hugo Chinese documentation](https://hugo.opendocs.io/)

[^3]: [Hugo Theme Stack](https://github.com/CaiJimmy/hugo-theme-stack)
