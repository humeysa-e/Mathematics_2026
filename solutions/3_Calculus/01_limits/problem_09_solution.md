## Question

Analyze the left-hand and right-hand limits of

$$f(x)=\frac1{x-2}$$

as $x\to2$.

1. Find the left-hand limit and the right-hand limit.
2. Decide whether the two-sided limit exists.
3. Interpret the result on a sketch of the graph and identify the vertical asymptote.

## Solution

**1. One-sided limits.**

- Left-hand limit ($x\to2^-$): for $x<2$ the denominator $x-2$ is a small **negative** number, so $f(x)$ is a large negative number. For example $f(1.9)=-10$, $f(1.99)=-100$, $f(1.999)=-1000$. Hence
$$\lim_{x\to2^-}\frac1{x-2}=-\infty.$$
- Right-hand limit ($x\to2^+$): for $x>2$ the denominator is a small **positive** number. For example $f(2.1)=10$, $f(2.01)=100$, $f(2.001)=1000$. Hence
$$\lim_{x\to2^+}\frac1{x-2}=+\infty.$$

**2. Two-sided limit.** The two-sided limit exists only if both one-sided limits exist and are equal. Here one tends to $-\infty$ and the other to $+\infty$, so $\lim_{x\to2}\frac1{x-2}$ **does not exist**.

**3. Sketch and asymptote.** The dotted line `:` is the line $x=2$.

```
          ^ y                 : x = 2
          |                   :  *
          |                   :  *
          |                   :  **
          |                   :   **
          |                   :    **
          |                   :     **
          |                   :      ****
          |                   :         ********
          |                   :                **************
----------+------------------------------------------------->
**************                :2                            x
          |  ********         :
          |         ****      :
          |            **     :
          |             **    :
          |              **   :
          |               **  :
          |                *  :
          |                *  :
          |                ** :
```

The graph has two branches. The right branch goes up along the line $x=2$ and the left branch goes down. The line $x=2$ is the **vertical asymptote**: the graph gets arbitrarily close to it but never touches it.