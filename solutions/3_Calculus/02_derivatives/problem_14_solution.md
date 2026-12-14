## Question

Investigate the behavior at $x=0$ of

$$f(x)=
\begin{cases}
x^2,&x\ge0, \\
ax,&x<0.
\end{cases}$$

1. For which values of $a$ is the function continuous?
2. For which values of $a$ do the one-sided derivatives exist and agree?
3. For which value of $a$ is the function differentiable?
4. Explain why continuity alone is not sufficient.

## Solution

**1. Continuity.** We compare the three quantities at $x=0$:

$$f(0)=0,\qquad \lim_{x\to0^+}x^2=0,\qquad \lim_{x\to0^-}ax=0.$$

They are equal for every $a$, so $f$ is continuous at $0$ for **all** real $a$.

**2. One-sided derivatives.**

$$f'_+(0)=\lim_{h\to0^+}\frac{h^2-0}h=\lim_{h\to0^+}h=0,\qquad f'_-(0)=\lim_{h\to0^-}\frac{ah-0}h=a.$$

Both one-sided derivatives exist for every $a$, but they **agree** only when $a=0$.

**3. Differentiability.** A function is differentiable at a point exactly when both one-sided derivatives exist and are equal. So $f$ is differentiable at $0$ only for $a=0$, and then $f'(0)=0$.

**4. Why continuity is not enough.** For $a\neq0$ the function is continuous, but the graph has a corner at $x=0$: the slope coming from the left is $a$ and the slope going to the right is $0$. There is no single tangent line, so the derivative does not exist. For example, for $a=1$ the graph is the line $y=x$ for $x<0$ and the parabola $y=x^2$ for $x\ge0$. Every differentiable function is continuous, but not every continuous function is differentiable.