## Question

Given the points $A=(1,2)$ and $B=(4,-1)$:

1. Find the equation of the line through $A$ and $B$ in parametric form.
2. Find the equation of the line in general form.
3. Identify a direction vector and an example of a normal vector.
4. Check that both points satisfy the equations you obtained.

## Solution

**1. Parametric form.** A direction vector is

$$\overrightarrow{AB}=B-A=(3,-3).$$

Starting at $A$ and moving along this direction:

$$(x,y)=(1,2)+t(3,-3),\qquad t\in\mathbb R.$$

**2. General form.** A normal vector must be perpendicular to $(3,-3)$. Take $n=(1,1)$, since $1\cdot3+1\cdot(-3)=0$. Then the line has the form $x+y=c$. Substituting $A$ gives $c=1+2=3$:

$$x+y-3=0.$$

**3. Vectors.** Direction vector: $(3,-3)$ (or the shorter $(1,-1)$). Normal vector: $n=(1,1)$.

**4. Check.** For $A$: $1+2-3=0$. For $B$: $4+(-1)-3=0$. In the parametric form, $t=0$ gives $A$ and $t=1$ gives $(1+3,\,2-3)=(4,-1)=B$.