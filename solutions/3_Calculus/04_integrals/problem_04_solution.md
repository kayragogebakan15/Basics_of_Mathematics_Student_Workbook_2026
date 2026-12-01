# Exercise 4 — Substitution as Reversing the Chain Rule

## 1. Problem Statement
Compute $\int2x(x^2+1)^4dx$ and identify the substitution.

## 2. Theoretical Background
Substitution reverses the chain rule when the derivative of an inner function appears as a factor.

## 3. Detailed Step-by-Step Solution
Let $u=x^2+1$, so $du=2x\,dx$. Then
$$\int2x(x^2+1)^4dx=\int u^4du=\frac{u^5}{5}+C=\frac{(x^2+1)^5}{5}+C.$$

## 4. Verification and Consistency Checks
Differentiating the result gives $(x^2+1)^4(2x)$.

## 5. Final Answer
$$\boxed{\frac{(x^2+1)^5}{5}+C.}$$
