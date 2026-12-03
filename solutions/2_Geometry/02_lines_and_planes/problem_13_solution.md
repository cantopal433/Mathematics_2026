## Question

Find the point on the plane $x+2y+2z=4$ closest to $P=(3,0,0)$. Give the distance and check that the segment joining the two points is perpendicular to the plane.

## Solution

The closest point of a plane to a given point is the foot of the perpendicular, so it lies on the line through $P$ in the direction of the normal vector $n=(1,2,2)$:

$$
P+sn=(3+s,\ 2s,\ 2s).
$$

Substituting into the plane equation:

$$
(3+s)+2\cdot2s+2\cdot2s=4\quad\Longrightarrow\quad 3+9s=4\quad\Longrightarrow\quad s=\frac19.
$$

The closest point is

$$
F=\left(3+\frac19,\ \frac29,\ \frac29\right)=\left(\frac{28}{9},\ \frac29,\ \frac29\right).
$$

**Distance.** The vector from $P$ to $F$ is $\frac19n$, and $\|n\|=\sqrt{1+4+4}=3$, so

$$
\mathrm{dist}(P,\Pi)=\frac19\cdot3=\frac13.
$$

The point-to-plane formula gives the same value:

$$
\frac{|3+0+0-4|}{\sqrt{1+4+4}}=\frac13.
$$

## Verification

$F$ lies on the plane:

$$
\frac{28}{9}+2\cdot\frac29+2\cdot\frac29=\frac{28+4+4}{9}=4.
$$

The segment from $P$ to $F$ is $F-P=\left(\frac19,\frac29,\frac29\right)=\frac19(1,2,2)$, a multiple of the normal vector, so it is perpendicular to the plane.
