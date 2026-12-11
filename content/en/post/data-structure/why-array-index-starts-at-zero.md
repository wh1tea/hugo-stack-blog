---
title: Why Array Indexes Start at Zero
slug: why-array-index-starts-at-zero
date: 2026-09-10T00:00:00+08:00
description: "Zero-based indexing explained through memory offsets, C pointer arithmetic, and Dijkstra's interval argument: where the convention came from and why it stuck."
tags:
  - c
  - best-practices
categories:
  - data-structure
---

Zero-based indexing comes from zero-cost addressing by memory offset. C cemented it, and Dijkstra's interval argument gave it a mathematical defence.

## It starts with memory addresses

An array is a **contiguous block of memory**. The index is not a label for "the Nth item" — it is the **offset from the start address**.

Say the array begins at address `1000` and each element takes 4 bytes:

| Position | Colloquial | Memory address | Index |
| :------- | :--------- | :------------- | :---- |
| First    | 1st        | 1000           | 0     |
| Second   | 2nd        | 1004           | 1     |
| Third    | 3rd        | 1008           | 2     |

The start address is the address of the first element itself, so the first element's offset has to be 0. The addressing formula then collapses to `start + i × element_size`. Start at 1 instead and every single access pays for a subtraction first.

## How C fixed it

C ties indexing directly to pointer arithmetic: `a[i]` is exactly equivalent to `*(a + i)`[^1]. That correspondence only holds if the index starts at 0 — otherwise the expression stops being true. C's success made zero-based indexing the de facto standard, and C++, Java, JavaScript and Python followed in turn.

Before C, Fortran, Algol and COBOL defaulted to 1, and Pascal even let you declare arbitrary index ranges. Zero-based is not timeless convention; it is a win by the C ecosystem.

## Dijkstra's mathematical argument

In a 1982 note called *Why numbering should start at zero*, Edsger W. Dijkstra gave the mathematical case[^2]. For the range from `2` to `12` he listed four ways to write it:

| Notation | Meaning      |
| :------- | :----------- |
| a)       | `2 ≤ i < 13` |
| b)       | `1 < i ≤ 12` |
| c)       | `2 ≤ i ≤ 12` |
| d)       | `1 < i < 13` |

He argued a) is best, for two reasons:

1. The difference is the length: upper bound minus lower bound (13 − 2 = 11) is exactly the number of elements.
2. The empty set falls out naturally: when the bounds are equal (`2 ≤ i < 2`) the sequence is empty.

Apply that half-open interval to the indexes of an array of length N: starting at 1 gives `1 ≤ i < N+1`, starting at 0 gives `0 ≤ i < N`, and the latter is markedly cleaner. Dijkstra's conclusion: an element's ordinal equals the number of elements before it.

## Objections and caveats

Dijkstra's argument is not airtight. When Ned Batchelder[^3] and Hacker News[^4] reposted the note, commenters pointed out:

- "\`0 ≤ i < N\` is prettier" is an aesthetic judgement, and it will not persuade anyone already used to counting from 1.
- Half-open intervals make computing lengths and concatenating neighbours easy, but finding the maximum element is less intuitive than with a closed interval.
- Human language says "the first", "the second" — zero-based indexing is out of step with that intuition, and that mismatch is where the economic cost of C's off-by-one bugs comes from.

Put another way, zero-based is the confluence of engineering efficiency and mathematical elegance, not simply "the correct choice".

## Conclusion

Knowing where zero-based indexing came from makes slices, loops and pointer arithmetic read more naturally, and it means that the moment someone says "the Nth one" you can translate it to `N-1` without stopping to think.

## References

- [Hash tables: collisions, load factor and resizing](hash-table.md): another structure that trades space for time
- [Data structures: complexity analysis and the core structures](data-structures-and-algorithms-intro.md): from complexity to address arithmetic

[^1]: [Zero-based numbering — Wikipedia](https://en.wikipedia.org/wiki/Zero-based_numbering)
[^2]: [EWD831: Why numbering should start at zero — Dijkstra](https://www.cs.utexas.edu/~EWD/transcriptions/EWD08xx/EWD831.html)
[^3]: [Why numbering should start at zero — Ned Batchelder](https://nedbatchelder.com/blog/200909/why_numbering_should_start_at_zero)
[^4]: [Hacker News discussion: Why numbering should start at zero](https://news.ycombinator.com/item?id=36742920)
