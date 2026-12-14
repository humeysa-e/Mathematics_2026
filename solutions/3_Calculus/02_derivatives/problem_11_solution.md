## Question

Using only

$$f'(x)=\lim_{h\to0}\frac{f(x+h)-f(x)}h,$$

1. find the derivative of $f(x)=x^2$,
2. compare the result with the power rule,
3. indicate where the limit is used in the calculation.

## Solution

**1. Derivative from the definition.**

$$\frac{f(x+h)-f(x)}h=\frac{(x+h)^2-x^2}h=\frac{x^2+2xh+h^2-x^2}h=\frac{2xh+h^2}h=2x+h\qquad(h\neq0).$$

Therefore

$$f'(x)=\lim_{h\to0}(2x+h)=2x.$$

**2. Comparison with the power rule.** The power rule gives $(x^2)'=2x^{2-1}=2x$. The two results are the same.

**3. Where the limit is used.** First we simplify the quotient algebraically, canceling $h$; this is allowed because in a limit $h\to0$ we have $h\neq0$. Only in the last step do we let $h\to0$ in $2x+h$, which gives $2x$. We could not put $h=0$ at the beginning, because we would get $\frac00$.