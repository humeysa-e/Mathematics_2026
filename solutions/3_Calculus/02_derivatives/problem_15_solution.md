## Question

Choose one function from the problem set and a point $x_0$ at which the derivative exists.

1. Compute $f'(x_0)$ exactly.
2. Calculate $\dfrac{f(x_0+h)-f(x_0)}h$ for $h=1$, $0.1$, and $0.01$.
3. Compare the values with $f'(x_0)$.
4. Explain why the difference quotient approaching a single number is consistent with the definition of the derivative, while a few computations do not replace a limit argument.

## Solution

I choose the function $f(x)=x^2-3x+1$ from Problem 10 and the point $x_0=2$.

**1. Exact derivative.** $f'(x)=2x-3$, so $f'(2)=1$. Also $f(2)=-1$.

**2. Difference quotients.**

| $h$ | $f(2+h)$ | $\dfrac{f(2+h)-f(2)}h$ |
|---|---|---|
| 1 | $f(3)=1$ | $\dfrac{1-(-1)}1=2$ |
| 0.1 | $f(2.1)=-0.89$ | $\dfrac{-0.89+1}{0.1}=1.1$ |
| 0.01 | $f(2.01)=-0.9899$ | $\dfrac{-0.9899+1}{0.01}=1.01$ |

**3. Comparison.** The values $2,\ 1.1,\ 1.01$ get closer and closer to $f'(2)=1$. The distance from $1$ is $1,\ 0.1,\ 0.01$, so it shrinks together with $h$.

**4. Consistency with the definition and the limit of observation.** The derivative is defined as the limit of the difference quotient as $h\to0$. The table shows exactly this pattern: as $h$ becomes smaller, the quotient settles near one number, $1$. Algebraically,

$$\frac{f(2+h)-f(2)}h=\frac{h+h^2}h=1+h\ \longrightarrow\ 1\quad(h\to0),$$

which is the actual argument. Three values of $h$ do not prove it, because the limit concerns all $h$ arbitrarily close to $0$, and finitely many values cannot exclude surprising behavior between or beyond them. For example, a quotient that equals $\sin\frac\pi h$ is $0$ for $h=1,\frac12,\frac13,\dots$, which suggests the limit $0$, but it oscillates between $-1$ and $1$ and has no limit.