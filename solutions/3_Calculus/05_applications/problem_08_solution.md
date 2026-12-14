## Question

The rate at which requests arrive at a server during the first 5 minutes is $r(t)=100+20t$ [requests/min], $0\le t\le5$.

1. Compute the total number of requests that arrived during this time.
2. Compute the average rate of incoming requests over this interval.
3. Compare the average rate with the values $r(0)$ and $r(5)$.

## Solution

**1. Total number of requests.** The integral of the rate over time is the total amount:

$$\int_0^5(100+20t)\,dt=\left[100t+10t^2\right]_0^5=500+250=750\ \text{requests}.$$

**2. Average rate.**

$$\frac{750}5=150\ \text{requests/min}.$$

**3. Comparison.** $r(0)=100$ and $r(5)=200$, so the average $150$ lies between them. Since $r$ is a linear function, the average equals the mean of the endpoint values, $\frac{100+200}2=150$, and also the value at the midpoint, $r(2.5)=150$.