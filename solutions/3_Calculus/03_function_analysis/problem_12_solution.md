## Question

Analyze

$$f(x)=|x^2-4|.$$

1. First sketch $x^2-4$.
2. Explain the effect of the absolute value and sketch $f$.
3. Indicate the points where the derivative does not exist and justify the reason geometrically.

## Solution

**1. The graph of $x^2-4$.** It is a parabola with vertex $(0,-4)$ and zeros $x=\pm2$.

```
   *                          ^ y                        *
   **                         |                         **
    **                        |                        **
     **                       |                       **
      *                       |                       *
      **                      |                      **
       **                     |                     **
        **                    |                    **
         **                   |                   **
          **                  |                  **
       (-2,0)                 |                 (2,0)
------------*O*---------------+---------------*O*----------->
              **              |              **             x
               **             |             **
                ***           |           ***
                  ***         |         ***
                    ***       |       ***
                      ****    |    ****
                         *****O*****
                              | min (0,-4)
                              |
```

**2. Effect of the absolute value.** The absolute value keeps the parts where $x^2-4\ge0$ (that is $|x|\ge2$) and reflects the part below the $x$-axis ($|x|<2$) upward:

$$f(x)=\begin{cases}x^2-4,&|x|\ge2,\\ 4-x^2,&|x|<2.\end{cases}$$

The function is never negative. It has local maximum $f(0)=4$ and minimum value $0$ at $x=\pm2$. It is decreasing on $(-\infty,-2)$, increasing on $(-2,0)$, decreasing on $(0,2)$ and increasing on $(2,\infty)$.

```
**                            ^ y                          **
 *                            |                            *
 **                           |                           **
  **                          |                          **
   *                          |                          *
   **                         |                         **
    **                        |                        **
     *                        | max (0,4)              *
     **                   ****O****                   **
      **               ****   |   ****               **
       **           ****      |      ****           **
        **         **         |         **         **
         *       ***          |          ***       *
         **     **            |            **     **
          **   **             |             **   **
           *****              |              *****
------------*O----------------+----------------O*----------->
 corner (-2,0)                |                corner (2,0) x
                              |
```

**3. Where the derivative does not exist.** For $|x|>2$ we have $f'(x)=2x$ and for $|x|<2$ we have $f'(x)=-2x$. At $x=2$ the left derivative is $-4$ and the right derivative is $4$; at $x=-2$ the left derivative is $-4$ and the right derivative is $4$ as well. The one-sided derivatives are different, so $f'(2)$ and $f'(-2)$ **do not exist**. Geometrically, the parabola crosses the $x$-axis with a non-zero slope, and reflecting the lower part turns the smooth crossing into a sharp corner (a "V" shape). A sharp corner has no single tangent line. At $x=0$ the derivative exists and equals $0$.