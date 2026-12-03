## Question

Compute:

1. the distance from $P=(2,3)$ to the line $3x+4y-10=0$,
2. the distance from $Q=(2,-1,3)$ to the plane $2x-2y+z-4=0$.

Compare the two formulas and explain their common connection with the normal direction.

## Solution

**1. Point to line in the plane.** For the line $ax+by+c=0$ and the point $(x_0,y_0)$,

$$
\mathrm{dist}=\frac{|ax_0+by_0+c|}{\sqrt{a^2+b^2}}.
$$

With $a=3$, $b=4$, $c=-10$ and $P=(2,3)$:

$$
\mathrm{dist}(P,\ell)=\frac{|3\cdot2+4\cdot3-10|}{\sqrt{9+16}}=\frac{|8|}{5}=\frac85.
$$

**2. Point to plane in space.** For the plane $ax+by+cz+d=0$ and the point $(x_0,y_0,z_0)$,

$$
\mathrm{dist}=\frac{|ax_0+by_0+cz_0+d|}{\sqrt{a^2+b^2+c^2}}.
$$

With $(a,b,c)=(2,-2,1)$, $d=-4$ and $Q=(2,-1,3)$:

$$
\mathrm{dist}(Q,\Pi)=\frac{|2\cdot2-2\cdot(-1)+3-4|}{\sqrt{4+4+1}}=\frac{|5|}{3}=\frac53.
$$

**Comparison.** The two formulas have the same structure. The numerator is the left-hand side of the equation evaluated at the point, and the denominator is the length of the normal vector: $(3,4)$ for the line and $(2,-2,1)$ for the plane. The shortest path from a point to a line in the plane, or to a plane in space, goes along the normal direction. The value of the left-hand side measures how far the point is from the object along the normal vector, scaled by the length of that vector, so dividing by $\|n\|$ gives the true distance. The plane formula is the same idea with one more coordinate.

## Verification

For the line: moving from $P$ by $\frac85$ in the direction of the unit normal $\frac15(3,4)$, towards the line, gives

$$
P-\frac85\cdot\frac15(3,4)=\left(2-\frac{24}{25},\ 3-\frac{32}{25}\right)=\left(\frac{26}{25},\ \frac{43}{25}\right),
$$

and $3\cdot\frac{26}{25}+4\cdot\frac{43}{25}-10=\frac{78+172-250}{25}=0$, so this point lies on the line.

For the plane: moving from $Q$ by $\frac53$ along the unit normal $\frac13(2,-2,1)$, towards the plane, gives

$$
Q-\frac53\cdot\frac13(2,-2,1)=\left(2-\frac{10}{9},\ -1+\frac{10}{9},\ 3-\frac59\right)=\left(\frac89,\ \frac19,\ \frac{22}{9}\right),
$$

and $2\cdot\frac89-2\cdot\frac19+\frac{22}{9}-4=\frac{16-2+22-36}{9}=0$, so this point lies on the plane.
