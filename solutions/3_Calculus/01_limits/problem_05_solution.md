## Question

Compute

$$\lim_{n\to\infty}\left(1+\frac1n\right)^n.$$

1. Compute the limit.
2. Calculate several values for increasing $n$ and compare the observed behavior with the value of the limit.
3. Explain why a few values do not constitute a proof.

## Solution

**1. The limit.** The sequence $a_n=\left(1+\frac1n\right)^n$ is increasing and bounded above by $3$, so it converges. Its limit is the number $e$:

$$\lim_{n\to\infty}\left(1+\frac1n\right)^n=e\approx2.71828.$$

**2. Values.**

| $n$ | $\left(1+\frac1n\right)^n$ |
|---|---|
| 1 | 2 |
| 10 | 2.5937 |
| 100 | 2.7048 |
| 1 000 | 2.7169 |
| 10 000 | 2.7181 |
| 100 000 | 2.71827 |
| 1 000 000 | 2.71828 |

The values increase with $n$ and get closer and closer to $e\approx2.71828$, which agrees with the limit. Note that no term is equal to $e$; the terms only approach it.

**3. Why this is not a proof.** A table contains finitely many terms, but a limit depends on all the infinitely many terms after them. The first million values could look convincing and the sequence could still behave differently later, or approach a slightly different number than the one suggested by the table. A proof needs an argument valid for every $n$ (here: the sequence is increasing and bounded, hence convergent).