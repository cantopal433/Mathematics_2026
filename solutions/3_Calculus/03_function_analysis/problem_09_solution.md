## Question

Analyze the asymptotes of

$$
f(x)=\frac{x^2+1}{x-1}.
$$

Perform polynomial division and explain why the remainder term vanishes for large $|x|$.

## Solution

**Domain.** The denominator vanishes at $x=1$, so $D_f=\mathbb R\setminus\{1\}$.

**Polynomial division.** Dividing $x^2+1$ by $x-1$:

$$
x^2+1=(x-1)(x+1)+2,
$$

since $(x-1)(x+1)=x^2-1$ and the remainder is $x^2+1-(x^2-1)=2$. Therefore, for $x\ne1$,

$$
f(x)=x+1+\frac{2}{x-1}.
$$

**Vertical asymptote.** At $x=1$ the numerator equals $2\ne0$ and the denominator tends to $0$:

$$
\lim_{x\to1^-}f(x)=-\infty,\qquad \lim_{x\to1^+}f(x)=+\infty.
$$

So the line $x=1$ is a vertical asymptote.

**No horizontal asymptote.** The numerator has a higher degree than the denominator, so $f(x)\to-\infty$ as $x\to-\infty$ and $f(x)\to+\infty$ as $x\to+\infty$. The function does not approach a constant.

**Oblique asymptote.** From the division,

$$
f(x)-(x+1)=\frac{2}{x-1}.
$$

**Why the remainder term vanishes for large $|x|$.** The numerator of $\frac{2}{x-1}$ is the fixed number $2$, while the denominator $x-1$ grows without bound in absolute value as $x\to\pm\infty$. A fixed number divided by an arbitrarily large number tends to $0$:

$$
\lim_{x\to\pm\infty}\frac{2}{x-1}=0.
$$

So the vertical distance between the graph and the line $y=x+1$ tends to $0$ on both sides, and the line

$$
y=x+1
$$

is an oblique asymptote for both $x\to+\infty$ and $x\to-\infty$. The quotient $x+1$ of the division gives the asymptote, and the remainder describes how the graph approaches it. For $x>1$ the remainder term is positive, so the graph lies above the asymptote; for $x<1$ it is negative, so the graph lies below it.

**Summary of asymptotes.** Vertical: $x=1$. Oblique: $y=x+1$, as $x\to\pm\infty$. No horizontal asymptote.

## Verification

The division is checked by multiplying back: $(x-1)(x+1)+2=x^2-1+2=x^2+1$.

The distance from the asymptote at some points:

| $x$ | $11$ | $101$ | $-9$ |
|---|---|---|---|
| $f(x)$ | $12.2$ | $102.02$ | $-8.2$ |
| $x+1$ | $12$ | $102$ | $-8$ |
| $f(x)-(x+1)$ | $0.2$ | $0.02$ | $-0.2$ |

The differences equal $\frac{2}{x-1}$ and shrink as $|x|$ grows, positive on the right and negative on the left.
