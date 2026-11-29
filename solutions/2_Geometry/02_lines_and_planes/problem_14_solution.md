## Question

From the point $P=(0,0,1)$, two lines are drawn with direction vectors $v_1=(2,1,-1)$ and $v_2=(2,1,0)$.

1. For each line, analyze its position relative to the plane $z=0$.
2. For the line that intersects the plane, find the intersection point.
3. For the other line, explain how parallelism can be recognized without solving an equation.

## Solution

The plane $z=0$ has normal vector $n=(0,0,1)$.

**1. Positions.** For the first line: $n\cdot v_1=-1\neq0$, so it **intersects** the plane at one point. For the second line: $n\cdot v_2=0$, so it is parallel to the plane or lies in it. Since its starting point $P=(0,0,1)$ has $z=1\neq0$, it is **parallel** to the plane and has no common points with it.

**2. Intersection point of the first line.** A point of the line is $(2t,\ t,\ 1-t)$. Setting $z=0$ gives $t=1$:

$$(2,1,0).$$

**3. Recognizing parallelism.** The third coordinate of $v_2$ is $0$, so moving along the line never changes the height $z$. The line stays at $z=1$ forever and can never reach $z=0$. In other words, $n\cdot v_2=0$ already tells us the line is parallel to the plane.