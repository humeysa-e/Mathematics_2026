## Question

Given the planes $x+y+z=3$ and $x-y+z=1$:

1. Find a parametric equation of the line that is their intersection.
2. Find its direction vector from the system of equations.
3. Find its direction vector from the cross product of the normal vectors.
4. Compare the results.

## Solution

**1. and 2. From the system.** Adding the two equations gives $2x+2z=4$, so $x+z=2$. Subtracting the second from the first gives $2y=2$, so $y=1$. Let $x=t$. Then $z=2-t$ and $y=1$:

$$(x,y,z)=(0,1,2)+t(1,0,-1).$$

The direction vector is $(1,0,-1)$.

Check of the point $(0,1,2)$: $0+1+2=3$ and $0-1+2=1$.

**3. From the cross product.** The normals are $n_1=(1,1,1)$ and $n_2=(1,-1,1)$:

$$n_1\times n_2=(1\cdot1-1\cdot(-1),\ 1\cdot1-1\cdot1,\ 1\cdot(-1)-1\cdot1)=(2,0,-2).$$

**4. Comparison.** $(2,0,-2)=2\,(1,0,-1)$, so both methods give the same direction. This makes sense: the line lies in both planes, so its direction is perpendicular to both normals, and the cross product is perpendicular to both normals.