---
title: A Hyperbolic-Function Analogue of a Calculus Competition Problem
slug: calculus-hyperbolic-analogue
date: 2026-04-14T03:32:00+08:00
description: Swapping the trigonometric functions for hyperbolic ones in a competition problem changes nothing — y < x < 2y still holds, the iterates still go to zero and the series still converges, with the full proof.
tags:
  - inequality
  - hyperbolic-function
  - mean-value-theorem
  - series
categories:
  - math
math: true
---

The same proof transfers to the hyperbolic functions: Lagrange's mean value theorem turns the difference quotient of $\operatorname{sh}$ into the value of $\operatorname{ch}$ at an intermediate point, and what is left is only monotonicity plus a pair of inequalities with remainder terms.

## The original problem and its analogue

**(A)** Given $\sin x = x \cos y$ with $x, y \in (0, \pi/2)$, prove that $y < x < 2y$.

**(B)** Let $x_1 = 1$ and $\sin x_n = x_n \cos x_{n+1}$ with $x_{n+1} \in (0, \pi/2)$. Prove that $\lim_{n \to \infty} x_n = 0$ and that $\sum_{n=1}^{\infty} x_n$ converges.

**(C)** Given $\operatorname{sh} x = x \operatorname{ch} y$ with $x, y \in (0, 1)$, prove that $y < x < 2y$.

**(D)** Let $x_1 = 1$ and $\operatorname{sh} x_n = x_n \operatorname{ch} x_{n+1}$. Prove that $\lim_{n \to \infty} x_n = 0$ and that $\sum_{n=1}^{\infty} x_n$ converges.

The proofs of (A) and (B) correspond sentence by sentence to those of (C) and (D): replace the monotone increase of $\operatorname{ch}$ on $(0, 1)$ with the monotone decrease of $\cos$ on $(0, \pi/2)$, and $\operatorname{sh} t > t$ with $\sin t < t$.

## Proof of (C)

By Lagrange's mean value theorem,

$$\operatorname{sh} x = \operatorname{sh} x - \operatorname{sh} 0 = x \operatorname{ch} \xi, \quad \xi \in (0, x)$$

Comparing with the hypothesis $\operatorname{sh} x = x \operatorname{ch} y$ (both equal $\operatorname{sh} x / x$) gives $\operatorname{ch} \xi = \operatorname{ch} y$. Since $\operatorname{ch}$ is strictly increasing on $(0, 1)$ and $y, \xi \in (0, 1)$, it follows that $y = \xi < x$.

For the other side: $\operatorname{ch} t > 1$ for $t > 0$, so integrating over $[0, x]$ gives $\operatorname{sh} x > x$. Hence

$$\operatorname{sh} x = 2 \operatorname{sh} \frac{x}{2} \operatorname{ch} \frac{x}{2} > x \operatorname{ch} \frac{x}{2}$$

Comparing again with $\operatorname{sh} x = x \operatorname{ch} y$ gives $\operatorname{ch} y > \operatorname{ch} \frac{x}{2}$, and monotonicity gives $y > \frac{x}{2}$, that is $x < 2y$.

## Proof of (D)

First pin every term inside $(0, 1)$ with the mean value theorem. From $x_1 = 1$ and

$$\operatorname{sh} x_1 = \operatorname{sh} x_1 - \operatorname{sh} 0 = x_1 \operatorname{ch} \xi_1 = \operatorname{ch} \xi_1, \quad \xi_1 \in (0, 1)$$

together with the hypothesis $\operatorname{sh} x_1 = x_1 \operatorname{ch} x_2 = \operatorname{ch} x_2$, we get $\operatorname{ch} \xi_1 = \operatorname{ch} x_2$, that is $x_2 = \xi_1 \in (0, 1)$.

If $0 < x_n < 1$, the same argument gives

$$\operatorname{sh} x_n = x_n \operatorname{ch} \xi_n = x_n \operatorname{ch} x_{n+1}, \quad 0 < \xi_n < x_n < 1$$

so $x_{n+1} = \xi_n \in (0, x_n)$. By induction $0 < x_n < 1$ for $n \ge 2$, and the sequence $x_n$ is monotonically decreasing.

Then use the two inequalities valid for $0 < x < 1$ (both checkable from Taylor expansions with remainder terms)

$$\operatorname{sh} x \le x + \frac{x^3}{5}, \qquad \operatorname{ch} x \ge 1 + \frac{x^2}{2} - \frac{x^4}{20}$$

along with $\operatorname{sh} x_n = x_n \operatorname{ch} x_{n+1}$ to obtain

$$x_n + \frac{x_n^3}{5} \ge \operatorname{sh} x_n = x_n \operatorname{ch} x_{n+1} \ge x_n \left(1 + \frac{x_{n+1}^2}{2} - \frac{x_{n+1}^4}{20}\right)$$

Divide both sides by $x_n > 0$:

$$\frac{x_n^2}{5} \ge \frac{x_{n+1}^2}{2} - \frac{x_{n+1}^4}{20} \ge \frac{x_{n+1}^2}{2} - \frac{x_{n+1}^2}{20} = \frac{9}{20} x_{n+1}^2$$

The second inequality uses $x_{n+1}^4 \le x_{n+1}^2$ (because $x_{n+1} < 1$). So $x_{n+1} \le \frac{2}{3} x_n$, and recursion gives

$$x_n \le \left(\frac{2}{3}\right)^{n-1} x_1 = \left(\frac{2}{3}\right)^{n-1}$$

Since $x_n > 0$, the squeeze theorem gives $\lim_{n \to \infty} x_n = 0$; and since $\sum_{n=1}^{\infty} (2/3)^{n-1}$ converges, the comparison test for series of positive terms gives convergence of $\sum_{n=1}^{\infty} x_n$.

## Conclusion

The proof leans on only two things: the monotonicity of $\operatorname{ch}$, and a set of polynomial bounds with remainder terms. The constants $1/5$ and $1/2 - 1/20$ exist solely to push the ratio into $(0, 1)$ — any remainder estimate that achieves that yields the same convergence conclusion.

## References

- [A circle tangent to a parabola inside a square](circle-tangent-parabola.md): another geometry competition problem
- [Complex numbers and Euler's formula](complex-number-euler-formula.md): the exponential form of a complex number
