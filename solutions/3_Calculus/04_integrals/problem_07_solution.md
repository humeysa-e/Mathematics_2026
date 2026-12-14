## Question

Compute

$$\int xe^x\,dx.$$

1. Write the product differentiation rule and, on that basis, explain the meaning of the integration-by-parts formula.
2. Compute the integral.
3. Verify the result by differentiation.

## Solution

**1. From the product rule to integration by parts.** The product rule is

$$(uv)'=u'v+uv'.$$

Integrating both sides gives $uv=\int u'v\,dx+\int uv'\,dx$, that is

$$\int uv'\,dx=uv-\int u'v\,dx.$$

So integration by parts is the product rule read backwards: it moves the derivative from one factor to the other.

**2. Computation.** Choose $u=x$ and $v'=e^x$, so $u'=1$ and $v=e^x$:

$$\int xe^x\,dx=xe^x-\int1\cdot e^x\,dx=xe^x-e^x+C=e^x(x-1)+C.$$

**3. Verification.**

$$\big(e^x(x-1)\big)'=e^x(x-1)+e^x\cdot1=xe^x.$$