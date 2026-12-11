---
title: The Unnormalised Sinc Function
slug: unnormalized-sinc-function
date: 2026-10-28
description: Starting from the one-variable unnormalised sinc function sin r / r embedded in three-dimensional space, this covers its axisymmetric level sets, domain, zeros, envelope and extrema, then traces its origins in spherical waves, signal sampling and diffraction.
tags:
  - sinc
  - signal-processing
categories:
  - math
math: true
---

Start on $\mathbb{R}^3\setminus\{r=0\}$ with

$$
f(x,y,z)=\frac{\sin\sqrt{x^2+y^2}}{\sqrt{x^2+y^2}}
$$

Visualisation:
<iframe 
  src="https://codepen.io/editor/wh1tea/pen/01a1821f-1583-7adf-8f32-5905ce31d39e" 
  frameborder="0" 
  allowfullscreen
  style="width: 100%; aspect-ratio: 4 / 3; border: none;"
></iframe>

Here $r=\sqrt{x^2+y^2}$ is the distance to the $z$ axis, not the radius of a three-dimensional sphere. The expression contains no $z$, so what is actually being looked at is the one-variable function $f(r)=\sin r/r$ ($r>0$) embedded in three-dimensional space; its level sets are cylinders about the $z$ axis rather than spheres. $f(r)$ is the unnormalised sinc function[^1]. It has a removable singularity at $r=0$ (the whole $z$ axis), oscillates and decays over $r>0$ with zeros at $r=n\pi$, and is the shared prototype of the spherical wave and the ideal low-pass filter. To keep the notation straight, $r$ below always means the cylindrical radial distance; when spherical waves are discussed, $R$ denotes the three-dimensional radius.

## Domain and the removable singularity

For $r>0$ the expression is defined everywhere; at $r=0$ (the entire $z$ axis) the denominator vanishes. From the Taylor expansion of $\sin r$

$$
\frac{\sin r}{r}=1-\frac{r^2}{6}+\frac{r^4}{120}-\cdots
$$

it follows that $\lim_{r\to0}\sin r/r=1$. Filling in the value $1$ along the $z$ axis makes $f$ continuous on all of $\mathbb{R}^3$, and in fact smooth. In a numerical implementation, assigning $r=0$ separately avoids `0/0`.

## Axisymmetry and level sets

$f$ depends on $r$ alone, so fixing $x,y$ leaves the value independent of $z$, and rotating about the $z$ axis changes nothing either; that is, $f$ is axisymmetric about the $z$ axis. A level set $f=c$ is therefore a family of coaxial cylinders about the $z$ axis, not a sphere.

Concretely, for $|c|<1$ and $c\neq0$ the equation $\sin r/r=c$ has only finitely many positive roots, because $|\sin r/r|\le 1/r$ forces $r\le 1/|c|$, so the level set is a finite collection of coaxial cylinders; for $c=0$ it is the infinite family of coaxial cylinders at $r=n\pi$ ($n=1,2,\dots$). After filling in the value at the origin, the level set for $c=1$ degenerates to the $z$ axis itself; for $c=-1$ and $|c|>1$ the level set is empty, because $|\sin r/r|<1$ for $r>0$.

## Zeros, envelope and extrema

Zeros occur where $\sin r=0$ with $r\neq0$, that is at $r=n\pi$ ($n=1,2,\dots$). In space these are the coaxial cylinders of radius $\pi,2\pi,3\pi,\dots$, and the function is exactly zero on them. In the normalised version $\sin(\pi r)/(\pi r)$ the zeros fall on integer $r$; the two differ only by the scale of the independent variable.

The amplitude is bounded by $|\sin r/r|\le 1/r$ and decays as $1/r$. That decay comes from the $r$ in the denominator and corresponds, in the spherical-wave setting, to the geometric factor by which energy spreads over a sphere's surface area.

For $r>0$ the extrema satisfy

$$
f'(r)=\frac{r\cos r-\sin r}{r^2}=0,
$$

that is $\tan r=r$. This is a transcendental equation with no closed-form solution. The $m$th positive root $r_m$ lies in

$$
m\pi<r_m<\left(m+\frac12\right)\pi,\qquad m=1,2,\dots
$$

where odd $m$ give $f(r_m)<0$, a local minimum, and even $m$ give $f(r_m)>0$, a local maximum. The asymptotic form is

$$
r_m=\left(m+\frac12\right)\pi-\frac{1}{\left(m+\frac12\right)\pi}+O(m^{-3}),
$$

which holds for reasonably large $m$; the first root $r_1\approx4.493$ already differs from $3\pi/2\approx4.712$ by about $0.22$, so it cannot simply be called "slightly off". After the value at the origin is filled in, $r=0$ is a maximum with $f(0)=1$.

## Applications

**Spherical waves:** for sound or electromagnetic waves from a point source, the travelling-wave solution is written $e^{ikR}/R$, and $\sin(kR)/R$ is a standing-wave combination of it. A travelling wave's amplitude decays as $1/R$, which keeps the time-averaged energy flux through a sphere of radius $R$ from decaying as $R$ grows; $\sin(kR)/R$, being a superposition of two travelling waves, still has an envelope decaying as $1/R$, but the energy flux density oscillates in space — the decay of the envelope cannot be equated directly with conservation of energy flux.

**Signal processing:** at the normalised cutoff frequency, $\sin x/x$ is the impulse response of an ideal low-pass filter, more generally written $\sin(\omega_c t)/(\pi t)$. It is also the kernel that reconstructs a band-limited signal in the Nyquist–Shannon sampling theorem.

**Optics:** the Airy pattern of circular-aperture diffraction has intensity

$$
I(\theta)=I_0\left[\frac{2J_1(ka\sin\theta)}{ka\sin\theta}\right]^2,
$$

where $J_1$ is the first-order Bessel function, $a$ the aperture radius, $k=2\pi/\lambda$ and $\theta$ the diffraction angle. Single-slit diffraction has intensity $I_0\,\mathrm{sinc}^2(u)$ with $u=d\pi\sin\theta/\lambda$ (sinc unnormalised). The two are results for different apertures: the circular aperture gives the square of $2J_1(x)/x$, the single slit the square of $\sin x/x$. For small $x$ their main lobes look alike, expanding as $1-x^2/4+\cdots$ and $1-x^2/3+\cdots$ respectively, but the zeros sit in different places: the first zero of $\operatorname{sinc}$ is at $x=\pi$, the first zero of the Airy pattern at $x\approx3.8317$. The sinc function is not an exact simplification of the Airy pattern.[^2]

**Quantum mechanics:** in an infinite spherical square well, the radial wave function of the $l=0$ state contains $\sin(kR)/R$ ($R$ the three-dimensional radius).

What these settings share is one structure: the numerator oscillates, the denominator decays.

## Conclusion

When an expression of the form $\sin r/r$ turns up, first check whether the origin can be filled in with $1$; if it can, treat the function as continuous and assign $r=0$ separately in code. Zeros, envelope and extrema all follow from $r$ alone, so reduce the problem to one variable when analysing it — and remember that the embedding used here produces cylindrical level sets, not spherical ones.

## References

- [Complex numbers and Euler's formula](complex-number-euler-formula.md): the exponential in Euler's formula
- [A circle tangent to a parabola inside a square](circle-tangent-parabola.md): another problem built on an integral

[^1]: [Sinc function](https://en.wikipedia.org/wiki/Sinc_function)

[^2]: [Diffraction](https://en.wikipedia.org/wiki/Diffraction)
