## Question

Given $\dfrac{x^2}{16}-\dfrac{y^2}{9}=1$:

1. Find the intercepts with the $x$-axis.
2. Find the asymptotes.
3. Make a sketch.
4. Explain why the asymptotes describe the behavior of the curve far from the center.

## Solution

**1. Intercepts.** For $y=0$: $x^2=16$, so the intercepts are $(\pm4,0)$. For $x=0$ we would need $-\frac{y^2}{9}=1$, which has no real solution, so there are no $y$-intercepts.

**2. Asymptotes.** Replace the $1$ on the right by $0$:

$$\frac{x^2}{16}-\frac{y^2}{9}=0\quad\Longrightarrow\quad y=\pm\frac34x.$$

**3. Sketch.** `O` marks the vertices $(\pm4,0)$ and the dotted lines `.` are the asymptotes $y=\pm\frac34x$.

```
       ***..                    ^ y                  ..***
         ***...                 |                 ...***
           *** ..               |               .. ***
             *** ...            |            ... ***
               *** ...          |          ... ***
                 **   ..        |        ..   **
                   **   ...     |     ...   **
                    **     ..   |   ..     **
                     *       ...|...       *                  x
---------------------O----------.----------O-------------------->
                    -4       ...|...      4*
                    **     ..   |   ..     **
                   **   ...     |     ...   **
                 **   ..        |        ..   **
               *** ...          |          ... ***
             *** ...            |            ... ***
           *** ..               |               .. ***
         ***...                 |                 ...***
       ***..                    |                    ..***
```

**4. Why asymptotes.** Solving for $y$ gives

$$y=\pm\frac34x\sqrt{1-\frac{16}{x^2}}.$$

For large $|x|$ the fraction $\frac{16}{x^2}$ is close to $0$, so $y\approx\pm\frac34x$. Far from the center the constant $1$ in the equation becomes negligible compared with $\frac{x^2}{16}$ and $\frac{y^2}{9}$, so the curve behaves like the two lines.