## Question

Determine the type of object described by:

1. $4x^2+9y^2=36$,
2. $x^2-y^2=1$,
3. $x^2-4y=0$,
4. $x^2+y^2+1=0$.

In the last case, explain why there are no real points.

## Solution

**1. $4x^2+9y^2=36$.** Both variables are squared with positive coefficients. Dividing by $36$ gives

$$
\frac{x^2}{9}+\frac{y^2}{4}=1,
$$

which is an **ellipse** centered at the origin with semiaxes $3$ along the $x$-axis and $2$ along the $y$-axis.

**2. $x^2-y^2=1$.** Both variables are squared, but with opposite signs, and the right-hand side is $1$. This is a **hyperbola** with $a=b=1$, vertices $(\pm1,0)$ and asymptotes $y=\pm x$. Because $a=b$, the asymptotes are perpendicular; such a hyperbola is called rectangular.

**3. $x^2-4y=0$.** Only $x$ is squared, while $y$ appears in the first power. Solving for $y$:

$$
y=\frac{x^2}{4},
$$

which is a **parabola** with vertex $(0,0)$, axis of symmetry the $y$-axis, opening upward. In the form $x^2=4py$ we have $p=1$, so the focus is $(0,1)$.

**4. $x^2+y^2+1=0$.** Rewriting gives $x^2+y^2=-1$. The equation looks like a circle, but the "radius squared" is negative. **There are no real points**: for all real $x$ and $y$, the squares satisfy $x^2\ge0$ and $y^2\ge0$, so

$$
x^2+y^2+1\ge1>0,
$$

and the left-hand side can never equal $0$. The set described by the equation is empty (sometimes called an imaginary circle).

## Verification

Sample points: $(3,0)$ gives $36+0=36$ in the first equation; $(1,0)$ gives $1-0=1$ in the second; $(2,1)$ gives $4-4=0$ in the third. In the fourth case, even the smallest possible value, at $(0,0)$, is $0+0+1=1\ne0$.
