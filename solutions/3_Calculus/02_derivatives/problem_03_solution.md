## Question

For

$$f(x)=(x^2+1)e^x$$

1. Compute the derivative.
2. Compare the correct result with the incorrect idea $f'(x)\stackrel{?}{=}(2x)e^x$ and explain which term is missing.

## Solution

**1. Derivative.** The function is a product of $u=x^2+1$ and $v=e^x$, so we use the product rule $(uv)'=u'v+uv'$, with $u'=2x$ and $v'=e^x$:

$$f'(x)=2x\,e^x+(x^2+1)e^x=e^x(x^2+2x+1)=e^x(x+1)^2.$$

**2. The incorrect idea.** The expression $(2x)e^x$ equals only the first term $u'v$. The missing term is

$$uv'=(x^2+1)e^x.$$

The mistake is to differentiate only the factor $x^2+1$ and leave $e^x$ unchanged. But $e^x$ also changes with $x$, and the change of the second factor contributes the second term. The derivative of a product is **not** the product of derivatives, and also not "the derivative of one factor times the other".