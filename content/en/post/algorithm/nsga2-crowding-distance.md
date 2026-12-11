---
title: Crowding Distance and Truncation in NSGA-II
slug: nsga2-crowding-distance
date: 2024-06-04T10:20:00+08:00
description: "NSGA-II picks solutions inside a front with crowding distance: sort by objective, give the boundary points infinity, normalise by the spread, plus a five-point worked example and the pitfalls of a sorted implementation."
tags:
  - nsga2
  - multi-objective-optimization
  - crowding-distance
categories:
  - algorithm
math: true
---

Non-dominated sorting only answers "which layer does a solution sit in"; it says nothing about "who gets kept within that layer". Take solutions layer by layer and a single layer fills up with near-identical points. NSGA-II uses crowding distance to order solutions inside a layer, keeping the ones with sparse neighbourhoods.

## The algorithm

Computed per front, objective by objective:

1. Sort by that objective's value in ascending order.
2. Give the first and last solution after sorting a crowding distance of ∞ (they set the width of the front and must survive).
3. For the solutions in between, accumulate the difference to their two neighbours on that objective, then divide by the objective's spread over the front.

$$d_i = \sum_m \frac{f_m(i+1) - f_m(i-1)}{f_m^{\max} - f_m^{\min}}$$

Dividing by the spread keeps objectives with different scales comparable: one with a large range cannot swamp one with a small range.

## A five-point example

Both objectives are to be minimised, with five solutions on the same front:

| Solution | $f_1$ | $f_2$ |
| :--- | ----: | ----: |
| P1   |     1 |   100 |
| P2   |     2 |    50 |
| P3   |     4 |    25 |
| P4   |     5 |    20 |
| P5   |    10 |    10 |

The spread on $f_1$ is 9 and on $f_2$ it is 90. The end points P1 and P5 get ∞.

Ascending by $f_1$ is P1→P5: P2 gets $(4-1)/9 = 0.333$, P3 gets $(5-2)/9 = 0.333$, P4 gets $(10-4)/9 = 0.667$.

Ascending by $f_2$ is P5→P1: P4 gets $(25-10)/90 = 0.167$, P3 gets $(50-20)/90 = 0.333$, P2 gets $(100-25)/90 = 0.833$.

In total P2 = 1.167, P3 = 0.667, P4 = 0.833, with P1 and P5 at ∞. P3's neighbours are the tightest, so it is the first to be truncated away.

## The order of selection

Collect solutions by ascending Rank, finishing one layer before moving to the next; when the last front does not fit, truncate it by descending crowding distance. In other words: Rank is the primary key, and crowding distance only breaks ties within a Rank.

The usual MATLAB idiom implements that lexicographic order through **stable sorting**:

```matlab
function [pop, F] = SortPopulation(pop)
    % sort by crowding distance (desc), then by rank (asc) — stable sorts
    [~, cds] = sort([pop.CrowdingDistance], 'descend');
    pop = pop(cds);
    [~, rso] = sort([pop.Rank]);
    pop = pop(rso);

    ranks = [pop.Rank];
    F = cell(max(ranks), 1);
    for r = 1:max(ranks)
        F{r} = find(ranks == r);
    end
end
```

Because `sort` is stable, the second sort does not disturb the crowding-distance order already established inside each Rank. `sortrows` gets there in one pass:

```matlab
[~, idx] = sortrows([[pop.Rank]', -[pop.CrowdingDistance]'], [1 2]);
pop = pop(idx);
```

## Three easy mistakes

1. **Computing crowding distance over the whole population**: the spread has to be taken within a single front. Normalising across fronts makes solutions from different layers incomparable.
2. **Not giving boundary points ∞**: truncation can then drop a boundary solution at random, and both ends of the Pareto front slowly contract.
3. **A spread of 0**: every solution has the same value on that objective, so the denominator is zero. Skip that objective (or treat its contribution as 0), otherwise you get NaN and the sort stops working entirely.

## Conclusion

Crowding distance does exactly one thing: within a Rank, it gives solutions with sparse neighbours a higher priority to survive. Implementation comes down to three rules — group by front, give both ends infinity, normalise by each objective's spread — and the rest is writing the sort with Rank as the primary key and crowding distance as the secondary one.

## References

- [Integer linear programming: knowledge layers and a study path](ilp-getting-started.md): the same problems seen from a solver's angle
- [Data structures: complexity analysis and the core structures](../data-structure/data-structures-and-algorithms-intro.md): the wider map of algorithms and data structures
