## Question

Find the projection of $u=(4,2)$ onto the direction $v=(1,1)$. Then compute $r=u-\mathrm{proj}_v\,u$ and verify that $r\cdot v=0$. Explain this geometrically.

## Solution

The projection formula is

$$\mathrm{proj}_v\,u=\frac{u\cdot v}{v\cdot v}\,v.$$

We have $u\cdot v=4+2=6$ and $v\cdot v=1+1=2$, so

$$\mathrm{proj}_v\,u=\frac{6}{2}(1,1)=(3,3).$$

The perpendicular component is

$$r=u-\mathrm{proj}_v\,u=(4,2)-(3,3)=(1,-1).$$

Check:

$$r\cdot v=1\cdot1+(-1)\cdot1=0.$$

Geometrically, $u$ is split into a part $(3,3)$ lying along the line of $v$ and a part $r=(1,-1)$ perpendicular to that line, so that $u=(3,3)+(1,-1)$. The projection is the "shadow" of $u$ on the line spanned by $v$.