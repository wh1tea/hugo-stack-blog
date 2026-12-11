---
title: "Integer Linear Programming: Knowledge Layers and a Study Path"
slug: ilp-getting-started
date: 2026-09-25T21:00:00+08:00
description: From the linear programming prerequisites to branch and bound, a four-layer map of integer linear programming and a one-to-two-week study plan.
tags:
  - algorithm
  - math
  - python
categories:
  - algorithm
---

Integer linear programming (ILP) optimises an objective under linear constraints while requiring some or all decision variables to be integral. It is much harder than linear programming because the feasible region is no longer continuous. What follows lays out a four-layer knowledge structure leading from zero to usable, plus a one-to-two-week crash syllabus for linear programming.

## The four layers

### Layer 1: mathematics and programming basics

- **Linear algebra**: the most important piece. Matrix and vector operations, solving linear systems, the basic notions of convex sets and convex cones — all of it goes into expressing multi-variable problems and understanding the structure of the solution space.
- **Calculus**: understanding functions of several variables and gradients is enough; most ILP methods do not rely on continuous differentiation.
- **Probability and statistics**: expectation, variance, random sampling. These turn up mainly in randomised algorithms such as randomised rounding.
- **Programming**: `if`, `for` and recursion in at least one language (Python recommended). In practice you hand the work to a solver (OR-Tools, CPLEX, Gurobi) rather than solving by hand.

### Layer 2: linear programming prerequisites

This is the most direct theoretical prerequisite, and linear programming has to come first.

- **Geometric interpretation**: the feasible region is a convex polytope and the optimum sits at a vertex.
- **Solution algorithms**: the simplex method (understand the iteration logic), interior point methods (know the idea).
- **Theoretical foundation**: duality is mandatory — it supplies the bounds that matter so much in integer programming; complementary slackness and sensitivity analysis belong to this layer too.
- **Graph theory and network flow**: graphs, trees, shortest paths, max-flow min-cut. TSP and the assignment problem are graph problems to begin with.

### Layer 3: concepts specific to integer programming

- **Model classes**: pure integer programming, mixed integer programming, 0-1 integer programming.
- **Where the difficulty comes from**: the feasible region is discrete and disconnected, so you cannot walk along an edge towards the optimum.
- **Classic problems**: knapsack, assignment, travelling salesman, facility location — the proving ground for any algorithm.
- **Modelling techniques**: expressing logical constraints ("if … then …") with binary variables, piecewise linear functions, fixed costs.

### Layer 4: solution algorithms

Two are compulsory:

- **Branch and bound**: the soul of every solver. Understand its four steps — relaxation, branching, bounding, pruning.
- **Cutting planes**: add linear inequalities to cut away the fractional optimum of the relaxation.

Worth knowing beyond those: Lagrangian relaxation (move the hard constraints into the objective to get tighter bounds), column generation (for large problems with vast numbers of variables), and heuristics (genetic algorithms, simulated annealing — fast feasible solutions with no optimality guarantee).

## A crash syllabus for linear programming

One to two weeks, one to two hours a day.

### Basic concepts (0.5 day)

The standard form `min c^T x` s.t. `Ax = b`, `x ≥ 0`, which any LP can be converted into. The feasible region is a convex polytope, and if an optimum exists it is attained at a vertex. Practise drawing 2-variable LPs, marking the vertices and the direction in which the objective improves.

### Modelling (1 day)

Decision variables, objective, constraints — the usual trio. Hand-write one model each for production planning, diet formulation and transportation. Note that a free variable splits into positive and negative parts, and a `≥` constraint becomes an equation by adding a slack variable.

### The simplex method (2 days)

Geometrically it walks from one vertex along an edge to a better neighbour; algebraically it uses the simplex tableau to pick entering and leaving variables. When an initial basic feasible solution is hard to come by (with `≥` or equality constraints), use the two-phase method or the big-M method. Knowing that degeneracy and cycling can occur is enough — real solvers have anti-cycling strategies.

Run a small example by hand:

```text
max z = 3x1 + 2x2
s.t. x1 + x2 ≤ 4
     2x1 + x2 ≤ 5
     x1, x2 ≥ 0
```

### Duality (1.5 days)

A primal maximisation corresponds to a dual minimisation, with a symmetric relationship between constraint directions and variable signs. Weak duality gives dual objective ≤ primal objective; strong duality guarantees the optimal values coincide; complementary slackness verifies optimality and derives cutting planes. This layer directly explains "why the bounds a linear relaxation gives are useful for integer programming".

### Sensitivity analysis (1 day)

The shadow price is how much the objective changes per unit increase in a resource constraint's right-hand side, and it equals the value of the corresponding dual variable. Understanding the concept is enough — there is no need to memorise formulas. It helps fix variables or generate cuts during integer programming preprocessing.

### Calling a solver (1 day)

Pick one tool: PuLP (syntax close to mathematical notation), OR-Tools (LP / IP / CP), Pyomo (more professional). A PuLP example:

```python
from pulp import *
prob = LpProblem("example", LpMaximize)
x1 = LpVariable("x1", lowBound=0)
x2 = LpVariable("x2", lowBound=0)
prob += 3*x1 + 2*x2
prob += x1 + x2 <= 4
prob += 2*x1 + x2 <= 5
prob.solve()
print(value(x1), value(x2), value(prob.objective))
```

Write three different LPs (production, transportation, portfolio), solve them, and check against the hand calculations.

### Bridging to integer programming (0.5 day)

Dropping the integer constraints gives the LP relaxation, whose optimum bounds the integer program. The LP feasible region is a convex set; the IP feasible region is a set of discrete points you cannot walk along, and that is the root of IP's difficulty. Branch and bound is exactly this: solve the LP relaxation, branch, and prune with the bounds.

## Schedule

| Day  | Content                       | Practice                   |
| :--- | :------------------------- | :------------------------- |
| 1    | Basic concepts, standard form | Draw a 2D plot, convert to standard form |
| 2    | Modelling production / diet / transportation | Hand-write 3 complete LP models |
| 3    | The simplex method (tableau) | Work 2 small examples by hand |
| 4    | Two-phase method / big-M | One example with `≥` |
| 5    | Duality (writing the dual, weak duality) | Given the primal, derive the dual and verify weak duality |
| 6    | Strong duality, complementary slackness | Verify the complementary slackness conditions |
| 7    | Sensitivity / shadow prices | Analyse a change in the right-hand side |
| 8    | Python + PuLP practice | Solve 3 models and read the output |
| 9    | Recap and the bridge to IP | Review the LP relaxation concept |

One to two hours a day; double up at the weekend and it compresses to a single week.

## Self-check list

- [ ] Can write the LP model for a factory production plan
- [ ] Can find the optimal vertex of a 2-variable LP by drawing it
- [ ] Can iterate a small example through the simplex tableau (within 3 steps)
- [ ] Can write the dual of an LP correctly
- [ ] Can verify optimality with complementary slackness
- [ ] Can solve an LP in Python with PuLP and print the result

Once all of that passes, you are ready for **branch and bound** and **cutting planes**.

## Resources

- Books: *Introduction to Linear Optimization* (Bertsimas), chapters 1–4; *Integer Programming* (Wolsey); *Model Building in Mathematical Programming* (Williams, modelling-focused); the Tsinghua edition of *Operations Research*, chapters 1 and 2
- Video: on Bilibili, search the Chinese terms for operations research, linear programming and the simplex method; or Stephen Boyd's Convex Optimization
- Online tools: [Simplex Calculator](https://www.phpsimplex.com/), [OR-Tools LP examples](https://developers.google.com/optimization/lp)

## References

- [Crowding distance and truncation in NSGA-II](nsga2-crowding-distance.md): another face of multi-objective optimisation
- [Data structures: complexity analysis and the core structures](../data-structure/data-structures-and-algorithms-intro.md): the prerequisite data structures and complexity
