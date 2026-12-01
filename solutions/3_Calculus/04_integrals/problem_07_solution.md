# Exercise 7 — Integration by Parts as Reversing the Product Rule

## 1. Problem Statement
Compute $\int xe^x dx$ and connect integration by parts to the product rule.

## 2. Theoretical Background
From $(uv)'=u'v+uv'$, integration and rearrangement give $\int u\,dv=uv-\int v\,du$.

## 3. Detailed Step-by-Step Solution
Choose $u=x$, $dv=e^x dx$, so $du=dx$, $v=e^x$. Then
$$\int xe^x dx=xe^x-\int e^x dx=e^x(x-1)+C.$$
Differentiating $x$ simplifies it, making this a useful choice.

## 4. Verification and Consistency Checks
$(e^x(x-1))'=e^x(x-1)+e^x=xe^x$.

## 5. Final Answer
$$\boxed{e^x(x-1)+C.}$$
