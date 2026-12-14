## Question

Compute

$$\lim_{x\to3}\frac{x^2-4x+3}{x-3}.$$

1. Compute the limit.
2. Explain why the value of the function at $x=3$ is not needed to compute the limit.

## Solution

**1. Computation.** Substituting $x=3$ gives $\frac00$, so we factor the numerator:

$$x^2-4x+3=(x-1)(x-3).$$

For $x\neq3$ we can cancel the factor $x-3$:

$$\frac{x^2-4x+3}{x-3}=\frac{(x-1)(x-3)}{x-3}=x-1.$$

Therefore

$$\lim_{x\to3}\frac{x^2-4x+3}{x-3}=\lim_{x\to3}(x-1)=2.$$

**2. Why the value at $x=3$ is not needed.** The function is not even defined at $x=3$ (the denominator is $0$), but the limit exists and equals $2$. A limit describes what happens for $x$ close to $3$ but **different from** $3$. The function is equal to $x-1$ at all those points, so it approaches $2$, whatever is (or is not) happening at the point $x=3$ itself.