## Question

From a $30\,\mathrm{cm}\times40\,\mathrm{cm}$ sheet, squares of side length $x$ are cut from the corners and the edges are folded up to form an open box.

1. Write the volume as a function of $x$.
2. Determine the physically meaningful domain.
3. Find the value of $x$ for which the volume is greatest.

## Solution

**1. Model.** After cutting squares of side $x$ and folding, the box has height $x$ and base dimensions $(40-2x)$ by $(30-2x)$ (we lose $x$ at both ends of each side):

$$V(x)=x(30-2x)(40-2x)=4x^3-140x^2+1200x.$$

**2. Domain.** The height must be positive and the base sides must be positive: $x>0$ and $30-2x>0$, so $0<x<15$.

**3. Maximum.**

$$V'(x)=12x^2-280x+1200=4(3x^2-70x+300)=0.$$

$$x=\frac{70\pm\sqrt{4900-3600}}6=\frac{70\pm10\sqrt{13}}6.$$

The two solutions are $x\approx5.66$ and $x\approx17.68$. The second is outside the domain $(0,15)$, so we keep

$$x=\frac{35-5\sqrt{13}}3\approx5.66\ \text{cm}.$$

**Verification and result.** $V''(x)=24x-280$, and $V''(5.66)\approx-144<0$, so this is a maximum (also $V\to0$ at both ends of the domain). The dimensions of the box are about $28.69\times18.69\times5.66$ cm, and the maximum volume is

$$V(5.66)\approx3032\ \text{cm}^3.$$