## Question

Compute

$$\int 2x(x^2+1)^4\,dx.$$

1. Identify a candidate for the new variable $u$ and show that its derivative appears in the integral.
2. Compute the integral.
3. Verify the result by differentiation.

## Solution

**1. Recognizing the substitution.** The integrand has the form "inner function $\cdot$ its derivative": the expression $x^2+1$ is inside a power, and its derivative $2x$ stands next to it as a factor. So we take

$$u=x^2+1,\qquad du=2x\,dx.$$

This is the chain rule read backwards.

**2. Computation.**

$$\int2x(x^2+1)^4\,dx=\int u^4\,du=\frac{u^5}5+C=\frac{(x^2+1)^5}5+C.$$

**3. Verification.**

$$\left(\frac{(x^2+1)^5}5\right)'=\frac{5(x^2+1)^4\cdot2x}5=2x(x^2+1)^4.$$