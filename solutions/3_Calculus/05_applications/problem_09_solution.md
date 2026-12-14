## Question

A closed cylinder has fixed volume $V$.

1. Write the volume constraint.
2. Eliminate one of the variables.
3. Express the surface area as a function of the radius $r$.
4. Find the relation between the height $h$ and the radius $r$ for which the material usage is minimal.
5. Interpret the obtained relation geometrically.

## Solution

**1. Constraint.** With radius $r$ and height $h$: $V=\pi r^2h$.

**2. Elimination.** From the constraint, $h=\dfrac V{\pi r^2}$.

**3. Surface area.** The total surface consists of two bases and the side:

$$S=2\pi r^2+2\pi rh=2\pi r^2+2\pi r\cdot\frac V{\pi r^2}=2\pi r^2+\frac{2V}r,\qquad r>0.$$

**4. Minimum.**

$$S'(r)=4\pi r-\frac{2V}{r^2}=0\quad\Longrightarrow\quad r^3=\frac V{2\pi}\quad\Longrightarrow\quad r=\sqrt[3]{\frac V{2\pi}}.$$

Using $V=2\pi r^3$ in $h=\frac V{\pi r^2}$:

$$h=\frac{2\pi r^3}{\pi r^2}=2r.$$

This is a minimum: $S''(r)=4\pi+\frac{4V}{r^3}>0$ for $r>0$ (and $S\to\infty$ as $r\to0^+$ and as $r\to\infty$).

**5. Interpretation.** The height equals the diameter, $h=2r$. The cross-section through the axis of the optimal cylinder is a **square** with side $2r$. The can that uses the least material is "as tall as it is wide".