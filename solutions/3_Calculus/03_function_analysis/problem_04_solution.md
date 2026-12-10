## Question

Analyze

$$
f(x)=\frac1{x^2-1}.
$$

Determine the domain, asymptotes, sign, and monotonicity on the intervals of the domain. Explain why each interval must be analyzed separately.

## Solution

**Domain.** $x^2-1=(x-1)(x+1)\ne0$, so

$$
D_f=(-\infty,-1)\cup(-1,1)\cup(1,\infty).
$$

**Asymptotes.** The lines $x=-1$ and $x=1$ are vertical asymptotes, because the numerator equals $1$ while the denominator tends to $0$. The one-sided limits are

$$
\lim_{x\to-1^-}f=+\infty,\quad \lim_{x\to-1^+}f=-\infty,\quad \lim_{x\to1^-}f=-\infty,\quad \lim_{x\to1^+}f=+\infty.
$$

The line $y=0$ is a horizontal asymptote, since $\lim_{x\to\pm\infty}\frac1{x^2-1}=0$.

**Sign.** The numerator is positive, so the sign of $f$ is the sign of $x^2-1$:

- $f(x)>0$ for $|x|>1$, that is on $(-\infty,-1)$ and $(1,\infty)$,
- $f(x)<0$ for $|x|<1$, that is on $(-1,1)$.

The function has no zeros. It is even, $f(-x)=f(x)$, so its graph is symmetric about the $y$-axis.

**Monotonicity.** By the chain rule:

$$
f'(x)=-\frac{2x}{(x^2-1)^2}.
$$

The denominator is positive on the domain, so the sign of $f'$ is the sign of $-2x$:

| interval | $(-\infty,-1)$ | $(-1,0)$ | $(0,1)$ | $(1,\infty)$ |
|---|---|---|---|---|
| sign of $f'$ | $+$ | $+$ | $-$ | $-$ |
| $f$ | increasing | increasing | decreasing | decreasing |

At $x=0$ the derivative changes from $+$ to $-$ inside the interval $(-1,1)$, so there is a local maximum $f(0)=-1$ there.

**Why each interval must be analyzed separately.** The function is not defined at $x=\pm1$, and near these points it jumps between $+\infty$ and $-\infty$. Monotonicity is a property on an interval where the function is defined, and the sign of the derivative only describes the function within such an interval. Although $f'>0$ on both $(-\infty,-1)$ and $(-1,0)$, the function is not increasing on their union: $f(-2)=\frac13$ is larger than $f(-\frac12)=-\frac43$, even though $-2<-\frac12$.

## Verification

$f(-2)=f(2)=\frac13>0$, $f(\frac12)=-\frac43<0$, and $f(0)=-1$ is larger than the neighboring values $f(\pm\frac12)=-\frac43$, confirming the local maximum on $(-1,1)$.
