---
title: 'Hugo leaf bundles: what they are and when to use them'
slug: hugo-leaf-bundle
date: 2026-08-16T16:00:00+00:00
description: What a leaf bundle means, how it differs from a branch bundle, the packaging advantage for page resources, and what it costs you when you go looking for a file.
tags:
  - hugo
  - template
categories:
  - hugo
---

"Leaf bundle" is not a universal term; what it means depends on context. The best-known definition comes from the static site generator Hugo, though it also turns up in game development frameworks and elsewhere. This post is only about leaf bundles in Hugo.

## The two forms of a page bundle

In Hugo, a leaf bundle is one of the two kinds of "page bundle", used to package a post together with its related resources (images, attachments and so on) in a single folder. It sits alongside the "branch bundle".

The core differences:

| Property      | Leaf bundle           | Branch bundle                                   |
| :------------ | :-------------------- | :---------------------------------------------- |
| Core file     | Must contain `index.md` | Must contain `_index.md`                        |
| Subdirectories | Cannot contain subdirectories or nested bundles | Can contain subdirectories and nested bundles |
| Page type     | Single page           | List page, listing every page beneath it        |
| Analogy       | A leaf: a terminal node | A branch: it can fork again                    |

One directory tree makes it concrete:

```text
content/
├── about/               <-- leaf bundle
│   └── index.md
├── posts/               <-- branch bundle
│   └── _index.md
│   └── my-first-post/   <-- leaf bundle
│       ├── index.md
│       └── photo.jpg    <-- resource exclusive to that post
└── another-section/
    └── another-leaf-bundle/
        └── index.md     <-- leaf bundle
```

That is how Hugo reads the content structure and generates pages of different types.

## Why use a leaf bundle

The one hard motivation behind the design is **page resources**.

For plain-text Markdown a leaf bundle brings no advantage at all, and is even a burden. But the moment a post carries several images, a PDF attachment or a thumbnail, the advantage is immediate:

- **Relative references**: write `![image](photo.jpg)` straight into `index.md`; the image sits in the same directory as the post, and moving the post means copying one folder.
- **Image processing**: Hugo's `.Resources` object can resize and crop images inside the folder (`Resize` / `Crop`). In a flat structure the images are scattered under `static/` and cannot be bound to a particular post, which makes that kind of processing very hard.

## The trade-off between resources and findability

A leaf bundle is not free. With a very large number of posts (thousands, say) it gets clumsier than a flat structure for filesystem lookups and command-line search:

- **IDE / file manager**: the tree is wall-to-wall files named `index.md`. To find a post by file name in VS Code with `Ctrl+P` under a flat structure you just type the name (`linux-commands-cheatsheet`); with a leaf bundle you have to type the folder name (`git-cheat-sheet`) to land on it.
- **Terminal `grep`**: `grep -r "keyword" *.md` is obvious in a flat structure; a leaf bundle needs `find . -name "index.md" | xargs grep "keyword"`.
- **Build performance**: for Hugo's compilation the difference between the two structures is negligible — across tens of thousands of posts the scan time differs by milliseconds. "Slow to search" is about the daily editing experience of whoever writes the content.

In other words, a leaf bundle trades file-finding convenience for resource packaging.

## Against a category-based layout

Another common approach is to build directories by category, such as `post/git/file.md`. Hugo calls that an ordinary page (a normal page), and it is perfectly viable technically. Here is an objective comparison:

| Aspect          | Leaf bundle (`post/foo/index.md`)             | Category layout (`post/git/file.md`)    |
| :-------------- | :--------------------------------------------- | :--------------------------------------- |
| Resources       | Excellent; images travel with the post         | Poor; images must live under `static/`, where names collide and files get lost |
| URL             | Generated as `/post/foo/`                     | Generated as `/post/git/file/`, longer and hierarchical |
| File search     | Harder; you must remember the folder name      | Excellent; search the file name         |
| Physical grouping | Not enforced; relies on tags / categories    | Enforced; posts of a kind sit together by construction |
| Multilingual    | The folder must be repeated under `content/en`, `content/zh` | Naturally separated by top-level language directories |

## Living side by side

The two modes can coexist under `content/` with no need to standardise:

- Posts that are pure text with almost no images are easier to search and rename in a flat / category layout.
- Posts with many images that need resizing are worth building as their own leaf bundle.

Hugo also lets `my-post.md` and a `my-post/` folder sit side by side and links them implicitly, but that is tiresome to maintain and not recommended as a habit.

## Conclusion

The trade-off is clear: **file-finding convenience in exchange for resource packaging**.

- For a pure technical blog that rarely embeds images, or that uses an image host, a category layout matches intuition and is easier both to search and to edit.
- For travel, photography or tutorial blogs where a post carries a dozen images, a leaf bundle is the better fit.
- The two can coexist; decide per post whether it needs resource management.

The official Hugo tutorials favour leaf bundles because they need to show off the asset pipeline and image processing. That is not "the only correct way", just a recommendation aimed at a particular goal.

## References

- [Hugo build failure: skipping files that should not be parsed](hugo-ignore-content-files.md): which files Hugo reads is decided by mounts
- [Swapped template function arguments turned every internal link into a dead one](hugo-render-link-trimsuffix.md): how internal links get rendered
- [Building a blog with Hugo + the Stack theme + GitHub Pages](hugo-stack-github-pages/index.md): building a whole site this way
