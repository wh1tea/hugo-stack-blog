---
title: Complex Numbers and Euler's Formula
slug: complex-number-euler-formula
date: 2026-03-30T12:56:00+08:00
description: The algebraic, trigonometric and exponential forms of a complex number and how to convert between them, how Euler's formula links the complex exponential to the trigonometric functions, and Euler's identity.
tags:
  - complex-number
  - euler-formula
categories:
  - math
math: true
---

A complex number has three forms, each suited to a different operation: the real and imaginary parts are readable directly in one, the modulus and argument in another, and the exponential form turns multiplication and division into operations on modulus and argument.

## Algebraic form

Numbers of the shape

$$z = a + b\,\mathrm{i}$$

are called complex numbers, where $a, b \in \mathbb{R}$ and $\mathrm{i}$ is the imaginary unit, satisfying

$$\mathrm{i}^2 = -1$$

- $a = \operatorname{Re}(z)$ is the **real part** of $z$;
- $b = \operatorname{Im}(z)$ is the **imaginary part** of $z$.

## Trigonometric form

Treating $(a, b)$ as a point in the plane and writing it in polar coordinates gives

$$z = r(\cos\theta + \mathrm{i}\sin\theta)$$

where $r = |z| = \sqrt{a^2 + b^2}$ is the modulus and $\theta = \arg(z)$ is the argument.

## Exponential form and Euler's formula

Euler's formula links the complex exponential to the trigonometric functions:

$$\mathrm{e}^{\mathrm{i}\theta} = \cos\theta + \mathrm{i}\sin\theta, \quad \theta \in \mathbb{R}$$

Substituting that into the trigonometric form gives the **exponential form**:

$$z = r\,\mathrm{e}^{\mathrm{i}\theta}$$

Taking $\theta = \pi$ yields Euler's identity:

$$\mathrm{e}^{\mathrm{i}\pi} + 1 = 0$$

## Conclusion

In the exponential form, multiplying two complex numbers just multiplies the moduli and adds the arguments:

$$r_1 \mathrm{e}^{\mathrm{i}\theta_1} \cdot r_2 \mathrm{e}^{\mathrm{i}\theta_2} = r_1 r_2\, \mathrm{e}^{\mathrm{i}(\theta_1 + \theta_2)}$$

Compared against the trigonometric form, this is precisely the angle addition formula for $\sin$ and $\cos$.

## References

- [The unnormalised sinc function](unnormalized-sinc-function.md): complex exponentials and integrals
- [A hyperbolic-function analogue of a calculus competition problem](calculus-hyperbolic-analogue.md): trigonometric against hyperbolic
