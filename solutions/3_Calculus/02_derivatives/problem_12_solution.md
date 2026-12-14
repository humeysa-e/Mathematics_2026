## Question

For

$$f(x)=(x^2+1)^3e^x$$

1. Write a plan: which rule applies to the whole expression and which rule applies to one of its factors.
2. Compute the derivative.
3. Organize the result by factoring out common factors.

## Solution

**1. Plan.** The whole expression is a **product** of $u=(x^2+1)^3$ and $v=e^x$, so we use the product rule $(uv)'=u'v+uv'$. The factor $u=(x^2+1)^3$ is a composition (outer: cube, inner: $x^2+1$), so to find $u'$ we use the **chain rule**.

**2. Derivative.**

$$u'=3(x^2+1)^2\cdot2x=6x(x^2+1)^2,\qquad v'=e^x.$$

$$f'(x)=6x(x^2+1)^2e^x+(x^2+1)^3e^x.$$

**3. Factoring.** Both terms contain $(x^2+1)^2e^x$:

$$f'(x)=(x^2+1)^2e^x\left[6x+(x^2+1)\right]=(x^2+1)^2e^x(x^2+6x+1).$$