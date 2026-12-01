# Exercise 6 — Average Value of a Function

## 1. Problem Statement
Find the average value of $f(x)=x^2$ on $[0,3]$ and $c$ such that $f(c)$ equals it.

## 2. Theoretical Background
$f_{\rm avg}=\frac1{b-a}\int_a^b f(x)dx$. Continuity guarantees a point attaining this average.

## 3. Detailed Step-by-Step Solution
$$f_{\rm avg}=\frac13\int_0^3x^2dx=\frac13\left[\frac{x^3}{3}\right]_0^3=3.$$
Solve $c^2=3$; with $c\in[0,3]$, $c=\sqrt3$.

## 4. Verification and Consistency Checks
$(\sqrt3)^2=3$. Geometrically, a rectangle of width $3$ and height $3$ has the same area as the area under the curve.

## 5. Final Answer
$$\boxed{f_{\rm avg}=3,\quad c=\sqrt3.}$$
