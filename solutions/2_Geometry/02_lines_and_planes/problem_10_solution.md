## Question

Given the point $P=(2,1,3)$ and the plane $x+y+z=3$:

1. Find the orthogonal projection of $P$ onto the plane.
2. Find the reflection of $P$ across the plane.
3. Check that the midpoint of the segment joining $P$ and its reflection lies on the plane.

## Solution

The normal vector is $n=(1,1,1)$ and $n\cdot P=2+1+3=6$, which is $6-3=3$ above the plane's value.

**1. Projection.** Move from $P$ along $-n$ until the plane is reached:

$$Q=P-\frac{n\cdot P-d}{n\cdot n}\,n=(2,1,3)-\frac33(1,1,1)=(1,0,2).$$

Check that $Q$ is on the plane: $1+0+2=3$.

**2. Reflection.** The reflection goes twice as far:

$$P'=P-2\cdot\frac{n\cdot P-d}{n\cdot n}\,n=(2,1,3)-2(1,1,1)=(0,-1,1).$$

**3. Midpoint check.**

$$\frac{P+P'}{2}=\left(\frac{2+0}{2},\frac{1-1}{2},\frac{3+1}{2}\right)=(1,0,2),$$

and $1+0+2=3$, so the midpoint lies on the plane. It is exactly the projection $Q$. Moreover, $P-P'=(2,2,2)$ is parallel to $n$, so the segment is perpendicular to the plane.