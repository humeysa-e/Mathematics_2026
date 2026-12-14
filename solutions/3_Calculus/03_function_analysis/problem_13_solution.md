## Question

Perform a complete analysis of

$$f(x)=\frac{\ln x}x,\qquad x>0.$$

1. Find the zero and the sign of $f$.
2. Find the behavior at the ends of the domain.
3. Find the monotonicity and the maximum.
4. Explain which information is necessary for a correct sketch, and sketch the graph.

## Solution

**1. Zero and sign.** $f(x)=0$ only for $x=1$. Since $x>0$, the sign of $f$ is the sign of $\ln x$: negative for $0<x<1$ and positive for $x>1$.

**2. Behavior at the ends.**

$$\lim_{x\to0^+}\frac{\ln x}x=-\infty\qquad(\ln x\to-\infty\text{ and }x\to0^+),$$

so $x=0$ is a vertical asymptote. Also

$$\lim_{x\to\infty}\frac{\ln x}x=0^+,$$

because the logarithm grows slower than any power of $x$, so $y=0$ is a horizontal asymptote and the graph approaches it from above.

**3. Monotonicity and maximum.**

$$f'(x)=\frac{\frac1x\cdot x-\ln x\cdot1}{x^2}=\frac{1-\ln x}{x^2}.$$

$f'=0$ for $x=e$, $f'>0$ on $(0,e)$ and $f'<0$ on $(e,\infty)$. So $f$ is increasing on $(0,e)$, decreasing on $(e,\infty)$, with a **maximum** at $x=e$:

$$f(e)=\frac1e\approx0.37.$$

(For the curvature: $f''(x)=\frac{2\ln x-3}{x^3}$, so the graph is concave for $x<e^{3/2}\approx4.5$ and convex after that.)

**4. Needed information and sketch.** For a correct sketch we need: the domain $x>0$, the vertical asymptote at $0$ with the limit $-\infty$, the zero $x=1$, the maximum $\left(e,\frac1e\right)$, and the horizontal asymptote $y=0$ at infinity (approached from above). Without the limits we could not tell that the graph falls to $-\infty$ at the left end and flattens at the right end.

```
   ^ y
   |
   |                 max (e,1/e)
   |          ******O***************
   |      *****                    ********************************
---+-----O*------------------------------------------------------->
   |    *(1,0)                                                    x
   |    *
   |   **
   |   *
   |   *
   |  **
   |  *
   |  *
   |  *
   |  *
   |  *
   |  *
   |  *
```