## Question

For

$$
f(x)=(x^2+1)^3e^x
$$

compute the derivative. Before calculating, write down a plan: which rule applies to the whole expression and which rule applies to one of its factors. Finally, organize the result by factoring out common factors.

## Solution

**Plan.** The whole expression is a **product** of two factors,

$$
u(x)=(x^2+1)^3,\qquad v(x)=e^x,
$$

so the product rule $(uv)'=u'v+uv'$ applies to the whole function. The factor $u$ is itself a **composition** (a power of a polynomial), so its derivative needs the chain rule.

**Derivative of $u$ (chain rule).** Outer function $w^3$, inner function $w=x^2+1$:

$$
u'(x)=3(x^2+1)^2\cdot2x=6x(x^2+1)^2.
$$

**Derivative of $v$.** $v'(x)=e^x$.

**Product rule.**

$$
f'(x)=6x(x^2+1)^2e^x+(x^2+1)^3e^x.
$$

**Factoring out common factors.** Both terms contain $(x^2+1)^2$ and $e^x$:

$$
f'(x)=(x^2+1)^2e^x\left[6x+(x^2+1)\right]=(x^2+1)^2(x^2+6x+1)e^x.
$$

In this form the sign of $f'$ is easy to read: $(x^2+1)^2>0$ and $e^x>0$, so the sign is determined by $x^2+6x+1$.

## Verification

At $x=0$ the formula gives $f'(0)=1\cdot1\cdot1=1$. At $x=1$ it gives $4\cdot8\cdot e\approx86.985$, and the difference quotient with $h=10^{-6}$ gives $86.985$.
