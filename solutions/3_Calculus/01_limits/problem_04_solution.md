## Question

Analyze

$$\left(\frac23\right)^n,\qquad \left(\frac32\right)^n,\qquad (-1)^n,\qquad \frac{(-1)^n}{n}.$$

1. For each sequence, describe the type of behavior.
2. Justify your answer for each sequence.

## Solution

**1. and 2. Behavior and justification.**

- $\left(\frac23\right)^n$: **converges to $0$.** It is a geometric sequence with ratio $q=\frac23$ and $|q|<1$, so each term is $\frac23$ of the previous one and the terms shrink to $0$.
- $\left(\frac32\right)^n$: **diverges to $+\infty$.** Here $q=\frac32>1$. By Bernoulli's inequality $\left(1+\frac12\right)^n\ge1+\frac n2$, which grows without bound.
- $(-1)^n$: **diverges (oscillates).** The terms are $-1,1,-1,1,\dots$. The even-indexed terms tend to $1$ and the odd-indexed terms tend to $-1$; two subsequences with different limits mean that the sequence has no limit.
- $\frac{(-1)^n}{n}$: **converges to $0$.** The terms are $-1,\frac12,-\frac13,\frac14,\dots$ and they change sign, but $-\frac1n\le\frac{(-1)^n}{n}\le\frac1n$. Both bounds tend to $0$, so by the squeeze theorem the sequence tends to $0$.

The last example shows that oscillation (changing sign) does not rule out convergence: what matters is whether the size of the terms settles down to a single value.