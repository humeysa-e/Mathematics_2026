## Question

The function $F$ satisfies $F'(x)=2xe^{x^2}$ and $F(0)=3$.

1. Recognize the method needed to find the function $F$.
2. Determine the entire family of functions with the given derivative.
3. Use the condition $F(0)=3$ to determine the correct constant.
4. Verify the final result by differentiation and substitution of $x=0$.

## Solution

**1. Method.** We need $F(x)=\int2xe^{x^2}\,dx$. The integrand has the form "outer function $e^u$ with inner function $u=x^2$, times the derivative of the inner function $2x$". This is the structure for **substitution** (the chain rule read backwards).

**2. Family of functions.** Let $u=x^2$, so $du=2x\,dx$:

$$\int2xe^{x^2}\,dx=\int e^u\,du=e^u+C=e^{x^2}+C.$$

So $F(x)=e^{x^2}+C$ for some constant $C$.

**3. Using the condition.**

$$F(0)=e^0+C=1+C=3\quad\Longrightarrow\quad C=2.$$

So $F(x)=e^{x^2}+2$.

**4. Verification.**

$$F'(x)=e^{x^2}\cdot2x=2xe^{x^2},\qquad F(0)=e^0+2=3.$$

Both conditions are satisfied.