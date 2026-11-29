## Question

Given the planes $\Pi_1:x+y+z=1$ and $\Pi_2:x-y=2$:

1. Use the normal vectors to decide whether the planes are parallel.
2. If they are not parallel, compute the angle between them.
3. Explain why the normal vectors alone are enough for this calculation.

## Solution

**1. Parallel?** The normal vectors are $n_1=(1,1,1)$ and $n_2=(1,-1,0)$. They are not multiples of each other, so the planes are **not parallel**.

**2. Angle.** The dot product is

$$n_1\cdot n_2=1\cdot1+1\cdot(-1)+1\cdot0=0.$$

Therefore

$$\cos\theta=\frac{|n_1\cdot n_2|}{\|n_1\|\,\|n_2\|}=\frac{0}{\sqrt3\cdot\sqrt2}=0\quad\Longrightarrow\quad\theta=90^\circ.$$

The planes are perpendicular.

**3. Why normals are enough.** Each normal vector is perpendicular to its plane, so tilting a plane tilts its normal by the same angle. Hence the angle between the planes equals the angle between their normals (taking the acute angle, which is why we use the absolute value). The positions of the planes (the numbers $1$ and $2$ on the right-hand sides) do not affect the angle.