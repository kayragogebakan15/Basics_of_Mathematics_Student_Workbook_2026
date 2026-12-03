# Exercise 9 — One-Sided Limits and an Asymptote

## 1. Problem Statement
Analyze the left-hand and right-hand limits of $f(x)=1/(x-2)$ at $x=2$, decide whether its two-sided limit exists, and explain the vertical asymptote with a qualitative sketch.

## 2. Theoretical Background and Concepts
A one-sided limit studies the function as $x$ approaches a point from only one direction. If the numerator remains positive and the denominator tends to zero through negative or positive values, the quotient diverges to negative or positive infinity, respectively. A finite two-sided limit requires both one-sided limits to agree. A line $x=a$ is a vertical asymptote if at least one one-sided function limit is infinite as $x\to a$.

## 3. Detailed Step-by-Step Solution
For $x<2$, the denominator $x-2$ is negative. As $x$ approaches $2$ from below, it approaches $0$ through negative values, so

$$
\lim_{x\to2^-}\frac1{x-2}=-\infty.
$$

For $x>2$, the denominator is positive and approaches zero through positive values, so

$$
\lim_{x\to2^+}\frac1{x-2}=+\infty.
$$

The left-hand and right-hand behaviors disagree. Thus no two-sided limit exists, even as a common infinite limit. Both sides become unbounded near $2$, so $x=2$ is a vertical asymptote.

Qualitative sketches of the two branches (not to scale). The colon marks the vertical asymptote $x=2$. In each plot, the horizontal axis is the line $y=0$; **the right-hand branch stays entirely above this axis**.

Left branch, $x<2$: negative and decreasing, tending to $-\infty$ as $x\to2^-$.

~~~text
       y
       ^
-------+-----------------:----> x   (y=0)
       |    ____         :
       |        \        :
       |          \      :
       |            \    :
       |              \  :
       |               \ :
       |                \:
                        x=2
~~~

Right branch, $x>2$: positive and decreasing, tending to $+\infty$ as $x\to2^+$ and approaching $0$ **from above** as $x\to+\infty$. In the coordinate plot below, the bottom row represents the $x$-axis $y=0$, the left colon marks the asymptote $x=2$, and the two O symbols represent the sample points $(2.5,2)$ and $(3,1)$. The horizontal window is $2<x\le7$ and the vertical window is $0\le y\le6$; points with $y>6$ continue upward off the top next to the asymptote. The curve is sampled from the actual formula $f(x)=1/(x-2)$.

~~~text
: *
: *
: *
: *
: **
:  *
:  *
:  *
:  **
:   *
:   **
:    **
:     O*
:      **
:       ***
:         **O**
:             ***********
:                       *************************************
+------------------------------------------------------------
  x=2                                        x increases to the right
  y=0 is the bottom horizontal line; all plotted curve points are above it.
~~~

For the right branch the sign is decisive:

$$
x>2\quad\Longrightarrow\quad x-2>0
\quad\Longrightarrow\quad f(x)=\frac1{x-2}>0.
$$

Therefore the right branch **cannot intersect or cross the $x$-axis**. More precisely,

$$
f(2.5)=\frac1{0.5}=2,\qquad
f(3)=\frac1{1}=1,\qquad
\lim_{x\to+\infty}f(x)=0^+.
$$

The points $(2.5,2)$ and $(3,1)$ fix the branch's location and descending direction, while the limiting statements fix both ends of its shape.

To make the direction of each branch unambiguous, compare representative values in order of increasing $x$:

| Left branch ($x<2$) | $f(x)$ | Right branch ($x>2$) | $f(x)$ |
|---:|---:|---:|---:|
| $1$ | $-1$ | $2.01$ | $100$ |
| $1.5$ | $-2$ | $2.1$ | $10$ |
| $1.9$ | $-10$ | $2.5$ | $2$ |
| $1.99$ | $-100$ | $3$ | $1$ |

For any two numbers $x_1<x_2$ on the same side of $2$, the difference satisfies

$$
f(x_2)-f(x_1)
=\frac1{x_2-2}-\frac1{x_1-2}
=\frac{x_1-x_2}{(x_2-2)(x_1-2)}<0.
$$

The numerator is negative, while the denominator is positive because both factors have the same sign on either side of $2$. Thus **both branches are strictly decreasing**. The right branch approaches $+\infty$ when traced *toward* $x=2$ from the right (that is, while $x$ decreases), which does not contradict its decreasing behavior when $x$ increases.

## 4. Verification and Consistency Checks
For $x=1.9$, $f(x)=1/(-0.1)=-10$; for $x=1.99$, $f(x)=-100$. From the right, $f(2.1)=10$ and $f(2.01)=100$. These values agree with the proven signs and unbounded behavior. The function is undefined at $2$, which is consistent with, but is not by itself proof of, the asymptote.

## 5. Final Answer
The left-hand limit is $-\infty$, the right-hand limit is $+\infty$, the two-sided limit does not exist, and the vertical asymptote is $x=2$.
