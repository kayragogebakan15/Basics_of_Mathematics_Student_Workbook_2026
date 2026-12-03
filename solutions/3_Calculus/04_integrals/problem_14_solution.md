# Exercise 14 — A Piecewise-Defined Function

## 1. Problem Statement
For $f(x)=x+1$ on $[-1,1)$ and $f(x)=2$ on $[1,3]$, split and compute $\int_{-1}^3f(x)dx$ and verify geometrically.

## 2. Theoretical Background
A piecewise function must be integrated separately on intervals where its defining formula is different.

## 3. Detailed Step-by-Step Solution

**Sketch before calculation.** The graph rises on the segment $y=x+1$ from $(-1,0)$ to $(1,2)$, then stays horizontal at $y=2$ from $(1,2)$ to $(3,2)$. The two pieces meet at the **join $(1,2)$**.

~~~text
   y
 2 |                 O===============O (3,2)
   |               / |               |
   |             /   |   RECTANGLE   |
 1 |           /     |               |
   |         /       |               |
   |       / TRIANGLE|               |
 0 +------O----------+---------------+----> x
        (-1,0)      x=1             x=3
                  JOIN (1,2)
~~~

The left region is a triangle with base $2$ and height $2$, so area $\frac12(2)(2)=2$. The right is a rectangle of width $2$ and height $2$, so area $2\cdot2=4$. **Geometric prediction: total area $6$.**

Split at $x=1$:

$$
\begin{aligned}
\int_{-1}^{3} f(x)\,dx
&=\int_{-1}^{1}(x+1)\,dx+\int_1^3 2\,dx\\
&=\left[\frac{x^2}{2}+x\right]_{-1}^1+[2x]_1^3\\
&=\left(\frac32-\left(-\frac12\right)\right)+(6-2)\\
&=2+4=6.
\end{aligned}
$$

The join is continuous because the rising piece tends to $1+1=2$ and the right-hand piece equals $2$ there.

## 4. Verification and Consistency Checks
The first region is a triangle with base $2$ and height $2$, area $2$. The second is a $2\times2$ rectangle, area $4$. Total $6$.

## 5. Final Answer
$$\boxed{\int_{-1}^3f(x)dx=6.}$$
