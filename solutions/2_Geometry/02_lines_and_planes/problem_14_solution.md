## Question

From the point $P=(0,0,1)$, two lines are drawn with direction vectors

$$
v_1=(2,1,-1),\qquad v_2=(2,1,0).
$$

For each line, analyze its position relative to the plane $z=0$.

For the line that intersects the plane, find the intersection point. For the other line, explain how you can recognize parallelism without solving an equation.

## Solution

The plane $z=0$ has normal vector $n=(0,0,1)$. The point $P=(0,0,1)$ does not lie in the plane, because its $z$-coordinate is $1\ne0$.

**Line 1, direction $v_1=(2,1,-1)$.**

$$
n\cdot v_1=0\cdot2+0\cdot1+1\cdot(-1)=-1\ne0,
$$

so the line is not parallel to the plane and meets it in exactly one point. The line is $(2t,\ t,\ 1-t)$, and the condition $z=0$ gives $1-t=0$, so $t=1$. The intersection point is

$$
(2,\ 1,\ 0).
$$

**Line 2, direction $v_2=(2,1,0)$.**

$$
n\cdot v_2=0\cdot2+0\cdot1+1\cdot0=0,
$$

so the direction of the line is perpendicular to the normal vector, and the line is parallel to the plane. Since its starting point $P$ is not in the plane, the line has no common points with the plane.

**Recognizing parallelism without solving.** It is enough to look at the direction vector: its $z$-coordinate is $0$, so moving along the line never changes the height $z$. Every point of the line has $z=1$, and therefore it can never reach the plane $z=0$. In terms of vectors, this is exactly the condition $n\cdot v_2=0$ together with $P$ not in the plane.

## Verification

For line 1, the point $(2,1,0)$ has $z=0$, and it is obtained for $t=1$: $(0,0,1)+1\cdot(2,1,-1)=(2,1,0)$.

For line 2, a general point is $(2t,\ t,\ 1)$; its $z$-coordinate is $1$ for every $t$, so the equation $z=0$ has no solution.
