## Question

Compute

$$\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}$$

by rationalizing the numerator.

1. Compute the limit.
2. Compare the idea with Exercise 3 involving a sequence.

## Solution

**1. Computation.** Substituting $x=4$ gives $\frac00$. Multiply the numerator and the denominator by the conjugate $\sqrt x+2$:

$$\frac{\sqrt{x}-2}{x-4}\cdot\frac{\sqrt{x}+2}{\sqrt{x}+2}=\frac{x-4}{(x-4)(\sqrt{x}+2)}=\frac1{\sqrt{x}+2}\qquad(x\neq4).$$

Hence

$$\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}=\lim_{x\to4}\frac1{\sqrt{x}+2}=\frac1{2+2}=\frac14.$$

**2. Comparison with Exercise 3.** The idea is the same: an expression containing a square root is multiplied by its conjugate, and the identity $(a-b)(a+b)=a^2-b^2$ removes the root. The difficulty is different. In Exercise 3 we had $\infty-\infty$, and after the conjugate we divided by $n$ to deal with $\frac{\infty}{\infty}$. Here we have $\frac00$, and after the conjugate the factor $x-4$ appears in the numerator and cancels with the denominator.