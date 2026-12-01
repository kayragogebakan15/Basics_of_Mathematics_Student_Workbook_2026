# Exercise 5 — Distance from Velocity

## 1. Problem Statement
For $v(t)=4t+2$ m/s over $0\le t\le5$, compute distance, explain the integral, and discuss negative velocity.

## 2. Theoretical Background
Integrating velocity gives displacement. If velocity is nonnegative, displacement equals distance; in general distance is $\int|v(t)|dt$.

## 3. Detailed Step-by-Step Solution
Here $4t+2>0$ on the interval:
$$d=\int_0^5(4t+2)dt=[2t^2+2t]_0^5=60\text{ m}.$$
If velocity became negative, the signed integral would subtract that motion; total distance instead integrates $|v|$, splitting at zeros when needed.

## 4. Verification and Consistency Checks
The linear velocity's average is $(2+22)/2=12$ m/s; over $5$ s this gives $60$ m, agreeing with the integral.

## 5. Final Answer
$$\boxed{60\text{ m}.}$$
