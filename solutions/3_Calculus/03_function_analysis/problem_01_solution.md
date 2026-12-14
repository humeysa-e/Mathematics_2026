## Question

Analyze the monotonicity and extrema of

$$f(x)=x^3-3x^2+2.$$

1. Find the intervals of monotonicity.
2. Find the extrema.
3. Sketch the graph based on the results and mark the critical points.

## Solution

**1. Monotonicity.** The derivative is

$$f'(x)=3x^2-6x=3x(x-2).$$

It is zero at $x=0$ and $x=2$. Since $f'$ is a parabola opening upward:

| interval | $(-\infty,0)$ | $(0,2)$ | $(2,\infty)$ |
|---|---|---|---|
| sign of $f'$ | $+$ | $-$ | $+$ |
| $f$ | increasing | decreasing | increasing |

(Check with test points: $f'(-1)=9>0$, $f'(1)=-3<0$, $f'(3)=9>0$.)

**2. Extrema.** At $x=0$ the derivative changes from $+$ to $-$: a **local maximum** with $f(0)=2$. At $x=2$ it changes from $-$ to $+$: a **local minimum** with $f(2)=8-12+2=-2$.

**3. Sketch.** The critical points are $(0,2)$ and $(2,-2)$. The graph also crosses the $x$-axis at $x=1$, since $f(1)=1-3+2=0$. The graph rises from $-\infty$, reaches the maximum at $(0,2)$, falls through $(1,0)$ to the minimum at $(2,-2)$, and then rises to $+\infty$.

```
                  ^ y                                   *
                  |                                     *
                  |                                    **
                  |                                    *
                  | max (0,2)                         **
               ***O***                                *
             ***  |  ****                            **
            **    |     ***                          *
           **     |       ***                       **
          **      |         **                     **
---------**-------+----------*O*------------------**-------->
      -1**        |            **         2      **         x
       **         |             ***             **
       *          |               ***          **
      **          |                 ****     ***
      *           |                    ***O***
     **           |                   min (2,-2)
     *            |
    **            |
    *             |
    *             |
```