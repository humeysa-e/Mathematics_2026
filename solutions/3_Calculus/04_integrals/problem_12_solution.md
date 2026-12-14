## Question

Compare

$$\int_{-2}^{2}x\,dx\qquad\text{and}\qquad\int_{-2}^{2}|x|\,dx.$$

1. Before calculating, predict the results from symmetry and a sketch.
2. Carry out the calculation.
3. Explain the difference.

## Solution

**1. Prediction.** The function $y=x$ is odd: its graph is symmetric about the origin, so the area below the axis on $[-2,0]$ is the same size as the area above the axis on $[0,2]$, but with the opposite sign. We expect $0$.

```
                        ^ y
                        |            (2,2)
                        |                 *O
                        |               ***.
                        |            ****...
                        |          ***......
                        |       ****........
                        |     ***...........
                        |   ***.............
                        |****...............    x
-----------------------***---------------------->
     -2.............****|                  2
     .............***   |
     ...........***     |
     ........****       |
     ......***          |
     ...****            |
     .***               |
     O*                 |
     (-2,-2)            |
                        |
```

The function $y=|x|$ is even and never negative. Its graph is a "V" and the region below it consists of two triangles of the same size, both counted as positive. We expect a positive number:

```
                        ^ y
                        |
     O*                 |                 *O
   (-2,2)               |               (2,2)
     ...****            |            ****...
     ......***          |          ***......
     ........****       |       ****........
     ...........***     |     ***...........
     .............***   |   ***.............
     ...............****|****...............    x
-----------------------*O*---------------------->
     -2                 |                  2
                        |
```

**2. Calculation.**

$$\int_{-2}^2x\,dx=\left[\frac{x^2}2\right]_{-2}^2=2-2=0.$$

For $|x|$ we split at $0$:

$$\int_{-2}^2|x|\,dx=\int_{-2}^0(-x)\,dx+\int_0^2x\,dx=\left[-\frac{x^2}2\right]_{-2}^0+\left[\frac{x^2}2\right]_0^2=2+2=4.$$

This also equals the sum of the areas of the two triangles, $\frac12\cdot2\cdot2+\frac12\cdot2\cdot2=4$.

**3. The difference.** For the odd function $x$ the signed contributions on the two sides of $0$ cancel, so the integral is $0$. For $|x|$ the absolute value turns the negative part into a positive one, so the contributions add up and the integral is $4$. The first integral is $0$ even though the area under the graph is not zero.