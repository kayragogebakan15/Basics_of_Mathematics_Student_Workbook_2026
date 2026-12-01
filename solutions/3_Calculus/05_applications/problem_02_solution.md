# Exercise 2 — Maximum Area of a Rectangle

## 1. Problem Statement
A rectangle has perimeter $40$. Model its area, determine its domain, and find and justify the maximum.

## 2. Theoretical Background
The constraint $2x+2y=40$ reduces the two-variable area to a one-variable function.

## 3. Detailed Step-by-Step Solution
Let sides be $x,y>0$. Then $y=20-x$, with $0<x<20$, and
$$A(x)=x(20-x)=20x-x^2.$$
$A'(x)=20-2x=0$ gives $x=10$, $y=10$. Since $A''=-2<0$, this is a strict maximum; area tends to zero at both ends.

## 4. Verification and Consistency Checks
$A(10)=100$, while $A(9)=A(11)=99$.

## 5. Final Answer
$$\boxed{10\times10,\quad A_{\max}=100.}$$
