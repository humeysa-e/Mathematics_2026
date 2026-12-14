## Question

Compute

$$\int\left(2\sqrt{x}+\frac{3}{x^2}-x^{1/3}\right)\,dx.$$

1. Rewrite the terms as powers.
2. Determine the domain of the original expression.
3. Compute the integral.
4. Verify the result by differentiation.

## Solution

**1. Powers.**

$$2\sqrt x+\frac3{x^2}-x^{1/3}=2x^{1/2}+3x^{-2}-x^{1/3}.$$

**2. Domain.** $\sqrt x$ requires $x\ge0$, $\frac3{x^2}$ requires $x\neq0$, and $x^{1/3}$ is used here as a power for $x\ge0$. Together the domain is $x>0$.

**3. Integral.** Using $\int x^n\,dx=\frac{x^{n+1}}{n+1}$:

$$\int2x^{1/2}\,dx=2\cdot\frac{x^{3/2}}{3/2}=\frac43x^{3/2},\qquad \int3x^{-2}\,dx=3\cdot\frac{x^{-1}}{-1}=-\frac3x,$$

$$\int x^{1/3}\,dx=\frac{x^{4/3}}{4/3}=\frac34x^{4/3}.$$

Hence

$$\int\left(2\sqrt{x}+\frac{3}{x^2}-x^{1/3}\right)dx=\frac43x^{3/2}-\frac3x-\frac34x^{4/3}+C,\qquad x>0.$$

**4. Verification.**

$$\left(\frac43x^{3/2}-3x^{-1}-\frac34x^{4/3}\right)'=2x^{1/2}+3x^{-2}-x^{1/3}.$$

This is the original expression.