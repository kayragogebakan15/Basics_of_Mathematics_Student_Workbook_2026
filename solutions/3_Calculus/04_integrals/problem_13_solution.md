# Exercise 13 — An Integral Depending on the Upper Limit

## 1. Problem Statement
For $F(x)=\int_0^x(t^2+1)dt$, find $F$, compute $F'$, and explain accumulated area.

## 2. Theoretical Background
The Fundamental Theorem of Calculus gives $\frac{d}{dx}\int_a^x f(t)dt=f(x)$ for continuous $f$.

## 3. Detailed Step-by-Step Solution
$$F(x)=\left[\frac{t^3}{3}+t\right]_0^x=\frac{x^3}{3}+x,$$
so $F'(x)=x^2+1$. A thin increase in the upper limit adds a strip whose height is approximately the integrand value, making that height the local rate of accumulated area.

## 4. Verification and Consistency Checks
The derivative equals the integrand at $t=x$, and $F(0)=0$ as expected for zero interval length.

## 5. Final Answer
$$\boxed{F(x)=\frac{x^3}{3}+x,\quad F'(x)=x^2+1.}$$
