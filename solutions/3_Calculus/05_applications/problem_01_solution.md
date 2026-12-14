## Question

The position of a point is described by

$$s(t)=t^3-6t^2+9t+2,\qquad t\ge0.$$

1. Determine the velocity and acceleration.
2. Find the times at which the point stops.
3. Determine on which intervals the point moves in the positive direction of the axis and on which intervals it moves in the negative direction.

## Solution

**1. Velocity and acceleration.** Velocity is the derivative of position and acceleration is the derivative of velocity:

$$v(t)=s'(t)=3t^2-12t+9=3(t-1)(t-3),\qquad a(t)=v'(t)=6t-12=6(t-2).$$

**2. Stops.** The point stops when $v(t)=0$, that is at $t=1$ and $t=3$. The positions are $s(1)=1-6+9+2=6$ and $s(3)=27-54+27+2=2$.

**3. Direction of motion.** The velocity is a parabola opening upward, so it is positive outside the roots and negative between them:

| interval | $[0,1)$ | $(1,3)$ | $(3,\infty)$ |
|---|---|---|---|
| sign of $v$ | $+$ | $-$ | $+$ |
| motion | positive direction | negative direction | positive direction |

(Test points: $v(0)=9>0$, $v(2)=-3<0$, $v(4)=9>0$.) The point starts at $s(0)=2$, moves forward to $s(1)=6$, returns to $s(3)=2$, and then moves forward again without stopping. At $t=2$ the acceleration is $0$ (the velocity is smallest there).