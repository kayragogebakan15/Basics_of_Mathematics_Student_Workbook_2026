# Exercise 14 — A Piecewise-Defined Function

## 1. Problem Statement
For $f(x)=x+1$ on $[-1,1)$ and $f(x)=2$ on $[1,3]$, split and compute $\int_{-1}^3f(x)dx$ and verify geometrically.

## 2. Theoretical Background
A piecewise function must be integrated separately on intervals where its defining formula is different.

## 3. Detailed Step-by-Step Solution
The graph is a line from $(-1,0)$ to $(1,2)$, followed by a horizontal segment $y=2$ to $x=3$. Split at $x=1$:
$$\begin{aligned}
\int_{-1}^3f(x)dx
&=\int_{-1}^1(x+1)dx+\int_1^3 2dx\\
&=\left[\frac{x^2}{2}+x\right]_{-1}^1+[2x]_1^3=2+4=6.
\end{aligned}$$

## 4. Verification and Consistency Checks
The first region is a triangle with base $2$ and height $2$, area $2$. The second is a $2\times2$ rectangle, area $4$. Total $6$.

## 5. Final Answer
$$\boxed{\int_{-1}^3f(x)dx=6.}$$
