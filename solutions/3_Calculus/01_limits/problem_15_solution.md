## Question

Choose one sequence and one function from this set.

1. For the sequence, compute several values for increasingly large $n$.
2. For the function, prepare a table of values with arguments approaching the limit point from the left and from the right.
3. Sketch the behavior of both objects.
4. Compare the observation with the analytical result.
5. Explain why a finite number of calculations or a sketch does not constitute a proof that the limit exists.

## Solution

I choose the sequence $a_n=\left(1+\frac1n\right)^n$ (Exercise 5) and the function $f(x)=\dfrac{x^2-4x+3}{x-3}$ as $x\to3$ (Exercise 7).

**1. Values of the sequence.**

| $n$ | $a_n$ |
|---|---|
| 1 | 2 |
| 10 | 2.5937 |
| 100 | 2.7048 |
| 1 000 | 2.7169 |
| 10 000 | 2.7181 |
| 100 000 | 2.71827 |
| 1 000 000 | 2.71828 |

**2. Table for the function.**

| $x$ (from the left) | $f(x)$ | $x$ (from the right) | $f(x)$ |
|---|---|---|---|
| 2.9 | 1.9 | 3.1 | 2.1 |
| 2.99 | 1.99 | 3.01 | 2.01 |
| 2.999 | 1.999 | 3.001 | 2.001 |

**3. Sketches.** First, the first ten terms of $a_n$ (`O`) and the line $y=e$ (dashes):

```
   |                                    limit e = 2.718
---|----------------------------------------------------
   |
   |                                               O
   |                                O    O    O
   |                      O    O
   |                 O
   |            O
   |
   |       O
   |
   |
   |
   |  O
   |
   |
      1    2    3    4    5    6    7    8    9   10   <- n
```

Second, the graph of $f$ near $x=3$. It is the line $y=x-1$ with a hole `o` at the point $(3,2)$:

```
^ y                                            **
|                                           ***
|                                        ***
|                                     ***
|                                  ***
|                               ***
|                            ***
|                         hole (3,2)
|                      *o*
|                   ***
|                ***
|             ***
|          ***                                x
+-------***------------------------------------->
|    ***                3
| ***
**
```

**4. Comparison with the analytical result.** The sequence values increase toward $2.71828$, and analytically $\lim a_n=e\approx2.71828$. For the function, $f(x)=x-1$ for $x\neq3$, so $\lim_{x\to3}f(x)=2$, and the table values from both sides approach $2$. The observations agree with the analytical results.

**5. Why observation is not a proof.** A table or a sketch contains only finitely many points, while a limit concerns infinitely many terms (all large $n$) or infinitely many arguments (all $x$ close to the point). Two examples:

- Let $b_n=0$ for $n\le10^6$ and $b_n=1$ for $n>10^6$. Any table of values up to $10^6$ suggests the limit $0$, but $\lim b_n=1$.
- For $g(x)=\sin\frac\pi x$ the values at $x=\frac1{10},\frac1{100},\frac1{1000},\dots$ are all $0$, which suggests the limit $0$ as $x\to0$, but $g$ oscillates between $-1$ and $1$ and has no limit.

A proof must give an argument valid for all $n$ or all $x$ near the point, such as factoring and canceling in $\frac{(x-1)(x-3)}{x-3}$, or showing that a sequence is increasing and bounded.