## Question

Perform a complete analysis of

$$f(x)=\frac{x}{x^2+1}.$$

1. Determine the domain, symmetry, and zeros.
2. Find the limits at infinity.
3. Find the monotonicity and extrema.
4. Find the convexity and inflection points.
5. Produce a sketch based only on this information.

## Solution

**1. Domain, symmetry, zeros.** The denominator $x^2+1$ is never zero, so the domain is $\mathbb R$. Since $f(-x)=-f(x)$, the function is odd (symmetric about the origin). The only zero is $x=0$.

**2. Limits.** The degree of the numerator is smaller than the degree of the denominator, so $\lim_{x\to\pm\infty}f(x)=0$ and $y=0$ is a horizontal asymptote.

**3. Monotonicity and extrema.**

$$f'(x)=\frac{(x^2+1)-x\cdot2x}{(x^2+1)^2}=\frac{1-x^2}{(x^2+1)^2}.$$

$f'=0$ at $x=\pm1$; $f'>0$ for $|x|<1$ and $f'<0$ for $|x|>1$. So $f$ is decreasing on $(-\infty,-1)$, increasing on $(-1,1)$, and decreasing on $(1,\infty)$. Local minimum at $x=-1$ with $f(-1)=-\frac12$, local maximum at $x=1$ with $f(1)=\frac12$.

**4. Convexity.**

$$f''(x)=\frac{2x(x^2-3)}{(x^2+1)^3}.$$

The denominator is positive, so the sign of $f''$ is the sign of $x(x^2-3)$:

| interval | $(-\infty,-\sqrt3)$ | $(-\sqrt3,0)$ | $(0,\sqrt3)$ | $(\sqrt3,\infty)$ |
|---|---|---|---|---|
| sign of $f''$ | $-$ | $+$ | $-$ | $+$ |
| shape | concave | convex | concave | convex |

Inflection points: $x=0$ (value $0$) and $x=\pm\sqrt3$ (values $\pm\frac{\sqrt3}4\approx\pm0.43$).

**5. Sketch.** `O` marks the extrema and the inflection points; the dotted line is $y=0$.

```
                                 ^ y
                                 |
                                 |
                                 |     max (1,1/2)
                                 |  **O***
                                 | **    O****
                                 |**         *******
                                 |*                **************
                                 **                             ***
---------------------------------O-------------------------------->
***                             **infl                            x
  **************                *|
               *******         **|
                     ****O    ** |
                         ***O**  |
                      min (-1,-1/2)
                                 |
                                 |
                                 |
```