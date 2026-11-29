## Question

Given the plane $x+2y+2z=4$ and the point $P=(3,0,0)$:

1. Find the point on the plane closest to $P$.
2. Give the distance from $P$ to the plane.
3. Check that the segment joining the two points is perpendicular to the plane.

## Solution

The normal vector is $n=(1,2,2)$, with $\|n\|=3$, and $n\cdot P=3$, so $n\cdot P-d=3-4=-1$.

**1. Closest point.**

$$Q=P-\frac{n\cdot P-d}{n\cdot n}\,n=(3,0,0)+\frac19(1,2,2)=\left(\frac{28}{9},\frac29,\frac29\right).$$

Check that $Q$ is on the plane: $\frac{28}{9}+\frac49+\frac49=\frac{36}{9}=4$.

**2. Distance.**

$$d=\frac{|n\cdot P-d|}{\|n\|}=\frac13.$$

It matches the length of $\overrightarrow{PQ}=\frac19(1,2,2)$, which is $\frac19\cdot3=\frac13$.

**3. Perpendicularity.** $\overrightarrow{PQ}=\frac19\,n$ is a multiple of the normal vector, so the segment is perpendicular to the plane. As a second check, $(2,-1,0)$ lies in the plane's direction (since $n\cdot(2,-1,0)=0$) and $\overrightarrow{PQ}\cdot(2,-1,0)=\frac{2-2}{9}=0$.