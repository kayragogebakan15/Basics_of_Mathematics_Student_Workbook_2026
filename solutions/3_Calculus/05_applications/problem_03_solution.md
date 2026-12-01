# Exercise 3 — A Box Made from Cardboard

## 1. Problem Statement
Cut corner squares of side $x$ from a $30\text{ cm}\times40\text{ cm}$ sheet and fold an open box. Find volume model, physical domain, and maximum.

## 2. Theoretical Background
The box dimensions are $x$, $30-2x$, and $40-2x$; all must be positive.

## 3. Detailed Step-by-Step Solution
The domain is $0<x<15$. The volume is
$$V=x(30-2x)(40-2x)=4x^3-140x^2+1200x.$$
Then $V'=12x^2-280x+1200=4(3x^2-70x+300)$. Solving gives
$$x=\frac{35\pm5\sqrt{13}}3.$$
Only $x_*=(35-5\sqrt{13})/3\approx5.65$ lies in $(0,15)$; the larger root is outside the physical domain. The derivative changes from positive to negative at the admissible root.

## 4. Verification and Consistency Checks
The volume extends continuously to zero at $x=0$ and $x=15$, and is positive inside. The only admissible stationary point is therefore the maximum.

## 5. Final Answer
$$\boxed{x_* =\frac{35-5\sqrt{13}}3\text{ cm}\approx5.65\text{ cm}.}$$
