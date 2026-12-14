## Question

Let

$$f(x)=
\begin{cases}
x+1,&-1\le x<1, \\
2,&1\le x\le3.
\end{cases}$$

1. Sketch the graph.
2. Decide where to split the integral.
3. Compute $\int_{-1}^{3}f(x)\,dx$.
4. Verify the result geometrically.

## Solution

**1. Sketch.** The graph is the line $y=x+1$ from $(-1,0)$ to $(1,2)$, followed by the horizontal segment $y=2$ from $x=1$ to $x=3$. The shaded area `.` is the region under the graph.

```
                ^ y
                |
                |
                |
                |       (1,2)              (3,2)
                |         *O*********************O
                |      ****......................
                |   ****.........................
                | ***............................
               ****..............................
            ****|................................
         ****...|................................
       ***......|................................     x
-----O**--------+------------------------------------->
  (-1,0)        |          1                     3
                |
```

**2. Where to split.** The formula for $f$ changes at $x=1$, so we split the integral there.

**3. Computation.**

$$\int_{-1}^3f(x)\,dx=\int_{-1}^1(x+1)\,dx+\int_1^32\,dx.$$

$$\int_{-1}^1(x+1)\,dx=\left[\frac{x^2}2+x\right]_{-1}^1=\left(\frac12+1\right)-\left(\frac12-1\right)=2,\qquad\int_1^32\,dx=2\cdot2=4.$$

Therefore

$$\int_{-1}^3f(x)\,dx=2+4=6.$$

**4. Geometric check.** On $[-1,1]$ the region is a triangle with base $2$ and height $2$, so its area is $\frac12\cdot2\cdot2=2$. On $[1,3]$ the region is a rectangle with width $2$ and height $2$, so its area is $4$. The total area is $2+4=6$, which matches the integral.