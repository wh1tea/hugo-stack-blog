---
title: "YAML Basics: Syntax and Pitfalls"
slug: yaml-intro
date: 2026-08-16T22:28:16+08:00
description: YAML syntax, data types, lists and mappings, block scalars and the pitfalls around them, with a worked Hugo front matter example.
tags:
  - yaml
  - hugo
  - configuration
categories:
  - tutorial
---

YAML (YAML Ain't Markup Language) is a configuration-oriented data serialisation format. It expresses the same data structures as JSON but puts readability first. Hugo's front matter, GitHub Actions workflows, Docker Compose files, Ansible playbooks and Kubernetes manifests are all written in YAML.[^1]

It reads more comfortably than JSON, and the price is implicit type conversion — `001` turns into a number, `yes` is taken as a boolean, and a single tab character breaks the whole file. What follows runs from syntax to pitfalls and ends with the front matter block at the top of every post on this site.[^2]

## Basic syntax

YAML rests on two things: **key-value pairs** and **indentation**:

```yaml
# key: value — a space after the colon is mandatory
title: My Blog
author: wh1tea

# Indentation expresses nesting; use spaces, never tabs
site:
  name: wh1tea's blog
  language: zh
```

Three points to remember:

- Indent with spaces (two is the convention) and **never with tabs** — mixing the two fails to parse outright
- A leading `#` starts a comment that runs to the end of the line
- Keys are strings by default; values can be any data type

## Data types

| Type     | Examples                                  | Notes                                                    |
| :------- | :---------------------------------------- | :------------------------------------------------------- |
| String   | `hello`, `"hello"`, `'hello'`             | A bare string is the common case; quote it for special characters |
| Number   | `42`, `3.14`, `1e3`, `0x1F`                | Integer / float / scientific notation / hexadecimal      |
| Boolean  | `true`, `false`                           | YAML 1.2 recognises only these two                       |
| Null     | `null`, `~`, left empty                   | All three are equivalent                                 |
| Date/time | `2026-08-16`, `2026-08-16T22:00:00+08:00` | A bare date is parsed as a date object (see the pitfalls) |

On quoting: double quotes allow escapes (`"\n"` is a newline), single quotes are literal. Quote any string that needs a leading zero preserved or that contains `:` or `#`.

## Lists and mappings

A list (array) starts each item with `-`, or uses the inline form `[...]`:

```yaml
tags:
  - yaml
  - hugo
  - config

# equivalent inline form
tags: [yaml, hugo, config]
```

A mapping (object) is just key-value pairs, nested to any depth. A list of mappings is the most common shape in configuration files:

```yaml
menu:
  - name: Home
    url: /
  - name: Archives
    url: /archives/
```

## Block scalars

Long text uses block scalars: `|` preserves newlines and `>` folds them into spaces:

```yaml
description: |
  First line
  Second line

summary: >
  This whole paragraph
  will be folded
  into one line
```

`|` suits code blocks and anything whose formatting must survive; `>` suits long paragraphs. A trailing newline is kept, and `|-` or `>-` strips it.

## Anchors and aliases

Define an anchor with `&` and reference it with `*` to avoid repeating configuration:

```yaml
defaults: &defaults
  timeout: 30
  retries: 3

job-a:
  <<: *defaults
  command: build

job-b:
  <<: *defaults
  command: deploy
```

`<<` is the merge key, which expands the anchor's contents into the current mapping. It earns its keep when several environments or CI jobs share configuration.

## Common pitfalls

- Tab indentation. YAML accepts only spaces, and an editor that looks fine may still contain tabs — check indentation first when parsing fails.
- Leading zeros become numbers. `001` parses as `1`, so quote student numbers, IDs and version strings as `"001"`.
- `yes` / `no` / `on` / `off` are boolean traps. YAML 1.1 parsers (older PyYAML, for example) read them as booleans; quoting them, or writing `true` / `false`, removes the ambiguity.
- A colon needs a space after it. `key:value` fails to parse unless the whole string is quoted.
- Bare dates get parsed. `date: 2026-08-16` becomes a date object and may be re-emitted in a different format; quote it to keep the string.
- Values starting with special characters need quotes. `*`, `&`, `!`, `|`, `>` and `@` are syntax symbols at the start of a value, so quoting is the safe move.
- Chinese text needs no quoting — YAML is UTF-8 natively — but never use the full-width colon `：` as the key-value separator[^3].

## Using it with Hugo

The front matter at the top of every post on this site is a YAML block, and two conventions matter most:

- `tags` / `categories` use block sequences (one `-` per line) rather than inline arrays
- `date` uses RFC3339 with a timezone (`2026-08-16T22:28:16+08:00`) to avoid ambiguity
- `slug` must be written explicitly; a Chinese title without one gets URL-encoded into gibberish

The full front matter reference is in the [Front Matter CMS guide](../vscode/front-matter-cms.md), and a worked example of building a blog with it is in [Building a Hugo Blog](../hugo/hugo-stack-github-pages/index.md).[^4]

## Conclusion

There is not much YAML syntax to learn — half an hour gets you productive. Key-value pairs with indentation are the skeleton, lists and mappings the body, and quoting plus block scalars handle the special cases. What actually bites is implicit type conversion: `001`, `yes` and bare dates look harmless until a downstream tool receives the wrong type.

One rule covers most of it: when in doubt, quote it. Two extra quote marks cost nothing, and leaving them out can cost half an hour of debugging.

With a visual tool like Front Matter CMS you rarely write front matter by hand, but being able to read YAML is what lets you debug configuration and write CI workflows.

[^1]: [YAML specification (yaml.org)](https://yaml.org/) — the specification home and the latest Spec 1.2.2

[^2]: [Learn X in Y minutes — YAML](https://learnxinyminutes.com/docs/yaml/) — a one-page cheat sheet covering every syntax point

[^3]: [yaml-multiline.info](https://yaml-multiline.info/) — side-by-side behaviour of block scalars (`|` / `>`)

[^4]: [Hugo documentation — Front Matter](https://gohugo.io/content-management/front-matter/) — Hugo's definition of the front matter fields
