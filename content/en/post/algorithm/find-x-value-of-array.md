---
title: Find the X Value of an Array
slug: find-x-value-of-array-i
date: 2026-09-21T12:00:00+08:00
description: "LeetCode 3524 in plain terms: cutting a prefix and a suffix always leaves one non-empty contiguous subarray, so the task reduces to counting subarrays by product modulo k, worked through a full example."
tags:
  - javascript
  - algorithm
  - array
categories:
  - algorithm
---

> LeetCode 3524[^1]

The Chinese translation of the statement reads awkwardly, so here it is reorganised:

> Given an array of positive integers `nums` and a positive integer `k`.  
> You may perform one operation on `nums`: remove a prefix and a suffix such that the remaining part is non-empty and the two parts do not overlap.  
> You need to compute the *x-value* of `nums` — the number of ways to perform the operation such that the product of the remaining elements divided by `k` leaves a remainder of `x`.  
> Return an array `result` of size `k`, where `result[x]` is the *x-value* of `nums` for `0 <= x <= k - 1`.  
> A prefix of an array is a subarray that starts at the beginning of the array and extends to any position inside it.  
> A suffix of an array is a subarray that starts at any position inside the array and extends to its end.  
> Note that the prefix and suffix chosen by an operation may be empty arrays.

It is easy to get lost on a first read. This post restates the problem in plain words, works the whole thing through with `nums = [1,2,3,4,5]` and `k = 3`, and then gives JavaScript that runs as written.

## What the problem is actually asking

One sentence carries it: **remove a prefix and a suffix, and what is left is always a contiguous subarray from the middle of the original array.**

The prefix is cut from the front and the suffix from the back, so whatever remains is exactly `nums[start..end]`. Both parts may be empty, so every non-empty contiguous subarray can be produced by some choice of cuts, and conversely every choice of cuts leaves a non-empty contiguous subarray.

The problem therefore becomes:

> Enumerate every non-empty contiguous subarray of `nums`, take the product of its elements modulo `k`, and count how many times each remainder occurs.

The number of operations equals the number of non-empty contiguous subarrays. An array of length `n` has `n × (n+1) / 2` of them.

## A worked example

Input `nums = [1,2,3,4,5]`, `k = 3`, output `[9, 2, 4]`.

The reading is: nine operations give remainder 0, two give 1, four give 2. Since 9 + 2 + 4 = 15 = 5 × 6 / 2, the counts account for every non-empty contiguous subarray.

Listing all fifteen subarrays with their products and remainders:

| Start | Subarray    | Product | Product % 3 |
| ---: | :---------- | ---: | -------: |
|    1 | [1]         |    1 |        1 |
|    1 | [1,2]       |    2 |        2 |
|    1 | [1,2,3]     |    6 |        0 |
|    1 | [1,2,3,4]   |   24 |        0 |
|    1 | [1,2,3,4,5] |  120 |        0 |
|    2 | [2]         |    2 |        2 |
|    2 | [2,3]       |    6 |        0 |
|    2 | [2,3,4]     |   24 |        0 |
|    2 | [2,3,4,5]   |  120 |        0 |
|    3 | [3]         |    3 |        0 |
|    3 | [3,4]       |   12 |        0 |
|    3 | [3,4,5]     |   60 |        0 |
|    4 | [4]         |    4 |        1 |
|    4 | [4,5]       |   20 |        2 |
|    5 | [5]         |    5 |        2 |

Grouped by remainder:

- Remainder 0: `[1,2,3]`, `[1,2,3,4]`, `[1,2,3,4,5]`, `[2,3]`, `[2,3,4]`, `[2,3,4,5]`, `[3]`, `[3,4]`, `[3,4,5]` — nine in total.
- Remainder 1: `[1]`, `[4]` — two in total.
- Remainder 2: `[1,2]`, `[2]`, `[4,5]`, `[5]` — four in total.

So `result = [9, 2, 4]`.

Note that `nums[2] = 3` is a multiple of `k = 3` in this example, so any subarray containing it has a product divisible by 3 and a remainder of 0. Exactly nine subarrays contain the 3, which is why remainder 0 dominates.

## JavaScript code

The direct approach enumerates all subarrays with two loops, reducing modulo `k` as it multiplies so the product cannot overflow:

```javascript

```

The outer `start` is the subarray's left end and the inner `end` its right end. `product` holds the running product's remainder — each new element multiplies in and the result is reduced again. `result[product]++` files that operation under its remainder.

Time is O(n²) and space O(k). That is enough for `n` up to a few thousand; beyond that you need a prefix-product table plus a hash map, which drags in modular inverses and moves the complexity up a notch. Measured in practice on this site, the double loop times out at the scale of LeetCode 3524's first part.

## Conclusion

The whole problem is one observation: **removing a prefix and a suffix leaves a non-empty contiguous subarray**. Once that lands, the task is just enumerating contiguous subarrays and counting product remainders. In code, reduce modulo `k` as you multiply so the numbers stay bounded.

## References

- [Maximum number of non-overlapping palindrome substrings with DP](max-non-overlapping-palindromes.md): another loop optimisation over an array
- [Hash tables: collisions, load factor and resizing](../data-structure/hash-table.md): the next optimisation step starts with hashing

[^1]: [3524. Find X Value of Array I](https://leetcode.com/problems/find-x-value-of-array-i/)
