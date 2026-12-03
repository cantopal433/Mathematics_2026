## Question

Find the orthogonal projection of $P=(2,1,3)$ onto the plane $x+y+z=3$, and then find the reflection of $P$ across this plane. Check that the midpoint of the segment joining the point and its reflection lies on the plane.

## Solution

The plane $x+y+z=3$ has normal vector $n=(1,1,1)$. The orthogonal projection of $P$ is the point where the line through $P$ in the direction of $n$ meets the plane.

**Projection.** Points of this line are

$$
P+sn=(2+s,\ 1+s,\ 3+s).
$$

Substituting into the plane equation:

$$
(2+s)+(1+s)+(3+s)=3\quad\Longrightarrow\quad 6+3s=3\quad\Longrightarrow\quad s=-1.
$$

So the projection is

$$
P'=P-n=(2-1,\ 1-1,\ 3-1)=(1,0,2).
$$

**Reflection.** The reflection $P''$ lies on the same normal line, on the other side of the plane, at the same distance. Going from $P$ to $P'$ means moving by $-n$, so moving by $-n$ once more gives

$$
P''=P-2n=(2-2,\ 1-2,\ 3-2)=(0,-1,1).
$$

Equivalently, $P'$ is the midpoint of $P$ and $P''$, so $P''=2P'-P$.

## Verification

The projection lies on the plane: $1+0+2=3$. The vector $P-P'=(1,1,1)$ is parallel to $n$, so the segment $PP'$ is perpendicular to the plane.

The midpoint of $P$ and its reflection is

$$
\frac{P+P''}{2}=\left(\frac{2+0}{2},\ \frac{1-1}{2},\ \frac{3+1}{2}\right)=(1,0,2),
$$

and $1+0+2=3$, so the midpoint lies on the plane. It coincides with the projection $P'$, as it should.
