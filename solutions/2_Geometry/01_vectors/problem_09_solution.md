## Question

For $u=(1,2,0)$ and $v=(0,1,3)$ compute $u\times v$. Use dot products to check perpendicularity to both vectors, compute $v\times u$, and compare.

## Solution

Using the cross product formula

$$u\times v=(u_2v_3-u_3v_2,\ u_3v_1-u_1v_3,\ u_1v_2-u_2v_1),$$

we get

$$u\times v=(2\cdot3-0\cdot1,\ 0\cdot0-1\cdot3,\ 1\cdot1-2\cdot0)=(6,-3,1).$$

Check perpendicularity with dot products:

$$(u\times v)\cdot u=6\cdot1+(-3)\cdot2+1\cdot0=0,\qquad (u\times v)\cdot v=6\cdot0+(-3)\cdot1+1\cdot3=0.$$

Now the reversed order:

$$v\times u=(1\cdot0-3\cdot2,\ 3\cdot1-0\cdot0,\ 0\cdot2-1\cdot1)=(-6,3,-1)=-(u\times v).$$

Comparison: swapping the order reverses the vector, so $v\times u=-(u\times v)$. It has the same length and still points perpendicular to the plane of $u,v$, but in the opposite direction.