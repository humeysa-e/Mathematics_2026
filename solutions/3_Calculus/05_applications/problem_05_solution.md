## Question

The velocity of a car during the first five seconds is described by $v(t)=4t+2$ [m/s].

1. Compute the distance traveled.
2. Explain why the integral of velocity gives the change in position.
3. Answer what would have to be changed in the reasoning if the velocity also took negative values.

## Solution

**1. Distance.**

$$\int_0^5(4t+2)\,dt=\left[2t^2+2t\right]_0^5=50+10=60\ \text{m}.$$

**2. Why the integral gives the change in position.** Velocity is the derivative of position, $v=s'$, so position is an antiderivative of velocity. By the Fundamental Theorem of Calculus,

$$\int_0^5v(t)\,dt=s(5)-s(0),$$

which is the change in position. Intuitively, in a short time $dt$ the car moves by about $v\,dt$, and the integral adds up all these small displacements.

**3. Negative velocity.** If $v$ took negative values, the car would move backwards on those intervals. The integral $\int v\,dt$ would count them with a minus sign, so it would give the **displacement** (change in position), not the distance traveled. The total distance traveled would then be $\int_0^5|v(t)|\,dt$: we would find where $v=0$, split the integral there, and add the absolute values of the pieces. Here $v(t)=4t+2>0$ on $[0,5]$, so displacement and distance are both $60$ m.