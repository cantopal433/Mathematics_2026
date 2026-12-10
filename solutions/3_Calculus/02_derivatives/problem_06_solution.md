## Question

For

$$
f(x)=x\sin x+\cos x
$$

compute the derivative and simplify the result. Then compute $f'(0)$ and interpret the direction of the tangent line at that point.

## Solution

**The derivative.** The first term $x\sin x$ is a product, so the product rule is needed; the second term uses $(\cos x)'=-\sin x$:

$$
f'(x)=(x)'\sin x+x(\sin x)'+(\cos x)'=1\cdot\sin x+x\cos x-\sin x.
$$

The terms $\sin x$ and $-\sin x$ cancel, so

$$
f'(x)=x\cos x.
$$

**Value at $0$.**

$$
f'(0)=0\cdot\cos0=0.
$$

**Interpretation.** The slope of the tangent line at $x=0$ is $0$, so the tangent is **horizontal**. The point of tangency is $(0,f(0))=(0,1)$, since $f(0)=0+\cos0=1$, and the tangent line is

$$
y=1.
$$

Near $0$, $\cos x>0$, so $f'(x)=x\cos x$ is negative for small $x<0$ and positive for small $x>0$. The function decreases before $0$ and increases after it, so $(0,1)$ is a local minimum.

## Verification

At $x=1$ the formula gives $f'(1)=\cos1\approx0.5403$, and the difference quotient with $h=10^{-6}$ gives $0.5403$. Near $0$: $f(0.01)\approx1.00005>1$ and $f(-0.01)\approx1.00005>1$, consistent with a horizontal tangent at a local minimum.
