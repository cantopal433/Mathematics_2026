## Question

Let

$$
L:p+tv,\qquad \Pi:n\cdot x=d.
$$

State the conditions distinguishing the three cases: one intersection point, parallel with no common points, and the line contained in the plane. Then illustrate each case with your own simple numerical example.

## Solution

**Derivation of the conditions.** A point $p+tv$ of the line lies in the plane exactly when

$$
n\cdot(p+tv)=d\quad\Longleftrightarrow\quad (n\cdot v)\,t=d-n\cdot p.
$$

This is a linear equation in $t$, and the number of its solutions is the number of common points:

**Case 1: one intersection point.** This happens when $n\cdot v\ne0$. Then the equation has exactly one solution,

$$
t=\frac{d-n\cdot p}{n\cdot v}.
$$

Geometrically, the direction of the line is not perpendicular to the normal vector, so the line crosses the plane.

**Case 2: parallel, no common points.** This happens when $n\cdot v=0$ and $n\cdot p\ne d$. The equation becomes $0=d-n\cdot p\ne0$, which has no solution. The line is parallel to the plane, but its point $p$ is not in the plane.

**Case 3: line contained in the plane.** This happens when $n\cdot v=0$ and $n\cdot p=d$. The equation becomes $0=0$, which holds for every $t$. The line is parallel to the plane and passes through one of its points, so it lies entirely in it.

**Examples.** All three use the plane $z=0$, that is $n=(0,0,1)$ and $d=0$.

- One point: $p=(0,0,1)$, $v=(1,0,-1)$. Then $n\cdot v=-1\ne0$ and $t=\frac{0-1}{-1}=1$, giving the point $(1,0,0)$.
- Parallel: $p=(0,0,1)$, $v=(1,0,0)$. Then $n\cdot v=0$ and $n\cdot p=1\ne0$, so there are no common points.
- Contained: $p=(0,0,0)$, $v=(1,0,0)$. Then $n\cdot v=0$ and $n\cdot p=0=d$, so the whole line lies in the plane.

## Verification

- First example: $(0,0,1)+1\cdot(1,0,-1)=(1,0,0)$, which has $z=0$.
- Second example: the points $(t,0,1)$ have $z=1\ne0$ for every $t$.
- Third example: the points $(t,0,0)$ have $z=0$ for every $t$.

Each example behaves as predicted by its condition.
