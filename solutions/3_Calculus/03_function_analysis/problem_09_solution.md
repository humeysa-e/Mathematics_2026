## Question

Analyze the asymptotes of

$$f(x)=\frac{x^2+1}{x-1}.$$

1. Find the vertical asymptote.
2. Perform polynomial division and find the oblique asymptote.
3. Explain why the remainder term vanishes for large $|x|$.

## Solution

**1. Vertical asymptote.** The denominator is zero at $x=1$, and the numerator there is $2\neq0$, so $x=1$ is a vertical asymptote:

$$\lim_{x\to1^+}f(x)=+\infty,\qquad \lim_{x\to1^-}f(x)=-\infty.$$

**2. Polynomial division.** $x^2+1=(x-1)(x+1)+2$, so

$$f(x)=x+1+\frac2{x-1}.$$

The oblique asymptote is $y=x+1$. There is no horizontal asymptote, because $f(x)$ grows like $x$.

**3. Why the remainder vanishes.** The difference between the function and the line is

$$f(x)-(x+1)=\frac2{x-1},$$

and $\frac2{x-1}\to0$ as $x\to\pm\infty$. So for large $|x|$ the graph is almost the same as the line $y=x+1$. The graph lies above the line for $x>1$ (the remainder is positive) and below the line for $x<1$ (the remainder is negative).