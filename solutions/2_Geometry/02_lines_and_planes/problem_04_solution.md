## Question

Find the equation of the plane through

$$
A=(1,0,0),\quad B=(0,1,0),\quad C=(0,0,1).
$$

First construct two vectors lying in the plane, and then use the cross product. Check the resulting equation on all three points.

## Solution

**Two vectors in the plane.** All three points lie in the plane, so the vectors joining them also lie in it:

$$
u=\overrightarrow{AB}=B-A=(-1,1,0),\qquad w=\overrightarrow{AC}=C-A=(-1,0,1).
$$

They are not parallel, so together with the point $A$ they determine the plane.

**Normal vector from the cross product.** The cross product of two vectors is perpendicular to both of them, so $u\times w$ is perpendicular to the plane. Using

$$
u\times w=(u_2w_3-u_3w_2,\ u_3w_1-u_1w_3,\ u_1w_2-u_2w_1),
$$

we get

$$
u\times w=(1\cdot1-0\cdot0,\ 0\cdot(-1)-(-1)\cdot1,\ (-1)\cdot0-1\cdot(-1))=(1,1,1).
$$

So $n=(1,1,1)$ is a normal vector of the plane.

**The equation.** A plane with normal vector $(a,b,c)$ has an equation $ax+by+cz=d$. With $n=(1,1,1)$ this is $x+y+z=d$, and substituting $A=(1,0,0)$ gives $d=1$. The plane is

$$
x+y+z=1.
$$

## Verification

All three points satisfy the equation:

$$
A:\ 1+0+0=1,\qquad B:\ 0+1+0=1,\qquad C:\ 0+0+1=1.
$$

Also, $n$ is perpendicular to both vectors: $n\cdot u=-1+1+0=0$ and $n\cdot w=-1+0+1=0$.
