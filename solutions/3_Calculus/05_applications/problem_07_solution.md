## Question

Assume the model $N(t)=N_0e^{kt}$, $k>0$.

1. Verify by differentiation that the model satisfies the relation $N'(t)=kN(t)$.
2. Find the population doubling time.
3. Explain why the doubling time does not depend on $N_0$.

## Solution

**1. Verification.**

$$N'(t)=N_0\cdot ke^{kt}=k\cdot N_0e^{kt}=kN(t).$$

So the growth rate is proportional to the current size of the population, with the coefficient $k$.

**2. Doubling time.** We need a time $T$ with $N(T)=2N_0$:

$$N_0e^{kT}=2N_0\quad\Longrightarrow\quad e^{kT}=2\quad\Longrightarrow\quad T=\frac{\ln2}k.$$

**3. Independence of $N_0$.** The quantity $N_0$ cancels from both sides of the equation $N_0e^{kT}=2N_0$. This follows from the fact that the rate of growth is proportional to the current size: a population twice as large also grows twice as fast, so the time to double does not depend on where we start.