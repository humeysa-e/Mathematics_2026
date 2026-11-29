## Question

Compute:

1. the distance from $P=(2,3)$ to the line $3x+4y-10=0$,
2. the distance from $Q=(2,-1,3)$ to the plane $2x-2y+z-4=0$,
3. compare the two formulas and explain their common connection with the normal direction.

## Solution

**1. Point to line.** The formula is $d=\dfrac{|Ax_0+By_0+C|}{\sqrt{A^2+B^2}}$:

$$d=\frac{|3\cdot2+4\cdot3-10|}{\sqrt{3^2+4^2}}=\frac{|8|}{5}=\frac85.$$

**2. Point to plane.** The formula is $d=\dfrac{|Ax_0+By_0+Cz_0+D|}{\sqrt{A^2+B^2+C^2}}$:

$$d=\frac{|2\cdot2-2\cdot(-1)+3-4|}{\sqrt{2^2+(-2)^2+1^2}}=\frac{|5|}{3}=\frac53.$$

**3. Comparison.** Both formulas have the same shape: the numerator is the absolute value of the left side of the equation evaluated at the point, and the denominator is the length of the normal vector, $(3,4)$ or $(2,-2,1)$. The shortest path from a point to a line or plane is perpendicular, so it runs along the normal direction. Dividing by $\|n\|$ turns the value of the equation into the length of the point's offset measured along the unit normal.