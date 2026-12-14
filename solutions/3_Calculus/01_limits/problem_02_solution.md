## Question

Compute

$$\lim_{n\to\infty}\frac{3n+1}{n^2+4},\qquad \lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}.$$

1. Compute both limits.
2. Compare the two cases and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

## Solution

**1. Computation.** First limit: divide by $n^2$:

$$\frac{3n+1}{n^2+4}=\frac{\frac3n+\frac1{n^2}}{1+\frac4{n^2}}\ \longrightarrow\ \frac{0+0}{1+0}=0.$$

Second limit: divide by $n^2$:

$$\frac{2n^3-n}{5n^2+1}=\frac{2n-\frac1n}{5+\frac1{n^2}}.$$

The numerator grows without bound and the denominator tends to $5$, so the sequence tends to $+\infty$ (it has no finite limit, it diverges to infinity).

**2. Comparison and general observation.** In the first case the numerator has degree $1$ and the denominator has degree $2$; the denominator grows faster, so the quotient tends to $0$. In the second case the numerator has degree $3$ and the denominator has degree $2$; the numerator grows faster, so the quotient tends to infinity.

General rule for a quotient of polynomials in $n$:

- degree of numerator $<$ degree of denominator: the limit is $0$,
- degrees equal: the limit is the ratio of the leading coefficients (as in Exercise 1),
- degree of numerator $>$ degree of denominator: the sequence diverges to $+\infty$ or $-\infty$ (depending on the signs of the leading coefficients).