---
title: "Frontend Roadmap: 8 Weeks from Zero to Deployed (Personal Use)"
slug: frontend-roadmap
date: 2026-07-10
description: "A week-by-week self-study plan for frontend: environment, Git, HTML/CSS layout, JavaScript, DOM and async, Vite + React, with 12 projects that each come with acceptance criteria, common sticking points and demos."
tags:
  - frontend
  - web
  - html
  - css
  - javascript
categories:
  - tutorial
---

The usual ending for someone starting frontend from zero is not "I could not learn it" but getting stuck on the environment, stuck on layout, stuck on an error nobody answers — and quitting. This roadmap splits 8 weeks into 12 deliverables you can sign off: at the end of every week you have a page you can open, deploy and put on a résumé.

## How to use this roadmap

### Who it is for

| Your situation                      | How to use this roadmap                                    |
| :---------------------------------- | :--------------------------------------------------------- |
| Have never written code             | Work through week 1 onwards in order; do not skip          |
| Know some HTML/CSS, no JS           | Weeks 1–4 as revision, use the acceptance lists to find gaps; the real work starts at week 5 |
| Just want a personal site           | Finish week 4 and jump to "Wrapping up"                    |
| Aiming at a frontend internship or a career change | Do all of it, then add TypeScript and tooling (see "Self-assessment" L4) |

### The 8-week schedule

| Week | Main line                  | Hours | Deliverable            |
| :--- | :------------------------- | ----: | :--------------------- |
| 1    | Environment, Git, HTML, debugging | 10 | Pure HTML résumé       |
| 2    | CSS basics and the box model |  10 | Styled résumé          |
| 3    | Flex, Grid, responsive     |    12 | Three-page static blog |
| 4    | Style tooling, CSS frameworks, deployment | 10 | Blog online |
| 5    | JavaScript language core   |    13 | Counter, number guessing |
| 6    | DOM, events, forms         |    12 | Todo v1                |
| 7    | Persistence, async, animation | 14 | Todo v2, pomodoro, weather |
| 8    | Vite and React             |    14 | Cocktail SPA           |

That is 10–14 hours a week — two hours a day on average with one day off — about 95 hours in total. If you can only invest half the time, stretch 8 weeks into 16, and **do not compress the acceptance checks**: they are the only thing here that separates "I actually learned it" from "I think I learned it".

### Five hard rules

1. **One task at a time.** If week 1 is not signed off, do not go and read about Flex from week 3.
2. **Tick every box before moving on.** If you cannot tick one, you have not learned it yet; stay where you are. That is not failure.
3. **Commit at least once a day.** Even if you only changed one colour, `git commit` makes the progress visible and reversible.
4. **Stuck for 30 minutes, change method**: read the error → check MDN → search the exact error → ask an AI. How to ask is in "What to do when you are stuck".
5. **Make it run before you make it good.** The first version can be ugly and duplicated; running is the win. Refactor next week.

### Environment checklist

| Tool           | Purpose     | Check                  | Notes                                |
| :------------- | :---------- | :--------------------- | :----------------------------------- |
| VS Code        | Writing code | `code -v`             | Extensions in "Install the editor and four extensions" |
| Chrome/Firefox | Running and debugging | Keep it current | DevTools is the main tool of this roadmap |
| Git            | Version control | `git --version` ≥ 2.40 | Set `user.name` and `user.email` right after installing |
| Node.js        | Only needed in week 8 | `node -v` ≥ 22 | Install LTS only, never Current      |
| Live Server    | Local preview | VS Code extension     | Default port 5500                    |
| Prettier       | Code formatting | VS Code extension    | Set it to format on save             |

Three more things trip people up on Windows:

- Line endings should be LF; otherwise changing one line makes the whole file show as modified — the cause and the setting are in [Git line endings](../git/git-line-endings.md).
- Use Windows Terminal with PowerShell (or Git Bash) as the terminal, not cmd.

Versions are as of the time of writing; install the latest stable release. When a command reports that an option is unsupported, check that tool's official documentation for the version requirement first.

### Repository and directories

Keep the practice projects in one `frontend-lab` repository, in directories numbered by week; the three milestone projects (blog, weather, SPA) get repositories of their own, because they get deployed and go on a résumé.

```text
frontend-lab/
├── 01-resume-html/
│   └── index.html
├── 02-resume-css/
│   ├── index.html
│   ├── style.css
│   └── assets/avatar.webp
├── 03-blog/
│   ├── index.html
│   ├── post.html
│   ├── about.html
│   └── style.css
└── README.md
```

Start each project directory with nothing but an `index.html`, and add `style.css` and `main.js` when you need them. Split into directories once a single file passes 300 lines — do not design an architecture on day one.

## Week 1: Environment, Git and the first page

By the end of this week: a résumé page built from HTML alone sits on GitHub, with at least 5 commits.

### Install the editor and four extensions

Two are essential: **Live Server** (reload on save, no manual F5) and **Prettier** (format on save, no more indentation chaos). Two are optional: **Chinese (Simplified) Language Pack** to switch the UI to Chinese; **Error Lens** to show errors at the end of the line instead of opening a panel.

Then change four settings; search for the name in the settings UI:

| Setting               | Value  | Why                      |
| :-------------------- | :----- | :----------------------- |
| `editor.formatOnSave` | `true` | Format on save           |
| `editor.tabSize`      | `2`    | The frontend ecosystem's standard indent |
| `editor.wordWrap`     | `on`   | Long lines do not scroll sideways |
| `files.eol`           | `"\n"` | Uniform LF, no whole-file diffs |

Expanding the HTML skeleton with `!` and Tab depends on Emmet's Tab trigger; the configuration is in [Emmet Tab expansion in VS Code](../vscode/vscode-emmet-tab.md). Add the remaining extensions as needed, and do not install twenty at once — extension configuration and pitfalls are in [VS Code extension configuration](../vscode/vscode-extensions-config.md).

**Acceptance**: create a new `.html` file, type `!` and press Tab to expand the skeleton; indentation lines up by itself on save.

### Writing the first page

Create `01-resume-html/index.html`, expand the skeleton and change three things: `<title>` to "Zhang San's résumé", `<h1>` to your name, `<p>` to a one-line introduction, then add an `<img>`.

Four lines in the skeleton must not be deleted; each one maps to a real failure:

| Line                         | Purpose      | What happens if you delete it      |
| :--------------------------- | :----------- | :--------------------------------- |
| `<!DOCTYPE html>`            | Declares standards mode | The browser drops into quirks mode and computes the box model differently |
| `lang="zh-CN"`               | Page language | Screen readers read Chinese with an English voice |
| `<meta charset="UTF-8">`     | Encoding     | Chinese text turns into mojibake    |
| `<meta name="viewport" ...>` | Viewport width | On a phone the whole page is shrunk into a tiny block |

<!-- CODEPEN D1 · Demo: a minimal page and an image -->

**Acceptance**: the browser tab shows the title you wrote; switch DevTools to 375px width and the text size does not change; break the image path on purpose and the page shows the `alt` text instead of a blank box.

### Local server and live reload

Right-click `index.html` and choose **Open with Live Server**; the address bar shows `http://127.0.0.1:5500/01-resume-html/`. After that every `Ctrl+S` reloads the browser.

Do not double-click the file to open it. Under `file://` the browser treats every file as its own origin, and calling an API in week 7 fails with CORS straight away; `127.0.0.1` is a normal web origin, and only there do relative paths behave the way they do online.

**Sticking point**: if port 5500 is taken, Live Server offers another one — accept it; if the address bar still says `file://`, you never clicked **Go Live** in the bottom-right corner.

**Acceptance**: change the `<h1>`, save, and the browser updates without you reloading, with an address starting with `127.0.0.1`.

### Git and GitHub

The whole sequence — install, configure your identity, create the repository, set up SSH — is in [Git quickstart: from install to first push](../git/git-quickstart.md); authentication is in [GitHub SSH authentication](../git/git-github-ssh.md). What follows only fixes the daily routine from week 1 onwards:

```bash
git status          # see what changed first
git add .           # stage everything
git commit -m "feat: add resume skeleton"
git push
```

Write commit messages in **Conventional Commits** ([Conventional Commits](https://www.conventionalcommits.org/zh-hans/v1.0.0/)): `feat: add skills list to résumé`, `fix: wrong avatar path`, `style: adjust card spacing`. Never `update`, never `tweaked it a bit`.

Create `.gitignore` from the start with `node_modules/`, `dist/` and `.DS_Store`.

**Acceptance**: `git log --oneline` shows at least 3 entries (5+ by the end of the week); the GitHub repository page shows the files; change one more line locally, push, and the new content shows up on the web.

**Sticking point**: when a push fails, look at the error type first — [GitHub push failures](../git/github-push-failures.md) covers authentication, proxy and non-fast-forward; for whole-file diffs on Windows see [Git line endings](../git/git-line-endings.md); if you committed a file you should not have, roll back with [Git undo and rewriting commit history](../git/git-undo-and-rewrite.md) instead of deleting the repository and starting over.

### HTML: learn these 10 tag groups first (2.5 hours)

Do not memorise a tag table; get to the point where these 10 groups let you organise content clearly:

| Tag                                   | Purpose    | Must remember                                          |
| :------------------------------------ | :--------- | :----------------------------------------------------- |
| `h1`–`h6`                             | Heading levels | One `h1` per page, never skip a level              |
| `p`                                   | Paragraph  | Do not force line breaks with `<br>`                   |
| `a`                                   | Link       | `href`; for a new window add `target="_blank"` and `rel="noopener"` |
| `img`                                 | Image      | `src` plus `alt`; `alt` describes the content, not "image" |
| `ul` / `ol` / `li`                    | Lists      | Navigation is a list, not a pile of `a`                |
| `div` / `span`                        | Non-semantic containers | Use a semantic tag whenever one fits       |
| `header` / `nav` / `main` / `footer`  | Page regions | One `main` per page                                  |
| `form` / `input` / `button` / `label` | Forms      | A `label`'s `for` equals the `input`'s `id`            |
| `table`                               | Tables     | Data only, never layout                                |
| `section` / `article`                 | Content blocks | Only use `section` when it has a heading          |

Four rules:

- **Block versus inline**: `div`, `p` and `h1` take a whole line; `span`, `a` and `img` sit on the same line as other content.
- **`class` versus `id`**: `class` repeats and is for styling; `id` is unique per page and is for anchors and `label` associations.
- **Semantics**: `header`, `nav` and `main` instead of layer after layer of `div` buys you screen-reader navigation, search-engine recognition, and your own comprehension six months later.
- **Three accessibility rules**: every image has `alt`, every form control has a `label`, and link text makes sense on its own (never "click here").

When you cannot remember a tag or attribute, see the [HTML syntax and common tasks cheat sheet](../web/html-cheat-sheet.md); to display characters like `<`, `>` and `&` on the page, see [HTML entities](../web/html-entities.md).

**Exercise**: build a "my bookmarks" page with 3 links, each with a sentence on why you saved it.

### DevTools: reading beats writing (1 hour)

Press F12; this week practise only these six panels:

| Panel          | What to use it for                 |
| :------------- | :--------------------------------- |
| Elements       | Inspect the DOM, change text or delete elements temporarily |
| Styles         | See which rule wins; a struck-through rule lost to something |
| Computed       | See the final computed value (width, height, font size, colour) |
| Console        | Read errors, run a line of JS      |
| Network        | See request status codes and JSON responses |
| Device Toolbar | Switch to 375px and simulate a phone |

A ten-minute exercise: open any site, change a heading colour; delete the navigation; find a 404 in Network; switch to iPhone SE width and watch the layout change.

Remember one thing: **changes in DevTools are temporary** — a reload wipes them. It is an operating table, not a medical record.

### Project A: pure HTML résumé (2 hours)

Build the résumé with the tags listed in "HTML: learn these 10 tag groups first", with no styling at all.

- `header`: avatar, name (`h1`), one-line introduction
- `main`: skills list (at least 5 items), education, one project
- `footer`: two or more social links, `target="_blank"` with `rel="noopener"`
- Put images in `assets/` and reference them with relative paths

**Acceptance**:

- [x] One `h1` on the whole page
- [x] Every image has a descriptive `alt`
- [x] Tab walks through every link in order, with a visible focus ring
- [ ] [W3C Validator](https://validator.w3.org/) reports 0 errors
- [ ] The commit messages show what changed at each step

<!-- CODEPEN A · Answer: pure HTML résumé -->

**Extensions**: mark up dates with `<time>`; write skill levels with `<dl>`; add a `<blockquote>` with a personal note.

## Week 2: CSS basics (10 hours)

By the end of this week: the résumé is fully styled and does not scroll sideways at phone width.

### Selectors, the cascade and specificity (2 hours)

Styles live in an external file pulled in with `<link rel="stylesheet" href="style.css">`. Inline `style` and an embedded `<style>` block are for quick experiments only.

| Selector | Syntax      | What it selects       |
| :----- | :---------- | :-------------------- |
| Tag    | `p`         | Every `p`             |
| Class  | `.card`     | Elements with `class="card"` |
| ID     | `#logo`     | The element with `id="logo"` |
| Descendant | `.card a` | Every link inside a card |
| Child  | `.card > a` | Links that are direct children of a card |
| Pseudo-class | `a:hover` | The link under the pointer |

When the same property is declared in several places, specificity decides the winner: inline styles (1000) > `id` (100) > `class` (10) > tag (1); at equal specificity **the later one wins**. Fonts and colours are inherited from the parent element; `margin` and `padding` are not.

There is only one way to tell: find the struck-through rule in the Styles panel and hover it to see which file and line it came from.

> Two rules of discipline: no `!important`; no selector nesting deeper than 3 levels. Both are the classic source of "it works today, and in three months nobody dares touch it".

**Acceptance**: break a style so it stops applying, and you can point at the rule in the Styles panel and say what overrode it.

### The box model (2 hours)

Every element is a box with four layers from the inside out: content → padding → border → margin.

```text
margin
  border
    padding
      content
```

By default `width` covers the content only, so an element with `width: 300px; padding: 20px; border: 1px` actually occupies 342px. Set `box-sizing: border-box` globally on `*`, `*::before` and `*::after` and width and height include padding and border — the modern CSS default.

<!-- CODEPEN D2 · Demo: box-sizing, both modes side by side -->

Two pitfalls you will actually hit:

- **Margin collapsing**: two stacked blocks take the larger of the two margins, not their sum. Do not use margins for vertical spacing; use `gap`.
- **Parent-child margin bleed**: a child's `margin-top` pushes through the parent. Add `padding-top` or `display: flow-root` to the parent.

**Acceptance**: how wide is `width: 300px; padding: 20px` under each `box-sizing` mode? 340px and 300px means you have it.

### Units, fonts and colours (2 hours)

| Unit      | Relative to                              | When to use it                   |
| :-------- | :--------------------------------------- | :------------------------------- |
| `px`      | Nothing                                  | Borders, hairlines, icon sizes   |
| `rem`     | The root font size (16px by default)      | Font sizes and spacing that follow the user's text size |
| `em`      | The element's own font size (in `font-size`, the parent's) | Spacing relative to a component |
| `%`       | The parent element                       | Widths, heights, images          |
| `vw`/`vh` | The viewport                             | Full-screen sections             |
| `ch`      | Character width                          | Body text line length            |

Four typography rules of thumb: body text at `16–18px`; line height as a unitless number around `1.6`; body line length capped at `65ch` (45–75 characters per line reads most comfortably); fluid heading sizes with `clamp()`, e.g. `clamp(1.75rem, 4vw, 2.5rem)`, so they neither crowd on small screens nor drift apart on large ones.

Start with a system font stack — zero loading cost: `system-ui, -apple-system, "Segoe UI", "Microsoft YaHei", sans-serif`. When you do need Google Fonts, the meaning of each `<link>` parameter and the steps to swap it in are in [How to use Google Fonts in CSS](../web/how-to-use-googel-frots-in-css-dev.md).

Colours can be `#rrggbb` or `hsl()`; what matters is contrast: at least 4.5:1 for body text against the background and 3:1 for large text. DevTools' colour picker marks pass or fail directly.

### Project B: styling the résumé

- External CSS, a centred container with a 720px maximum width
- Card-style sections: rounded corners, shadow, padding
- The avatar cropped to a circle without distorting the aspect ratio
- The underline slides in on link hover (`transition`)
- Font sizes, line heights and colours as recommended in "Units, fonts and colours"

**Acceptance**:

- [ ] No horizontal scrollbar at 375px
- [ ] Zero inline styles; everything lives in `style.css`
- [ ] Body-to-background contrast ≥ 4.5:1 (select the body text, right-click, inspect, then click the colour swatch in the Styles panel to see the colour and the contrast ratio)
- [ ] Links and buttons have a visible focus style when tabbing
- [ ] The avatar is round and undistorted (`border-radius: 50%` plus `object-fit: cover`)
- [ ] At 200% browser zoom the text neither overlaps nor overflows

<!-- CODEPEN B · Answer: styled résumé -->

**Sticking point**: the container has both `width: 100%` and `padding`, so its total width exceeds the screen and a horizontal scrollbar appears — exactly what `box-sizing` in "The box model" solves.

## Week 3: Flex, Grid and responsive layout (12 hours)

By the end of this week: a three-page static blog with three columns on desktop, two on tablet and one on phone.

### Flex: one-dimensional layout (3 hours)

Add `display: flex` to the container and the children line up in a row. The container handles the whole, the items handle themselves:

| Property          | Applied to | Effect                                            |
| :---------------- | :----- | :------------------------------------------------ |
| `flex-direction`  | Container | Main axis: `row` horizontal, `column` vertical  |
| `justify-content` | Container | Main-axis alignment: `flex-start`, `center`, `space-between` |
| `align-items`     | Container | Cross-axis alignment, usually `center`          |
| `flex-wrap`       | Container | Wrap when there is no room                        |
| `gap`             | Container | Spacing between items, cleaner than margin        |
| `flex`            | Item   | `1` means take the remaining space                |

Three patterns that cover most needs: a navbar with `justify-content: space-between` plus `align-items: center`; horizontal and vertical centring with `justify-content: center` plus `align-items: center` (the container needs a height); a fixed sidebar with `flex: 0 0 240px` and a main area with `flex: 1`.

<!-- CODEPEN D3 · Demo: navbar, centring and sidebar in Flex -->

One pitfall you will definitely hit: long text inside a Flex child blows the container open, because its minimum width defaults to the content width. Add `min-width: 0` to the child and it wraps or ellipsises normally.

### Grid: two-dimensional layout (3 hours)

`display: grid` defines the columns first, then you put things into them:

| Property                | Effect                            |
| :---------------------- | :-------------------------------- |
| `grid-template-columns` | Column widths; `repeat(3, 1fr)` is three equal columns |
| `gap`                   | Row and column spacing            |
| `grid-column: span 2`   | This item spans two columns       |
| `grid-template-areas`   | Draw the page skeleton with names |
| `place-items: center`   | Centre every item in the container |

One line solves "responsive card lists": `grid-template-columns: repeat(auto-fit, minmax(240px, 1fr))`. A wide container gets more columns, a narrow one drops to a single column, and no media query is needed.

`grid-template-areas` is the clearest way to build a page skeleton: three rows and two columns of header / sidebar + content / footer, where changing the layout means changing one string.

<!-- CODEPEN D4 · Demo: auto-fitting card grid plus a page skeleton -->

**Which one to use**: Flex for a single row or column; Grid when you need rows and columns at once, or cards that reflow by themselves. They nest; neither replaces the other.

### Responsive and mobile first (2 hours)

`<meta name="viewport">` is already in place; what is left is breakpoints. Mobile first means **the default styles are written for the phone**, then added to with `min-width`.

| Breakpoint | Typical layout     |
| :------- | :----------------- |
| Default  | One column, vertical navigation |
| `640px`  | Two card columns   |
| `768px`  | Horizontal navigation, two-column body |
| `1024px` | Three card columns |

Choose breakpoints from the content, not by copying device sizes — the breakpoint is wherever the layout starts to look bad.

Images blow containers open by default; add `img { max-width: 100%; height: auto; }` globally. On phones, let the navigation wrap first (`flex-wrap: wrap`) and save the collapsed menu for week 6, once you know JS.

<!-- CODEPEN D5 · Demo: one HTML file, three layouts -->

**Acceptance**: no horizontal scrollbar at 375, 768 or 1440; no overlapping text at 200% zoom.

### Project C: three-page static blog (4 hours)

Three pages: `index.html` with the post list, `post.html` with a post, `about.html` with an about page. Use placeholder content for the posts; the point is layout and navigation.

- Navigation with Flex — logo left, three menu items right — plus `aria-current="page"` on the current page
- The post list with Grid's `auto-fit`, no hard-coded column count
- One `style.css` shared by all three pages
- `header` / `nav` / `main` / `footer` on every page

**Acceptance**:

- [ ] All three pages reach each other, and the navigation shows where you are
- [ ] The layout holds at 375, 768 and 1440 with no horizontal scrolling
- [ ] The column count comes from `auto-fit` and changes as the window resizes
- [ ] Every image has `alt`, and `max-width: 100%` is applied
- [ ] No `!important` anywhere on the site
- [ ] The commit history shows the three stages: skeleton → styling → responsive

<!-- CODEPEN C · Answer: three-page static blog -->

**Extensions**: add a table-of-contents sidebar to the post page (a two-column Grid); make cards lift on hover (`transform` plus `transition`).

## Week 4: Style tooling, CSS frameworks and going live (10 hours)

By the end of this week: the blog rewritten on a framework, with a URL somebody else can open.

### Organising CSS (2 hours)

Three things, and your CSS stops getting away from you:

- **Variables**: colours, spacing, radii and font sizes all in `:root`, so changing the theme is one edit.
- **Naming**: lowercase with hyphens, named after the component (`.site-header`, `.post-card`), not after the appearance (`.red`, `.left`).
- **Order**: reset → variables → base elements → layout → components → utilities. Add new styles to the matching section, not to the end of the file.

Past 300 lines, split into `base.css`, `layout.css` and `components.css` and link them in that order in the HTML.

### Picking a CSS framework (3 hours)

| Framework      | What it gives you                | Good for                     |
| :------------- | :------------------------------- | :--------------------------- |
| Bootstrap 5    | Ready-made components: navbar, cards, buttons, forms | Seeing a result fastest, and accepting the default look |
| Tailwind CSS 4 | Atomic classes, styles written straight into the HTML | Precise design control, and remembering class names |

Pick one, learn one. Beginners should start with Bootstrap: copy a component and it works, so the feedback is immediate. Tailwind's advantage is never inventing class names and never jumping between files to change a style; the price is longer HTML.

Migrate in three steps, not one rewrite: build the skeleton with the framework's container and grid → swap the navbar, cards and buttons for framework components → delete the old CSS that is no longer used. To override framework styles, change its CSS variables (Bootstrap's `--bs-*`), not `!important`.

### Deploying (2 hours)

Three routes, pick one:

| Platform     | Good for         | Key point                              |
| :----------- | :--------------- | :------------------------------------- |
| GitHub Pages | Purely static, zero config | Repository Settings → Pages → choose the branch and root directory |
| Vercel       | Frontend projects, SPA included | Import the repository, choose Other as the framework, `.` as the output directory |
| Netlify      | Same, drag and drop | Drag the folder into the dashboard   |

A GitHub Pages project site lives at `https://username.github.io/repo-name/`, **with an extra path segment**. So use relative paths for styles and images (`./style.css`); `/style.css` is a guaranteed 404 online. The mechanism is explained in [How a static blog works](../hugo/how-static-blog-works.md).

After deploying, do three things: open it once on mobile data (not the same Wi-Fi, which rules out "it only works for me"); check Network in DevTools for 404s; send the link to a real person and have them open it.

### Project D: the framework blog goes live

Take the three pages from week 3, rewrite the home page and the post page with the framework, then deploy.

**Acceptance**:

- [ ] The live URL opens directly and is not `localhost`
- [ ] The navigation works and nothing scrolls sideways at phone width
- [ ] The CSS is at least 30% shorter than in week 3 (write both numbers in the README)
- [ ] No `!important` was used to fight the framework
- [ ] The first line of the README is the live URL

**Extensions**: attach a custom domain; add a 404 page.

## Week 5: JavaScript language core (13 hours)

By the end of this week: two small games you can play, with no inline `onclick` anywhere in the code.

### How the code runs (1 hour)

Put `<script src="main.js" defer></script>` in the `<head>`; `defer` guarantees it runs after the DOM is parsed. Putting it at the end of `<body>` also works, but do not do neither — the script runs before the elements exist, `querySelector` returns `null` and everything after that throws.

The console is the main battlefield: `console.log` for values, `console.table` for arrays and objects, `console.dir` for an object's structure. Three lines of an error are enough to locate it: the error type, the message, and `file:line`.

```text
Uncaught TypeError: Cannot read properties of null (reading 'addEventListener')
    at main.js:12
```

There is only one meaning here: the selector on line 12 did not match an element. Log `document.querySelector("#btn")` on the line above to see whether it is `null`, then check the id spelling and when the script runs.

Breakpoint debugging: click a line number in the Sources panel to set a red dot, reload, and execution stops there — F10 steps over, F11 steps into a function, hovering shows variables. Faster than ten `console.log` calls.

### Values and types (2 hours)

Prefer `const`; use `let` only when you need to reassign; skip `var`. Seven primitive types: `string`, `number`, `boolean`, `null`, `undefined`, `symbol`, `bigint`; everything else is an object.

Template strings use backticks: `Hello, ${name}`. Always compare with `===`; `==` coerces. Memorise the six falsy values: `false`, `0`, `""`, `null`, `undefined`, `NaN` — everything else is truthy.

The full rules for `typeof` and type conversion, and pitfalls like `typeof null === "object"`, are in [JS type checking and type conversion](../javascript/js-type-conversion.md) and are not repeated here.

**Acceptance**: work out `1 + "2"` (`"12"`), `"3" * "2"` (`6`) and `[] + []` (`""`) in your head and explain why.

### Control flow (1.5 hours)

`if / else if / else` for branches; the ternary operator for a simple either-or. Learn `for` and `for...of` first, and `forEach` for iterating arrays.

Two habits from day one: **return early** to flatten nested `if`s; use `for` when you need the index or need to break out, and `forEach` when you are only iterating.

**Exercise**: print 1 to 100, with `Fizz` for multiples of 3, `Buzz` for multiples of 5 and `FizzBuzz` for multiples of 15. If you cannot, the condition order is not clear in your head yet.

### Functions (2 hours)

A function wraps logic: arguments in, `return` out. Three ways to write one: `function add(a, b) { ... }` is a declaration, `const add = function (a, b) { ... }` an expression, `const add = (a, b) => a + b` an arrow function. Declarations suit top-level functions; arrow functions suit callbacks and short logic.

Default parameters such as `function greet(name = "guest")` handle missing values. Aim for **pure** functions: same input, same output, no mutation of outer variables — those are the easiest to test and the easiest to reuse.

Arrow functions' `this`, default parameters, rest parameters and the ASI pitfall of a newline before `return` are in [Functions, this and parameters](../javascript/js-function-and-this.md).

**Exercise**: `formatPrice(1230)` returns `"¥12.30"`; `clamp(n, min, max)` keeps a number inside a range.

### Arrays and objects (2.5 hours)

Arrays order things, objects describe things, and together they are the most common data shape on the frontend: `[{ id, name, price }]`.

| Operation | Methods                                          |
| :----- | :----------------------------------------------- |
| Add and remove | `push`, `pop`, `shift`, `unshift`, `splice` |
| Subsets | `slice`, `filter`                              |
| Transform | `map`, `reduce`                              |
| Search | `find`, `findIndex`, `includes`, `some`, `every` |
| Sort   | `sort` (mutates the array; the comparator returns a number) |

The big three for objects: destructuring `const { name } = product`, spreading `{...product, price: 9}`, optional chaining `user?.address?.city`. `JSON.stringify` and `JSON.parse` are the most-used conversions between objects and strings — week 7's localStorage depends on them.

**Exercise**: given a list of products, filter out everything under 50, turn the names and prices into `<li>` strings, `join("")` them and insert the result into the page in one go.

### Scope and strict mode (1 hour)

`let` and `const` are block-scoped and `var` is function-scoped — which is why a callback always sees the last value when you declare a loop index with `var`.

Strict mode turns silent failures into errors, such as assigning to an undeclared variable. Modern projects get it by default through modules or a bundler; in a plain `<script>` it is worth adding the line explicitly. The mechanism and the scope-chain lookup rules are in [JavaScript strict mode and the scope chain](../javascript/use-strict.md).

### Project E: counter (1.5 hours)

Follow along with [Building a counter from scratch](../javascript/counter.md); it has four iterations and a self-test round at the end.

**Acceptance**:

- [ ] `+`, `−` and `Reset` all work
- [ ] Negative numbers turn red, positive green, zero black
- [ ] The console shows no errors
- [ ] Events are bound with `addEventListener`; there is no `onclick` in the HTML

**Rework it**: add keyboard support (the `+`, `-` and `0` keys); move the colour values into CSS variables.

### Project F: number guessing (1.5 hours)

Follow along with [Building a number-guessing game from scratch](number-guessing-game.md).

**Acceptance**:

- [ ] The random number is 1–100 and is regenerated every round
- [ ] It says "too high / too low / correct"
- [ ] It shows how many guesses have been made, and offers "play again" after a win
- [ ] Empty, non-numeric and out-of-range input is reported without crashing

**Rework it**: keep the guess history in a list; limit the player to 10 attempts.

## Week 6: DOM, events and forms (12 hours)

By the end of this week: a todo list with full CRUD, and a malicious string in a task does not pop an alert.

### Querying and changing the DOM (2.5 hours)

| Operation      | Syntax                                                     |
| :------ | :---------------------------------------------------------- |
| Query one  | `document.querySelector(".card")`                          |
| Query all  | `document.querySelectorAll("li")`, an array-like — use `forEach` |
| Change text  | `el.textContent = "New heading"`                        |
| Change HTML | `el.innerHTML = "<span>...</span>"`                      |
| Change classes  | `el.classList.add / remove / toggle / contains`         |
| Change attributes  | `el.dataset.id`, `el.setAttribute("aria-expanded", "true")` |
| Create nodes  | `document.createElement("li")` plus `append`              |

Two hard lines:

- **Always render user input with `textContent`**. Building HTML from user input with `innerHTML` is XSS: a task text of `<img src=x onerror=alert(1)>` pops an alert the moment the page reloads.
- **Static styles belong in CSS**; `el.style` is only for values that can be computed at runtime, such as a progress bar width.

### Events and delegation (3 hours)

`addEventListener("click", handler)` is the only recommended form: it allows several listeners on one element and is easy to remove (pass the same function reference).

Two properties of the event object are the easiest to mix up: `e.target` is the element actually clicked (possibly a `<span>` inside), while `e.currentTarget` is the element the listener is bound to. Events bubble up from the target, which is the basis of **event delegation**: bind one listener on the list container and use `e.target.closest("li")` to find the row that was clicked. Add or remove a hundred rows and you never rebind.

<!-- CODEPEN D6 · Demo: deleting list items with event delegation -->

Common events: `click`, `input` (fires on every keystroke), `change` (on blur or option change), `submit` (form submission), `keydown` (a key). `e.preventDefault()` stops the default behaviour — needed for both form submission and link navigation.

### Forms and validation (2 hours)

HTML gives you one free layer of validation: `required`, `type="email"`, `type="number"`, `minlength`, `pattern`. A `label`'s `for` must equal the control's `id`, so clicking the text focuses it too.

The JS layer does three things: listen for `submit` and call `preventDefault`; run business validation with `form.checkValidity()` or item by item; disable the button on submit so a double click cannot submit twice. Read the values with `new FormData(form)` plus `Object.fromEntries`, which is steadier than a `querySelector` per field.

### Project G: todo v1 (4.5 hours)

Settle the data structure first: `[{ id, text, done }]`. Every operation mutates the array only, then calls `render()` to redraw the whole list — that is "data-driven UI", and week 8's React is simply that mechanism built in.

Feature list: an input plus an "add" button (Enter also adds), ticking items off (with a line through them), deleting a single item, a remaining count at the bottom, and an empty state when the list is empty.

**Acceptance**:

- [ ] Empty input and whitespace-only input add nothing
- [ ] Both Enter and the button add, without adding twice
- [ ] `<img src=x onerror=alert(1)>` as a task text does not pop an alert
- [ ] The remaining count updates after a delete
- [ ] Event delegation is used, so new tasks need no new listeners
- [ ] A reload clears the list (v1 should clear; persistence is next week)

<!-- CODEPEN G · Answer: todo v1 -->

**Extensions**: double-click a task's text to edit it; add "complete all / clear completed".

## Week 7: Persistence, async and animation (14 hours)

By the end of this week: the todo list survives a reload, the pomodoro is still accurate after a tab switch, and the weather app handles three states.

### localStorage (2 hours)

It only stores strings, so `JSON.stringify` objects on the way in and `JSON.parse` on the way out. Prefix and version the key (`todo.v1`), and give the read a fallback: `JSON.parse(localStorage.getItem("todo.v1") ?? "[]")`.

Wrap it in `try/catch` and fall back to an empty array when parsing fails — a user who edited storage by hand, or an older data shape, makes `JSON.parse` throw, and not handling that means a blank page.

Three limits: about 5MB of capacity; shared per origin, so a different port is different data (5500 and 5173 do not see each other); never store passwords or tokens.

### Timers and time (2 hours)

`setInterval` and `setTimeout` return ids, and `clearInterval` / `clearTimeout` cancel them. Do not implement a countdown with `count--` once a second: timers drift by themselves, and background tabs are throttled to once a second, so ten minutes in you are tens of seconds off.

The correct approach is to remember the end timestamp: compute `endAt = Date.now() + 25 * 60 * 1000` once at the start, then each tick computes the remainder with `Math.max(0, endAt - Date.now())`.

That way, switching to another tab for five minutes and coming back still shows the right remainder. Pad the display with `String(min).padStart(2, "0")`.

**Acceptance**: pausing and resuming does not reset; after 5 minutes in another tab the remainder matches real time.

### fetch and the three states (3 hours)

A request is three steps: `const res = await fetch(url)` for the response, check `res.ok`, then `await res.json()` to parse. Throwing when `res.ok` is `false` is far easier to debug than waiting for `res.json()` to blow up.

**`fetch` does not reject on 404 or 500** — it only throws when the network layer fails. Without checking `res.ok`, an error page from the API gets handed to `res.json()`, which reports a parse error unrelated to the real cause. For how to diagnose status codes see [HTTP 4xx status code troubleshooting](../web/http-4xx-error.md).

The page must handle three states: loading (a skeleton or text), success (render the data) and failure (an error message plus a retry button). Add two more edges: empty results, and the **race** caused by fast typing — an earlier request that returns later overwrites the newer result, so cancel the previous one with `AbortController`.

<!-- CODEPEN D7 · Demo: fetch's loading / success / failure states -->

Security reminder: an API key in frontend code is always visible. Only use keys with a limited free quota and treat the quota running out as your circuit breaker; do not count on hiding it.

### Project H: todo v2 (2 hours)

Rework v1: write to localStorage after every add, edit and delete, and read it back on load; add "clear all"; split the HTML, CSS and JS into separate files.

**Acceptance**:

- [ ] The data is still there after a reload, and after closing and reopening the tab
- [ ] After clearing, a reload is still empty
- [ ] The stored JSON is readable and its field names match the code
- [ ] Setting the stored value to `{` by hand does not blank the page

<!-- CODEPEN H · Answer: todo v2 -->

### Project I: pomodoro (2 hours)

A 25-minute countdown with start / pause / reset and a break prompt at zero. Use the timestamp approach from 7.2, not a decrementing counter.

**Acceptance**:

- [ ] Pausing leaves the remainder unchanged, and resuming continues from there
- [ ] The button state is correct at zero, and it cannot be started twice
- [ ] After 5 minutes in another tab the remainder is correct

<!-- CODEPEN I · Answer: pomodoro -->

**Extensions**: show the remainder in the tab title; play a chime when it ends.

### Project J: weather app (3 hours)

Sign up for [OpenWeatherMap](https://openweathermap.org/) for a free key, request `https://api.openweathermap.org/data/2.5/weather?q=Beijing&appid=KEY&units=metric&lang=zh_cn`, and display the temperature, the weather description and the icon.

**Acceptance**:

- [ ] Empty input sends no request
- [ ] A loading state shows while the request is in flight
- [ ] A missing city says "city not found" instead of a blank page or `undefined`
- [ ] Being offline shows an error and a retry
- [ ] The key lives in a separate config file, excluded by `.gitignore`, with the README explaining how to set it

<!-- CODEPEN J · Answer: weather app -->

A newly registered key may not work immediately; wait a few minutes and try again. The city name in `q=` is URL-encoded by the browser automatically, so you never escape it by hand.

### Project K: ball battle (optional, 4 hours)

Follow along with [Ball Battle: pixel-style ball combat](../javascript/ball-battle.md); it goes from drawing a rectangle to collisions, particles and an ES module refactor. This is the on-ramp to canvas and game development.

**Acceptance**: use `requestAnimationFrame` rather than `setInterval`; move by the delta between two frames, `dt`, so the speed is the same on a 120Hz screen; bounce correctly off the edges; clicking adds a ball.

## Week 8: Vite and React (14 hours)

By the end of this week: an SPA with search, a list, a detail page and routing, deployed online.

### Node, npm and Vite (2 hours)

Installing Node and a package manager, mirrors and the common commands are in the [npm, pnpm and Node.js guide](../web/npm-pnpm-nodejs-guide.md). Here we only run the scaffold:

```bash
npm create vite@latest cocktail-explorer -- --template react
cd cocktail-explorer
npm install
npm run dev
```

Open `http://localhost:5173` and seeing the default page means success. Keep the three commands apart: `npm run dev` for local development (hot reload), `npm run build` produces `dist/`, `npm run preview` serves the build locally. `node_modules` never goes into git, and neither does `dist`.

### Components, props and state (3 hours)

Split the page into components; a component is a function returning JSX, with a capitalised name. Props are read-only inputs passed down from the parent; state is the component's own memory, declared with `useState`.

This roadmap uses React as the example; Vue works just as well, with single-file components, `ref`, `onMounted` and Vue Router as the equivalents, and the HTML/CSS/JS part unchanged.

Three old habits you have to drop:

- **Do not touch the DOM directly.** Change state to change the UI; React redraws.
- **Do not mutate arrays and objects.** Use `setItems([...items, newItem])`; an in-place `push` triggers no render.
- **Key list items by a stable id**, not by the array index — deleting a middle item makes the index point at the wrong element.

Write events as `onClick={() => setCount(count + 1)}`, never `onClick={setCount(count + 1)}` (that runs during the render).

<!-- CODEPEN D8 · Demo: React state, lists and conditional rendering -->

### Side effects and data fetching (3 hours)

The render function must be pure; requests, timers and subscriptions are side effects and belong in `useEffect`. The dependency array decides when it reruns: `[]` runs once, `[query]` runs when `query` changes, and no array at all runs on every render.

The returned function is the cleanup, for cancelling requests and clearing timers — without cleanup the component keeps calling `setState` after it unmounts and the console fills with warnings. In development `StrictMode` runs effects twice on purpose as a stress test; the answer is a proper cleanup function, not a flag that dodges it.

### Routing (2 hours)

After `npm install react-router-dom`, wire two routes with `BrowserRouter`, `Routes` and `Route`: `/` for the search page and `/cocktail/:id` for the detail page. Navigate with `Link`, not `<a>` — the latter reloads the whole page and the SPA is pointless. The detail page reads the id with `useParams()` and then fetches. Add a `*` route for 404.

Remember the SPA fallback when deploying: on Vercel add a rewrite that sends every path back to `/index.html`; on Netlify put `_redirects` in the root directory. Without it, opening a detail URL directly 404s, because no such file exists on the server.

### Project L: cocktail SPA (4 hours)

Use [TheCocktailDB](https://www.thecocktaildb.com/api.php) (free, no key): search with `search.php?s=name`, look up details with `lookup.php?i=id`.

- Search page: an input plus a button, Enter also searches, empty input sends nothing
- List page: image plus name in a grid, click through to the detail
- Detail page: image, ingredient list (filtering out empty ingredient fields), instructions
- Every state covered: loading, success, no results, error, image failed to load

**Acceptance**:

- [ ] Search, list, detail and back all work
- [ ] Opening `/cocktail/11007` directly and reloading does not 404 (the fallback is configured)
- [ ] No results says "not found" instead of showing a blank page
- [ ] A failed request offers a retry button
- [ ] The list `key` is `idDrink`
- [ ] The live URL is reachable and written into the README

<!-- CODEPEN L · Answer: cocktail SPA -->

**Extensions**: filter by ingredient; put the search term in the URL (`?q=margarita`) so a reload keeps it.

## Wrapping up: portfolio and résumé (4 hours)

After week 8 you have six projects — résumé, deployed blog, todo, pomodoro, weather, SPA — plus three follow-along games: counter, number guessing, ball battle. Turning them into a portfolio takes three steps.

**One: a portfolio page.** Pick 6 projects and give each four things: a screenshot, a one-line description, the stack, and links to both the live site and the source. Host it on Vercel and put the URL on your résumé.

**Two: a README for every repository.** Six sections: what the project is, a screenshot, the stack, how to run it locally, the live URL, and the problems you hit and how you solved them. That last section is the most valuable one in an interview: it proves you actually built the thing rather than copied it.

**Three: put results on the résumé, not process.** Turn "made a cocktail app with React" into "cocktail search app built with React and React Router; search responds in under 300ms; deployed and live; 12 components in the source". Numbers, links, things that can be verified.

## Self-assessment: which level are you at

### L1 Static pages (weeks 1–4)

- Build and deploy a three-page site from an empty file, without a tutorial
- Explain the box model, specificity and `box-sizing`
- Write one common layout from memory in each of Flex and Grid
- No horizontal scrolling and no distorted images at phone width

### L2 Vanilla interaction (weeks 5–7)

- Full CRUD plus persistence in vanilla JS
- Read a console error and locate the exact line
- Handle loading, success, failure and empty results with `fetch`
- Know why user input must not go through `innerHTML`

### L3 Frameworks (week 8)

- Split a page into components and organise the data flow with props and state
- Explain why direct DOM manipulation is out
- Configure routing, and know why a deployed SPA needs a fallback
- Deploy a routed project on your own

### L4 Next stops

- **TypeScript**: add types to an existing project, starting with props and API return values
- **Testing**: unit tests with Vitest, one end-to-end test with Playwright
- **Tooling**: ESLint, Prettier configuration, Git hooks, CI
- **Deeper framework work**: state management, server-side rendering (Next.js / Nuxt), performance
- **Backend**: Node with a database, or walk through [the Express generator scaffold](../web/npx-express-generator-guide.md) to get a feel for an API

## What to do when you are stuck

### Read three lines of the error

The last line is the error type and message, the one before it the file and line number; open that line and see which variable is used. Log that variable first and check whether it is `null`, `undefined` or a misspelled selector. Most "weird bugs" are "I thought I had the element and I did not".

### The 30-minute rule

| Time        | What to do                                 |
| :--------- | :----------------------------------------- |
| 0–10 minutes | Read the error, log intermediate values at the key points |
| 10–20 minutes | Check the matching MDN entry, search the exact error in quotes |
| 20–30 minutes | Start a fresh CodePen with only the minimum code that reproduces the problem |
| After 30 minutes | Ask an AI, giving it the information in the template below |

```text
Goal: I want the search box to trigger a query on Enter
Code: <the minimum relevant code>
Error: <the full error, including file and line>
Tried: <what you changed, and what happened>
Expected: <current behaviour vs expected behaviour>
```

Those five lines carry far more than "my code does not work, please take a look". How to choose AI tools and save tokens is in the [AI usage guide for programmers](../ai/ai-usage-guide-for-programmers.md).

### Six places people give up

| Sticking point            | Countermeasure                                             |
| :----------------- | :-------------------------------------------------------- |
| Cannot install the environment | Write code in CodePen first; solve the environment at the weekend and do not let it block the learning |
| Cannot turn a design into CSS | Copy an existing page, then change it; taste comes from volume |
| Understand the tutorial but cannot write it | Close the tutorial and rewrite from a blank file; go back only if you cannot |
| Stuck halfway through a project | Cut features down to a minimum viable version and get it running |
| Two weeks in with no feedback | Post a screenshot of your work every Sunday; public progress is the cheapest positive feedback |
| Dozens of tutorials bookmarked | Follow this one roadmap only and pretend the rest of the bookmarks do not exist |

## Resources

### Documentation

- [MDN Web Docs](https://developer.mozilla.org/zh-CN/): the authoritative reference for HTML/CSS/JS, the first stop for any API
- [JavaScript.info](https://zh.javascript.info/): from language mechanics to the browser, with solid examples
- [web.dev Learn](https://web.dev/learn): systematic courses on CSS, performance and accessibility
- [CSS-Tricks Flexbox guide](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) and [Grid guide](https://css-tricks.com/snippets/css/complete-guide-grid/): every property explained in two diagrams
- [roadmap.sh frontend roadmap](https://roadmap.sh/frontend): for finding gaps, not for finishing in one go
- [Can I use](https://caniuse.com/): whether a CSS/JS feature is usable yet

### Tools

- [CodePen](https://codepen.io/): small demos, reproducing problems
- [W3C Validator](https://validator.w3.org/): HTML structural errors
- [Lighthouse](https://developer.chrome.com/docs/lighthouse/overview): built into DevTools, runs performance and accessibility checks
- [Vercel](https://vercel.com/), [Netlify](https://www.netlify.com/): static sites and SPA hosting

### APIs to practise on

- [TheCocktailDB](https://www.thecocktaildb.com/api.php): cocktail data, no key needed, good for a first real request
- [OpenWeatherMap](https://openweathermap.org/): weather, free key, good for practising error handling
- [JSONPlaceholder](https://jsonplaceholder.typicode.com/): fake data endpoints, good for lists and details

## Conclusion

Finishing and committing that pure HTML résumé from week 1 matters more than which roadmap you pick; finish week 8 and you have six presentable projects and a stack you can explain clearly. If any week gets stuck, go back to that week's acceptance list, fill in the boxes you could not tick, and then move on.
