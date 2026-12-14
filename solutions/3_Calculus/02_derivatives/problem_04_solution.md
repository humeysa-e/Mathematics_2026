## Question

For

$$f(x)=\frac{x^2+1}{x-1}$$

1. Determine the domain.
2. Compute the derivative and simplify the result.
3. Explain why the restriction $x\neq1$ remains important.

## Solution

**1. Domain.** The denominator must not be zero, so $x\neq1$.

**2. Derivative.** By the quotient rule $\left(\frac uv\right)'=\frac{u'v-uv'}{v^2}$ with $u=x^2+1$, $v=x-1$:

$$f'(x)=\frac{2x(x-1)-(x^2+1)\cdot1}{(x-1)^2}=\frac{2x^2-2x-x^2-1}{(x-1)^2}=\frac{x^2-2x-1}{(x-1)^2}.$$

**3. Why $x\neq1$ remains.** The numerator $x^2-2x-1$ does not contain the factor $x-1$ (at $x=1$ it equals $-2$), so nothing cancels and the denominator $(x-1)^2$ is still $0$ at $x=1$. The function is not defined at $x=1$ (its graph has a vertical asymptote there), so it has no derivative there either. The domain of $f'$ is the same set $x\neq1$.