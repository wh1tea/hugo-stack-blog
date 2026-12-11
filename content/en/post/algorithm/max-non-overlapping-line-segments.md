---
title: Number of Sets of K Non-Overlapping Line Segments
slug: max-non-overlapping-line-segments
date: 2026-09-20
description: A LeetCode 1621 walkthrough that counts the ways to pick exactly k non-overlapping line segments, once with combinatorics and once with two DP state definitions, plus complexity analysis.
tags:
  - leetcode
  - dynamic-programming
  - combinatorics
  - medium
categories:
  - algorithm
---

LeetCode 1621[^1] asks for exactly `k` non-overlapping line segments on `n` points in a one-dimensional plane, each segment covering at least two points, with endpoints allowed to coincide. Given `2 ≤ n ≤ 1000`, there are two standard routes: **combinatorics**, which gets there in one step, or **dynamic programming**, which builds it up. This post gives two DP state definitions and complete implementations.

## Understanding the problem

Endpoints may coincide, which means adjacent segments can share an endpoint.

## The combinatorial solution

Start with the case where endpoints **cannot** coincide: choose `2k` points out of `n` and pair them into `k` segments, giving `C(n, 2k)` arrangements.

The problem allows endpoints to coincide, which is equivalent to letting each segment "continue" from the right endpoint of the previous one. Add `k - 1` virtual points to represent those continuations, and the problem becomes choosing `2k` points out of `n + k - 1`:

```javascript
const MOD = 1e9 + 7;

function comb(n, r) {
    if (r > n) return 0;
    let res = 1;
    for (let i = 0; i < r; i++) {
        res = res * (n - i) % MOD;
        res = res * modInverse(i + 1) % MOD;
    }
    return res;
}

var numberOfSets = function (n, k) {
    return comb(n + k - 1, 2 * k);
};
```

This needs modular inverses precomputed, giving a time complexity of O(k log MOD).

## The DP solution (two states)

Let `dp[i][j][0]` be the number of ways to pick `j` segments from the first `i` points where the **last segment does not end at point `i`**, and `dp[i][j][1]` the same but where the **last segment ends at point `i`**.

The transition considers the role of point `i`:

```javascript
var numberOfSets = function (n, k) {
    const MOD = 1e9 + 7;
    // dp[i][j][0]: first i points, j segments, last one does not end at i
    // dp[i][j][1]: first i points, j segments, last one ends at i
    const dp = Array.from({ length: n }, () =>
        Array.from({ length: k + 1 }, () => [0, 0])
    );
    dp[0][0][0] = 1;

    for (let i = 1; i < n; i++) {
        for (let j = 0; j <= k; j++) {
            // point i is not the endpoint of any segment: inherit the state at i-1
            dp[i][j][0] = (dp[i - 1][j][0] + dp[i - 1][j][1]) % MOD;

            // point i is the endpoint of some segment
            // case A: the segment is longer than 1, i-1 is also an endpoint, so it carries over
            dp[i][j][1] = dp[i - 1][j][1];

            // case B: the segment has length 1 (that is, it covers i-1 to i), j >= 1
            // build j-1 segments from the first i-1 points, then add one more segment (i-1, i)
            if (j > 0) {
                dp[i][j][1] = (dp[i][j][1] + dp[i - 1][j - 1][0] + dp[i - 1][j - 1][1]) % MOD;
            }
        }
    }

    return (dp[n - 1][k][0] + dp[n - 1][k][1]) % MOD;
};
```

Time O(nk), space O(nk). The third dimension rolls into O(k) with a rolling array.

## The DP solution (prefix sums)

A tighter definition: `dp[i][j]` is the number of ways to build `j` segments from the first `i` points. Enumerating the right endpoint `t` of the last segment gives the transition

`dp[i][j] = dp[i-1][j] + sum(dp[t][j-1] for t from j to i-1)`

Precomputing prefix sums for the inner sum takes it from O(n²k) down to O(nk).

```javascript
var numberOfSets = function (n, k) {
    const MOD = 1e9 + 7;
    let dp = Array.from({ length: n + 1 }, () => new Array(k + 1).fill(0));
    for (let i = 1; i <= n; i++) dp[i][0] = 1;

    for (let j = 1; j <= k; j++) {
        const prefix = new Array(n + 1).fill(0);
        for (let i = 1; i <= n; i++) {
            prefix[i] = (prefix[i - 1] + dp[i][j - 1]) % MOD;
        }
        const next = new Array(n + 1).fill(0);
        for (let i = j + 1; i <= n; i++) {
            next[i] = (next[i - 1] + prefix[i - 1] - prefix[j] + MOD) % MOD;
        }
        dp = dp.map((row, idx) => {
            const copy = [...row];
            if (idx > j) copy[j] = next[idx];
            return copy;
        });
    }

    return dp[n][k];
};
```

## Complexity

| Solution       | Time         | Space |
| :------------- | :----------- | :---- |
| Combinatorics  | O(k log MOD) | O(1)  |
| Two-state DP   | O(nk)        | O(nk) |
| Prefix-sum DP  | O(nk)        | O(nk) |

The combinatorial solution is optimal but needs the formula derived; the DP solutions generalise better to weighted or constrained variants.

## Complete code (combinatorics, recommended)

```javascript
const MOD = 1e9 + 7;

function modPow(base, exp) {
    let res = 1;
    base %= MOD;
    while (exp > 0) {
        if (exp & 1) res = res * base % MOD;
        base = base * base % MOD;
        exp >>= 1;
    }
    return res;
}

function comb(n, r) {
    if (r > n) return 0;
    r = Math.min(r, n - r);
    let num = 1, den = 1;
    for (let i = 0; i < r; i++) {
        num = num * (n - i) % MOD;
        den = den * (i + 1) % MOD;
    }
    return num * modPow(den, MOD - 2) % MOD;
}

var numberOfSets = function (n, k) {
    return comb(n + k - 1, 2 * k);
};
```

## Conclusion

This kind of combinatorial problem with shared endpoints is really about correcting for double counting once adjacent segments are allowed to share an endpoint: `C(n, 2k)` becomes `C(n + k - 1, 2k)`. If deriving the formula is not appealing, either DP definition will do — mark whether the last segment ends at the current point with a `[0/1]` flag, or compress the enumeration with prefix sums.

## References

- [Maximum number of non-overlapping palindrome substrings with DP](max-non-overlapping-palindromes.md): the same style of state design and transition
- [Find the X value of an array](find-x-value-of-array.md): a comparison of array traversal styles

[^1]: [LeetCode 1621. Number of Sets of K Non-Overlapping Line Segments](https://leetcode.com/problems/number-of-sets-of-k-non-overlapping-line-segments/)
