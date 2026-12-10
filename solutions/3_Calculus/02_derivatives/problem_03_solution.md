## Question

For

$$
f(x)=(x^2+1)e^x
$$

compute the derivative. Then compare the correct result with the incorrect idea

$$
f'(x)\stackrel{?}{=}(2x)e^x
$$

and explain which term is missing.

## Solution

**Why the product rule.** The function is a product of two factors that both depend on $x$:

$$
u(x)=x^2+1,\qquad v(x)=e^x,
$$

with $u'(x)=2x$ and $v'(x)=e^x$. The derivative of a product is not the product of the derivatives; the product rule is

$$
(uv)'=u'v+uv'.
$$

**The derivative.**

$$
f'(x)=2x\cdot e^x+(x^2+1)\cdot e^x=(x^2+2x+1)e^x=(x+1)^2e^x.
$$

**Comparison with the incorrect idea.** The proposal $f'(x)=(2x)e^x$ contains only the first term $u'v$: it differentiates the factor $x^2+1$ but treats $e^x$ as if it were a constant. The missing term is

$$
uv'=(x^2+1)e^x,
$$

which describes how the product changes because the second factor $e^x$ also changes. Both factors vary with $x$, so both contributions must be included.

## Verification

At $x=0$ the correct formula gives $f'(0)=1\cdot e^0=1$, while the incorrect one gives $0$. The difference quotient $\frac{f(h)-f(-h)}{2h}$ with $h=10^{-6}$ gives $1.000$, confirming the correct result. At $x=0.5$ the formula gives $(1.5)^2e^{0.5}\approx3.7096$, and the difference quotient gives the same value.
