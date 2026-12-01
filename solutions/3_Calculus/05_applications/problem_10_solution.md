# Exercise 10 — A Cable Through Water and Land

## 1. Problem Statement
River width is $100$ m; $B$ is $500$ m along the opposite bank from the point directly across from $A$. Underwater cable costs twice land cable. Minimize cost.

## 2. Theoretical Background
Let the exit point on the opposite bank be the decision variable. The underwater distance follows from Pythagoras; the remaining distance to $B$ is land cable.

## 3. Detailed Step-by-Step Solution
Let $x$ be the distance along the far bank from the point opposite $A$ toward $B$, so $0\le x\le500$. Water length is $\sqrt{x^2+10000}$; land length is $500-x$. If land cost per meter is $c$, then
$$C(x)=c\left(2\sqrt{x^2+10000}+500-x\right).$$
Ignoring positive factor $c$, differentiate:
$$g'(x)=\frac{2x}{\sqrt{x^2+10000}}-1=0.$$
Thus $2x=\sqrt{x^2+10000}$, so $3x^2=10000$ and $x=100/\sqrt3$. Moreover $g''(x)=20000/(x^2+10000)^{3/2}>0$.

## 4. Verification and Consistency Checks
The optimizer is in the allowed interval and the second derivative is positive, confirming a strict minimum.

## 5. Final Answer
$$\boxed{x=\frac{100}{\sqrt3}\approx57.7\text{ m}.}$$
