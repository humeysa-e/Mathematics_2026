## Question

Compute

$$\int xe^{x^2}\,dx.$$

1. Compare the structure with Problem 4 and explain what is common despite the different appearance of the function.
2. Compute the integral.

## Solution

**1. Comparison with Problem 4.** In both problems we have an inner function ($x^2+1$ there, $x^2$ here), an outer function (a power there, $e^u$ here), and the derivative of the inner function appears as a factor: $2x$ in Problem 4 and $x$ here, which is $2x$ up to the constant $\frac12$. The substitution is recognized by this **structure**, not by the type of function.

**2. Computation.** Let $u=x^2$, so $du=2x\,dx$ and $x\,dx=\frac12du$:

$$\int xe^{x^2}\,dx=\frac12\int e^u\,du=\frac12e^u+C=\frac12e^{x^2}+C.$$

Verification:

$$\left(\frac12e^{x^2}\right)'=\frac12e^{x^2}\cdot2x=xe^{x^2}.$$