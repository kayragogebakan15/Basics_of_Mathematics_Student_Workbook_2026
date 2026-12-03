# Exercise 12 — Complete Model and Computer Verification

## 1. Problem Statement
A rectangular room is built beside a wall. The two perpendicular sides cost 300 PLN/m each; the new side parallel to the wall costs 500 PLN/m. Budget: 30,000 PLN. Maximize area and verify numerically.

## 2. Theoretical Background
The wall side requires no construction. The cost constraint links the two remaining dimensions, reducing the area to a one-variable optimization problem.

## 3. Detailed Step-by-Step Solution
**Why the full budget is used.** Suppose a feasible room has two positive dimensions $x>0$ and $y>0$ but leaves some budget unspent, so $600x+500y<30000$. Keeping $x$ fixed, we can increase $y$ by a sufficiently small $\Delta y>0$ without exceeding the remaining budget. This increases area by $x\Delta y>0$. Thus a feasible room with unused budget cannot maximize area. Therefore the optimum must satisfy the equality $600x+500y=30000$, not merely the inequality.

Let $x>0$ be each perpendicular side (m), and $y>0$ the new side parallel to the wall. The budget gives
$$600x+500y=30000,\quad y=60-1.2x.$$
Thus $0<x<50$ and
$$A(x)=xy=60x-1.2x^2.$$
$A'(x)=60-2.4x=0$ gives $x=25$, then $y=30$. Since $A''=-2.4<0$, this is a strict maximum.

## 4. Verification and Consistency Checks
**Graph on the modeled domain $0<x<50$.** The curve is $A(x)=60x-1.2x^2=750-1.2(x-25)^2$ in square meters. Its vertex is $(25,750)$. The limiting endpoint coordinates are $(0,0)$ and $(50,0)$, shown as open circles because both dimensions must be positive and neither endpoint describes a valid rectangular room.

~~~text
A (m^2)
  750 |                         ● (25,750)
      |                    .-'''''''''-.
  600 |                .-'             '-.
      |             .-'                   '-.
  400 |          .-'                         '-.
      |        .'                               '.
  200 |     .-'                                   '-.
      |   .'                                         '.
    0 | ○---------------------------------------------○
      +---------------------------------------------------> x (m)
        0                        25                     50
        (0,0) open endpoint                (50,0) open endpoint
~~~

The plot is schematic, with a maximum at $x=25$ and zero limits at the two excluded boundaries. In particular, for $0<x<50$, the square term is nonnegative and

$$
A(x)=750-1.2(x-25)^2\le750,
$$

with equality only at $x=25$. As $x\to0^+$ or $x\to50^-$, $A(x)\to0$. This confirms the shape and the maximum independently of the numerical table.

The graph is a downward parabola with zeros at $0,50$ and vertex $(25,750)$. Numerical values:
| $x$ | $y$ | $A$ |
|---:|---:|---:|
| 20 | 36 | 720 |
| 24 | 31.2 | 748.8 |
| 25 | 30 | 750 |
| 26 | 28.8 | 748.8 |
| 30 | 24 | 720 |
The budget is exactly used: $600(25)+500(30)=30000$. Modeling was the translation of costs into the constraint; differentiation and evaluation were calculation. The table and parabola are checks, not substitutes for the derivative proof.

## 5. Final Answer
$$\boxed{x=25\text{ m},\quad y=30\text{ m},\quad A_{\max}=750\text{ m}^2.}$$
