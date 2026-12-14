## Question

Compute

$$\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}.$$

1. Compute the limit.
2. Explain why the highest-degree terms determine the result.

## Solution

**1. Computation.** Divide the numerator and the denominator by the highest power, $n^2$:

$$\frac{4n^2-3n+1}{2n^2+5n-7}=\frac{4-\frac3n+\frac1{n^2}}{2+\frac5n-\frac7{n^2}}.$$

Since $\frac1n\to0$ and $\frac1{n^2}\to0$,

$$\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}=\frac{4-0+0}{2+0-0}=2.$$

**2. Why the highest-degree terms decide.** For large $n$, the term $n^2$ is much bigger than $n$ or $1$, so $-3n+1$ and $5n-7$ become negligible compared with $4n^2$ and $2n^2$. After dividing by $n^2$, all lower-degree terms turn into expressions that tend to $0$, and only the ratio of the leading coefficients $\frac42=2$ remains.