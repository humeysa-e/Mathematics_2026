## Question

Compute

$$\int\left(2e^x+3\cos x-4\sin x\right)\,dx.$$

1. Match each term with a known derivative.
2. Compute the integral.
3. Verify the entire result with one differentiation.

## Solution

**1. Known derivatives.**

$$(e^x)'=e^x,\qquad (\sin x)'=\cos x,\qquad (\cos x)'=-\sin x.$$

So the antiderivative of $e^x$ is $e^x$, the antiderivative of $\cos x$ is $\sin x$, and the antiderivative of $\sin x$ is $-\cos x$ (because $(-\cos x)'=\sin x$).

**2. Integral.**

$$\int\left(2e^x+3\cos x-4\sin x\right)dx=2e^x+3\sin x+4\cos x+C.$$

**3. Verification.**

$$\big(2e^x+3\sin x+4\cos x+C\big)'=2e^x+3\cos x-4\sin x.$$

This is the original integrand.