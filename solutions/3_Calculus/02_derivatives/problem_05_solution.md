## Question

For

$$f(x)=(3x^2-2x+1)^5$$

1. Identify the inner and the outer function.
2. Compute their derivatives and combine them according to the chain rule.
3. Explain the origin of the additional factor.

## Solution

**1. Layers.** The inner function is $u=3x^2-2x+1$ and the outer function is $g(u)=u^5$, so $f(x)=g(u(x))$.

**2. Derivatives and the chain rule.**

$$g'(u)=5u^4,\qquad u'(x)=6x-2.$$

The chain rule says $f'(x)=g'(u(x))\cdot u'(x)$:

$$f'(x)=5(3x^2-2x+1)^4\cdot(6x-2)=10(3x-1)(3x^2-2x+1)^4.$$

**3. The additional factor.** The factor $6x-2$ is the rate at which the inner function $u$ changes when $x$ changes. The outer function reacts to $u$ (rate $5u^4$), but $u$ itself depends on $x$. The total rate of change is the product of the two: how fast the outer function changes with respect to $u$, times how fast $u$ changes with respect to $x$. If we forgot $6x-2$, we would be differentiating as if $u$ were the variable.