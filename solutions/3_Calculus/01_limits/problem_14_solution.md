## Question

Compute

$$\lim_{x\to0}\frac{1-\cos x}{x^2}$$

without using l'Hôpital's rule.

1. Compute the limit using a trigonometric identity and the fundamental limit.
2. Justify each step of the result.

## Solution

**1. Computation.** Substituting $x=0$ gives $\frac00$. Multiply the numerator and the denominator by $1+\cos x$:

$$\frac{1-\cos x}{x^2}\cdot\frac{1+\cos x}{1+\cos x}=\frac{1-\cos^2x}{x^2(1+\cos x)}.$$

By the identity $\sin^2x+\cos^2x=1$ we have $1-\cos^2x=\sin^2x$, so

$$\frac{1-\cos x}{x^2}=\frac{\sin^2x}{x^2(1+\cos x)}=\left(\frac{\sin x}{x}\right)^2\cdot\frac1{1+\cos x}.$$

**2. Justification.** As $x\to0$:

- $\frac{\sin x}{x}\to1$ (the fundamental limit), so $\left(\frac{\sin x}{x}\right)^2\to1$,
- $\cos x\to1$, so $\frac1{1+\cos x}\to\frac12$.

Therefore

$$\lim_{x\to0}\frac{1-\cos x}{x^2}=1\cdot\frac12=\frac12.$$