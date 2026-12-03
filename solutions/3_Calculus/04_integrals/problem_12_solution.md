# Exercise 12 — Symmetry, Sign, and Absolute Value

## 1. Problem Statement
Compare $\int_{-2}^{2}x\,dx$ and $\int_{-2}^{2}|x|\,dx$, predicting from symmetry.

## 2. Theoretical Background
An odd function integrates to zero over a symmetric interval. For an even function, the integral is twice the integral over the positive half.

## 3. Detailed Step-by-Step Solution

**Before calculation — sketch $y=x$ on $[-2,2]$.** This straight line joins $(-2,-2)$, $(0,0)$ and $(2,2)$.

~~~text
    y
  2 |                 * (2,2)
    |               /
  1 |             /
  0 +----------O----------------> x
    |        / (0,0)
 -1 |      /
 -2 * (-2,-2)
    -2         0          2
~~~

The triangle under the axis on $[-2,0]$ has base $2$, height $2$, and signed area $-2$. The congruent triangle above the axis on $[0,2]$ contributes $+2$. **Prediction: cancellation, so the first integral is $0$.**

**Before calculation — sketch $y=|x|$ on $[-2,2]$.** The negative left segment reflects above the x-axis, producing a V-shaped graph through $(-2,2)$, $(0,0)$, and $(2,2)$.

~~~text
    y
  2 *                     *
    | \                 /
  1 |    \           /
    |       \      /
  0 +----------O---------------> x
              (0,0)
    -2         0         2
~~~

Both triangles are above the axis; each has area $\frac12(2)(2)=2$. **Prediction: addition, so the second integral is $4$.**

Now integrate to verify both predictions. Since $x$ is odd,

$$
\int_{-2}^{2}x\,dx
=\left[\frac{x^2}{2}\right]_{-2}^{0}
+\left[\frac{x^2}{2}\right]_{0}^{2}
=-2+2=0.
$$

Since $|x|=-x$ for negative $x$ and $|x|=x$ for nonnegative $x$,

$$
\int_{-2}^{2}|x|\,dx
=\int_{-2}^{0}(-x)\,dx+\int_0^2 x\,dx
=2+2=4.
$$

## 4. Verification and Consistency Checks
Splitting the first integral gives $-2+2=0$. For the absolute value, both halves contribute $2$, so the total is $4$.

## 5. Final Answer
$$\boxed{\int_{-2}^{2}x\,dx=0,\quad\int_{-2}^{2}|x|\,dx=4.}$$
