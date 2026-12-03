## Question

For

$$
L:(x,y,z)=(1,1,0)+t(1,-1,0),\qquad \Pi:x+y+z=2,
$$

determine whether the line intersects the plane at one point, is parallel to it, or lies in it. Explain the role of the dot product of the direction vector and the normal vector.

## Solution

The line has direction vector $v=(1,-1,0)$ and passes through $p=(1,1,0)$. The plane has normal vector $n=(1,1,1)$.

**Role of the dot product.** Substituting a general point of the line into the plane equation gives

$$
(1+t)+(1-t)+0=2+0\cdot t.
$$

In general, substituting $p+tv$ into $n\cdot x=d$ gives

$$
n\cdot p+t\,(n\cdot v)=d,
$$

so the coefficient of $t$ is $n\cdot v$. If $n\cdot v\ne0$, there is exactly one value of $t$, so one intersection point. If $n\cdot v=0$, the direction of the line is perpendicular to the normal vector, which means the line is parallel to the plane. It then either lies in the plane or has no common points with it, depending on whether one point of the line satisfies the plane equation.

**This case.**

$$
n\cdot v=1\cdot1+1\cdot(-1)+1\cdot0=0,
$$

so the line is parallel to the plane. Checking the point $p=(1,1,0)$:

$$
1+1+0=2,
$$

which satisfies the plane equation. A line parallel to a plane with one point in the plane lies entirely in the plane. So $L$ lies in $\Pi$.

## Verification

For every $t$, the point $(1+t,\ 1-t,\ 0)$ gives $(1+t)+(1-t)+0=2$. For example, $t=3$ gives $(4,-2,0)$ with $4-2+0=2$. Every point of the line satisfies the plane equation.
