---
title: "reorder_fm.py: Reordering Markdown Front Matter in Bulk"
slug: reorder-fm
date: 2026-08-22T07:40:19+08:00
description: "One command from reorder_fm.py reorders the front matter keys across a whole directory of Markdown files, in three steps: slicing out the boundaries, rebuilding the mapping in order, and writing back idempotently."
tags:
  - hugo
  - front-matter
  - yaml
categories:
  - python
---

Every Markdown post opens with a block of metadata wrapped in `---`, called the **front matter** (title, date, tags and categories all live there). This blog's writing spec fixes the key order: `title` → `slug` → `date` → `description` → `tags` → `categories` → `image` (when present).

Keeping that order by hand is easy enough for a new post and painful once you are tidying dozens of old ones. `reorder_fm.py` under the blog repository's `scripts/` directory reorders the front matter of an entire directory recursively with a single command.[^1]

## What front matter is

Front matter is the YAML block at the top of a Markdown file, fenced by two `---` lines, holding the post's metadata:[^2]

```yaml
---
title: "My First Blog"
date: 2026-08-22
tags:
  - python
categories:
  - tutorial
---
The main text begins here.
```

Static site generators such as Hugo and Hexo read this block to render the page title, archive dates, tag pages and category pages. Without it a post has no title, no date and no tags.

## Why fix the key order

Key order does not affect the rendered output — Hugo does not care whether `title` comes before or after `date`. A uniform order is a convention for humans:

- Readability: open any post and the first thing you see is where the title, slug, date, description, tags and categories are
- Consistency: posts created in Front Matter CMS already use this order, so handwritten posts line up with the rest of the site once aligned
- Diffability: in `git diff` the same key sits in the same place, so changes are obvious

Once the convention exists, the remaining problem is how to fix the files that do not follow it, in bulk.

## Prerequisites

`reorder_fm.py` needs two things:

- Python 3 (any version)
- The `ruamel.yaml` library, which reads and writes YAML while preserving formatting[^3]

Install the dependency:

```bash
pip install ruamel.yaml
```

Under an Anaconda environment (the local `py_env`, for example) `ruamel.yaml` is preinstalled and the script runs as is. The script itself is about 110 lines and lives in the blog repository's `scripts/` directory.

## Basic usage

There is exactly one command, and the path can be either a file or a directory:

```bash
python reorder_fm.py target-file.md
python reorder_fm.py ./docs          # recurse over every .md in the directory
```

Reordering this blog's post directory from `scripts/reorder_fm.py`:

```bash
python reorder_fm.py ../content/zh/post
```

Afterwards each modified file prints an updated line with its path, and files that were already in order print an unchanged line.

### Custom key order

The default order is `title slug date description tags categories`, matching the blog spec. Pass `--order` when you need something else:

```bash
python reorder_fm.py document.md --order title date tags
```

The arguments:

| Argument  | Meaning                                                     | Default                                       |
| :-------- | :---------------------------------------------------------- | :-------------------------------------------- |
| `path`    | File or directory to process; directories are searched recursively for every `.md` | required                                      |
| `--order` | Space-separated list of keys                                | `title slug date description tags categories` |

## How the script works

The core logic is three steps: slice out the front matter, rebuild the mapping in order, write the file back.

### Finding the front matter boundaries

The first line must be `---`; find the second `---` below it and everything between the two is YAML:

```python
lines = content.splitlines()
if not lines or lines[0].strip() != "---":
    return content                      # no front matter; return unchanged

end = next(i for i in range(1, len(lines)) if lines[i].strip() == "---")
fm = "\n".join(lines[1:end])            # everything between the two --- lines
```

This is why files without front matter are skipped automatically — ordinary notes sitting in the same directory are never touched by mistake.

### Rebuilding the mapping in order

A plain Python dict does not guarantee insertion order, so the script uses `ruamel.yaml`'s `CommentedMap`, a dict subclass that preserves order:

```python
from ruamel.yaml import YAML
from ruamel.yaml.comments import CommentedMap

DEFAULT_ORDER = ["title", "slug", "date", "description", "tags", "categories"]

yaml = YAML()                            # round-trip mode
data = yaml.load(fm)

new_data = CommentedMap()
for key in DEFAULT_ORDER:                # canonical keys first
    if key in data:
        new_data[key] = data.pop(key)
for key in list(data):                   # the rest keep their relative order
    new_data[key] = data[key]
```

`ruamel.yaml`'s round-trip mode preserves comments, indentation and other formatting details as far as possible, which is what makes it a better fit for this kind of tool than `json` or a plain `yaml.safe_load`.

### Writing the file back

The reordered YAML is stitched back between the `---` fences; if anything changed the file is overwritten, and if nothing changed it is left alone:

```python
out = YAML()
out.indent(mapping=2, sequence=4, offset=2)   # match the blog spec's indentation
buf = StringIO()
out.dump(new_data, buf)
new_lines = lines[:1] + buf.getvalue().splitlines() + lines[end:]

if new_content != orig:
    open(filepath, "w", encoding="utf-8").write(new_content)
    print(f"已更新: {filepath}")
else:
    print(f"无变化: {filepath}")
```

The read-only, write-nothing-when-unchanged design means repeated runs are safe: files that already have the right order are never rewritten again and again.

## Measured results

A front matter with the keys deliberately shuffled:

```yaml
---
categories:
  - python
date: 2026-08-21
description: A test file with the key order deliberately scrambled.
tags:
  - test
title: "Test Document"
slug: "test-doc"
---
```

After running `python reorder_fm.py test.md`:

```yaml
---
title: Test Document
slug: test-doc
date: 2026-08-21
description: A test file with the key order deliberately scrambled.
tags:
  - test
categories:
  - python
---
```

The key order now matches the spec exactly. Two details are worth noting: the quotes around `title` and `slug` are normalised away, because the script always writes unquoted values, which has no effect on Hugo's rendering; and running it a second time reports that nothing changed.

## FAQ

### `ModuleNotFoundError: No module named 'ruamel'`

The dependency is missing; run `pip install ruamel.yaml` first.

### Windows Python cannot open `/mnt/...` paths

Native Windows Python does not understand WSL's `/mnt/` paths, so the argument has to be in Windows form:

```bash
python D:\Projects\hugo-stack-blog\scripts\reorder_fm.py D:\docs
```

Or use `python3` inside WSL together with `/mnt/d/...` paths.

### Will non-blog files mixed into the directory be changed?

No. The script only processes `.md` files that start with `---` and contain a complete front matter; everything else is skipped untouched.

### Keeping the quotes or custom indentation

The script always writes values unquoted, with 2-space indentation and 4-space sequence indentation. If you need something else, change the parameters of `out.indent(...)` and the dump section in the script.

## Conclusion

`reorder_fm.py` solves one very specific problem: turning the front matter key order convention into a repeatable command. The core ideas — reordering YAML with the order-preserving `CommentedMap`, and not writing to disk when nothing changed — carry over to any other "tidy up metadata in bulk" job. To go one step further, add a pre-commit check so ordering problems are caught at the source.

[^1]: `reorder_fm.py` source: `scripts/reorder_fm.py`

[^2]: Related reading: [YAML basics](../tutorial/yaml-intro.md), [Markdown guide](../tutorial/markdown-for-typora.md)

[^3]: [ruamel.yaml documentation](https://yaml.dev/doc/ruamel.yaml/)
