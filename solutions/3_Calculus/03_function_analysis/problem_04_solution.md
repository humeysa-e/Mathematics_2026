## Question

Analyze

$$f(x)=\frac1{x^2-1}.$$

1. Determine the domain and the asymptotes.
2. Determine the sign of $f$.
3. Determine the monotonicity on the intervals of the domain.
4. Explain why each interval must be analyzed separately.

## Solution

**1. Domain and asymptotes.** The denominator is zero at $x=\pm1$, so the domain is $\mathbb R\setminus\{-1,1\}$. There are vertical asymptotes $x=-1$ and $x=1$, and a horizontal asymptote $y=0$ (since $f\to0$ as $x\to\pm\infty$).

**2. Sign.** $x^2-1>0$ for $|x|>1$ and $x^2-1<0$ for $|x|<1$, so $f>0$ on $(-\infty,-1)\cup(1,\infty)$ and $f<0$ on $(-1,1)$. The function has no zeros.

**3. Monotonicity.**

$$f'(x)=-\frac{2x}{(x^2-1)^2}.$$

The denominator is positive, so the sign of $f'$ is the sign of $-2x$:

| interval | $(-\infty,-1)$ | $(-1,0)$ | $(0,1)$ | $(1,\infty)$ |
|---|---|---|---|---|
| sign of $f'$ | $+$ | $+$ | $-$ | $-$ |
| $f$ | increasing | increasing | decreasing | decreasing |

There is a local maximum at $x=0$ with $f(0)=-1$.

Limits near the asymptotes: $f\to+\infty$ as $x\to-1^-$ and $x\to1^+$, and $f\to-\infty$ as $x\to-1^+$ and $x\to1^-$.

**4. Why separately.** The function is not defined at $x=\pm1$ and it jumps from $+\infty$ to $-\infty$ there. For example, $f$ is increasing on $(-\infty,-1)$ and increasing on $(-1,0)$, but it is **not** increasing on the union: it takes values near $+\infty$ just to the left of $-1$ and values near $-\infty$ just to the right of it. Monotonicity makes sense only on intervals where the function is defined and continuous.