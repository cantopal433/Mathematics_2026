## Question

Analyze the domain, zeros, asymptotes, and monotonicity of

$$
f(x)=\frac{x+1}{x-2}.
$$

Finally, sketch a graph consistent with all the information obtained.

## Solution

**Domain.** The denominator must not vanish: $D_f=\mathbb R\setminus\{2\}$.

**Zeros and intercepts.** $f(x)=0$ when the numerator is zero and the denominator is not: $x+1=0$, so $x=-1$. The $y$-intercept is $f(0)=\frac{1}{-2}=-\frac12$.

**Vertical asymptote.** At $x=2$ the numerator equals $3\ne0$ while the denominator tends to $0$:

$$
\lim_{x\to2^-}\frac{x+1}{x-2}=-\infty,\qquad \lim_{x\to2^+}\frac{x+1}{x-2}=+\infty.
$$

So $x=2$ is a vertical asymptote.

**Horizontal asymptote.** Dividing by $x$:

$$
\lim_{x\to\pm\infty}\frac{x+1}{x-2}=\lim_{x\to\pm\infty}\frac{1+\frac1x}{1-\frac2x}=1,
$$

so $y=1$ is a horizontal asymptote on both sides.

**Monotonicity.** By the quotient rule:

$$
f'(x)=\frac{1\cdot(x-2)-(x+1)\cdot1}{(x-2)^2}=\frac{-3}{(x-2)^2}.
$$

The numerator is negative and the denominator is positive, so $f'(x)<0$ on the whole domain. The function is **decreasing on $(-\infty,2)$ and decreasing on $(2,\infty)$**, separately. It is not decreasing on the union: for example $f(0)=-\frac12<f(3)=4$. There are no extrema.

The function can also be written as $f(x)=1+\frac{3}{x-2}$, which shows that its graph is the hyperbola $y=\frac3x$ shifted by $2$ to the right and $1$ up.

**Sketch.**

```text
                  ^ y   .*
                  |     .x=2
                  |     . *
                  |     . **
                  |     .  **
                  |     .   ***   (5,2)
                  |     .     ***o********y=1
*******...................................*******
------*********o**o-----.----------------------->
        (-1,0)    *(0,-1/2)
                  | **  .
                  |  ** .
                  |   * .
                  |   **.
                  |    *.

Legend:
  *  graph of f(x) = (x+1)/(x-2), decreasing on each of the two intervals
  .  asymptotes: vertical x = 2 and horizontal y = 1
  o  zero (-1,0), y-intercept (0,-1/2), and the point (5,2)
```

## Verification

$f(-1)=0$, $f(0)=-\frac12$, $f(5)=\frac63=2$, and $f(1000)=\frac{1001}{998}\approx1.003$, close to the asymptote $y=1$. The left branch passes below $y=1$ and the right branch above it, as in the sketch.
