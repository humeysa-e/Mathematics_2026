## Question

It is known that

$$f'(x)=(x-1)(x+2).$$

1. Determine the monotonicity and the locations of the extrema.
2. Sketch a possible qualitative shape of the function.
3. For $g(x)=\frac{x^3}3+\frac{x^2}2-2x$ verify that $g'(x)=(x-1)(x+2)$.
4. Compare the specific graph with the earlier qualitative sketch.

## Solution

**1. Monotonicity and extrema.** $f'=0$ at $x=-2$ and $x=1$. Since $f'$ is a parabola opening upward, it is positive outside the roots and negative between them:

| interval | $(-\infty,-2)$ | $(-2,1)$ | $(1,\infty)$ |
|---|---|---|---|
| sign of $f'$ | $+$ | $-$ | $+$ |
| $f$ | increasing | decreasing | increasing |

(Test points: $f'(-3)=4>0$, $f'(0)=-2<0$, $f'(2)=4>0$.) So $x=-2$ is a local maximum and $x=1$ is a local minimum.

**2. Qualitative shape.** The graph rises, reaches a hill at $x=-2$, falls to a valley at $x=1$, and then rises again, like a cubic with a positive leading coefficient. We do not know the exact heights, because $f$ is determined by $f'$ only up to adding a constant.

**3. Verification for $g$.**

$$g'(x)=x^2+x-2=(x-1)(x+2).$$

**4. Comparison.** The specific graph has exactly the predicted shape: a local maximum at $x=-2$ with $g(-2)=-\frac83+2+4=\frac{10}3$ and a local minimum at $x=1$ with $g(1)=\frac13+\frac12-2=-\frac76$. Any other function with the same derivative, e.g. $g(x)+5$, has the same shape shifted vertically.

```
                                  ^ y
                                  |                         *
                                  |                        **
                                  |                       **
                                  |                       *
                                  |                      **
                  max (-2,10/3)   |                     **
               **O**              |                     *
            ****    *****         |                    **
          ***           ****      |                   **
        ***                ***    |                  **
       **                    **** |                ***
      **                        ***               **
-----**---------------------------****----------***--------->
    **                            |  ******O*****           x
   **                             |         min (1,-7/6)
   *                              |
  **                              |
 **                               |
 *                                |
**                                |
*                                 |
                                  |
```