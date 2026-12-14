## Question

A rectangle has perimeter $40$.

1. Write its area as a function of the length of one side.
2. Determine the domain of this function resulting from the geometry of the problem.
3. Find the dimensions that give the maximum area.
4. Justify that the point found actually gives a maximum.

## Solution

**1. Model.** Let $x$ be the length of one side. The perimeter is $2x+2y=40$, so the other side is $y=20-x$ and the area is

$$A(x)=x(20-x)=20x-x^2.$$

**2. Domain.** Both sides must be positive: $x>0$ and $20-x>0$, so $0<x<20$.

**3. Maximum.**

$$A'(x)=20-2x=0\quad\Longrightarrow\quad x=10.$$

Then $y=20-10=10$. The rectangle with the largest area is a **square** with side $10$, and the maximum area is $A(10)=100$.

**4. Justification.** $A'(x)>0$ for $x<10$ and $A'(x)<0$ for $x>10$, so $A$ increases and then decreases: this is a maximum. Also $A''(x)=-2<0$. At the ends of the domain the area tends to $0$, which is smaller than $100$.