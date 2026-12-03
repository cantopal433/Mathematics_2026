## Question

Find a parametric equation of the line that is the intersection of

$$
x+y+z=3,\qquad x-y+z=1.
$$

Find its direction vector in two ways: from the system of equations and from the cross product of the normal vectors. Compare the results.

## Solution

**Method 1: from the system of equations.** The points of the intersection line satisfy both equations:

$$
\begin{cases}
x+y+z=3, \\
x-y+z=1.
\end{cases}
$$

Subtracting the second equation from the first eliminates $x$ and $z$:

$$
2y=2\quad\Longrightarrow\quad y=1.
$$

Substituting $y=1$ into the first equation gives $x+z=2$. Two equations in three unknowns leave one free variable; let $z=t$. Then $x=2-t$, and the line is

$$
(x,y,z)=(2-t,\ 1,\ t)=(2,1,0)+t\,(-1,0,1),\qquad t\in\mathbb R.
$$

The direction vector obtained from the system is $v=(-1,0,1)$.

**Method 2: from the cross product.** The intersection line lies in both planes, so its direction is perpendicular to both normal vectors $n_1=(1,1,1)$ and $n_2=(1,-1,1)$. Their cross product has exactly this property:

$$
n_1\times n_2=(1\cdot1-1\cdot(-1),\ 1\cdot1-1\cdot1,\ 1\cdot(-1)-1\cdot1)=(2,0,-2).
$$

**Comparison.** The two direction vectors are parallel:

$$
(2,0,-2)=-2\cdot(-1,0,1).
$$

A direction vector is determined only up to a nonzero multiple, so both methods describe the same line direction.

## Verification

The point $(2,1,0)$ satisfies both equations: $2+1+0=3$ and $2-1+0=1$. A general point $(2-t,1,t)$ gives $(2-t)+1+t=3$ and $(2-t)-1+t=1$ for every $t$, so the whole line lies in both planes.
