## Question

Compute

$$\int_{-1}^{2}x\,dx.$$

1. Compute the definite integral.
2. Separately compute the areas of the parts of the graph below and above the $x$-axis.
3. Explain the difference between the definite integral and geometric area.

## Solution

**1. The integral.**

$$\int_{-1}^2x\,dx=\left[\frac{x^2}2\right]_{-1}^2=\frac42-\frac12=\frac32.$$

**2. Areas.** The graph of $y=x$ is below the $x$-axis on $[-1,0]$ and above it on $[0,2]$ (the shaded areas `.`):

```
                  ^ y
                  |                     (2,2)
                  |                       O
                  |                     ***
                  |                  ****..
                  |                ***.....
                  |             ****.......
                  |           ***..........
                  |         ***............
                  |      ****..............
                  |    ***.................
                  | ****...................     x
------------------***--------------------------->
      -1........***                       2
      .......**** |
      .....***    |
      ..****      |
      ***         |
      O           |
    (-1,-1)       |
                  |
```

- Below the axis ($x\in[-1,0]$): a triangle with base $1$ and height $1$, area $\frac12$.
- Above the axis ($x\in[0,2]$): a triangle with base $2$ and height $2$, area $2$.

**3. Difference.** The definite integral counts the area above the axis as positive and the area below the axis as negative:

$$\int_{-1}^2x\,dx=2-\frac12=\frac32.$$

The geometric area is the sum of the sizes of both parts:

$$2+\frac12=\frac52.$$

So the integral $\frac32$ is a signed accumulation, and the geometric area is $\frac52$.