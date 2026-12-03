# Exercise 11 — Choose the Method First

## 1. Problem Statement
Choose an appropriate integration method and compute (i) $\int\sin(3x)\,dx$, (ii) $\int x\ln x\,dx$, and (iii) $\int\frac{x}{\sqrt{x^2+1}}\,dx$. Explain why the method suits each integral before carrying it out.

## 2. Theoretical Background
**Substitution** reverses the chain rule: if an integral contains a composition together with a constant multiple of its inner derivative, introduce the inner expression as a new variable. **Integration by parts** reverses the product rule:

$$
\int u\,dv=uv-\int v\,du.
$$

It is useful when differentiating one factor simplifies the remaining integral. The logarithm $\ln x$ is real-valued only when $x>0$.

## 3. Detailed Step-by-Step Solution

**(i) Substitution — $\int\sin(3x)\,dx$.**

Choose substitution because the inner function is $3x$ and its derivative is the constant $3$. We can compensate for this factor by introducing $u=3x$ and $dx=du/3$:

$$
\begin{aligned}
\int\sin(3x)\,dx
&=\frac13\int\sin u\,du\\
&=-\frac13\cos u+C\\
&=-\frac13\cos(3x)+C.
\end{aligned}
$$

**(ii) Integration by parts — $\int x\ln x\,dx$, for $x>0$.**

Choose integration by parts because differentiating $\ln x$ gives $1/x$, which cancels one factor of the $x^2$ obtained by integrating $x$. This makes the remaining integral a simple polynomial integral. Set

$$
u=\ln x,\quad du=\frac1x\,dx,\qquad
dv=x\,dx,\quad v=\frac{x^2}{2}.
$$

Apply the formula:

$$
\begin{aligned}
\int x\ln x\,dx
&=\frac{x^2}{2}\ln x-\int\frac{x^2}{2}\cdot\frac1x\,dx\\
&=\frac{x^2}{2}\ln x-\frac12\int x\,dx\\
&=\frac{x^2}{2}\ln x-\frac{x^2}{4}+C.
\end{aligned}
$$

**(iii) Substitution — $\int\frac{x}{\sqrt{x^2+1}}\,dx$.**

Choose substitution because the inner expression $x^2+1$ has derivative $2x$, and the numerator $x$ is exactly half that derivative. Let $u=x^2+1$, so $du=2x\,dx$ and $x\,dx=du/2$:

$$
\begin{aligned}
\int\frac{x}{\sqrt{x^2+1}}\,dx
&=\frac12\int u^{-1/2}\,du\\
&=\frac12\cdot2u^{1/2}+C\\
&=\sqrt{x^2+1}+C.
\end{aligned}
$$

This substitution is valid for all real $x$ because $x^2+1>0$.

## 4. Verification and Consistency Checks
Differentiate each antiderivative independently:

$$
\frac{d}{dx}\left(-\frac13\cos(3x)\right)
=-\frac13(-3\sin(3x))=\sin(3x).
$$

For $x>0$, the product rule gives

$$
\begin{aligned}
\frac{d}{dx}\left(\frac{x^2}{2}\ln x-\frac{x^2}{4}\right)
&=x\ln x+\frac{x^2}{2}\cdot\frac1x-\frac x2\\
&=x\ln x.
\end{aligned}
$$

Finally,

$$
\frac{d}{dx}\sqrt{x^2+1}
=\frac{2x}{2\sqrt{x^2+1}}
=\frac{x}{\sqrt{x^2+1}}.
$$

All three checks recover their original integrands, and a constant $C$ differentiates to zero.

## 5. Final Answer
The antiderivatives are, respectively,

$$
-\frac13\cos(3x)+C,\qquad
\frac{x^2}{2}\ln x-\frac{x^2}{4}+C\quad(x>0),\qquad
\sqrt{x^2+1}+C.
$$
