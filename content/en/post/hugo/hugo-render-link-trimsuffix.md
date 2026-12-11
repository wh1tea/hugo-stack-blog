---
title: Swapped template function arguments turned every internal link into a dead one
slug: hugo-render-link-trimsuffix
date: 2026-09-11T22:22:00+08:00
description: One function's arguments were written in the wrong order and every internal link on the site became a href=.md dead link, while the build reported nothing at all. How it was found, fixed and verified.
tags:
  - template
  - troubleshooting
categories:
  - hugo
---

Shortly after the site went live, the internal links between posts stopped working: click one and you get a 404. The build output showed why — every internal link came out as `<a class="link" href=".md">some post</a>`.

The nastiest part is that the Hugo build printed no error and no warning. Page counts, sitemap, RSS were all normal; only the links were quietly broken. This is the record of finding, fixing and verifying it, plus one very easy pitfall it illustrates: **Hugo's template function argument order is not the same as the Go standard library's**.

## Symptom: every internal link is dead

A link from the build output:

```html
<a class="link" href=".md">some post</a>
```

The browser treats `.md` as a relative path and requests "current page directory + .md", that is `/p/<current post>/.md`, which is a 404 by construction. All 49 internal links across 20 files ended up this way.

## Root cause: the arguments were the wrong way round

The culprit was the project's link render hook, `layouts/_default/_markup/render-link.html`, which handled the `.md` suffix like this:

```go-html-template
{{- $href = strings.TrimSuffix $href ".md" -}}
```

Hugo's signature is `strings.TrimSuffix SUFFIX STRING`, **suffix first**[^1], while the Go standard library has `strings.TrimSuffix(s, suffix)`, string first[^2]. Writing it in the intuitive Go order — "strip the `.md` suffix off `$href`" — falls over in Hugo.

What actually ran was "strip the suffix `$href` off the string `.md`". The two do not match at all, so the function dutifully returned `.md` unchanged. Swapped arguments raise no error: the function still returns a valid string, and the problem goes silently into the output.

Measured comparison on Hugo 0.164:

| Call                                | Returns | Meaning                                                    |
| :---------------------------------- | :------ | :--------------------------------------------------------- |
| `strings.TrimSuffix ".md" "foo.md"` | `foo`  | Correct: suffix first                                      |
| `strings.TrimSuffix "foo.md" ".md"` | `.md`  | Swapped: strip the suffix `foo.md` off the string `.md`; it does not match, so the input comes back unchanged |

## Fix: restore the argument order, then resolve the target page

The most direct fix is to swap the arguments back:

```go-html-template
{{- $href = strings.TrimSuffix ".md" $href -}}
```

But swapping alone is not robust enough. What comes out is a relative path, which happens to equal the flat URL `/p/<slug>/` only when the file name is the slug; for a post without a `slug` (where the URL is derived from the title) or a cross-folder `../topic/x.md`, the browser still resolves it wrong.

The sturdier approach is to **resolve the target page and output its RelPermalink**, which carries the baseURL subpath and is correct both locally and in production[^3]. The hook context offers `PageInner` for looking pages up[^4].

```go-html-template
{{- $href := .Destination -}}
{{- $isExternal := or (strings.HasPrefix $href "http") (strings.HasPrefix $href "mailto:") (strings.HasPrefix $href "#") -}}
{{- if not $isExternal -}}
    {{- $path := strings.TrimSuffix ".md" (strings.TrimPrefix "./" $href) -}}
    {{- $target := .PageInner.GetPage $path -}}
    {{- if not $target -}}
        {{- with .PageInner.File -}}{{- $target = site.GetPage (path.Join .Dir $path) -}}{{- end -}}
    {{- end -}}
    {{- with $target -}}{{- $href = .RelPermalink -}}{{- end -}}
{{- end -}}
<a class="link" href="{{ $href | safeURL }}" {{ with .Title}} title="{{ . }}"
    {{ end }}>{{ .Text | safeHTML }}</a>
```

The second layer with `path.Join` is there for leaf bundles: for pages like `xxx/index.md`, `GetPage` cannot resolve `../topic/x.md`, so the link has to be joined against the current page's file directory before being handed to `site.GetPage`. Hugo's own built-in link hook works the same way: resolve the target page, then output its `.RelPermalink`[^5]. If you also want Obsidian-style links that give only a file name, add a final fallback that matches on `.File.ContentBaseName`.

## How to spot dead links and verify the fix

Template bugs like this raise nothing, so the output is the only thing you can inspect — the build succeeding proves nothing.

- Quick scan: `grep -ro 'href="\.md"' public/ | wc -l`. That number was 49 before the change and 0 after.
- Site-wide check: write a script that walks every HTML file under `public/`, pulls out each internal `href`, maps it back to a path in the build output and checks that the file exists. Any broken one among a thousand links gets listed, which is far more reliable than spot-checking; it is worth running after any change to templates, permalinks or folders.
- Negative check: swap the arguments back deliberately and confirm the problem reproduces. Only a reproducible problem proves the fix is what cured it — otherwise it may just happen to look fine.

## Conclusion

- Before copying a template function, read the Syntax line in the official docs: Hugo's argument order is often the reverse of the Go standard library, and `strings.TrimSuffix` is the textbook "suffix first" case[^1].
- Silent failures like this cannot be caught by "the build succeeded"; only output-level checks catch them. Solidify the link-checking script and run it whenever you change a template or a URL structure.
- For how internal links work and the rest of this site's mechanical details, see the build notes: [Building a blog with Hugo + the Stack theme + GitHub Pages](hugo-stack-github-pages/index.md).

[^1]: [Hugo: strings.TrimSuffix function documentation (Syntax: `strings.TrimSuffix SUFFIX STRING`)](https://gohugo.io/functions/strings/trimsuffix/)

[^2]: [Go documentation: strings.TrimSuffix (signature is `func TrimSuffix(s, suffix string) string`, the opposite of Hugo)](https://go.dev/pkg/strings/#TrimSuffix)

[^3]: [Hugo: Page.RelPermalink method (permanent link relative to baseURL)](https://gohugo.io/methods/page/relpermalink/)

[^4]: [Hugo: link render hooks (Destination / PageInner and other hook context)](https://gohugo.io/render-hooks/links/)

[^5]: [Hugo source: the built-in link hook render-link.html (resolves the target page, then outputs .RelPermalink)](https://github.com/gohugoio/hugo/blob/v0.164.0/tpl/tplimpl/embedded/templates/_markup/render-link.html)
