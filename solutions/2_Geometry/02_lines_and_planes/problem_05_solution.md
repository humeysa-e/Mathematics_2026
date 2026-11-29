## Question

Given the lines

$$L_1:(x,y,z)=(1,1,0)+t(1,2,1),\qquad L_2:(x,y,z)=(2,0,1)+s(0,1,-1).$$

1. Decide whether the lines are parallel.
2. Decide whether they intersect, and if so, give the intersection point.
3. If they do not intersect, classify them as parallel or skew and justify the classification.

## Solution

**1. Parallel?** The direction vectors are $v_1=(1,2,1)$ and $v_2=(0,1,-1)$. They are not multiples of each other (the first coordinates are $1$ and $0$), so the lines are **not parallel**.

**2. Intersection?** We need $t,s$ with

$$1+t=2,\qquad 1+2t=s,\qquad t=1-s.$$

The first equation gives $t=1$, the second gives $s=3$. The third equation then requires $t=1-3=-2$, but $t=1$. This is a contradiction, so the lines **do not intersect**.

**3. Classification.** The lines are not parallel and do not intersect, so they are **skew**.

Second check with the triple product: $P_2-P_1=(1,-1,1)$ and

$$v_1\times v_2=(2\cdot(-1)-1\cdot1,\ 1\cdot0-1\cdot(-1),\ 1\cdot1-2\cdot0)=(-3,1,1),$$

$$(P_2-P_1)\cdot(v_1\times v_2)=-3-1+1=-3\neq0.$$

The lines do not lie in one common plane, which confirms that they are skew.