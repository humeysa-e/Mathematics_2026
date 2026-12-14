## Question

Compute

$$\lim_{n\to\infty}\sqrt[n]{5^n+2^n}.$$

1. Compute the limit.
2. Explain which term dominates and why the transformation looks different from the case of a quotient of polynomials.

## Solution

**1. Computation.** Factor out the dominant term $5^n$:

$$\sqrt[n]{5^n+2^n}=\sqrt[n]{5^n\left(1+\left(\tfrac25\right)^n\right)}=5\cdot\sqrt[n]{1+\left(\tfrac25\right)^n}.$$

Since $\left(\frac25\right)^n\to0$, for large $n$ we have $1\le1+\left(\frac25\right)^n\le2$, so

$$1\le\sqrt[n]{1+\left(\tfrac25\right)^n}\le\sqrt[n]{2}\to1.$$

By the squeeze theorem the $n$-th root tends to $1$, and therefore

$$\lim_{n\to\infty}\sqrt[n]{5^n+2^n}=5\cdot1=5.$$

**2. Dominant term and the difference.** The term $5^n$ dominates $2^n$, because the base $5$ is larger than the base $2$ and the ratio $\left(\frac25\right)^n$ tends to $0$. In a quotient of polynomials we divided by the highest power of $n$. Here the dominant term is an exponential, so we factor out the larger exponential $5^n$, and the remaining factor under the root tends to $1$ (which we justify by squeezing).