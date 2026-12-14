## Question

Analyze

$$f(x)=\frac{x+1}{x-2}.$$

1. Determine the domain and the zeros.
2. Find the asymptotes.
3. Analyze the monotonicity.
4. Sketch a graph consistent with all the information obtained.

## Solution

**1. Domain and zeros.** The denominator must not be zero, so the domain is $x\neq2$. The zero is $x=-1$ (the numerator), and $f(0)=-\frac12$.

**2. Asymptotes.** Vertical asymptote $x=2$: the numerator at $x=2$ is $3>0$, so

$$\lim_{x\to2^+}f(x)=+\infty,\qquad \lim_{x\to2^-}f(x)=-\infty.$$

Horizontal asymptote: $\lim_{x\to\pm\infty}\frac{x+1}{x-2}=1$, so $y=1$.

**3. Monotonicity.**

$$f'(x)=\frac{1\cdot(x-2)-(x+1)\cdot1}{(x-2)^2}=\frac{-3}{(x-2)^2}<0\quad\text{for }x\neq2.$$

So $f$ is decreasing on $(-\infty,2)$ and on $(2,\infty)$. There are no extrema.

**4. Sketch.** Writing $f(x)=1+\frac3{x-2}$ shows that the left branch lies below $y=1$ and the right branch lies above $y=1$.

```
                           ^ y       :   *
                           |         :   *
                           |         :x=2**
                           |         :    *
                           |         :    **
                           |         :     **
                           |         :      ***
                           |         :        *****
                           |         :            **********
                           |         :                 y=1 ******
...........................|.........:...........................
*****************          |         :
----------------*****O****-+------------------------------------>
                  (-1,0) **O*        :                          x
                           |(0,-1/2) :
                           |  ***    :
                           |    *    :
                           |    **   :
                           |     **  :
                           |      *  :
                           |      *  :
                           |      ** :
                           |       * :
```