## Question

Analyze the monotonicity and extrema of

$$
f(x)=x^3-3x^2+2.
$$

Sketch the graph based on the results and mark the critical points.

## Solution

**Domain and limits.** The function is a polynomial, defined on $\mathbb R$. The leading term $x^3$ dominates for large $|x|$, so

$$
\lim_{x\to-\infty}f(x)=-\infty,\qquad \lim_{x\to\infty}f(x)=+\infty.
$$

**Derivative and critical points.**

$$
f'(x)=3x^2-6x=3x(x-2).
$$

The derivative vanishes at $x=0$ and $x=2$; these are the critical points.

**Sign of $f'$ and monotonicity.**

| interval | $(-\infty,0)$ | $(0,2)$ | $(2,\infty)$ |
|---|---|---|---|
| sign of $3x$ | $-$ | $+$ | $+$ |
| sign of $x-2$ | $-$ | $-$ | $+$ |
| sign of $f'(x)$ | $+$ | $-$ | $+$ |
| $f$ | increasing | decreasing | increasing |

**Extrema.**

- At $x=0$ the derivative changes from $+$ to $-$, so there is a **local maximum** $f(0)=2$.
- At $x=2$ the derivative changes from $-$ to $+$, so there is a **local minimum** $f(2)=8-12+2=-2$.

Because of the limits at $\pm\infty$, neither extremum is global.

**Additional points for the sketch.** Since $f(1)=0$, the polynomial factors as

$$
x^3-3x^2+2=(x-1)(x^2-2x-2),
$$

so the zeros are $x=1$ and $x=1\pm\sqrt3$, about $-0.73$ and $2.73$. The second derivative $f''(x)=6x-6$ changes sign at $x=1$, so $(1,0)$ is also the inflection point, exactly halfway between the two critical points.

**Sketch.**

```text
               ^ y                *
               | (0,2) local max **
               M                 *
             *****               *
            ** | **             **
            *  |  **            *
           **  |   **           *
  1-sqrt3  *   |    **         **            x
----------*o---+-----I*--------o------------->
          *    |      **      **1+sqrt3
          *    |       **     *
         **    |        **   **
         *     |         **m**
         *     |             (2,-2) local min
        **     |
        *      |

Legend:
  M  local maximum (0,2);  m  local minimum (2,-2)
  I  (1,0): zero and inflection point;  o  the other zeros x = 1 - sqrt3 and x = 1 + sqrt3
  f increases on (-inf,0], decreases on [0,2], increases on [2,inf)
```

## Verification

The critical values satisfy $f'(0)=0$ and $f'(2)=12-12=0$. Sample values confirm the monotonicity: $f(-1)=-2<f(0)=2$, then $f(1)=0$ and $f(2)=-2$ are decreasing, and $f(3)=2>f(2)$.
