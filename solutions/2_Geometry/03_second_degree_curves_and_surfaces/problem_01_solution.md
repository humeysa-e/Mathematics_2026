## Question

Recognize the curves

$$x^2+y^2=9,\qquad \frac{x^2}{16}+\frac{y^2}{9}=1,\qquad y^2=8x,\qquad \frac{x^2}{9}-\frac{y^2}{4}=1.$$

1. For each curve, identify the type and the most important features.
2. Make a sketch of each curve.
3. Explain which parts of the equation let you recognize the type of curve.

## Solution

**1. Types and features.**

- $x^2+y^2=9$ is a **circle** with center $(0,0)$ and radius $3$.
- $\dfrac{x^2}{16}+\dfrac{y^2}{9}=1$ is an **ellipse** with center $(0,0)$, semiaxes $a=4$ (along $x$) and $b=3$ (along $y$); it crosses the axes at $(\pm4,0)$ and $(0,\pm3)$.
- $y^2=8x$ is a **parabola** with vertex $(0,0)$, axis of symmetry the $x$-axis, opening to the right. Writing it as $y^2=4px$ gives $p=2$, so the focus is $(2,0)$ and the directrix is $x=-2$.
- $\dfrac{x^2}{9}-\dfrac{y^2}{4}=1$ is a **hyperbola** with center $(0,0)$, vertices $(\pm3,0)$, and asymptotes $y=\pm\frac23x$; its two branches open left and right.

**2. Sketches.** In the drawings, `O` marks the important points, `F` the focus, `:` the directrix and `.` the asymptotes.

Circle $x^2+y^2=9$:

```
                    ^ y
                    |
                    |
                    |
               *****O*3***
            ****    |    ****
          ***       |       ***
         **         |         **
        **          |          **
        *           |           *     x
--------O-----------+-----------O------->
       -3           |          3*
        **          |          **
         **         |         **
          ***       |       ***
            ****    |    ****
               *****O*-3**
                    |
                    |
                    |
                    |
```

Ellipse $\frac{x^2}{16}+\frac{y^2}{9}=1$:

```
                        ^ y
                        |
                  ******O*3****
             *****      |     ******
           ***          |          ***
         ***            |            ***
         *              |              *
        *               |              **     x
--------O---------------+---------------O------->
       -4               |              4*
         *              |              *
         ***            |            ***
           ***          |          ***
             *****      |     ******
                  ******O*-3***
                        |
                        |
```

Parabola $y^2=8x$:

```
    :       ^ y                          ****
    :x=-2 (directrix)              *******
    :       |                 ******
    :       |             *****
    :       |         *****
    :       |      *O*(2,4)
    :       |   ***
    :       | ***
    :       |**
    :       **                                x
------------O-------F--------------------------->
    :       V(0,0)     F(2,0)
    :       |**
    :       | ***
    :       |   ***
    :       |      *O*(2,-4)
    :       |         *****
    :       |             *****
    :       |                 ******
    :       |                      *******
    :       |                            ****
```

Hyperbola $\frac{x^2}{9}-\frac{y^2}{4}=1$:

```
         ***.                 ^ y               .***
           ***..              |              ..***
             ***..            |            ..***
               ** ..          |          .. **
                *** ..        |        .. ***
                  **  ..      |      ..  **
                   **   ...   |   ...   **
                    **     .. | ..     **                 x
---------------------O-------.+.-------O-------------------->
                    -3     .. | ..    3**
                   **   ...   |   ...   **
                  **  ..      |      ..  **
                *** ..        |        .. ***
               ** ..          |          .. **
             ***..            |            ..***
           ***..              |              ..***
         ***.                 |                 .***
```

**3. Recognizing the type.**

- Both $x^2$ and $y^2$ with plus signs and equal coefficients: circle.
- Both $x^2$ and $y^2$ with plus signs but different denominators: ellipse.
- Only one variable squared and the other to the first power: parabola.
- A minus sign between $x^2$ and $y^2$: hyperbola.