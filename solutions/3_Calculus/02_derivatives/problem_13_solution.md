## Question

For

$$f(x)=e^{\sin(x^2)}$$

1. Write the layers $x\longrightarrow x^2\longrightarrow\sin(x^2)\longrightarrow e^{\sin(x^2)}$.
2. Compute the derivative.
3. Explain why differentiation moves through the layers in the reverse order.

## Solution

**1. Layers.**

$$h(x)=x^2,\qquad g(u)=\sin u,\qquad k(v)=e^v,\qquad f(x)=k\big(g(h(x))\big).$$

**2. Derivative.** The chain rule multiplies the derivatives of all layers, each evaluated at what is inside it:

$$f'(x)=e^{\sin(x^2)}\cdot\cos(x^2)\cdot2x.$$

**3. Why the reverse order.** In the function, $x$ is first squared, then the sine is taken, and the exponential is applied last. The derivative starts from the outermost layer, the one applied last: first we differentiate $e^{(\cdot)}$ and keep everything inside unchanged, then we differentiate $\sin(\cdot)$ and keep $x^2$ unchanged, and at the end we differentiate $x^2$. It is like peeling an onion: we can only reach the inner layers after removing the outer ones.