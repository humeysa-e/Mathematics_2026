## Question

Given the line $L:(x,y,z)=(1,1,0)+t(1,-1,0)$ and the plane $\Pi:x+y+z=2$:

1. Determine whether the line intersects the plane at one point, is parallel to it, or lies in it.
2. Explain the role of the dot product of the direction vector and the normal vector.

## Solution

**1. Position.** The direction vector is $v=(1,-1,0)$ and the normal vector is $n=(1,1,1)$:

$$v\cdot n=1\cdot1+(-1)\cdot1+0\cdot1=0.$$

So the line is parallel to the plane or lies in it. To decide which, check one point of the line, $(1,1,0)$:

$$1+1+0=2.$$

The point satisfies the equation of the plane, so the line **lies in the plane**.

Check for all points: $(1+t)+(1-t)+0=2$ for every $t$.

**2. Role of $v\cdot n$.** If $v\cdot n\neq0$, the line moves "through" the plane and meets it at exactly one point. If $v\cdot n=0$, the direction lies along the plane, so the line is either parallel (no common points) or contained in the plane. A single point of the line then decides between these two cases.