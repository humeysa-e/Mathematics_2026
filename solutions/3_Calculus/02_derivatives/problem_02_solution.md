## Question

For

$$f(x)=2\sqrt{x}-\frac{3}{x^2}+x^{3/2}$$

1. Rewrite the function using powers.
2. Determine the domain.
3. Compute the derivative.
4. Compare the domain of the function with the domain of its derivative.

## Solution

**1. Powers.** Using $\sqrt x=x^{1/2}$ and $\frac1{x^2}=x^{-2}$:

$$f(x)=2x^{1/2}-3x^{-2}+x^{3/2}.$$

**2. Domain.** The terms $\sqrt x$ and $x^{3/2}$ require $x\ge0$, and $\frac3{x^2}$ requires $x\neq0$. Together: $x>0$, so the domain is $(0,\infty)$.

**3. Derivative.** By the power rule:

$$f'(x)=2\cdot\frac12x^{-1/2}-3\cdot(-2)x^{-3}+\frac32x^{1/2}=x^{-1/2}+6x^{-3}+\frac32x^{1/2},$$

that is,

$$f'(x)=\frac1{\sqrt x}+\frac6{x^3}+\frac32\sqrt x.$$

**4. Comparison of domains.** The terms $\frac1{\sqrt x}$ and $\frac6{x^3}$ require $x>0$ and $x\neq0$, so the domain of $f'$ is also $(0,\infty)$. The two domains are the same here, because $x=0$ was already excluded from $f$ by the term $\frac3{x^2}$. (In general the derivative can have a smaller domain: for example $\sqrt x$ is defined at $0$, but its derivative $\frac1{2\sqrt x}$ is not.)