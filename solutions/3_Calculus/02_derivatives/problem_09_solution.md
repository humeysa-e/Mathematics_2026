## Question

For

$$f(x)=\ln(x^2+1)$$

1. Compute the derivative.
2. Determine the sign of $f'(x)$ for $x<0$, $x=0$, and $x>0$.
3. Describe qualitatively how the function behaves around zero.

## Solution

**1. Derivative.** The outer function is $\ln u$ with derivative $\frac1u$, and the inner function is $u=x^2+1$ with derivative $2x$:

$$f'(x)=\frac1{x^2+1}\cdot2x=\frac{2x}{x^2+1}.$$

**2. Sign.** The denominator $x^2+1$ is always positive, so the sign of $f'(x)$ is the sign of $2x$:

- for $x<0$: $f'(x)<0$,
- for $x=0$: $f'(0)=0$,
- for $x>0$: $f'(x)>0$.

**3. Behavior around zero.** The function is decreasing for $x<0$, has a horizontal tangent at $x=0$, and is increasing for $x>0$. So $x=0$ is a minimum, with value $f(0)=\ln1=0$. Since $x^2+1\ge1$, we have $f(x)\ge0$ everywhere, and the graph is symmetric about the $y$-axis.