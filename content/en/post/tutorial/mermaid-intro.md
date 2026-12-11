---
title: Mermaid Diagram Syntax Basics
slug: mermaid-intro
date: 2023-06-25T20:25:00+08:00
description: Drawing flowcharts and pie charts from code — flowchart directions, node shapes, links and subgraphs, pie syntax, and three pitfalls that break a diagram.
tags:
  - mermaid
  - markdown
  - diagram
categories:
  - tutorial
---

Diagrams written inside code blocks give you three things: they live in version control, they show up in diffs, and editing the diagram means editing text. Mermaid draws flowcharts, pie charts, sequence diagrams and more with a syntax close to Markdown, and GitHub, Typora, Obsidian and this site's theme (the `render-codeblock-mermaid` partial in Stack) all render mermaid code blocks as images.[^1]

## Flowcharts: direction, nodes, links

```mermaid
flowchart LR
    A[Send request] --> B{Cache hit}
    B -- yes --> C[Return result]
    B -- no --> D[(Query database)] --> C
```

The direction goes on the first line: `TB` / `TD` top to bottom, `BT` bottom to top, `LR` left to right, `RL` right to left. `graph` is the older spelling of `flowchart`; the official docs state the two are equivalent.

Node shapes are set by the wrapping symbols:

| Syntax      | Shape                  |
| :---------- | :--------------------- |
| `A[text]`   | Rectangle              |
| `A(text)`   | Rounded rectangle      |
| `A([text])` | Stadium                |
| `A[[text]]` | Subroutine             |
| `A[(text)]` | Cylinder               |
| `A((text))` | Circle                 |
| `A{text}`   | Diamond                |
| `A{{text}}` | Hexagon                |
| `A[/text/]` | Parallelogram          |
| `A[\text\]` | Reverse parallelogram  |
| `A[/text\]` | Trapezoid              |
| `A[\text/]` | Reverse trapezoid      |

Since Mermaid 11.3 there is also an explicit shape syntax, `A@{ shape: cyl }`, which expands the set to more than thirty shapes (`cloud`, `doc`, `person`, `fork` and others).

Links:

| Syntax            | Effect                                    |
| :---------------- | :---------------------------------------- |
| `A --> B`         | Solid line with an arrow                  |
| `A --- B`         | Solid line, no arrow                      |
| `A -.-> B`        | Dotted line with an arrow                 |
| `A ==> B`         | Thick line with an arrow                  |
| `A -- text --> B` | Solid line with a label                   |
| `A -->\|text\| B` | Same thing, alternative spelling        |
| `A --> B & C`     | Connect two targets in one statement      |
| `A ---> B`        | One extra dash, a longer arrow            |

## Subgraphs and comments

```mermaid
flowchart TB
    subgraph fe[Front end]
        A[Page] --> B[Send request]
    end
    subgraph be[Back end]
        C[API] --> D[(Database)]
    end
    B --> C
```

Lines starting with `%%` are comments and are invisible in the rendered diagram. `subgraph` and `end` must always come in pairs.

## Pie charts

```mermaid
pie title Where the time goes
    "Writing code" : 45
    "Fixing bugs" : 30
    "Meetings" : 25
```

Slice labels go inside quotes and the number after the colon is turned into a percentage.

## Three pitfalls that break the diagram

1. A lowercase `end` inside node text. The parser reads it as the keyword that closes a `subgraph` and the whole diagram fails. Write `End` or `END` instead.
2. A node id starting with `o` or `x` immediately after `---`. `A---oB` is not "link to oB" — it draws a line from A to B with a circle at the end, and `A---xB` gives a cross. Add a space or capitalise the first letter.
3. Node text containing parentheses, brackets or braces must be quoted, as in `A["set(1, 2)"]`, otherwise those characters are parsed as shape syntax.

## Conclusion

Three things cover most flowchart work: direction, shape and links. The remaining diagram types (`sequenceDiagram`, `classDiagram`, `gantt`, `gitGraph`) each have a page of their own in the official documentation. The current major version is 12, which switched the default flowchart layout from Dagre to ELK and changed the default theme, so the same source renders with different styling — though identical semantics — on the new version.

## References

- [Markdown Syntax Reference: A Typora Guide](markdown-for-typora.md): the complete Markdown syntax
- [Pandoc Basics: Document Conversion in One Command](pandoc.md): converting between document formats

[^1]: [mermaid](https://mermaid.ai/)
