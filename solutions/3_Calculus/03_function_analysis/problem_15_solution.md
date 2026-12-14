## Question

For the function

$$f(x)=x^3-3x$$

the derivative was correctly computed as $f'(x)=3(x-1)(x+1)$. A student wrote:

> The derivative is positive between its zeros and negative outside them. Therefore, the function is decreasing on $(-\infty,-1)\cup(1,\infty)$, increasing on $(-1,1)$, has a local minimum at $x=-1$, and a local maximum at $x=1$.

1. Without differentiating again, explain why merely identifying the zeros of the derivative does not justify the stated sign chart, and find the error in the student's reasoning.
2. Construct the correct sign chart for $f'(x)$.
3. Give the correct intervals of monotonicity and the character of the extrema.
4. In each of the three intervals, choose one simple test point and show that the sign of the derivative confirms your classification.

## Solution

**1. The error.** The zeros of $f'$ only tell us **where** the sign can change, not **which sign** the derivative has on each interval. The sign has to be determined separately, for example by looking at the shape of $f'$ or by a test point. Here $f'(x)=3(x-1)(x+1)=3x^2-3$ is a parabola with a **positive** leading coefficient, so it opens upward: it is **negative between** the zeros and **positive outside** them. The student claimed the opposite, so the whole sign chart is reversed, and so are the conclusions about monotonicity and the types of the extrema.

**2. Correct sign chart.**

| interval | $(-\infty,-1)$ | $(-1,1)$ | $(1,\infty)$ |
|---|---|---|---|
| sign of $f'$ | $+$ | $-$ | $+$ |

**3. Monotonicity and extrema.** $f$ is increasing on $(-\infty,-1)$, decreasing on $(-1,1)$ and increasing on $(1,\infty)$. At $x=-1$ the derivative changes from $+$ to $-$, so there is a **local maximum** with $f(-1)=-1+3=2$. At $x=1$ it changes from $-$ to $+$, so there is a **local minimum** with $f(1)=1-3=-2$. The student's classification (minimum at $-1$, maximum at $1$) is the opposite of the truth.

**4. Test points.**

- $x=-2\in(-\infty,-1)$: $f'(-2)=3(-3)(-1)=9>0$, so $f$ is increasing.
- $x=0\in(-1,1)$: $f'(0)=3(-1)(1)=-3<0$, so $f$ is decreasing.
- $x=2\in(1,\infty)$: $f'(2)=3(1)(3)=9>0$, so $f$ is increasing.

These signs confirm the correct sign chart.