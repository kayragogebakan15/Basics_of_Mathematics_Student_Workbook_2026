# Exercise 4 — Area Between Curves

## 1. Problem Statement
Find the area bounded by $y=x$ and $y=x^2$, identifying intersections and the upper curve.

## 2. Theoretical Background
Area between curves is $\int_a^b(y_{\rm upper}-y_{\rm lower})dx$.

## 3. Detailed Step-by-Step Solution
Intersections satisfy $x=x^2$, hence $x=0,1$. On $[0,1]$, $x-x^2=x(1-x)\ge0$, so $y=x$ is above $y=x^2$:
$$A=\int_0^1(x-x^2)dx=\left[\frac{x^2}{2}-\frac{x^3}{3}\right]_0^1=\frac16.$$

## 4. Verification and Consistency Checks
The integrand is nonnegative and positive inside the interval, so the positive area is consistent with the graph.

## 5. Final Answer
$$\boxed{A=\frac16\text{ square units}.}$$
