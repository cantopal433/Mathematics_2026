## Question

Investigate the behavior at $x=0$ of

$$
f(x)=
\begin{cases}
x^2,&x\ge0, \\
ax,&x<0.
\end{cases}
$$

For which values of $a$ is the function continuous? For which values do the one-sided derivatives exist and agree? For which value of $a$ is the function differentiable? Explain why continuity alone is not sufficient.

## Solution

**Continuity at $0$.** The function value is given by the first formula, since $x\ge0$ includes $0$:

$$
f(0)=0^2=0.
$$

The one-sided limits are

$$
\lim_{x\to0^+}x^2=0,\qquad \lim_{x\to0^-}ax=0.
$$

Both are $0$ for **every** $a$, so the function is continuous at $0$ for all values of $a$.

**One-sided derivatives.** They are computed from the definition, using $f(0)=0$.

Right-hand derivative ($h>0$, first formula):

$$
f'_{+}(0)=\lim_{h\to0^+}\frac{h^2-0}h=\lim_{h\to0^+}h=0.
$$

Left-hand derivative ($h<0$, second formula):

$$
f'_{-}(0)=\lim_{h\to0^-}\frac{ah-0}h=a.
$$

Both one-sided derivatives exist for every $a$; they agree exactly when $a=0$.

**Differentiability.** A function is differentiable at a point when the two one-sided derivatives exist and are equal. So $f$ is differentiable at $0$ only for

$$
a=0,
$$

and then $f'(0)=0$.

**Why continuity alone is not sufficient.** Continuity only requires the two pieces to meet at the same point, so that the graph has no jump. Differentiability requires more: the two pieces must also meet with the same slope, so that the graph has no corner. For example, for $a=1$ the graph consists of the line $y=x$ on the left, with slope $1$, and the parabola $y=x^2$ on the right, with slope $0$ at the origin. The pieces join without a gap, but at an angle, so there is no single tangent line at the origin.

## Verification

For $a=1$ and $h=0.01$: the right difference quotient is $\frac{0.0001}{0.01}=0.01$, close to $0$, while the left one is $\frac{-0.01}{-0.01}=1$. The two values do not approach the same number. For $a=0$ both quotients, $0.01$ and $0$, approach $0$.
