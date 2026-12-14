## Question

The region under the graph $y=\sqrt x$, $x\in[0,4]$, is rotated about the $x$-axis.

1. Construct the integral describing the volume using the disk method.
2. Compute the volume.
3. Explain where the factor $\pi y^2$ in the integral comes from.

## Solution

**1. The integral.** A thin slice of the solid at position $x$ with thickness $dx$ is a disk of radius $y=\sqrt x$. So

$$V=\pi\int_0^4\left(\sqrt x\right)^2dx=\pi\int_0^4x\,dx.$$

**2. Computation.**

$$V=\pi\left[\frac{x^2}2\right]_0^4=\pi\cdot8=8\pi\approx25.1.$$

**3. Origin of $\pi y^2$.** When the region is rotated about the $x$-axis, the vertical segment of height $y$ at position $x$ sweeps out a circle of radius $y$, so the slice is a very thin disk (a cylinder). The area of the disk is $\pi y^2$ and its thickness is $dx$, so its volume is $\pi y^2\,dx$. The integral adds the volumes of all such disks from $x=0$ to $x=4$.