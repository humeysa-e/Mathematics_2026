## Question

A museum wants to create a rectangular exhibition room next to an existing straight wall. The side along the wall does not need to be built. The two sides perpendicular to the wall cost $300$ PLN/m each, and the side parallel to the wall costs $500$ PLN/m. The budget is $30\,000$ PLN.

Build a model that maximizes the area of the room and prepare a complete analysis containing:

1. definition of variables and units,
2. mathematical model,
3. domain resulting from the problem statement,
4. computation of the derivative,
5. determination and verification of the optimum,
6. interpretation of the result,
7. graph of the objective function,
8. numerical verification of several values near the optimum found,
9. an indication of which part of the solution required modeling and which part was only the execution of the calculation.

## Solution

**1. Variables and units.** Let $x$ be the length of each side perpendicular to the wall, in meters, and $y$ the length of the side parallel to the wall, in meters. The area is $A$ in $\mathrm{m}^2$.

**2. Model.** The cost is $2\cdot300x+500y=600x+500y$. To get the largest area we use the whole budget (spending less can only make the room smaller):

$$600x+500y=30\,000\quad\Longrightarrow\quad y=60-1.2x.$$

The objective function is the area:

$$A(x)=xy=x(60-1.2x)=60x-1.2x^2.$$

**3. Domain.** Both lengths must be positive: $x>0$ and $y=60-1.2x>0$, so $x<50$. The domain is $0<x<50$.

**4. Derivative.**

$$A'(x)=60-2.4x.$$

**5. Optimum and verification.** $A'(x)=0\iff x=25$. Then $y=60-1.2\cdot25=30$. The sign of $A'$ is positive for $x<25$ and negative for $x>25$, and $A''(x)=-2.4<0$, so this is a maximum. At the ends of the domain $A\to0$. The maximum area is

$$A(25)=25\cdot30=750\ \mathrm{m}^2.$$

Budget check: $600\cdot25+500\cdot30=15\,000+15\,000=30\,000$ PLN.

**6. Interpretation.** The best room has depth $25$ m (perpendicular to the wall) and length $30$ m (along the wall), with area $750\ \mathrm{m}^2$. Half of the budget ($15\,000$ PLN) goes to the two perpendicular walls and half to the parallel wall.

**7. Graph of the objective function** (a downward parabola, drawn only after the calculation, as a check):

```
^ A [m^2]            max (25, 750)
|                       *****O*****
|                   *****         *****
|                ****                 ***
|              ***                      ***
|            ***                          ***
|           **                              ***
|         ***                                 **
|        **                                    ***
|       **                                       **
|     ***                                         **
|    **                                            **
|   **                                              **
|  **                                                ***
| **                                                   **
|**                                                     **
**                                                       *
*--------------------------------------------------------**->
|                            25                         50   x [m]
```

**8. Numerical verification.**

| $x$ | $y=60-1.2x$ | $A=xy$ |
|---|---|---|
| 23 | 32.4 | 745.2 |
| 24 | 31.2 | 748.8 |
| 24.5 | 30.6 | 749.7 |
| **25** | **30** | **750** |
| 25.5 | 29.4 | 749.7 |
| 26 | 28.8 | 748.8 |
| 27 | 27.6 | 745.2 |

The values on both sides of $x=25$ are smaller than $750$, which confirms the maximum. The same table can be produced by a short program:

```python
def area(x):
    y = (30000 - 600 * x) / 500
    return x * y

for x in [23, 24, 24.5, 25, 25.5, 26, 27]:
    print(x, area(x))
```

**9. Modeling versus execution.**

- *Modeling* (the part that required thinking): choosing the variables $x$ and $y$; noticing that the side along the wall costs nothing; writing the cost $600x+500y$ with the two different prices; deciding that the whole budget should be used; eliminating $y$ to get one function $A(x)$; finding the domain from the requirement that both lengths are positive; and interpreting the result in terms of the room and the budget.
- *Execution* (routine calculation): differentiating $A(x)=60x-1.2x^2$, solving $A'(x)=0$, checking the sign of the second derivative, and computing the table and the graph.