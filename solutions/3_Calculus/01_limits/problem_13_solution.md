## Question

Using

$$\lim_{x\to0}\frac{\sin x}{x}=1,$$

compute

$$\lim_{x\to0}\frac{\sin5x}{x},\qquad \lim_{x\to0}\frac{\sin2x}{\sin3x}.$$

1. Compute the first limit.
2. Compute the second limit.
3. In each case, show how you reduce the expression to the fundamental limit.

## Solution

**1. First limit.** Multiply and divide by $5$ so that the denominator matches the argument of the sine:

$$\frac{\sin5x}{x}=5\cdot\frac{\sin5x}{5x}.$$

With $u=5x\to0$ we have $\frac{\sin u}{u}\to1$, so

$$\lim_{x\to0}\frac{\sin5x}{x}=5\cdot1=5.$$

**2. Second limit.** Make each sine appear with its own argument in the denominator:

$$\frac{\sin2x}{\sin3x}=\frac{\sin2x}{2x}\cdot\frac{3x}{\sin3x}\cdot\frac{2x}{3x}=\frac{\sin2x}{2x}\cdot\frac{1}{\frac{\sin3x}{3x}}\cdot\frac23.$$

Both $\frac{\sin2x}{2x}$ and $\frac{\sin3x}{3x}$ tend to $1$, so

$$\lim_{x\to0}\frac{\sin2x}{\sin3x}=1\cdot\frac11\cdot\frac23=\frac23.$$

**3. The reduction.** In both cases the trick is the same: multiply and divide by a constant so that the argument of the sine also appears in the denominator. Then the expression becomes $\frac{\sin u}{u}$ with $u\to0$, whose limit is $1$.