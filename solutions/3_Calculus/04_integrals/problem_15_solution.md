# Exercise 15 — Recovering a Function from Its Derivative and a Condition

## 1. Problem Statement
Given $F'(x)=2xe^{x^2}$ and $F(0)=3$, find the function, determine the constant, and verify.

## 2. Theoretical Background
Antidifferentiation recovers a family of functions; a value at one point fixes the integration constant.

## 3. Detailed Step-by-Step Solution
Since $2x$ is the derivative of $x^2$, use $u=x^2$, $du=2x dx$:
$$F(x)=\int2xe^{x^2}dx=e^{x^2}+C.$$
Apply $F(0)=3$: $1+C=3$, so $C=2$.

## 4. Verification and Consistency Checks
$(e^{x^2}+2)'=2xe^{x^2}$ and $F(0)=1+2=3$.

## 5. Final Answer
$$\boxed{F(x)=e^{x^2}+2.}$$
