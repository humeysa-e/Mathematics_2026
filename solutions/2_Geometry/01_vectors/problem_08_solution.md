## Question

Check whether $w=(5,1)$ can be written as $w=au+bv$, where $u=(1,1)$ and $v=(2,-1)$. If so, find $a,b$, reconstruct $w$, and explain the geometric meaning.

## Solution

We need $a(1,1)+b(2,-1)=(5,1)$, which gives the system

$$\begin{cases}a+2b=5\\ a-b=1\end{cases}$$

Subtracting the second equation from the first: $3b=4$, so $b=\frac43$. Then $a=1+b=\frac73$.

Check by reconstructing $w$:

$$\frac73(1,1)+\frac43(2,-1)=\left(\frac73+\frac83,\ \frac73-\frac43\right)=(5,1)=w.$$

Geometrically, $u$ and $v$ are not parallel (since $1\cdot(-1)-1\cdot2=-3\neq0$), so their directions span the whole plane $\mathbb R^2$. Therefore every vector, including $w$, can be reached by stretching $u$ by $a$ and $v$ by $b$ and adding the results.