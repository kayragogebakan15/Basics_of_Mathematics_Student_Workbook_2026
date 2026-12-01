# Exercise 2 — Powers, Roots, and the Domain

## 1. Problem Statement
Compute $\int(2\sqrt{x}+3/x^2-x^{1/3})dx$, rewrite powers, state the domain, and verify.

## 2. Theoretical Background
Use $\sqrt{x}=x^{1/2}$, $1/x^2=x^{-2}$, and $\int x^pdx=x^{p+1}/(p+1)+C$ for $p\ne-1$.

## 3. Detailed Step-by-Step Solution
The square root requires $x\ge0$ and the denominator excludes $0$, so the original integrand has domain $(0,\infty)$. Then
$$\begin{aligned}
\int(2x^{1/2}+3x^{-2}-x^{1/3})dx
&=\frac43x^{3/2}-3x^{-1}-\frac34x^{4/3}+C.
\end{aligned}$$

## 4. Verification and Consistency Checks
Differentiating gives $2x^{1/2}+3x^{-2}-x^{1/3}$, the original integrand; the result is valid for $x>0$.

## 5. Final Answer
$$\boxed{\frac43x^{3/2}-\frac3x-\frac34x^{4/3}+C,\quad x>0.}$$
