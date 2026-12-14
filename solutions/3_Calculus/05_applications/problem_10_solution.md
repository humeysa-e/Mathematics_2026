## Question

Point $A$ lies on one bank of a river of width $100$ m, and point $B$ lies on the other bank, $500$ m along the bank from the point directly opposite $A$. The cost per meter of cable underwater is twice the cost per meter of cable on land.

1. Build a cost function depending on the point where the cable comes out of the water.
2. Determine the domain.
3. Find the solution that minimizes the cost.

## Solution

**1. Model.** Let $c$ be the cost per meter on land, so the cost underwater is $2c$ per meter. Let $x$ (in meters) be the distance, measured along the bank, from the point directly opposite $A$ to the point $P$ where the cable comes out of the water, toward $B$. The cable goes straight from $A$ to $P$ under water, then along the bank from $P$ to $B$.

- Underwater length: $\sqrt{100^2+x^2}=\sqrt{10000+x^2}$.
- Length on land: $500-x$.

$$C(x)=2c\sqrt{10000+x^2}+c(500-x).$$

**2. Domain.** The point $P$ lies between the point opposite $A$ and the point $B$, so $0\le x\le500$.

**3. Minimum.**

$$C'(x)=\frac{2cx}{\sqrt{10000+x^2}}-c=0\quad\Longrightarrow\quad2x=\sqrt{10000+x^2}\quad\Longrightarrow\quad3x^2=10000.$$

$$x=\frac{100}{\sqrt3}\approx57.7\ \text{m}.$$

**Verification.** $C''(x)=\dfrac{20000c}{(10000+x^2)^{3/2}}>0$, so this is a minimum. Comparing with the ends of the domain:

| $x$ | cost |
|---|---|
| $0$ (straight across, then along the bank) | $700c$ |
| $57.7$ | $\approx673.2c$ |
| $500$ (straight to $B$ under water) | $\approx1019.8c$ |

**Result.** The cable should come out of the water about $57.7$ m from the point opposite $A$. The cost is then about $673.2c$, which is cheaper than the other two options.