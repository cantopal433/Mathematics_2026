## Question

For

$$
f(x)=\ln(x^2+1)
$$

compute the derivative. Then determine the sign of $f'(x)$ for $x<0$, $x=0$, and $x>0$, and describe qualitatively how the function behaves around zero.

## Solution

**The derivative.** The function is a composition: outer function $\ln u$ with derivative $\frac1u$, inner function $u=x^2+1$ with derivative $2x$. Since $x^2+1>0$ for every $x$, the function is defined on all of $\mathbb R$. By the chain rule:

$$
f'(x)=\frac1{x^2+1}\cdot2x=\frac{2x}{x^2+1}.
$$

**Sign of $f'$.** The denominator $x^2+1$ is always positive, so the sign of $f'(x)$ is the sign of the numerator $2x$:

- for $x<0$: $f'(x)<0$, the function is decreasing,
- for $x=0$: $f'(0)=0$, the tangent line is horizontal,
- for $x>0$: $f'(x)>0$, the function is increasing.

**Behavior around zero.** The function decreases up to $x=0$ and increases after it, so it has a minimum at $x=0$ with value $f(0)=\ln1=0$. Since $x^2+1\ge1$, the function is never negative, and the minimum is global. The graph is symmetric about the $y$-axis, because $f(-x)=f(x)$, and it has the shape of a valley with its lowest point at the origin.

## Verification

At $x=2$: $f'(2)=\frac{4}{5}=0.8$, and the difference quotient with $h=10^{-6}$ gives $0.8$. Values around $0$: $f(-1)=f(1)=\ln2\approx0.693>0=f(0)$, consistent with a minimum at $0$.
