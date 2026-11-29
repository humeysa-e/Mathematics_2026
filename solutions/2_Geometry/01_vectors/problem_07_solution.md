## Question

Given $u=(1,2,3)$, $v=(2,4,6)$, $w=(0,1,1)$. Identify a specific relation between $u$ and $v$, decide whether the three vectors can be linearly independent, and explain why no long calculation is needed.

## Solution

Compare the coordinates of $u$ and $v$:

$$v=(2,4,6)=2\,(1,2,3)=2u.$$

So $v$ is a multiple of $u$ (they are parallel). This gives a nontrivial linear relation:

$$2u-v+0\cdot w=(0,0,0),$$

with coefficients $2,-1,0$ that are not all zero. Hence $u,v,w$ are **linearly dependent** and cannot be linearly independent.

No long calculation (such as a determinant or row reduction) is needed, because if two vectors in a set are parallel, the set is automatically dependent, whatever the third vector is.