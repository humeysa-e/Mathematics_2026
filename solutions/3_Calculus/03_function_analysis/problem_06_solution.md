## Question

Analyze

$$f(x)=\ln x-x+1.$$

1. Determine the domain, the zero, and the monotonicity.
2. Explain why the analysis must begin with the domain.

## Solution

**1. Domain, zero, monotonicity.** The domain is $x>0$.

Zero: $f(1)=\ln1-1+1=0$.

Derivative:

$$f'(x)=\frac1x-1=\frac{1-x}x.$$

For $x>0$ the denominator is positive, so $f'>0$ for $0<x<1$ and $f'<0$ for $x>1$. So $f$ is increasing on $(0,1)$ and decreasing on $(1,\infty)$, with a maximum at $x=1$ and $f(1)=0$.

Because the maximum value is $0$, we get $f(x)\le0$ for all $x>0$, and $x=1$ is the only zero. The limits at the ends are $\lim_{x\to0^+}f(x)=-\infty$ and $\lim_{x\to\infty}f(x)=-\infty$.

**2. Why start with the domain.** The logarithm is defined only for $x>0$. All the later steps (the derivative, its sign, zeros, limits) make sense only on this set. For example, $f'(x)=\frac{1-x}x$ looks fine at $x=-1$, but the function does not exist there, so those values cannot be part of the analysis.