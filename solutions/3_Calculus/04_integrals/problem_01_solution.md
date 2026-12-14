## Question

For

$$f(x)=3x^2-4x+5$$

1. Find one antiderivative $F(x)$.
2. Write the entire family of antiderivatives.
3. Verify the result by differentiation.
4. Explain the meaning of the constant $C$.

## Solution

**1. One antiderivative.** We integrate term by term with the power rule $\int x^n\,dx=\frac{x^{n+1}}{n+1}$:

$$F(x)=x^3-2x^2+5x.$$

**2. The family.**

$$\int(3x^2-4x+5)\,dx=x^3-2x^2+5x+C,\qquad C\in\mathbb R.$$

**3. Verification.**

$$\big(x^3-2x^2+5x+C\big)'=3x^2-4x+5=f(x).$$

**4. Meaning of $C$.** The derivative of a constant is $0$, so adding any constant to an antiderivative gives another antiderivative of the same function. Two antiderivatives of $f$ always differ by a constant, so the family consists of graphs shifted up and down. The constant $C$ can be fixed only by an extra condition, such as the value of $F$ at one point.