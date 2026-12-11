---
title: Overriding theme CSS in Hugo, and selector specificity
slug: hugo-theme-css-override
date: 2026-10-22T14:30:00+08:00
description: "A rule written into custom.scss that has no effect usually means the selector is not specific enough. Shrinking the emoji badge in the Stack theme sidebar shows the whole path: find the rule, override the CSS variable, verify the output."
tags:
  - hugo
  - css
  - theme
  - troubleshooting
categories:
  - hugo
---

Put an emoji in `params.toml` and the Stack theme renders it as a round badge on the avatar; if that is too big and the rule you added to `custom.scss` does nothing, the file is not the problem — the selector is less specific than the theme's, and being last in the stylesheet will not force it through. What follows is that real investigation, turned into a routine for deciding where any given CSS detail should be changed.

## Symptom: custom styles will not touch the badge

`config/_default/params.toml` sets `[sidebar] emoji = "🥰"`, and the theme renders it as a round badge at the bottom right of the avatar: 40px across with a 20px glyph, sitting on top of an avatar that is itself only 100px — hard to miss.

As usual, add a rule to `assets/scss/custom.scss`:

```scss
.site-avatar .emoji {
  font-size: 2rem;
}
```

Rebuild, and nothing changes visually.

## First: not loaded, or overridden?

There are only two reasons a CSS change does nothing, and the build output tells you which. The theme's stylesheet goes through `resources.Fingerprint "sha256"`, so its file name carries a hash — search the output for the rule directly:

```powershell
Select-String -Path public\scss\*.css -Pattern 'emoji'
```

Both rules are there:

```text
.sidebar header .site-avatar .emoji{…;font-size:var(--emoji-font-size);…}
.site-avatar .emoji{font-size:2rem}
```

The custom rule made it into the output, which means the file is loading fine and the `@import` is not wrong. The problem is in the cascade.

## Where the theme source lives

A Hugo theme is a Go module, so its source is not in the project but in the module cache:

```text
%LOCALAPPDATA%\hugo_cache\modules\filecache\modules\pkg\mod\github.com\!cai!jimmy\hugo-theme-stack\v4@v4.0.3\
```

Searching by class name beats walking down that tree by hand:

```powershell
$t = "$env:LOCALAPPDATA\hugo_cache\modules\filecache\modules\pkg\mod\github.com\!cai!jimmy\hugo-theme-stack\v4@v4.0.3"
Select-String -Path "$t\assets\scss\*.scss", "$t\assets\scss\partials\*.scss" -Pattern 'emoji'
```

Two relevant pieces come back. The template `layouts/_partials/sidebar/left.html` wraps the emoji inside the avatar's `figure`:

```html
<figure class="site-avatar">
    …
    <span class="emoji">🥰</span>
</figure>
```

And `assets/scss/partials/sidebar.scss` defines two CSS variables on the sidebar, which the badge rule then consumes:

```scss
.left-sidebar {
    --emoji-size: 40px;
    --emoji-font-size: 20px;
}

.sidebar header {
    .site-avatar {
        .emoji {
            width: var(--emoji-size);
            height: var(--emoji-size);
            line-height: var(--emoji-size);
            font-size: var(--emoji-font-size);
        }
    }
}
```

## Losing on specificity, and on the value too

`.sidebar header .site-avatar .emoji` is three classes plus one element; `.site-avatar .emoji` is two classes:

| Rule                                  | Specificity                 |
| :------------------------------------ | :-------------------------- |
| `.sidebar header .site-avatar .emoji` | 3 classes + 1 element = (0,3,1) |
| `.site-avatar .emoji`                 | 2 classes = (0,2,0)         |

When specificity differs, source order does not come into it at all, so `.site-avatar .emoji` loses to the theme's rule even as the last `@import` in the stylesheet entry point.

The value is wrong in the other direction as well: `2rem = 32px`, larger than the theme's 20px default. And the badge's `width` / `height` / `line-height` are all driven by `--emoji-size`, so changing only the font size leaves the disc the same size and the whole thing looking more cramped, not less.

## The fix: override the CSS variables the theme exposes

The theme's own `assets/scss/style.scss` puts `custom.scss` on the last `@import` line[^1], which is the official blessing for project-side overrides. So as long as specificity is level, the later declaration wins:

```scss
.left-sidebar {
    --emoji-size: 28px;      /* diameter of the disc; also drives width / height / line-height */
    --emoji-font-size: 16px; /* glyph size */
}
```

Both selectors are (0,1,0) and `custom.scss` comes later, so the new values replace the theme's 40px / 20px.

Media queries add no specificity either, so the theme's reset of `--emoji-size` inside `@media (min-width: 1536px)` (the avatar grows to 120px on large screens and the badge goes back to 40px) is overridden too — 28px at every width.

The two variables have clearly separate jobs: if only the glyph looks too big, change `--emoji-font-size`; only shrink the disc by changing `--emoji-size` as well.

One thing to watch: `.left-sidebar.compact` is another source for these variables at specificity (0,2,0), which beats the rule above. This site leaves `[sidebar] compact` at the theme default of `false`, so nothing conflicts; enable compact mode and your selector has to be raised to the same level.

## When there is no variable to override

Not every property is wrapped in a variable. For a bare property, make your selector at least as specific as the theme's — copying the theme's own selector is the least effort:

```scss
.sidebar header .site-avatar .emoji {
    bottom: 4px; /* just nudge the badge inward a little */
}
```

You can also add the class names the real HTML carries (the `aside` holding the badge has both `sidebar` and `left-sidebar`). `!important` would win, but it also blocks every later override path, so this site does not use it.

## Three steps for locating any CSS detail

1. **Ask DevTools who won**: press F12, select the element, and the Styles panel shows live declarations on top and overridden ones struck through — which rule is beating which is obvious. Theme SCSS produces no sourcemap, so all you see here is a line number in `style.min.<hash>.css` with no path back to the original SCSS, which is why step 2 exists.
2. **Go back to the theme source for the shape of it**: search the module cache by class or property name. A `var(--xxx)` means the theme deliberately made that spot overridable, so prefer changing the variable over adding a selector.
3. **Change it in `custom.scss` and check specificity**: for variables a tie is settled by order; for bare properties you have to be more specific than the theme.

Where to look things up, in order: the theme repository's `assets/scss/` is the most accurate (the official docs often lag) → the theme's documentation site → MDN for general concepts such as how specificity is computed[^2]. This site's style pipeline, including why Dart Sass is specified explicitly, is in the build notes: [Building a blog with Hugo + the Stack theme + GitHub Pages](hugo-stack-github-pages/index.md).

## Verifying

The stylesheet carries a sha256 fingerprint, so any change produces a new file name, the browser will not serve a stale cache, and a normal refresh is enough — no `Ctrl+F5`. Only if the CSS content is genuinely unchanged after a refresh do you need to delete `resources/_gen/` and let Hugo recompute the assets.

Confirming the change also means looking at the output:

```powershell
Select-String -Path public\scss\*.css -Pattern '--emoji-size:\s*28px'
```

## Conclusion

The next time a rule has no effect, check the output to confirm the CSS loaded, then compute specificity — it is much faster than piling on `!important`. After a theme upgrade, re-check that the variable names overridden in `custom.scss` still exist: a renamed variable raises no error, it just stops working quietly.

[^1]: [Stack theme source: assets/scss/style.scss](https://github.com/CaiJimmy/hugo-theme-stack/blob/v4.0.3/assets/scss/style.scss)

[^2]: [MDN: CSS specificity](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_cascade/Specificity)
