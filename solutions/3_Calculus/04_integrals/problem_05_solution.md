# Exercise 5 — The Same Substitution in a Different Context

## 1. Problem Statement
Compute $\int xe^{x^2}dx$ and compare its structure with Problem 4.

## 2. Theoretical Background
The inner expression $x^2$ has derivative $2x$; the factor $x$ is half of that derivative.

## 3. Detailed Step-by-Step Solution
Set $u=x^2$, $du=2x\,dx$. Thus
$$\int xe^{x^2}dx=\frac12\int e^u du=\frac12e^{x^2}+C.$$
As in Problem 4, the method is recognized from the inner derivative, although the outer function differs.

## 4. Verification and Consistency Checks
$(\frac12e^{x^2})'=\frac12e^{x^2}(2x)=xe^{x^2}$.

## 5. Final Answer
$$\boxed{\frac12e^{x^2}+C.}$$
