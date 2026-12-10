## Question

For

$$
f(x)=\frac{x^2+1}{x-1}
$$

determine the domain, compute the derivative, simplify the result, and explain why the restriction $x\neq1$ remains important.

## Solution

**Domain.** The denominator must not be zero:

$$
x-1\ne0\quad\Longrightarrow\quad D_f=\mathbb R\setminus\{1\}.
$$

**The derivative.** The function is a quotient $\frac uv$ with $u=x^2+1$, $u'=2x$, $v=x-1$, $v'=1$. The quotient rule gives

$$
f'(x)=\frac{u'v-uv'}{v^2}=\frac{2x(x-1)-(x^2+1)\cdot1}{(x-1)^2}.
$$

**Simplifying the numerator.**

$$
2x^2-2x-x^2-1=x^2-2x-1,
$$

so

$$
f'(x)=\frac{x^2-2x-1}{(x-1)^2},\qquad x\ne1.
$$

**Why the restriction $x\ne1$ remains important.**

- The function itself is not defined at $x=1$, so there is no point of the graph at which a tangent could exist; a derivative can only exist at points of the domain.
- The formula for $f'$ also has $(x-1)^2$ in the denominator, so it is undefined at $x=1$ as well. The simplification did not remove this factor.
- Near $x=1$ the graph has a vertical asymptote, and the function changes from $-\infty$ to $+\infty$. Any statement about monotonicity must therefore be made separately on $(-\infty,1)$ and $(1,\infty)$.

The numerator $x^2-2x-1$ vanishes at $x=1\pm\sqrt2$, which are the critical points, both different from $1$.

## Verification

At $x=2$: $f'(2)=\frac{4-4-1}{1}=-1$, and at $x=0$: $f'(0)=\frac{-1}{1}=-1$. Difference quotients with $h=10^{-6}$ give $-1.000$ at both points.
