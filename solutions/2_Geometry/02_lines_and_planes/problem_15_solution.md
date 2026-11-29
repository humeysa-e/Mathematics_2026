## Question

Let $L:p+tv$ and $\Pi:n\cdot x=d$.

1. State the conditions distinguishing three cases: one intersection point, parallel with no common points, and the line contained in the plane.
2. Illustrate each case with your own simple numerical example.

## Solution

**1. Conditions.** Substitute a point of the line into the equation of the plane:

$$n\cdot(p+tv)=d\quad\Longrightarrow\quad (n\cdot v)\,t=d-n\cdot p.$$

- If $n\cdot v\neq0$: exactly one solution $t=\dfrac{d-n\cdot p}{n\cdot v}$, so the line meets the plane at **one point**.
- If $n\cdot v=0$ and $n\cdot p\neq d$: the equation has no solution, so the line is **parallel** to the plane with no common points.
- If $n\cdot v=0$ and $n\cdot p=d$: every $t$ is a solution, so the line is **contained** in the plane.

**2. Examples.** Take the plane $\Pi:z=0$, so $n=(0,0,1)$ and $d=0$.

- One point: $p=(0,0,1)$, $v=(1,0,-1)$. Then $n\cdot v=-1\neq0$, and $t=\dfrac{0-1}{-1}=1$ gives the point $(1,0,0)$.
- Parallel: $p=(0,0,1)$, $v=(1,0,0)$. Then $n\cdot v=0$ and $n\cdot p=1\neq0$, so there are no common points.
- Contained: $p=(0,0,0)$, $v=(1,0,0)$. Then $n\cdot v=0$ and $n\cdot p=0=d$, so the whole line lies in the plane.