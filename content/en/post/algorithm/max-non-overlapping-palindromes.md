---
title: Maximum Number of Non-Overlapping Palindrome Substrings with DP
slug: max-non-overlapping-palindromes
date: 2026-09-15T16:00:00+08:00
description: An O(n²) palindrome table first, then a linear DP that picks the most non-overlapping palindrome substrings, with the complete LeetCode 2472 solution and complexity analysis.
tags:
  - leetcode
  - hard
  - dynamic-programming
  - palindrome
  - string
categories:
  - algorithm
---

LeetCode 2472[^1] asks for as many non-overlapping palindrome substrings as possible from a string, each at least `k` characters long. With `n ≤ 2000`, an O(n²) preprocessing pass plus an O(n²) DP is perfectly acceptable. The solution has two steps: mark every palindromic substring, then select non-overlapping intervals over that table.

## Preprocessing the palindrome table

A two-dimensional boolean table `isPalindrome[i][j]` records whether `s[i..j]` is a palindrome. Fill it by increasing length:

- length 1 is always a palindrome;
- length 2 depends on whether the two characters match;
- length ≥ 3 requires `s[i] == s[j]` and `s[i+1..j-1]` being a palindrome.

```javascript
const isPalindrome = Array.from({ length: n }, () => new Array(n).fill(false));

for (let i = 0; i < n; i++) {
    isPalindrome[i][i] = true;
}

for (let length = 2; length <= n; length++) {
    for (let i = 0; i <= n - length; i++) {
        const j = i + length - 1;
        if (s[i] !== s[j]) continue;
        isPalindrome[i][j] = length === 2 ? true : isPalindrome[i + 1][j - 1];
    }
}
```

## The linear DP

### Understanding the transition through stair climbing

Climbing five steps one or two at a time, the last move can only come from step 4 or step 3, so the number of routes is the sum of the route counts at those two steps. What DP does is record that "look at where the last step came from" reasoning in a table, so nothing is recomputed twice.

### Back to this problem

Define `dp[i]` as the maximum number of segments selectable from the first `i` characters (`s[0..i-1]`). For the `i`th character there are two decisions:

- skip it: `dp[i] = dp[i-1]`;
- let it be the end of a segment: enumerate the start `j` with length `i - j ≥ k`, so `j ≤ i - k`; if `s[j..i-1]` is a palindrome then `dp[i] = max(dp[i], dp[j] + 1)`.

Mapped onto "the last step": the final palindrome segment counted by `dp[i]` ends at `i - 1`, and what precedes it is `dp[j]`.

```javascript
const dp = new Array(n + 1).fill(0);

for (let i = 1; i <= n; i++) {
    dp[i] = dp[i - 1];
    for (let j = i - k; j >= 0; j--) {
        if (isPalindrome[j][i - 1]) {
            dp[i] = Math.max(dp[i], dp[j] + 1);
        }
    }
}

return dp[n];
```

The inner loop runs downwards from `i - k` to `0`. With the end fixed at `i - 1`, the further left the start the longer the segment; order does not affect correctness, but counting down makes the boundary on `j` easier to read.

## Complexity

| Stage                | Time  | Space |
| :------------------- | :---- | :---- |
| Palindrome preprocessing | O(n²) | O(n²) |
| DP                   | O(n²) | O(n)  |
| Total                | O(n²) | O(n²) |

## Complete code

```javascript
var maxPalindromes = function (s, k) {
    const n = s.length;
    const isPalindrome = Array.from({ length: n }, () => new Array(n).fill(false));

    for (let i = 0; i < n; i++) {
        isPalindrome[i][i] = true;
    }

    for (let length = 2; length <= n; length++) {
        for (let i = 0; i <= n - length; i++) {
            const j = i + length - 1;
            if (s[i] !== s[j]) continue;
            isPalindrome[i][j] = length === 2 ? true : isPalindrome[i + 1][j - 1];
        }
    }

    const dp = new Array(n + 1).fill(0);
    for (let i = 1; i <= n; i++) {
        dp[i] = dp[i - 1];
        for (let j = i - k; j >= 0; j--) {
            if (isPalindrome[j][i - 1]) {
                dp[i] = Math.max(dp[i], dp[j] + 1);
            }
        }
    }

    return dp[n];
};
```

## Conclusion

"Preprocess, then linear DP" is a common combination for string problems: first settle the decision question (which substrings are palindromes), then the selection question (how to pick the most without overlap). Facing a new problem, the first question worth asking is whether the decision and the selection can be split into two steps.

## References

- [Number of sets of K non-overlapping line segments](max-non-overlapping-line-segments.md): DP over the same class of non-overlapping intervals
- [Data structures: complexity analysis and the core structures](../data-structure/data-structures-and-algorithms-intro.md): the complexity analysis background

[^1]: [LeetCode 2472. Maximum Number of Non-overlapping Palindrome Substrings](https://leetcode.com/problems/maximum-number-of-non-overlapping-palindrome-substrings/)
