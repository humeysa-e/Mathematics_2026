## Question

Let

$$F(x)=\int_0^x(t^2+1)\,dt.$$

1. Determine $F(x)$.
2. Compute $F'(x)$ and compare the result with the integrand.
3. Explain in your own words why the height of the function describes the local rate of increase of the accumulated area.

## Solution

**1. Computing $F(x)$.**

$$F(x)=\left[\frac{t^3}3+t\right]_0^x=\frac{x^3}3+x.$$

**2. Derivative.**

$$F'(x)=x^2+1,$$

which is exactly the integrand $f(t)=t^2+1$ evaluated at $t=x$.

**3. Explanation.** $F(x)$ is the area under the graph of $f$ from $0$ to $x$. If $x$ increases by a very small amount $h$, the area grows by a thin strip of width $h$ and height about $f(x)$, so

$$F(x+h)-F(x)\approx f(x)\cdot h,\qquad\text{so}\qquad\frac{F(x+h)-F(x)}h\approx f(x).$$

So the height of the graph at $x$ tells us how fast the accumulated area is growing at that point: a high graph adds area quickly, a low graph adds area slowly. This is the connection between integration and differentiation.