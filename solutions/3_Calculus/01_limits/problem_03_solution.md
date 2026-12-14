## Question

Compute

$$\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right).$$

1. Compute the limit.
2. Use the conjugate expression and explain why this transformation removes the difficulty.

## Solution

**1. Computation.** Multiply and divide by the conjugate $\sqrt{n^2+5n}+n$:

$$\sqrt{n^2+5n}-n=\frac{\left(\sqrt{n^2+5n}-n\right)\left(\sqrt{n^2+5n}+n\right)}{\sqrt{n^2+5n}+n}=\frac{(n^2+5n)-n^2}{\sqrt{n^2+5n}+n}=\frac{5n}{\sqrt{n^2+5n}+n}.$$

Now divide the numerator and the denominator by $n$:

$$\frac{5n}{\sqrt{n^2+5n}+n}=\frac{5}{\sqrt{1+\frac5n}+1}\ \longrightarrow\ \frac{5}{\sqrt{1+0}+1}=\frac52.$$

**2. Why the conjugate helps.** The original expression has the form $\infty-\infty$, which is an indeterminate form: both terms grow without bound and we cannot tell what remains of their difference. Multiplying by the conjugate uses the identity $(a-b)(a+b)=a^2-b^2$, so the square root disappears from the numerator and the difference $n^2+5n-n^2=5n$ becomes visible. The expression is now a quotient $\frac{\infty}{\infty}$, which we can handle by dividing by the highest power of $n$.