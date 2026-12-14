## Question

Compute

$$\lim_{x\to0}(1+3x)^{1/x}.$$

1. Compute the limit.
2. Connect the result with the limit from Exercise 5 and show the appropriate transformation.

## Solution

**1. Computation.** Substitute $t=3x$. Then $x\to0$ is equivalent to $t\to0$, and $\frac1x=\frac3t$:

$$(1+3x)^{1/x}=(1+t)^{3/t}=\left[(1+t)^{1/t}\right]^3.$$

The inner expression tends to $e$ as $t\to0$, so

$$\lim_{x\to0}(1+3x)^{1/x}=e^3\approx20.09.$$

**2. Connection with Exercise 5.** The expression $(1+t)^{1/t}$ is the same pattern as $\left(1+\frac1n\right)^n$ from Exercise 5 with $n=\frac1t$: as $t\to0^+$ we have $n\to\infty$. The transformation $t=3x$ was chosen so that the number added to $1$ and the exponent are reciprocals of each other, which is exactly the shape $(1+t)^{1/t}$ whose limit is known. The leftover factor $3$ in the exponent moves outside as a power.