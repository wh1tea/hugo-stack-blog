---
title: 'Hugo drops libsass: moving to Dart Sass'
slug: hugo-dart-sass-migration
date: 2026-10-23T14:20:00+08:00
description: 'The bare toCSS call in the theme template fires a libsass deprecation warning on every build. Override the template to use dartsass, silence only the two deprecation classes the theme triggers, and prove with a declaration-level diff that the styles are unchanged.'
tags:
  - hugo
  - sass
  - troubleshooting
categories:
  - hugo
---

Every `hugo` build prints `WARN deprecated: css.Sass: libsass was deprecated in Hugo v0.153.0` before anything else, even though the theme is current and the project config sets no Sass options at all. The warning comes from a single bare `toCSS` call in the theme's template: Hugo offers no global switch, so the only move is to override that template inside the project — and then the theme's own SCSS deprecation warnings still need handling on their own.

> Environment: Hugo 0.168.0 extended + hugo-theme-stack v4.0.3 (Hugo Modules), Windows.

## Where the warning comes from

First, confirm it is not our own code: searching `assets/`, `layouts/` and `config/` for `toCSS` and `css.Sass` turns up zero hits. The warning comes from the theme's `layouts/_partials/head/style.html`:

```go-html-template
{{ $sass := resources.Get "scss/style.scss" }}
{{ $style := $sass | toCSS | minify | resources.Fingerprint "sha256" }}
<link rel="stylesheet" href="{{ $style.RelPermalink }}">
```

`toCSS` is an alias for `css.Sass`, and its `transpiler` option defaults to `libsass` — the implementation bundled with Hugo extended. It has been marked deprecated since v0.153.0 and will be removed in a future release[^1].

`transpiler` can only be passed at the call site. Without changing the theme, the project-side fix is to place a template at the same path to override it: Hugo resolves templates project-first, then modules, so a `layouts/_partials/head/style.html` in the project wins over the theme's copy.

While at it, get the current state straight. In the output of `hugo env`:

```text
github.com/sass/libsass="3.6.6"
github.com/sass/dart-sass/compiler="1.106.1"
```

The libsass line being present does not mean libsass is in use — it is module information compiled into the Hugo binary and always there. **Whether the `dart-sass/compiler` line is present is what decides whether `dartsass` works**.

## Overriding the template to set the transpiler

Hugo does not bundle Dart Sass; it shells out to whatever `sass` is on PATH. So install the dependency first, then change the template.

| Platform       | Installation                                                                                          | Notes                                                                        |
| :------------- | :---------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------- |
| Windows        | `scoop install sass`                                                                                  | The shim directory is already on PATH, so `hugo env` shows 1.106.1 straight away |
| WSL / Linux    | Unpack the [prebuilt](https://github.com/sass/dart-sass/releases/latest) into `~/.local/dart-sass` and add it to PATH | The directory has to go on PATH; unpacking alone is not enough |
| GitHub Actions | Download the same prebuilt before building, then append the directory to `$GITHUB_PATH`               | The site's `deploy.yml` has had this step for a while, see the [build notes](hugo-stack-github-pages/index.md) |

The override file is the theme's three lines plus two more:

```go-html-template
{{ $sass := resources.Get "scss/style.scss" }}
{{ $opts := dict "transpiler" "dartsass" }}
{{ $style := $sass | css.Sass $opts | minify | resources.Fingerprint "sha256" }}
<link rel="stylesheet" href="{{ $style.RelPermalink }}">
```

`minify` and `Fingerprint` stay as they are, the output is still `scss/style.min.<sha256>.css`, and nothing on the page side needs updating — only the hash changes.

## One warning becomes 25

Change only the `transpiler` and Dart Sass immediately starts complaining about the theme's SCSS: `DEPRECATED [import]` (`@import` is deprecated and goes away in Dart Sass 3.0[^2]) and `DEPRECATED [global-builtin]` (global built-ins such as `map-get` are meant to become `map.get`). The log grows by 25 entries, 18 of which Hugo folds into a single `repetitive deprecation warnings omitted`.

Since the theme is not ours to change, use `silenceDeprecations` to suppress exactly those two classes:

```go-html-template
{{ $opts := dict
  "transpiler" "dartsass"
  "silenceDeprecations" (slice "import" "global-builtin")
}}
```

Only these two IDs are silenced; other classes (`slash-div`, `color-functions` and so on) stay visible. None of them appear today, so if one shows up it means the theme or our own SCSS has a real problem — muting them in advance would bury the migration reminder along with it. `--logLevel error` is the same trade: it mutes rather than handles.

## Verifying zero warnings and equivalent styles

`--panicOnWarning` turns any WARN into a build failure, which is exactly what is needed to test whether the warnings are really gone. Send both the output and the cache to a temporary directory so no `public/` lands in the repository:

```powershell
hugo --destination $env:TEMP\hugo-out --cacheDir $env:TEMP\hugo-cache --panicOnWarning
```

Run it once with the `ghpages` environment (the configuration CI uses) and once with the default; both exit 0 with zero WARNs.

Style equivalence needs confirming separately. Generate a `style.min.<hash>.css` from each version, strip `@charset`, split into blocks on `}` and each block into declarations on `;`, then sort and compare:

```powershell
$t = (Get-Content $css -Raw) -replace '@charset\s*"[^"]*";', ''
$t = $t -replace '(?<=[^;{}])\}', ';}'
[regex]::Matches($t, '([a-zA-Z-]+)\s*:\s*([^;{}]+);') | ForEach-Object {
  ($_.Groups[1].Value + ':' + ($_.Groups[2].Value -replace '\s+', ' ').Trim()).ToLower()
} | Sort-Object
```

The `-replace` on the second line is the crux: Dart Sass omits the semicolon on a block's last declaration, libsass keeps it. Without adding it back, the regex misses a batch of declarations on each side and the diff fills with phantom differences. With it, both sides come out at **1493 declarations**, and the only difference is that `calc(100% - (var(--x) * 2))` loses a redundant pair of parentheses — semantically identical.

## Two places not yet covered

Two more templates in the theme still use bare `toCSS`: `_partials/comments/provider/artalk.html` and `disqusjs.html`, both rendered only when the matching comment provider is enabled. This site has `[comments] enabled = false`, so they never fire; turn on Artalk or DisqusJS and the same warnings come back, at which point two more override files go in the same way.

## Conclusion

The override file is a stopgap — the theme's upstream `master` still calls bare `toCSS` today, and once that is fixed the file can be deleted. After a theme upgrade, run `hugo --panicOnWarning` once: if the libsass warning no longer appears, the override is safe to remove.

[^1]: [css.Sass documentation](https://gohugo.io/functions/css/sass/)
[^2]: [Sass @import deprecation notice](https://sass-lang.com/d/import)
