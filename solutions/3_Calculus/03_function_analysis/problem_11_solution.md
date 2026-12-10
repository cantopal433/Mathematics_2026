## Question

For

$$
f_a(x)=x^3-3ax
$$

depending on $a$, determine the number of critical points and their character. Separate the parameter cases and justify why the structure of the graph changes.

## Solution

**Derivative.**

$$
f_a'(x)=3x^2-3a=3(x^2-a).
$$

The critical points are the solutions of $x^2=a$. Their number depends on the sign of $a$, so three cases are separated.

**Case $a>0$: two critical points.** The equation $x^2=a$ has two solutions, $x=-\sqrt a$ and $x=\sqrt a$. The derivative $3(x^2-a)$ is an upward parabola in $x$, so

- $f_a'(x)>0$ for $x<-\sqrt a$ and for $x>\sqrt a$: $f_a$ is increasing there,
- $f_a'(x)<0$ for $-\sqrt a<x<\sqrt a$: $f_a$ is decreasing there.

At $x=-\sqrt a$ the sign changes from $+$ to $-$, so there is a **local maximum**; at $x=\sqrt a$ it changes from $-$ to $+$, so there is a **local minimum**. The values are

$$
f_a(-\sqrt a)=-a\sqrt a+3a\sqrt a=2a\sqrt a,\qquad f_a(\sqrt a)=a\sqrt a-3a\sqrt a=-2a\sqrt a.
$$

The second derivative $f_a''(x)=6x$ confirms this: $f_a''(-\sqrt a)<0$ and $f_a''(\sqrt a)>0$.

**Case $a=0$: one critical point, no extremum.** Then $f_0(x)=x^3$ and $f_0'(x)=3x^2$. The only critical point is $x=0$. The derivative is positive on both sides of $0$, so its sign does **not** change, and $x=0$ is not an extremum. The function is increasing on all of $\mathbb R$; at the origin it has a horizontal tangent and an inflection point.

**Case $a<0$: no critical points.** Then $x^2-a=x^2+|a|>0$ for all $x$, so $f_a'(x)>0$ everywhere. There are no critical points, and the function is strictly increasing on $\mathbb R$.

**Why the structure of the graph changes.** For $a>0$ the graph has a "hump" (local maximum) followed by a "dip" (local minimum), located at $x=\mp\sqrt a$ with heights $\pm2a\sqrt a$. As $a$ decreases towards $0$, the two critical points move towards each other and the heights shrink to $0$. At $a=0$ the maximum and the minimum merge into a single critical point at the origin, which is only a flat inflection point. For $a<0$ the derivative never vanishes, so the graph rises everywhere without any flat point. The parameter $a$ controls whether the equation $f_a'(x)=0$ has two, one, or no real solutions.

| $a$ | critical points | character |
|---|---|---|
| $a>0$ | $x=-\sqrt a$, $x=\sqrt a$ | local maximum, local minimum |
| $a=0$ | $x=0$ | no extremum (inflection point) |
| $a<0$ | none | strictly increasing |

## Verification

For $a=1$: $f_1(x)=x^3-3x$ has $f_1(-1)=2$ and $f_1(1)=-2$, matching $\pm2a\sqrt a=\pm2$. For $a=4$: $f_4(-2)=-8+24=16$ and $f_4(2)=-16$, matching $\pm2\cdot4\cdot2=\pm16$. For $a=-1$: $f'_{-1}(x)=3x^2+3\ge3>0$, with no zeros.
