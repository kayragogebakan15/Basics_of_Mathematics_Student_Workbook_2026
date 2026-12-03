# Exercise 10 — A Cable Through Water and Land

## 1. Problem Statement
River width is $100$ m; $B$ is $500$ m along the opposite bank from the point directly across from $A$. Underwater cable costs twice land cable. Minimize cost.

## 2. Theoretical Background
Let the exit point on the opposite bank be the decision variable. The underwater distance follows from Pythagoras; the remaining distance to $B$ is land cable.

## 3. Detailed Step-by-Step Solution
**Why the search interval is $[0,500]$.** Let $P$ denote the point on the opposite bank directly across from $A$, so $PB=500$ m. Measure the candidate exit location $E$ by a signed coordinate $x$ from $P$ toward $B$. A point between $P$ and $B$ has $0\le x\le500$.

A candidate *before* $P$ has $x<0$. Compared with exiting at $P$ ($x=0$), both the underwater distance $\sqrt{x^2+100^2}>100$ and the land distance $500-x>500$ are greater. Since both types of cable have positive costs, such a point cannot be optimal.

A candidate *beyond* $B$ has $x>500$. Compared with exiting at $B$ ($x=500$), the underwater distance $\sqrt{x^2+100^2}>\sqrt{500^2+100^2}$ and the land distance $x-500>0$ are both greater. That point also cannot be optimal.

Consequently every global minimum among exits along the opposite bank lies within the **closed interval $0\le x\le500$**. Within this interval the land length is $500-x$. Outside it the land length must instead be $|500-x|$, so extending the interior formula unchanged would give an invalid negative length.

Let $x$ be the distance along the far bank from the point opposite $A$ toward $B$, so $0\le x\le500$. Water length is $\sqrt{x^2+10000}$; land length is $500-x$. If land cost per meter is $c$, then
$$C(x)=c\left(2\sqrt{x^2+10000}+500-x\right).$$
Ignoring positive factor $c$, differentiate:
$$g'(x)=\frac{2x}{\sqrt{x^2+10000}}-1=0.$$
Thus $2x=\sqrt{x^2+10000}$, so $3x^2=10000$ and $x=100/\sqrt3$. Moreover $g''(x)=20000/(x^2+10000)^{3/2}>0$.

## 4. Verification and Consistency Checks
The optimizer is in the allowed interval and the second derivative is positive, confirming a strict minimum.

## 5. Final Answer
$$\boxed{x=\frac{100}{\sqrt3}\approx57.7\text{ m}.}$$
