## Question

For

$$f(x)=x^4-4x^2$$

1. Find the local extrema.
2. Find the intervals of convexity and concavity and the inflection points.
3. Sketch the graph and mark all the identified features on it.

## Solution

**1. Extrema.**

$$f'(x)=4x^3-8x=4x(x^2-2)=0\iff x=0,\ \pm\sqrt2.$$

| interval | $(-\infty,-\sqrt2)$ | $(-\sqrt2,0)$ | $(0,\sqrt2)$ | $(\sqrt2,\infty)$ |
|---|---|---|---|---|
| sign of $f'$ | $-$ | $+$ | $-$ | $+$ |
| $f$ | decreasing | increasing | decreasing | increasing |

Local minima at $x=\pm\sqrt2$ with $f(\pm\sqrt2)=4-8=-4$, and a local maximum at $x=0$ with $f(0)=0$.

**2. Convexity.**

$$f''(x)=12x^2-8=4(3x^2-2)=0\iff x=\pm\sqrt{\tfrac23}\approx\pm0.82.$$

For $|x|>\sqrt{\frac23}$ we have $f''>0$ (convex, curving upward), and for $|x|<\sqrt{\frac23}$ we have $f''<0$ (concave, curving downward). The sign of $f''$ changes at $x=\pm\sqrt{\frac23}$, so these are inflection points:

$$f\left(\pm\sqrt{\tfrac23}\right)=\frac49-\frac83=-\frac{20}9\approx-2.22.$$

The zeros of $f$ are $x^2(x^2-4)=0$, i.e. $x=0,\pm2$, and $f$ is even (symmetric about the $y$-axis).

**3. Sketch.** `O` marks the extrema, the inflection points (`infl`) and the zeros $(\pm2,0)$.

```
     *                        ^ y                      *
     *                        |                        *
     *                        |                        *
     *                        |                        *
     **                       |                       **
      *                       |                       *
      *                       |                       *
      *                       |                       *
      **                      | max (0,0)            **
-------O-------------------***O***-------------------O------>
       *                 ***  |  ***                 *      x
       **              ***    |    ***              **
        *             **      |      **             *
        **           **       |       **           **
         *          *O        |        O*          *
         **     infl*         |         infl      **
          **     ***          |          ***     **
           **  ***            |            ***  **
            **O*              |              *O**
             min              |              min
                              |
```