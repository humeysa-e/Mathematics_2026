## Question

Compute

$$\int\frac{2x}{x^2+5}\,dx.$$

1. Identify the denominator as a candidate for substitution and compare the numerator with its derivative.
2. Compute the integral.
3. Explain the source of the logarithm in the result.

## Solution

**1. Recognizing the structure.** Let $u=x^2+5$ (the denominator). Then $du=2x\,dx$, which is exactly the numerator. The integral has the form "derivative of the denominator over the denominator".

**2. Computation.**

$$\int\frac{2x}{x^2+5}\,dx=\int\frac{du}u=\ln|u|+C=\ln(x^2+5)+C.$$

The absolute value is not needed because $x^2+5>0$.

**3. Source of the logarithm.** The antiderivative of $\frac1u$ is $\ln|u|$, because $(\ln|u|)'=\frac1u$. Whenever the numerator is the derivative of the denominator, we get

$$\int\frac{f'(x)}{f(x)}\,dx=\ln|f(x)|+C.$$

Verification: $\big(\ln(x^2+5)\big)'=\frac{2x}{x^2+5}$.