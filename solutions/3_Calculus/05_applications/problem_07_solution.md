# Exercise 7 — Exponential Growth

## 1. Problem Statement
For $N(t)=N_0e^{kt}$, $k>0$, verify $N'=kN$, find doubling time, and explain independence from $N_0$.

## 2. Theoretical Background
The exponential growth rate is proportional to the current amount. Doubling time solves $N(t)=2N_0$.

## 3. Detailed Step-by-Step Solution
$$N'(t)=kN_0e^{kt}=kN(t).$$
For $N_0>0$, $N_0e^{kt}=2N_0$ reduces to $e^{kt}=2$, hence $t=\ln2/k$.

## 4. Verification and Consistency Checks
At this time $N=N_0e^{\ln2}=2N_0$. The initial amount cancels, so doubling time depends only on $k$.

## 5. Final Answer
$$\boxed{t_{\rm double}=\frac{\ln2}{k}.}$$
