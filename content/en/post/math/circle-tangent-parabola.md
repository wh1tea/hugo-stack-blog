---
title: A Circle Tangent to a Parabola Inside a Square
slug: circle-tangent-parabola
date: 2025-11-05T18:12:00+08:00
description: Find the circle inside the unit square that is tangent to x = 0, y = 1 and the parabola y = x² at once — the tangency condition has to be written along the normal, and the answer is r ≈ 0.361027.
tags:
  - geometry
  - tangency
  - parabola
categories:
  - math
math: true
---

Find a circle in the unit square $[0,1]^2$ of the first quadrant that is tangent to $x = 0$, $y = 1$ and the parabola $y = x^2$ at the same time. What separates the right solution from the common wrong one is how the tangency condition is written: the radius has to run along the normal.

## The problem

The square's four corners are $(0,0)$, $(1,0)$, $(1,1)$ and $(0,1)$. Find a circle of radius $r > 0$ such that:

- its centre lies inside the square;
- it is tangent to $x = 0$;
- it is tangent to $y = 1$;
- it is tangent to the parabola $y = x^2$, with the point of tangency in the first quadrant.

## The first two conditions fix the centre

Tangency to $x = 0$ with the centre inside means the abscissa is $h = r$; tangency to $y = 1$ with the centre below that line means the ordinate is $k = 1 - r$. So the centre is $C = (r, 1 - r)$ and the circle is

$$(x - r)^2 + (y - (1 - r))^2 = r^2$$

## Write the tangency condition along the normal

Let the point of tangency be $T = (x, x^2)$ with $0 < x < 1$. The normal vector of the parabola at $T$ is $(-2x, 1)$. Tangency means the vector from $T$ to $C$ is collinear with that normal and has length $r$:

$$\overrightarrow{TC} = (r - x,\ 1 - r - x^2) = \lambda(-2x,\ 1)$$

The second component gives $\lambda = 1 - r - x^2$; substitute into the first and rearrange:

$$r(1 - 2x) = x(2x^2 - 1) \tag{1}$$

Next, $|TC| = r$ means $\lambda^2 (4x^2 + 1) = r^2$:

$$r^2 = (1 - r - x^2)^2 (4x^2 + 1) \tag{2}$$

The right-hand side of (1) has to be positive ($r > 0$), which confines $x$ to $(0.5, 1/\sqrt{2})$.

## Solving numerically

Eliminating $x$ from (1) and (2) gives an equation in $r$:

$$2048r^7 - 7264r^6 + 7496r^5 - 2363r^4 - 1518r^3 + 1638r^2 - 594r + 81 = 0$$

It has exactly one root in $(0, 1)$, $r \approx 0.361027030$; the other two real roots, $-0.609799$ and $2.123431$, fail "the centre lies inside the square".

Bisecting (1) and (2) directly avoids the elimination:

```python
import math

def radius_at(x: float) -> float:
    """Radius as a function of the tangency point's x (equation 1)."""
    return x * (2 * x * x - 1) / (1 - 2 * x)

def gap(x: float) -> float:
    """Difference between the two sides of equation 2."""
    r = radius_at(x)
    return r - abs(1 - r - x * x) * math.sqrt(4 * x * x + 1)

lo, hi = 0.63, 0.66          # r < 1/2 on this interval, so the circle fits the square
for _ in range(100):
    mid = (lo + hi) / 2
    if gap(lo) * gap(mid) <= 0:
        hi = mid
    else:
        lo = mid

x = (lo + hi) / 2
print(f"x = {x:.9f}, r = {radius_at(x):.9f}")   # x = 0.646631769, r = 0.361027030
```

The `abs` comes from the square in (2); at the actual solution $\lambda = 1 - r - x^2 > 0$.

## Checking the result

- $|TC| - r$ is about $10^{-15}$: the radius condition holds to floating-point precision;
- the cross product of the radius vector and the normal vector is $0$, so the two really are collinear;
- $2r \approx 0.722 < 1$, so the circle lies entirely inside the square;
- sampling points on the circle, the minimum of $y - x^2$ occurs at the point of tangency (about $10^{-14}$) and is positive elsewhere: the circle touches the parabola at exactly one point.

## A common mistake

Another approach takes $F(x, y) = y - x^2$, evaluates the distance from the centre to the tangent line at the point whose abscissa equals $r$, and sets it equal to the radius:

$$\frac{1 - r - r^2}{\sqrt{4r^2 + 1}} = r$$

That amounts to assuming the point of tangency has abscissa exactly $r$, in other words that the radius is vertical. But at tangency the radius must lie along the normal $(-2x, 1)$, and $x$ is generally not equal to $r$.

The value this approach yields, $r = (\sqrt{5} - 1)/4 \approx 0.309017$, does not satisfy that equation (substituting leaves the two sides $0.232$ apart) and does not satisfy (2) either. Geometrically it is even plainer: for a circle of that radius, the shortest distance from the centre to the parabola is $0.434$, larger than the radius $0.309$, so the two do not intersect at all.

## Conclusion

The answer: $r \approx 0.361027$, centre $(0.361027, 0.638973)$, point of tangency $(0.646632, 0.418133)$. Both steps are needed — collinearity with the normal and $|TC| = r$; comparing only the vertical gap measures the distance from the centre to the tangent line at that point, not the distance from the centre to the curve.

## References

- [A hyperbolic-function analogue of a calculus competition problem](calculus-hyperbolic-analogue.md): the hyperbolic-function analogue
- [The unnormalised sinc function](unnormalized-sinc-function.md): handling integrals and limits
