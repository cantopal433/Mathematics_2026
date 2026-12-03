## Question

Find the equation of the plane containing

$$
(x,y,z)=(1,0,2)+t(1,1,-1)
$$

and the point $P=(0,2,1)$. Check that both the entire line and the point lie in the plane you obtain.

## Solution

**Two vectors in the plane.** The line passes through $A=(1,0,2)$ with direction vector $v=(1,1,-1)$. The plane must contain the whole line, so it contains the direction $v$. It must also contain $A$ and $P$, so it contains the vector

$$
w=\overrightarrow{AP}=P-A=(0-1,\ 2-0,\ 1-2)=(-1,2,-1).
$$

The vectors $v$ and $w$ are not parallel, which means that $P$ does not lie on the line, so exactly one plane contains both.

**Normal vector.** The cross product is perpendicular to both vectors:

$$
n=v\times w=(1\cdot(-1)-(-1)\cdot2,\ (-1)\cdot(-1)-1\cdot(-1),\ 1\cdot2-1\cdot(-1))=(1,2,3).
$$

**The equation.** The plane has the form $x+2y+3z=d$. Substituting $A=(1,0,2)$ gives $d=1+0+6=7$. The plane is

$$
x+2y+3z=7.
$$

## Verification

The point $P=(0,2,1)$:

$$
0+2\cdot2+3\cdot1=7.
$$

The entire line: a general point $(1+t,\ t,\ 2-t)$ gives

$$
(1+t)+2t+3(2-t)=1+t+2t+6-3t=7
$$

for every $t$, so every point of the line lies in the plane. This agrees with $n\cdot v=1+2-3=0$.
