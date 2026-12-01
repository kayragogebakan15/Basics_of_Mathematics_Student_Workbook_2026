# Exercise 9 — Minimizing the Material Used for a Can

## 1. Problem Statement
A closed cylinder has fixed volume $V$. Eliminate one variable, minimize surface area, and interpret the relation.

## 2. Theoretical Background
$V=\pi r^2h$ and $S=2\pi r^2+2\pi rh$. The constraint reduces surface area to one variable.

## 3. Detailed Step-by-Step Solution
$h=V/(\pi r^2)$, so
$$S(r)=2\pi r^2+\frac{2V}{r},\quad r>0.$$
Then $S'=4\pi r-2V/r^2=0$, giving $V=2\pi r^3$. Substituting into $V=\pi r^2h$ yields $h=2r$. Also $S''=4\pi+4V/r^3>0$, confirming a minimum.

## 4. Verification and Consistency Checks
As $r\to0^+$ or $r\to\infty$, $S(r)\to\infty$. The unique stationary point is the global minimum. Height equals the diameter.

## 5. Final Answer
$$\boxed{h=2r.}$$
