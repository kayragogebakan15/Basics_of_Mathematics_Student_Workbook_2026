# Exercise 8 — Choosing Factors in Integration by Parts

## 1. Problem Statement
Compute $\int x\cos xdx$ and justify the choice of factors.

## 2. Theoretical Background
Choose the factor whose derivative simplifies, while the other factor has an easy antiderivative.

## 3. Detailed Step-by-Step Solution
Let $u=x$, $dv=\cos xdx$, so $du=dx$, $v=\sin x$. Hence
$$\int x\cos xdx=x\sin x-\int\sin xdx=x\sin x+\cos x+C.$$
Differentiating $x$ gives $1$; differentiating $\cos x$ would not simplify the problem.

## 4. Verification and Consistency Checks
$(x\sin x+\cos x)'=\sin x+x\cos x-\sin x=x\cos x$.

## 5. Final Answer
$$\boxed{x\sin x+\cos x+C.}$$
