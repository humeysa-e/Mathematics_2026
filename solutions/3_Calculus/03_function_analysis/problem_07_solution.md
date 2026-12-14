## Question

On $[0,2\pi]$, analyze

$$f(x)=\sin x+\cos x.$$

1. Find the intervals of monotonicity and the extrema.
2. Include the endpoints and compare the function values at the critical points and at the endpoints.

## Solution

**1. Monotonicity and extrema.**

$$f'(x)=\cos x-\sin x=0\iff\tan x=1\iff x=\frac\pi4\ \text{ or }\ x=\frac{5\pi}4\quad(\text{in }[0,2\pi]).$$

Sign of $f'$ (where $\cos x>\sin x$ it is positive):

| interval | $\left[0,\frac\pi4\right)$ | $\left(\frac\pi4,\frac{5\pi}4\right)$ | $\left(\frac{5\pi}4,2\pi\right]$ |
|---|---|---|---|
| sign of $f'$ | $+$ | $-$ | $+$ |
| $f$ | increasing | decreasing | increasing |

So $x=\frac\pi4$ is a local maximum and $x=\frac{5\pi}4$ is a local minimum.

**2. Comparison of values.**

$$f(0)=1,\qquad f\left(\tfrac\pi4\right)=\sqrt2,\qquad f\left(\tfrac{5\pi}4\right)=-\sqrt2,\qquad f(2\pi)=1.$$

On $[0,2\pi]$ the **global maximum** is $\sqrt2\approx1.41$ at $x=\frac\pi4$ and the **global minimum** is $-\sqrt2$ at $x=\frac{5\pi}4$. The endpoint values $1$ lie between them, so the endpoints are neither global maxima nor global minima.

(Remark: $\sin x+\cos x=\sqrt2\sin\left(x+\frac\pi4\right)$, a sine wave with amplitude $\sqrt2$, which explains these values.)