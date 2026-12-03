# Exercise 3 — A Rational Function

## 1. Problem Statement
Analyze the domain, zeros, asymptotes, and monotonicity of $f(x)=(x+1)/(x-2)$. Sketch its graph consistently with these features.

## 2. Theoretical Background and Concepts
A rational function is undefined at a zero of its denominator. A zero of its numerator gives a function zero only where the denominator is nonzero. A vertical asymptote occurs at a noncancelable pole; a horizontal asymptote $y=L$ follows when $f(x)\to L$ as $x\to\pm\infty$. Derivative signs establish the direction of each graph branch.

## 3. Detailed Step-by-Step Solution
The denominator requires $x\ne2$, so the domain is $\mathbb R\setminus\{2\}$. The numerator vanishes at $x=-1$, giving zero $(-1,0)$. The $y$-intercept is $f(0)=1/(-2)=-1/2$.

Rewrite the expression:

$$
f(x)=\frac{x-2+3}{x-2}=1+\frac3{x-2}.
$$

Since $3/(x-2)\to0$ as $x\to\pm\infty$, $y=1$ is the horizontal asymptote. Near $x=2$, the numerator is close to $3>0$ and the denominator changes sign:

$$
\lim_{x\to2^-}f(x)=-\infty,\qquad
\lim_{x\to2^+}f(x)=+\infty.
$$

Thus $x=2$ is the vertical asymptote.

The derivative is

$$
f'(x)=\frac{(x-2)-(x+1)}{(x-2)^2}
=-\frac3{(x-2)^2}<0,\qquad x\ne2.
$$

Therefore **both branches decrease as $x$ increases**, separately on $(-\infty,2)$ and $(2,\infty)$. On the left, the graph approaches $y=1$ from below at $-\infty$, passes through $(-1,0)$ and $(0,-1/2)$, then falls to $-\infty$ near $2$. On the right, it descends from $+\infty$ near $2$ toward $y=1$ from above.

**Qualitative graphs reconstructed from the exact formula** $f(x)=1+3/(x-2)$. These are sampled coordinate plots, not freehand strokes; O marks a verified point.

**Left branch ($x<2$).** It lies strictly below the horizontal asymptote $y=1$. The top horizontal line in this plot is $y=1$; the colon on the far right marks $x=2$. The plotted points include $(-1,0)$ and $(0,-1/2)$. The branch decreases and falls to $-\infty$ beside $x=2$.

~~~text
--------------------------------------------------------------
**************************                                   :
                         *************O*                     :
                                       *******               :
                                             *O***           :
                                                 ***         :
                                                   ***       :
                                                     **      :
                                                      **     :
                                                       *     :
                                                       **    :
                                                        *    :
                                                        **   :
                                                         *   :
                                                         *   :
                                                         *   :
                                                          *  :
                                                          *  :
                                                          *  :
                                                          *  :
~~~

**Right branch ($x>2$).** The bottom horizontal line is $y=1$, **not the x-axis**; the left colon denotes the vertical asymptote $x=2$. The right-branch graph is plotted in the window $2<x\le10$, $1\le y\le9$. The O mark is the point $(3,4)$; values above $9$ continue upward beside $x=2$.

~~~text
:  *
:  *
:  *
:  *
:   *
:   *
:   *
:   **
:    *
:    **
:     *
:     **
:      *O
:       ***
:         ***
:           *****
:               *******
:                     ***************
:                                   **************************
--------------------------------------------------------------
~~~

The entire plotted right branch is **strictly above** $y=1$. This placement is forced by the exact inequality

$$
x>2\quad\Longrightarrow\quad f(x)-1=\frac3{x-2}>0.
$$

Moreover, $f(3)=1+3/(3-2)=4$, and

$$
\lim_{x\to2^+}f(x)=+\infty,\qquad
\lim_{x\to+\infty}f(x)=1^+.
$$

The derivative $f'(x)=-3/(x-2)^2<0$ also proves that this branch descends from $+\infty$ and approaches $y=1$ from above without reaching or crossing it.

## 4. Verification and Consistency Checks
At $x=-1$, $(-1+1)/(-1-2)=0$. At $x=0$, $f(0)=-1/2$, as above. Test slope signs: $f'(0)=-3/4<0$ and $f'(3)=-3<0$. These confirm the same decreasing direction on both sides; the branches are never connected across the excluded value $x=2$. At $x=1$, $f(1)=-2$, whereas at $x=3$, $f(3)=4$, matching the sides of the asymptotes.

## 5. Final Answer
Domain $\mathbb R\setminus\{2\}$; zero $x=-1$; vertical asymptote $x=2$; horizontal asymptote $y=1$; strictly decreasing on $(-\infty,2)$ and $(2,\infty)$.
