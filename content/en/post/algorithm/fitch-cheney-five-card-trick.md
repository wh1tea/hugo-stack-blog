---
title: The Fitch Cheney Five-Card Trick
slug: fitch-cheney-five-card-trick
date: 2026-10-28
description: In the five-card trick's encoding protocol, the tie-break rule for sorting the three remaining cards fixes how the six permutations are numbered, and indexOf quietly depends on object identity.
tags:
  - javascript
  - combinatorics
  - math
categories:
  - algorithm
---

In Fitch Cheney's five-card trick a spectator draws five cards, the assistant lays out four of them, and the magician names the hidden card from the order of those four. The rule itself is not hard: among five cards two always share a suit, and those two are at most six steps apart in either direction around the cycle A→2→…→K→A; the six permutations of the remaining three cards encode that distance.

What actually goes wrong is a detail of the encoding protocol — **how the three cards are ordered**. If the assistant and the magician use different comparison functions, the numbering of the six permutations falls apart[^1][^2].

## Permutation encoding needs a total order

The encoding rests on one premise: given three cards, their "natural order" is unique. Seeing those three cards, the magician has to recover which one the assistant put first and which second.

A playing card has only two attributes: rank `r` (A=1 … K=13) and suit `s`. Three cards share a rank often enough that rank alone cannot produce a total order, so the protocol has to say what happens when ranks tie.

## The sort key: rank first, then suit

In the implementation it is one line:

```js
rest.sort((x, y) => (x.r - y.r) || (x.s - y.s));
```

`x.r - y.r` sorts by rank ascending; when that is 0, `||` evaluates the right-hand side and sorts by suit index ascending. The suit index comes from the array position:

```js
const SUIT_CHARS = ['♠', '♥', '♦', '♣'];   // s = 0, 1, 2, 3
```

So when ranks tie, the agreed order is `♠ < ♥ < ♦ < ♣`.

Worth stressing: this order is **not** the suit ranking used in card games (bridge normally has ♠ > ♥ > ♦ > ♣). It exists purely for the encoding. The protocol only requires both ends to agree; it does not require the order to match any external convention. Switching to `♣ < ♦ < ♥ < ♠` works perfectly well, as long as the encoder and decoder change together.

A concrete example. The three remaining cards are "7♠, 7♥, 3♦", and the sort gives:

```text
3♦ < 7♠ < 7♥
```

So `7♠` is `rest[1]`, `7♥` is `rest[2]` and `3♦` is `rest[0]`. The assistant uses a `PERMS` table to map 1–6 onto index sequences into `rest`, and the magician looks them up in reverse. Both ends must agree exactly on "which card is at position 0/1/2".

## The decoder copies the same comparison function

The decoding side:

```js
const sorted = rest.slice().sort((x, y) => (x.r - y.r) || (x.s - y.s));
const idx = rest.map(c => sorted.indexOf(c));
```

`slice()` copies before sorting so the original array is left alone. Because the comparison function is character-for-character the same as on the encoding side, `sorted` must come out in the order the assistant used, and `indexOf` can turn each position back into 0, 1 or 2.

## indexOf works off object identity

That `indexOf` line has an implicit precondition: `rest` and `sorted` hold the same object references. `slice()` is a shallow copy, so the elements are still the original `{ r, s }` objects and reference equality is enough for `indexOf` to hit.

Once the card objects have been copied — read back out of `localStorage`, run through `JSON.parse(JSON.stringify(...))`, or deep-copied to avoid mutating the original array — the references break, every `indexOf` returns `-1`, and decoding fails silently. Comparing by value is sturdier:

```js
const idx = rest.map(c =>
  sorted.findIndex(o => o.r === c.r && o.s === c.s)
);
```

A `(r, s)` pair is unique within a deck, so a value search cannot collide with a second card. The price is O(n²), which is negligible at n=3.

## Conclusion

The lesson here is not "which suit order is right" but this: **every convention in an encoding protocol has to hold at both ends**. The sort key, the tie-break rule, the starting index of the `PERMS` table — an inconsistency in any one of them surfaces as the magician naming the wrong card, and it is very hard to work backwards from the result to the step that broke. When changing the protocol, read the encoder and decoder side by side; it is far more effective than testing each side alone.

## References

- [The birthday paradox: why 23 people are enough](../math/birthday-paradox.md): another small combinatorial counting problem
- [Getting started with integer linear programming](ilp-getting-started.md): a learning path into algorithmic topics

[^1]: [Fitch Cheney's Five Card Trick PPT](https://cklixx.people.wm.edu/teaching/math400/2020cards.pdf)

[^2]: [Fitch Cheney's Five Card Trick](https://www.jstor.org/stable/25678404)
