## Question

Find $a$ so that

$$f(x)=
\begin{cases}
ax+1,&x<2, \\
x^2-1,&x\ge2
\end{cases}$$

is continuous at $x=2$.

1. Compute the left-hand limit, the right-hand limit, and the function value at $x=2$.
2. Find $a$ so that these three quantities agree.
3. Check the result.

## Solution

**1. The three quantities.**

$$\lim_{x\to2^-}f(x)=\lim_{x\to2^-}(ax+1)=2a+1,$$

$$\lim_{x\to2^+}f(x)=\lim_{x\to2^+}(x^2-1)=3,\qquad f(2)=2^2-1=3.$$

**2. Condition for continuity.** The function is continuous at $x=2$ exactly when the left-hand limit, the right-hand limit, and $f(2)$ are all equal:

$$2a+1=3\quad\Longrightarrow\quad a=1.$$

**3. Check.** For $a=1$: the left-hand limit is $2\cdot1+1=3$, the right-hand limit is $3$, and $f(2)=3$. All three are equal, so $f$ is continuous at $x=2$.