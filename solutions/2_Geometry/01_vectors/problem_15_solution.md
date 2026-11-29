## Question

Given $a=(1,2,1)$, $b=(2,4,2)$, $c=(2,0,3)$. For each pair compute $\dfrac{u\cdot v}{\|u\|\,\|v\|}$, order the pairs by increasing angle, and explain why for $a$ and $b$ the value is $1$ even though the lengths differ.

## Solution

Lengths:

$$\|a\|=\sqrt{1+4+1}=\sqrt6,\qquad \|b\|=\sqrt{4+16+4}=2\sqrt6,\qquad \|c\|=\sqrt{4+0+9}=\sqrt{13}.$$

Pair $(a,b)$: $a\cdot b=2+8+2=12$, so

$$\cos\theta_{ab}=\frac{12}{\sqrt6\cdot2\sqrt6}=\frac{12}{12}=1\quad\Longrightarrow\quad\theta_{ab}=0^\circ.$$

Pair $(a,c)$: $a\cdot c=2+0+3=5$, so

$$\cos\theta_{ac}=\frac{5}{\sqrt6\cdot\sqrt{13}}=\frac{5}{\sqrt{78}}\approx0.566\quad\Longrightarrow\quad\theta_{ac}\approx55.5^\circ.$$

Pair $(b,c)$: $b\cdot c=4+0+6=10$, so

$$\cos\theta_{bc}=\frac{10}{2\sqrt6\cdot\sqrt{13}}=\frac{5}{\sqrt{78}}\approx0.566\quad\Longrightarrow\quad\theta_{bc}\approx55.5^\circ.$$

A larger cosine means a smaller angle, so the order by increasing angle is

$$(a,b)\ <\ (a,c)=(b,c).$$

For $a$ and $b$ the value is $1$ because $b=2a$: the vectors have the same direction and differ only in length. The cosine formula divides by both lengths, so it measures only direction, and the length cancels out. This is also why $(a,c)$ and $(b,c)$ give the same value.