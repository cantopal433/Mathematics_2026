## Question

For

$$
f(x)=e^{2x-3}+5^x
$$

compute the derivative. Explain why the factor $2$ appears in the first term and why $\ln5$ appears in the second.

## Solution

**First term: $e^{2x-3}$.** This is a composition with outer function $e^u$, whose derivative is $e^u$, and inner function $u=2x-3$, whose derivative is $2$. By the chain rule:

$$
\left(e^{2x-3}\right)'=e^{2x-3}\cdot2.
$$

**Second term: $5^x$.** For a base $a>0$, the derivative of $a^x$ is $a^x\ln a$. So

$$
\left(5^x\right)'=5^x\ln5.
$$

**The derivative.**

$$
f'(x)=2e^{2x-3}+5^x\ln5.
$$

**Why the factor $2$.** The exponent is $2x-3$, not $x$. When $x$ increases by a small amount, the exponent increases twice as much, so the exponential changes twice as fast. The factor $2$ is the derivative of the inner function.

**Why $\ln5$.** The natural exponential $e^x$ is the only exponential equal to its own derivative. Any other base can be written in terms of $e$:

$$
5^x=e^{x\ln5}.
$$

By the chain rule, the inner function $x\ln5$ has derivative $\ln5$, so $\left(5^x\right)'=e^{x\ln5}\cdot\ln5=5^x\ln5$. The factor $\ln5$ is the same kind of inner derivative as the factor $2$ in the first term.

## Verification

At $x=1$: $f'(1)=2e^{-1}+5\ln5\approx0.7358+8.0472=8.7829$. The difference quotient with $h=10^{-6}$ gives $8.7829$.
