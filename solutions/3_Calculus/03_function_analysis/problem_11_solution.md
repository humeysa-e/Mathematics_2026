## Question

For

$$f_a(x)=x^3-3ax$$

1. Depending on $a$, determine the number of critical points and their character, separating the cases of the parameter.
2. Justify why the structure of the graph changes.

## Solution

**1. Critical points.**

$$f_a'(x)=3x^2-3a=3(x^2-a).$$

- **Case $a<0$:** $x^2-a>0$ for every $x$, so $f_a'>0$ and there are **no critical points**. The function is strictly increasing and has no extrema.
- **Case $a=0$:** $f_0(x)=x^3$ and $f_0'(x)=3x^2$, so there is **one critical point**, $x=0$. But $f_0'\ge0$ does not change sign, so it is **not an extremum**; the function is still increasing (horizontal tangent at the origin).
- **Case $a>0$:** $f_a'(x)=0$ at $x=\pm\sqrt a$, so there are **two critical points**. $f_a'>0$ for $|x|>\sqrt a$ and $f_a'<0$ for $|x|<\sqrt a$. So $x=-\sqrt a$ is a **local maximum** with $f_a(-\sqrt a)=2a\sqrt a$, and $x=\sqrt a$ is a **local minimum** with $f_a(\sqrt a)=-2a\sqrt a$.

**2. Why the structure changes.** The number of critical points equals the number of solutions of $x^2=a$, which depends on the sign of $a$: none for $a<0$, one (double) for $a=0$, two for $a>0$. For $a>0$ the graph has a "hill" and a "valley" (an S-shape), which become closer as $a\to0$ and merge into one flat point at $a=0$; for $a<0$ they have disappeared and the graph just rises.