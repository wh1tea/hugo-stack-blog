---
title: "Front Matter CMS: Managing a Hugo Blog Inside VS Code"
slug: front-matter-cms
date: 2026-08-16T21:50:51+08:00
description: Running Hugo front matter and posts from the Front Matter CMS dashboard in VS Code, with the full frontmatter.json configuration and the four pitfalls met while setting it up.
tags:
  - vscode
  - front-matter
  - hugo
  - cms
categories:
  - devtool
---

Content management on a static blog has always been the awkward part: posts are plain Markdown, front matter has to be typed by hand, tags and categories have no visual editor, and every new post means recalling the template. Front Matter CMS is a VS Code extension that turns all of it into a visual dashboard.[^1]

This post walks through install, configuration and daily use on this blog (Hugo + Stack v4), and keeps the four pitfalls met during setup in a section of their own at the end.[^2]

## Introduction

Front Matter CMS (extension ID `eliostruyf.vscode-front-matter`) is a headless CMS for static sites: it adds no database and no backend service, the data stays in Markdown files, and the extension supplies only a visual editing front end.[^3]

It fits one specific situation: the site is built with an SSG such as Hugo, Next.js or 11ty, the content is mostly Markdown, and you want to stop hand-writing front matter without adopting a heavyweight CMS (Content Management System). Its core capabilities:

- Content dashboard: posts grouped by folder, with search, filtering and sorting
- Form-based front matter editing: title, date, tags, categories and cover image each get an input control
- Content type templates: define the fields once and every new post inherits them
- Taxonomy management: tags and categories maintained from a single sidebar

## Install and the dashboard

Search the marketplace for `Front Matter` and install it; the author is Elio Struyf.[^4]

A Front Matter icon then appears in the sidebar, and clicking it opens the dashboard (the "Open dashboard" command works as well). The content area puts the configured folder tree on the left and the post list on the right, with a search box and a sort dropdown across the top. Opening a post switches to the form view, where each front matter field maps to one input control and the body sits in a Markdown editor.

## The frontmatter.json configuration file

The extension's project configuration is `frontmatter.json` in the repository root. `$schema` declares the format, which brings completion and validation while editing in VS Code:

```json
{
  "$schema": "https://frontmatter.codes/frontmatter.schema.json"
}
```

The complete configuration for this blog is spread across the sections below. Mind the version difference: the v10 series reads only `frontmatter.json` in the root and the `.frontmatter/config/` directory, while the `.frontmatter/config.json` file mentioned in older documentation is no longer read.

### Content folders (pageFolders)

`frontMatter.content.pageFolders` declares the content directories, and only configured folders appear in the dashboard:

```json
"frontMatter.content.pageFolders": [
  {
    "title": "zh/post",
    "path": "[[workspace]]/content/zh/post",
    "contentTypes": ["default"],
    "excludePaths": [".obsidian", ".obsidian/**"]
  },
  {
    "title": "en/post",
    "path": "[[workspace]]/content/en/post",
    "contentTypes": ["default"]
  }
]
```

Two points matter:

- `path` must carry the `[[workspace]]/...` prefix or be an absolute path. A bare relative path such as `content/zh/post` is never joined with the workspace root, so on Windows it reports "Folder does not exist" every time (details in the pitfalls section)
- `excludePaths` filters out subdirectories, such as the `.obsidian` config directory that Obsidian leaves under `content/zh/post/` on this site

### Content types (contentTypes)

`frontMatter.taxonomy.contentTypes` defines the field template used when creating a post, each field mapping to a front matter key:

```json
"frontMatter.taxonomy.contentTypes": [
  {
    "name": "default",
    "pageBundle": false,
    "clearEmpty": true,
    "fields": [
      { "title": "Title", "name": "title", "type": "string", "required": true },
      { "title": "Slug", "name": "slug", "type": "string", "required": true },
      { "title": "Publishing date", "name": "date", "type": "datetime", "default": "{{now}}", "isPublishDate": true, "required": true },
      { "title": "Description", "name": "description", "type": "string" },
      { "title": "Categories", "name": "categories", "type": "categories" },
      { "title": "Tags", "name": "tags", "type": "tags" },
      { "title": "Featured image", "name": "image", "type": "image", "isPreviewImage": true },
      { "title": "Is in draft", "name": "draft", "type": "draft", "default": false }
    ]
  }
]
```

**The order of the fields array is the key order of a new post's front matter** — the extension writes the fields one by one in array order and does no re-sorting on output. To control the key order, arrange the fields in the target order (this blog uses title → slug → date → description → categories → tags → image → draft). Editing an existing post keeps the file's original order and is never reshuffled by fields.

Other points:

- A field marked `required: true` blocks saving when empty, which is the right way to force `slug` (a Chinese title without a slug gets URL-encoded into gibberish)
- `default: "{{now}}"` fills `date` with the current time on creation
- `isPublishDate: true` marks the field as the publish date, which is what the dashboard's built-in Published sorting uses
- `type: "draft"` maps to Hugo's `draft` field and renders as a toggle in the form; pair it with `default: false` so new posts start out published (without it the extension writes `draft: true` by default)
- `clearEmpty: true` skips empty fields, so creating a post leaves no `slug: ""` or `tags: []` noise behind
- Keep the content type named `default`: a custom name such as `post` adds an extra `fmContentType: <name>` field to the front matter of every new post (see the pitfalls section)

### Sorting

The sort dropdown holds two kinds of option. Three are built in and always present: LastModified (modification time), Published (publish time) and FileName (file name). `frontMatter.content.sorting` appends custom options, and `defaultSorting` picks the default one.

This site configures no custom sorting: the content type marks `date` with `isPublishDate: true`, so the built-in Published sort already orders by date, and custom sorts by date, file name or publish date would only duplicate it. The configuration therefore keeps a single line for the default:

```json
"frontMatter.content.defaultSorting": "PublishedDesc"
```

`defaultSorting` takes one of the built-in enum values (`LastModifiedAsc` / `LastModifiedDesc`, `FileNameAsc` / `FileNameDesc`, `PublishedAsc` / `PublishedDesc`), or the `id` of a custom sort.

If a custom sort really is needed (a Chinese label, say), `name` is the front matter field name and `type` decides whether values compare as strings or as dates; see the pitfall "Field names for filename sorting" below.

### Date format (dateFormat)

`frontMatter.taxonomy.dateFormat` controls how every date field is written, using a date-fns format string:

```json
"frontMatter.taxonomy.dateFormat": "yyyy-MM-dd'T'HH:mm:ssxxx"
```

Left unset, the extension falls back to `toISOString()` and produces UTC timestamps with milliseconds such as `2026-08-16T13:00:00.000Z`, which does not match the RFC3339 form with an offset that a Hugo blog expects (`2026-08-16T21:00:00+08:00`). The format string above emits RFC3339 when the machine sits in +08:00.

## Day-to-day workflow

With the configuration in place, writing a post is a fixed routine:

1. Open the dashboard and select the target folder (zh/post or en/post)
2. Check the sort dropdown; it already defaults to date, newest first
3. Click + to create a post and pick the `default` content type: fill in title, slug and description, with `date` already set to now
4. Write the body in the Markdown editor and edit front matter through the form
5. Save, and the post is in place for the normal Hugo build and deploy

One reminder: this site lays content out as `content/<lang>/post/<topic>/`, so when creating a post pick the specific topic subfolder (git, hugo, vscode and so on) rather than dropping the file straight into `post/`.

## Pitfalls

### A relative path reports "folder does not exist"

Set a `pageFolders` `path` to a relative value such as `content/zh/post` and the dashboard reports "Folder does not exist. Please remove it from the settings." Digging through the extension source shows that path resolution does exactly two things: replace `[[workspace]]` with the workspace root, and handle `../` hops. A bare relative path is never joined with the workspace — it goes straight into an `existsSync` check, which on Windows always fails.

The fix is to put the `[[workspace]]/` prefix back.

### The in-memory config overwrites outside edits

The extension caches its configuration in memory. Open VS Code first, then edit `frontmatter.json` by hand, and the moment the extension saves anything (changing any setting in the UI counts) it writes the whole stale in-memory object back and every manual edit is swallowed. This is the most insidious of the four. The fix: run `Developer: Reload Window` immediately after editing the file so the extension reads it again, and from then on edit `frontmatter.json` directly instead of going through the UI panels.

### Field names for filename sorting

The built-in By filename sort already covers sorting by file name, so a custom one is rarely needed. If you do write one (for a Chinese label, say), `name` must be the virtual field `fmFileName`: a custom sort reads the post object through `name`, and that object exposes `fmFileName` (file name), `fmModified` (modification time) and `fmPublished` (publish date) as its virtual fields. Writing `filename` raises no error and simply yields an empty result forever, which is a miserable thing to debug.

### A named content type writes fmContentType

Rename the content type to a custom value (such as `post`) and every new post gains an extra `fmContentType: post` field in its front matter, with no setting to turn it off. Hugo ignores unknown fields, but the front matter stops being clean. The fix: keep the content type named `default` and `fmContentType` is never written — which is why the examples above use `default` rather than `post`.

## Conclusion

All four pitfalls share one trait: none of them raise an error. A wrong `[[workspace]]` prefix only resolves to some other directory, the in-memory write-back makes you believe the file was never saved, a wrong `fmFileName` makes sorting fail silently, and `fmContentType` quietly adds one extra field. Each is noticed only when some operation returns the wrong result.

This configuration works out of the box for Hugo with the Stack theme; moving to another SSG means changing `framework.id` and `pageFolders` only. The complete configuration for this blog sits in `frontmatter.json` at the repository root and can be copied as is.

[^1]: [Front Matter CMS documentation](https://frontmatter.codes/docs) — the authoritative reference for settings and field types

[^2]: Related posts: [VS Code extension setup](../vscode/vscode-extensions-config.md), [Building this Hugo blog](../hugo/hugo-stack-github-pages/index.md)

[^3]: [IvonBlog — VS Code Front Matter CMS tutorial](https://ivonblog.com/posts/vscode-front-matter-cms/) — a Chinese-language walkthrough covering install and basic configuration

[^4]: [VS Code Marketplace — Front Matter](https://marketplace.visualstudio.com/items?itemName=eliostruyf.vscode-front-matter)
