# Exercise 5 — Distance from Velocity

## 1. Problem Statement
For $v(t)=4t+2$ m/s over $0\le t\le5$, compute distance, explain the integral, and discuss negative velocity.

## 2. Theoretical Background
Integrating velocity gives displacement. If velocity is nonnegative, displacement equals distance; in general distance is $\int|v(t)|dt$.

## 3. Detailed Step-by-Step Solution
**Why integration gives displacement.** If $s(t)$ is the position (in meters) and $v(t)$ is the velocity (in meters per second), then by definition $v(t)=s'(t)$. Because $v$ is continuous on $[0,5]$, the Fundamental Theorem of Calculus gives

$$
\int_0^5v(t)\,dt=\int_0^5s'(t)\,dt=s(5)-s(0).
$$

Thus integrating signed velocity returns the **change in position**, also called displacement, rather than automatically the total length of the path. For the given velocity, one possible position function is $s(t)=2t^2+2t+s(0)$; hence $s(5)-s(0)=50+10=60$ meters, independently identifying the integral.

When velocity is negative, position decreases, so that part of the signed integral contributes negatively to displacement. To measure **total distance traveled**, every movement must count positively; therefore integrate $|v(t)|$ and split at sign changes if necessary.

Here $4t+2>0$ on the interval:
$$d=\int_0^5(4t+2)dt=[2t^2+2t]_0^5=60\text{ m}.$$
If velocity became negative, the signed integral would subtract that motion; total distance instead integrates $|v|$, splitting at zeros when needed.

## 4. Verification and Consistency Checks
The linear velocity's average is $(2+22)/2=12$ m/s; over $5$ s this gives $60$ m, agreeing with the integral.

## 5. Final Answer
$$\boxed{60\text{ m}.}$$
