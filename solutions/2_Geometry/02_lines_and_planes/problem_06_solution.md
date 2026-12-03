## Question

Given

$$
\Pi_1:x+y+z=1,\qquad \Pi_2:x-y=2.
$$

First use the normal vectors to decide whether the planes are parallel. If not, compute the angle between them and explain why the normal vectors alone are enough for this calculation.

## Solution

The coefficients of $x,y,z$ in the equation of a plane form its normal vector:

$$
n_1=(1,1,1),\qquad n_2=(1,-1,0).
$$

**Parallel or not?** Two planes are parallel exactly when their normal vectors are parallel. The vectors $n_1$ and $n_2$ are not proportional, since the third coordinate of $n_2$ is $0$ while that of $n_1$ is $1$. So the planes are not parallel and they intersect along a line.

**Angle.** The angle $\varphi$ between the planes is computed from

$$
\cos\varphi=\frac{|n_1\cdot n_2|}{\|n_1\|\,\|n_2\|}.
$$

Here

$$
n_1\cdot n_2=1\cdot1+1\cdot(-1)+1\cdot0=0,
$$

so $\cos\varphi=0$ and

$$
\varphi=90^\circ.
$$

The planes are perpendicular.

**Why the normal vectors are enough.** Each normal vector is perpendicular to its plane, so it describes exactly how that plane is tilted in space. Turning one plane into the other turns its normal vector by the same angle. Therefore the angle between the planes equals the angle between their normal vectors, or its supplement; the absolute value in the formula selects the acute angle. The constants on the right-hand sides ($1$ and $2$) only shift the planes parallel to themselves and do not affect the angle.

## Verification

Perpendicular planes contain each other's normal directions. The vector $n_2=(1,-1,0)$ should be parallel to $\Pi_1$, and indeed $n_1\cdot n_2=0$. For example, the points $(1,0,0)$ and $(2,-1,0)$ both lie in $\Pi_1$ and differ by exactly $n_2$.
