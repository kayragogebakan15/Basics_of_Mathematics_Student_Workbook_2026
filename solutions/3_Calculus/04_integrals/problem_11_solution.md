# Exercise 11 — Choose the Method First

## 1. Problem Statement
Choose a method and compute (i) $\int\sin(3x)dx$, (ii) $\int x\ln xdx$, (iii) $\int\frac{x}{\sqrt{x^2+1}}dx$.

## 2. Theoretical Background
Use substitution when an inner derivative is present; use integration by parts when differentiating one factor simplifies it.

## 3. Detailed Step-by-Step Solution
(i) Put $u=3x$, $du=3dx$: $\int\sin(3x)dx=-\frac13\cos(3x)+C$.

(ii) For $x>0$, put $u=\ln x$, $dv=x dx$, so $du=dx/x$, $v=x^2/2$:
$$\int x\ln xdx=\frac{x^2}{2}\ln x-\frac12\int xdx=\frac{x^2}{2}\ln x-\frac{x^2}{4}+C.$$

(iii) Put $u=x^2+1$, $du=2x dx$:
$$\int\frac{x}{\sqrt{x^2+1}}dx=\frac12\int u^{-1/2}du=\sqrt{x^2+1}+C.$$

## 4. Verification and Consistency Checks
Differentiating each result returns its integrand. The logarithmic expression is on its real domain $x>0$.

## 5. Final Answer
$$\boxed{-\frac13\cos(3x)+C;\quad\frac{x^2}{2}\ln x-\frac{x^2}{4}+C;\quad\sqrt{x^2+1}+C.}$$
