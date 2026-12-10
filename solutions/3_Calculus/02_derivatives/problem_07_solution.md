## Question

For

$$
f(x)=\sin(x^2+1)
$$

compute the derivative. Explicitly identify the outer function, the inner function, and the derivative of the inner function. Finally, determine the sign of $f'(0)$.

## Solution

**Layers.** The function is a composition $f(x)=g(h(x))$:

- outer function: $g(u)=\sin u$, with derivative $g'(u)=\cos u$,
- inner function: $h(x)=x^2+1$,
- derivative of the inner function: $h'(x)=2x$.

**Chain rule.**

$$
f'(x)=\cos(x^2+1)\cdot2x=2x\cos(x^2+1).
$$

The cosine keeps the inner function $x^2+1$ as its argument; only the outer function is differentiated, and then the result is multiplied by the derivative of the inner function.

**Sign of $f'(0)$.**

$$
f'(0)=2\cdot0\cdot\cos1=0.
$$

The value is neither positive nor negative: the tangent line at $x=0$ is horizontal. This comes from the factor $2x$, the derivative of the inner function, which vanishes at $0$. The function is even, $f(-x)=f(x)$, so its graph is symmetric about the $y$-axis, which also forces a horizontal tangent at $x=0$.

## Verification

At $x=1$ the formula gives $f'(1)=2\cos2\approx-0.8323$, and the difference quotient with $h=10^{-6}$ gives $-0.8323$. At $x=0$: $f(0.001)-f(-0.001)=0$ by symmetry, so the symmetric difference quotient is exactly $0$.
