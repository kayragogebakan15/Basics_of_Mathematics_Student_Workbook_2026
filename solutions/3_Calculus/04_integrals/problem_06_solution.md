# Exercise 6 — When Does a Logarithm Appear?

## 1. Problem Statement
Compute $\int\frac{2x}{x^2+5}dx$ and explain the logarithm.

## 2. Theoretical Background
Since $(\ln|g(x)|)'=g'(x)/g(x)$, an integrand of this form has a logarithmic antiderivative.

## 3. Detailed Step-by-Step Solution
Set $u=x^2+5$, $du=2x\,dx$. Then $\int du/u=\ln|u|+C$. Since $x^2+5>0$ for all real $x$, remove the absolute value.

## 4. Verification and Consistency Checks
$(\ln(x^2+5))'=2x/(x^2+5)$; the denominator never vanishes.

## 5. Final Answer
$$\boxed{\ln(x^2+5)+C,\quad x\in\mathbb R.}$$
