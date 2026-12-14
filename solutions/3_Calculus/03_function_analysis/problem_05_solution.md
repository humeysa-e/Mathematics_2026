## Question

Analyze

$$f(x)=xe^{-x}.$$

1. Analyze the monotonicity and find the extrema.
2. Examine the behavior as $x\to\infty$.
3. Explain how the limit affects the shape of the graph on the right-hand side.

## Solution

**1. Monotonicity and extrema.** By the product rule:

$$f'(x)=e^{-x}-xe^{-x}=e^{-x}(1-x).$$

Since $e^{-x}>0$, the sign of $f'$ is the sign of $1-x$: positive for $x<1$ and negative for $x>1$. So $f$ is increasing on $(-\infty,1)$ and decreasing on $(1,\infty)$, with a **local (and global) maximum** at $x=1$:

$$f(1)=\frac1e\approx0.37.$$

The zero is $x=0$.

**2. Limit at infinity.**

$$\lim_{x\to\infty}xe^{-x}=\lim_{x\to\infty}\frac x{e^x}=0,$$

because the exponential function grows faster than any power of $x$. (For comparison, $\lim_{x\to-\infty}xe^{-x}=-\infty$.)

**3. Effect on the graph.** On the right side the function is positive and decreasing for $x>1$, and it tends to $0$. So the graph never reaches $0$ again; it approaches the line $y=0$ from above (a horizontal asymptote). The graph is a "hill" with its top at $\left(1,\frac1e\right)$, followed by a long tail that flattens toward the $x$-axis.