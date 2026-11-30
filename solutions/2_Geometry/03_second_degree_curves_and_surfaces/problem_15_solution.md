## Question

Consider the two equations

$$4x^2+9y^2-8x+36y+4=0,\qquad 4x^2+y^2=z^2.$$

For the first equation:

1. Reduce it to canonical form.
2. Recognize the curve and give its most important features.
3. Make a sketch.

For the second equation:

4. Describe the cross-sections $z=c$.
5. Describe the cross-sections by the planes $x=0$ and $y=0$, paying attention to the different scales along the axes.
6. Identify the surface and make a sketch.

## Solution

**1. Canonical form of the first equation.**

$$4(x^2-2x)+9(y^2+4y)=-4$$

$$4\big[(x-1)^2-1\big]+9\big[(y+2)^2-4\big]=-4$$

$$4(x-1)^2+9(y+2)^2=36$$

$$\frac{(x-1)^2}{9}+\frac{(y+2)^2}{4}=1.$$

**2. Curve and features.** This is an **ellipse** with center $(1,-2)$, semiaxis $3$ along $x$ and $2$ along $y$. Vertices: $(4,-2)$ and $(-2,-2)$. Co-vertices: $(1,0)$ and $(1,-4)$. Check on $(4,-2)$: $64+36-32-72+4=0$.

**3. Sketch of the ellipse.** `O` marks the vertices and co-vertices.

```
                    ^ y
                    |
                    |
                    |
                    |     (1,0)               x
--------------------****O****------------------->
                *****       *****
              ***   |           ***
             **     |             **
            **      |            (4,-2)
            O       |               O
         (-2,-2)    |     center (1,-2)
            **      |              **
             ***    |            ***
               ***  |          ***
                 *******O*******
                    |     (1,-4)
                    |
                    |
```

**4. Cross-sections $z=c$ of the second equation.** We get $4x^2+y^2=c^2$. For $c\neq0$:

$$\frac{x^2}{(c/2)^2}+\frac{y^2}{c^2}=1,$$

an ellipse with semiaxes $\frac{|c|}{2}$ along $x$ and $|c|$ along $y$. For $c=0$ the section is the single point $(0,0,0)$.

**5. Cross-sections by $x=0$ and $y=0$.**

- $x=0$: $y^2=z^2$, i.e. $z=\pm y$, two crossing lines.
- $y=0$: $4x^2=z^2$, i.e. $z=\pm2x$, two crossing lines (steeper in the $x$ direction).

The scales differ: at height $c$ the cross-section extends $\frac{|c|}{2}$ in the $x$ direction but $|c|$ in the $y$ direction, so the ellipses are twice as long in $y$ as in $x$, with the same ratio at every height.

**6. Identification and sketch.** The surface is an **elliptic cone** with its vertex at the origin and two nappes (upper and lower). Its horizontal sections are ellipses with ratio $1:2$ whose size grows linearly with $|z|$.

Cross-section $y=0$ (horizontal axis $x$; lines $z=\pm2x$, the steeper pair):

```
         **       ^ z     **
          **      |      **
           **     |     **
            **    |    **
              **  |  **
               ** | **
                **|**             x
-----------------*O*---------------->
                **|**
               ** | **
              **  |  **
            **    |    **
           **     |     **
          **      |      **
         **       |       **
```

Cross-section $x=0$ (horizontal axis $y$; lines $z=\pm y$, the flatter pair):

```
**                ^ z              **
 ****             |             ****
    ***           |           ***
      ****        |        ****
         ****     |     ****
            ***   |   ***
              ****|****           y
-----------------*O*---------------->
              ****|****
            ***   |   ***
         ****     |     ****
      ****        |        ****
    ***           |           ***
 ****             |             ****
**                |                **
```

Top view of the cross-sections $z=1$ and $z=2$, drawn to scale. For $z=1$ the semiaxes are $0.5$ along $x$ and $1$ along $y$; for $z=2$ they are $1$ along $x$ and $2$ along $y$. In both ellipses the $y$ semiaxis is twice the $x$ semiaxis (the picture is drawn with the vertical scale adjusted so that this is visible):

```
               | y
               |
           ****O*2**
         ***   |   ***
       ***     |     ***
      **       |       **
     **        |        **
    **      ***O*1*      **
    *      **  |  **      *
   **     **   |   **     **
   *     **    |    **     *
   *     *     |     *     * x
---O-----O-----+-----O-----O---
   *     *     |    0.5   1*
   *     **    |    **     *
   **     **   |   **     **
    *      **  |  **      *
    **      ***O***      **
     **        |        **
      **       |       **
       ***     |     ***
         ***   |   ***
           ****O****
               |
               |
```