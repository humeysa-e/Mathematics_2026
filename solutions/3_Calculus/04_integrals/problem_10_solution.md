## Question

Estimate and compute

$$\int_0^2(x^2+1)\,dx.$$

1. Before the exact calculation, estimate the possible range of values of the integral using $1\le x^2+1\le5$ on $[0,2]$.
2. Compute the integral exactly.
3. Compare the result with the earlier estimate.
4. Explain what type of computational error such a check can detect.

## Solution

**1. Estimate.** The interval $[0,2]$ has length $2$ and the integrand lies between $1$ and $5$, so

$$1\cdot2\le\int_0^2(x^2+1)\,dx\le5\cdot2,\qquad\text{that is}\qquad2\le\int_0^2(x^2+1)\,dx\le10.$$

**2. Exact calculation.**

$$\int_0^2(x^2+1)\,dx=\left[\frac{x^3}3+x\right]_0^2=\frac83+2=\frac{14}3\approx4.67.$$

**3. Comparison.** $\frac{14}3\approx4.67$ lies between $2$ and $10$, so the result agrees with the estimate.

**4. What the check detects.** The check finds **large** errors: a negative result, a result much larger than $10$ or smaller than $2$, a wrong sign, a mistake in the limits of integration, or a lost factor that changes the order of magnitude. It does not detect small errors, because many wrong values (for instance $\frac83$) still lie inside the range from $2$ to $10$.