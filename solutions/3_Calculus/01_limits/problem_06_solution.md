## Question

Compute

$$\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}.$$

1. Compute the limit.
2. Compare the method with Exercise 1. Explain what changes when moving from $n$ to a real variable $x$, and what stays the same.

## Solution

**1. Computation.** Divide the numerator and the denominator by $x^2$:

$$\frac{3x^2-x+1}{5x^2+4x-2}=\frac{3-\frac1x+\frac1{x^2}}{5+\frac4x-\frac2{x^2}}\ \longrightarrow\ \frac{3-0+0}{5+0-0}=\frac35.$$

**2. Comparison with Exercise 1.**

What stays the same: the method. We divide by the highest power of the variable, the terms $\frac1x$ and $\frac1{x^2}$ tend to $0$, and only the ratio of the leading coefficients, $\frac35$, remains. The rule about degrees of the numerator and the denominator is also identical.

What changes: the variable $x$ is a real number that takes all real values, not only the integers $1,2,3,\dots$. A limit as $x\to\infty$ requires that $f(x)$ is close to the limit for **every** large real $x$, and we can also consider $x\to-\infty$. If $\lim_{x\to\infty}f(x)=L$, then the sequence $f(n)$ also tends to $L$, but not the other way round (for example, $\sin(\pi n)=0$ for every integer $n$, while $\sin(\pi x)$ has no limit as $x\to\infty$).