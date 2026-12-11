---
title: "The Birthday Paradox: Why 23 People Are Enough"
slug: birthday-paradox
date: 2026-09-13
description: Why 23 people already make a shared birthday more likely than not — the complementary-count derivation, a Python check, and the correction to the "far smaller than intuition" misreading.
tags:
  - probability
  - combinatorics
  - python
categories:
  - math
math: true
---

How many people does it take before two of them share a birthday? Intuition usually says 183, half of 365. The right answer is 23. What follows explains where that counter-intuitive number comes from, with a derivation and code you can recompute, so you can check the probability for any group size yourself.

## What the question is actually asking

The key distinction:

- **Two specified people** share a birthday: the probability is always $1/365 \approx 0.27\%$, independent of group size.
- **Some pair inside a group** shares a birthday: the more people, the more pairs, and the probability climbs fast.

The birthday paradox asks the second question[^1]. It is not "someone shares your birthday" but "any two of them".

## Count the complement first

Computing "at least one matching pair" head-on is painful, so compute its complement instead — **everybody has a different birthday**.

The first person can be born on any day. The second must avoid the first, leaving $364/365$; the third has $363/365$, and so on. The probability that all $n$ birthdays differ is

$$
P(\text{all different}) = \frac{365}{365} \times \frac{364}{365} \times \cdots \times \frac{365-n+1}{365}
$$

So the probability of at least one matching pair is

$$
P(\text{a match}) = 1 - P(\text{all different})
$$

## Why it falls off so fast

Every extra person adds another constraint — they must not collide with anyone already there. Under multiplication, $P(\text{all different})$ decays far faster than linear intuition suggests:

| People $n$ | $P(\text{all different})$ | $P(\text{at least one match})$ |
| -------: | -----------------: | -----------------------: |
|       10 |              88.3% |                    11.7% |
|       20 |              58.9% |                    41.1% |
|       22 |              52.4% |                    47.6% |
|       23 |              49.3% |                **50.7%** |
|       30 |              29.4% |                    70.6% |
|       50 |               3.0% |                    97.0% |
|       70 |              0.08% |                   99.92% |

At $n=22$ it is still short; $n=23$ crosses 50% for the first time.

## The combinatorial view

An equivalent explanation: $n$ people form $\binom{n}{2} = n(n-1)/2$ pairs. At $n=23$ that is

$$
\binom{23}{2} = \frac{23 \times 22}{2} = 253
$$

pairs. Each pair matches with probability only $1/365$, but across 253 pairs the expected number of hits is no longer small. The rough estimate $1-(1-1/365)^{253}$ comes out near 50%, close to the exact value — the gap comes from the pairs not being independent.

## Checking it in Python

```python
def birthday_prob(n: int, days: int = 365) -> float:
    """Probability that at least two of n people share a birthday."""
    p_all_diff = 1.0
    for i in range(n):
        p_all_diff *= (days - i) / days
    return 1 - p_all_diff

for n in (10, 20, 22, 23, 30, 50, 70):
    print(f"n={n:2d}  P={birthday_prob(n):.4f}")
```

The output matches the table above, giving about `0.5073` at `n=23`.

## Conclusion

23 is the smallest group where "at least one matching pair" clears 50%. The intuition trap is mistaking the question for "two specified people match": here the number of pairs grows quadratically with $n$, while there it stays at $1/365$. Keep the complement trick in mind — compute "all different" and invert — because it is the standard approach to every "at least one" problem of this shape.

## References

- [A hyperbolic-function analogue of a calculus competition problem](calculus-hyperbolic-analogue.md): the analogy technique in competition problems
- [A circle tangent to a parabola inside a square](circle-tangent-parabola.md): breaking down a geometry problem

[^1]: [Birthday problem - Wikipedia](https://en.wikipedia.org/wiki/Birthday_problem)&[betterexplained](https://betterexplained.com/articles/understanding-the-birthday-paradox/)
