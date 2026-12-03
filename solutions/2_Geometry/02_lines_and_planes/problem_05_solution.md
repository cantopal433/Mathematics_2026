## Question

Analyze the position of

$$
L_1:(x,y,z)=(1,1,0)+t(1,2,1),
$$

$$
L_2:(x,y,z)=(2,0,1)+s(0,1,-1).
$$

If they intersect, give the intersection point. If not, determine whether they are parallel or skew. Justify the classification.

## Solution

**Step 1: are the lines parallel?** The direction vectors are

$$
v_1=(1,2,1),\qquad v_2=(0,1,-1).
$$

They are not proportional: the first coordinate of $v_2$ is $0$ while that of $v_1$ is $1$, so no number $k$ gives $v_1=kv_2$. The lines are therefore not parallel.

**Step 2: do they intersect?** Written in coordinates,

$$
L_1:\ (1+t,\ 1+2t,\ t),\qquad L_2:\ (2,\ s,\ 1-s).
$$

A common point requires one pair $(t,s)$ satisfying all three coordinate equations:

$$
\begin{cases}
1+t=2, \\
1+2t=s, \\
t=1-s.
\end{cases}
$$

The first equation gives $t=1$, and then the second gives $s=3$. Substituting into the third equation gives $1=1-3=-2$, which is false. The system has no solution, so the lines have no common point.

**Classification.** Two lines in space that are neither parallel nor intersecting are skew. So $L_1$ and $L_2$ are skew lines.

## Verification

An independent test uses the mixed product. With $P_1=(1,1,0)$ and $P_2=(2,0,1)$, the lines lie in one plane (and would then intersect, since they are not parallel) exactly when $(P_2-P_1)\cdot(v_1\times v_2)=0$. Here

$$
v_1\times v_2=(2\cdot(-1)-1\cdot1,\ 1\cdot0-1\cdot(-1),\ 1\cdot1-2\cdot0)=(-3,1,1),
$$

$$
(P_2-P_1)\cdot(v_1\times v_2)=(1,-1,1)\cdot(-3,1,1)=-3-1+1=-3\ne0.
$$

The lines do not lie in a common plane, which confirms that they are skew.
