## Question

Given the line $(x,y,z)=(1,0,2)+t(1,1,-1)$ and the point $P=(0,2,1)$:

1. Find two independent directions lying in the plane that contains the line and $P$.
2. Find a normal vector and the equation of the plane.
3. Check that both the entire line and the point lie in the plane.

## Solution

**1. Two directions.** Let $A=(1,0,2)$ be the point of the line used in the equation. Then

$$v=(1,1,-1),\qquad \overrightarrow{AP}=P-A=(-1,2,-1).$$

They are not parallel, so they are two independent directions in the plane.

**2. Normal vector and equation.**

$$n=v\times\overrightarrow{AP}=(1\cdot(-1)-(-1)\cdot2,\ (-1)\cdot(-1)-1\cdot(-1),\ 1\cdot2-1\cdot(-1))=(1,2,3).$$

The plane is $x+2y+3z=d$. Substituting $A$ gives $d=1+0+6=7$:

$$x+2y+3z=7.$$

**3. Check.** The point $P$: $0+4+3=7$. The entire line, with the point $(1+t,\ t,\ 2-t)$:

$$(1+t)+2t+3(2-t)=1+t+2t+6-3t=7\quad\text{for every }t.$$