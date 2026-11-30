## Question

Compare $x^2+y^2-z^2=1$ and $x^2+y^2-z^2=-1$.

1. For several values $z=c$, check whether the cross-section exists and what its radius is.
2. Describe qualitatively the difference between the surfaces.
3. Make sketches.

## Solution

**1. Cross-sections of $x^2+y^2-z^2=1$.** For $z=c$ we get $x^2+y^2=1+c^2$. This is positive for every $c$, so a circle always exists:

$$c=0:\ r=1,\qquad c=\pm1:\ r=\sqrt2,\qquad c=\pm2:\ r=\sqrt5.$$

**1. Cross-sections of $x^2+y^2-z^2=-1$.** For $z=c$ we get $x^2+y^2=c^2-1$. This requires $c^2\ge1$:

$$c=0:\ \text{no points},\qquad c=\pm1:\ \text{a single point},\qquad c=\pm2:\ r=\sqrt3.$$

For $|c|<1$ there are no points at all.

**2. Difference.** The first surface is a **hyperboloid of one sheet**: one connected surface with a "waist" of radius $1$ at $z=0$ that widens upward and downward. The second is a **hyperboloid of two sheets**: two separate bowls, one above $z=1$ and one below $z=-1$, with an empty gap between them.

**3. Sketches.** Both drawings are side views in the plane $y=0$ (the full surface is this picture rotated around the $z$-axis). `O` marks the points $(\pm1,0)$ and $(0,\pm1)$.

One sheet, $x^2-z^2=1$: the surface has a waist at $z=0$ and widens up and down.

```
    **              ^ z            **
     ***            |            ***
       ***          |          ***
         ***        |        ***
           ***      |      ***
             **     |     **
              **    |    **           x
---------------O----+----O-------------->
              **    |    **
             **     |     **
           ***      |      ***
         ***        |        ***
       ***          |          ***
     ***            |            ***
    **              |              **
```

Two sheets, $z^2-x^2=1$: two separate pieces, with the gap $|z|<1$ empty.

```
                    ^ z
     ***            |            ***
       ***          |          ***
         ***        |        ***
            ***     |     ***
              ***** | *****
                  **O**
                    |                 x
--------------------+------------------->
                    |
                  **O**
              ***** | *****
            ***     |     ***
         ***        |        ***
       ***          |          ***
     ***            |            ***
                    |
```