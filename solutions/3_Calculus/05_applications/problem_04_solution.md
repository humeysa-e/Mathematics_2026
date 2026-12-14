## Question

Find the area of the region bounded by the graphs $y=x$ and $y=x^2$.

1. Find the intersection points.
2. Justify which function is greater on the relevant interval.
3. Compute the area.

## Solution

**1. Intersection points.** $x=x^2\iff x(x-1)=0$, so $x=0$ and $x=1$, with points $(0,0)$ and $(1,1)$.

**2. Which function is greater.** Take a test point $x=\frac12$ in $(0,1)$: $y=x$ gives $\frac12$ and $y=x^2$ gives $\frac14$. So $x\ge x^2$ on $[0,1]$: the line is above the parabola. The shaded region `.` is between them:

```
      ^ y
      |                              *
      |                      y = x    ******
      |                             *(1,1)
      |                            O**
      |                         ****
      |                      ******    y = x^2
      |                    ***.**
      |                 ****.***
      |              ****..***
      |            ***...***
      |         ****...***
      |      ****....***
      |    ***....****
      | ****..*****                       x
------O********----------------------------->
      |(0,0)
      |
```

**3. Area.** The area between curves is the integral of (upper function $-$ lower function):

$$P=\int_0^1\left(x-x^2\right)dx=\left[\frac{x^2}2-\frac{x^3}3\right]_0^1=\frac12-\frac13=\frac16.$$