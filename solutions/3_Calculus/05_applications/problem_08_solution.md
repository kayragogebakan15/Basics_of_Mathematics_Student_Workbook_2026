# Exercise 8 — Number of Requests Handled by a Server

## 1. Problem Statement
The arrival rate is $r(t)=100+20t$ requests/min for $0\le t\le5$. Find total, average rate, and endpoint comparison.

## 2. Theoretical Background
Integrating a rate over time gives the accumulated count; average rate is total divided by elapsed time.

## 3. Detailed Step-by-Step Solution
$$R=\int_0^5(100+20t)dt=[100t+10t^2]_0^5=750.$$
Average rate is $750/5=150$ requests/min. Endpoint rates are $r(0)=100$ and $r(5)=200$.

## 4. Verification and Consistency Checks
Since the rate is linear, its mean is $(100+200)/2=150$, matching the integral average.

## 5. Final Answer
$$\boxed{750\text{ requests},\quad 150\text{ requests/min average}.}$$
