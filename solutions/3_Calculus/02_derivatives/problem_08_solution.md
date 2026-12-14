## Question

For

$$f(x)=e^{2x-3}+5^x$$

1. Compute the derivative.
2. Explain why the factor $2$ appears in the first term and why $\ln5$ appears in the second.

## Solution

**1. Derivative.**

$$f'(x)=2e^{2x-3}+5^x\ln5.$$

**2. The extra factors.**

- First term: $e^{2x-3}$ is a composition. The outer function $e^u$ has derivative $e^u$, and the inner function $u=2x-3$ has derivative $2$. The chain rule multiplies them, so the factor $2$ comes from the inner function.
- Second term: the base is $5$, not $e$. We write $5^x=e^{x\ln5}$. This is again a composition, with inner function $x\ln5$, whose derivative is $\ln5$. Hence $(5^x)'=5^x\ln5$. The factor $\ln5$ also comes from the chain rule, via the change of base.