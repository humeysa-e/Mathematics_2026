## Question

Compare $z=x^2+y^2$ and $z=x^2-y^2$.

1. For each surface, describe the cross-sections $x=0$, $y=0$, and $z=c$.
2. Make a qualitative sketch of each surface.

## Solution

**1. Cross-sections of $z=x^2+y^2$.**

- $x=0$: $z=y^2$, a parabola opening upward.
- $y=0$: $z=x^2$, a parabola opening upward.
- $z=c$: $x^2+y^2=c$. For $c>0$ a circle of radius $\sqrt c$; for $c=0$ the single point $(0,0,0)$; for $c<0$ no points.

**1. Cross-sections of $z=x^2-y^2$.**

- $x=0$: $z=-y^2$, a parabola opening **downward**.
- $y=0$: $z=x^2$, a parabola opening **upward**.
- $z=c$: $x^2-y^2=c$. For $c>0$ a hyperbola opening along $x$; for $c<0$ a hyperbola opening along $y$; for $c=0$ two crossing lines $y=\pm x$.

**2. Sketches.**

$z=x^2+y^2$ is a **circular paraboloid**, a bowl with its lowest point at the origin. Side view (cross-section $x=0$; the cross-section $y=0$ looks the same):

```
                  ^ z
 **               |               **
  **              |              **
   **             |             **
    **            |            **
     **           |           **
      ***         |         ***
        **        |        **
         ***      |      ***
           ****   |   ****        y
--------------****O****------------->
                  |
```

Top view of the horizontal cross-sections $z=1$ and $z=4$ (circles of radius $1$ and $2$):

```
                  ^ y
                  |
                  |
           ***************
         ***      |      ***
       ***    *********    ***
       *     **   |   **     *    x
-------*----**----+----**----*------>
       *     **   |   **     *
       ***    *********    ***
         ***      |      ***
           ***************
                  |
                  |
                  |
```

$z=x^2-y^2$ is a **hyperbolic paraboloid**, a saddle. Side view with both cross-sections in one picture: the upward parabola is $y=0$ ($z=x^2$), the downward parabola is $x=0$ ($z=-y^2$), and they meet at the saddle point $(0,0,0)$:

```
 *                ^ z              *
 **               |               **
   **             |             **
    **            |            **
     ***          |          ***
       ***        |        ***
         ****     |     ****
            *************         x/y
------------******O******----------->
         ****     |     ****
       ***        |        ***
     ***          |          ***
    **            |            **
   **             |             **
 **               |               **
 *                |                *
```

The main difference is the sign: with $+y^2$ both parabolas open the same way (bowl); with $-y^2$ they open in opposite ways (saddle).