# Exercise 10 — Definite Integral and Checking the Result

## 1. Problem Statement
Estimate $\int_0^2(x^2+1)dx$ from $1\le x^2+1\le5$, then compute exactly.

## 2. Theoretical Background
If $m\le f\le M$ over an interval of length $b-a$, then $m(b-a)\le\int_a^b f\le M(b-a)$.

## 3. Detailed Step-by-Step Solution
The given bounds imply $2\le I\le10$. Exactly,
$$I=\left[\frac{x^3}{3}+x\right]_0^2=\frac83+2=\frac{14}{3}.$$

## 4. Verification and Consistency Checks
$2<14/3<10$, so the exact value satisfies the independent estimate. A result outside these bounds would indicate a likely calculation or sign error.

## 5. Final Answer
$$\boxed{I=\frac{14}{3},\quad 2\le I\le10.}$$
