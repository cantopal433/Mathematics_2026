## Question

For

$$
f(x)=(3x^2-2x+1)^5
$$

identify the inner and outer functions, compute their derivatives, and combine the result according to the chain rule. Explain the origin of the additional factor.

## Solution

**Layers.** The function is a power of a polynomial, so it is a composition $f(x)=g(h(x))$:

- inner function: $h(x)=3x^2-2x+1$, with derivative $h'(x)=6x-2$,
- outer function: $g(u)=u^5$, with derivative $g'(u)=5u^4$.

**Chain rule.**

$$
f'(x)=g'(h(x))\cdot h'(x)=5(3x^2-2x+1)^4\cdot(6x-2).
$$

Since $6x-2=2(3x-1)$, the result can be written as

$$
f'(x)=10(3x-1)(3x^2-2x+1)^4.
$$

**Origin of the additional factor.** The outer derivative $5u^4$ tells how fast $u^5$ changes with respect to its argument $u$. But the argument is not $x$ itself; it is $u=3x^2-2x+1$, which changes $6x-2$ times as fast as $x$. The rates multiply, so the factor $6x-2$ appears. Without it, the result would describe the rate of change with respect to $u$, not with respect to $x$.

## Verification

At $x=1$: $h(1)=2$ and $h'(1)=4$, so $f'(1)=5\cdot2^4\cdot4=320$. The difference quotient $\frac{f(1+h)-f(1-h)}{2h}$ with $h=10^{-6}$ gives $320.000$.
