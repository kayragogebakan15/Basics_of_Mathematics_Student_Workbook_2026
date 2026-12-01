# Exercise 1 — Motion: from Position to Velocity

## 1. Problem Statement
For $s(t)=t^3-6t^2+9t+2$, $t\ge0$, find velocity, acceleration, stopping times, and direction.

## 2. Theoretical Background
Velocity is $s'$, acceleration is $s''$. A stop occurs at $v=0$; the sign of velocity gives direction.

## 3. Detailed Step-by-Step Solution
$$v(t)=3t^2-12t+9=3(t-1)(t-3),\quad a(t)=6t-12.$$
The stops are $t=1,3$. The factor signs give $v>0$ for $0\le t<1$, $v<0$ for $1<t<3$, and $v>0$ for $t>3$.

## 4. Verification and Consistency Checks
$v(0)=9>0$, $v(2)=-3<0$, $v(4)=9>0$, confirming the three intervals.

## 5. Final Answer
$$\boxed{v=3(t-1)(t-3),\quad a=6t-12.}$$
Positive direction on $[0,1)$ and $(3,\infty)$; negative on $(1,3)$.
