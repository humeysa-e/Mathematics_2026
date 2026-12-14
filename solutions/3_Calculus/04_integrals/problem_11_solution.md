## Question

For each integral, first write which method you choose and how you recognize it, and then compute:

1. $\int\sin(3x)\,dx$,
2. $\int x\ln x\,dx$,
3. $\int\frac{x}{\sqrt{x^2+1}}\,dx$.

## Solution

**1. $\int\sin(3x)\,dx$.**

*Method and recognition:* substitution. The sine has a linear inner function $3x$ whose derivative is the constant $3$.

Let $u=3x$, so $du=3\,dx$ and $dx=\frac13du$:

$$\int\sin(3x)\,dx=\frac13\int\sin u\,du=-\frac13\cos u+C=-\frac13\cos(3x)+C.$$

Check: $\left(-\frac13\cos3x\right)'=-\frac13\cdot(-\sin3x)\cdot3=\sin3x$.

**2. $\int x\ln x\,dx$.**

*Method and recognition:* integration by parts. It is a product of a power and a logarithm; the logarithm has no simple antiderivative but its derivative $\frac1x$ is simple, so we differentiate $\ln x$.

Take $u=\ln x$, $v'=x$, so $u'=\frac1x$ and $v=\frac{x^2}2$:

$$\int x\ln x\,dx=\frac{x^2}2\ln x-\int\frac{x^2}2\cdot\frac1x\,dx=\frac{x^2}2\ln x-\frac{x^2}4+C\qquad(x>0).$$

Check: $\left(\frac{x^2}2\ln x-\frac{x^2}4\right)'=x\ln x+\frac x2-\frac x2=x\ln x$.

**3. $\int\frac{x}{\sqrt{x^2+1}}\,dx$.**

*Method and recognition:* substitution. Inside the root is $x^2+1$, and its derivative $2x$ appears (up to a constant) in the numerator.

Let $u=x^2+1$, so $du=2x\,dx$ and $x\,dx=\frac12du$:

$$\int\frac x{\sqrt{x^2+1}}\,dx=\frac12\int u^{-1/2}\,du=\frac12\cdot2u^{1/2}+C=\sqrt{x^2+1}+C.$$

Check: $\left(\sqrt{x^2+1}\right)'=\frac{2x}{2\sqrt{x^2+1}}=\frac x{\sqrt{x^2+1}}$.