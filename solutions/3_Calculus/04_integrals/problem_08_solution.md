## Question

Compute

$$\int x\cos x\,dx.$$

1. Justify why it is convenient to differentiate $x$ and integrate $\cos x$, rather than the other way around.
2. Compute the integral.
3. Verify the result by differentiation.

## Solution

**1. Choice of factors.** In $\int uv'\,dx=uv-\int u'v\,dx$ the new integral should be simpler than the old one. If $u=x$, then $u'=1$ and the factor $x$ disappears. If we did the opposite, $u=\cos x$ and $v'=x$, then $v=\frac{x^2}2$ and the new integral $\int\frac{x^2}2\sin x\,dx$ would contain a **higher** power of $x$, so it would be worse.

**2. Computation.** Take $u=x$, $v'=\cos x$, so $u'=1$ and $v=\sin x$:

$$\int x\cos x\,dx=x\sin x-\int\sin x\,dx=x\sin x+\cos x+C.$$

**3. Verification.**

$$(x\sin x+\cos x)'=\sin x+x\cos x-\sin x=x\cos x.$$