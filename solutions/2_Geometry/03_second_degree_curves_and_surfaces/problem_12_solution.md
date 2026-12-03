## Question

A certain surface has the following properties:
- the cross-section $z=0$ is a point,
- for $z>0$, the cross-sections $z=\mathrm{const}$ are circles with increasing radius,
- vertical cross-sections through the $Oz$ axis are parabolas.

Propose a simple equation for such a surface and justify your choice.

## Solution

**Proposed equation.**

$$
z=x^2+y^2.
$$

This is the paraboloid of revolution. The choice is justified by checking the three properties one by one.

**Property 1: the cross-section $z=0$ is a point.** Substituting $z=0$ gives

$$
x^2+y^2=0.
$$

A sum of two squares is zero only when both squares are zero, so $x=y=0$. The cross-section is the single point $(0,0,0)$.

**Property 2: for $z>0$ the cross-sections are circles with increasing radius.** Substituting $z=c$ with $c>0$ gives

$$
x^2+y^2=c,
$$

which is a circle centered on the $z$-axis with radius $\sqrt c$. Since $\sqrt c$ is an increasing function of $c$, the circles grow as the height increases: for example, $c=1$ gives radius $1$, $c=4$ gives radius $2$, and $c=9$ gives radius $3$.

**Property 3: vertical cross-sections through the $Oz$ axis are parabolas.** A vertical plane containing the $z$-axis consists of the points

$$
(x,y,z)=(s\cos\varphi,\ s\sin\varphi,\ z),\qquad s\in\mathbb R,
$$

for a fixed angle $\varphi$, where $s$ is the signed distance from the $z$-axis inside that plane. Substituting into the equation:

$$
z=s^2\cos^2\varphi+s^2\sin^2\varphi=s^2.
$$

In the coordinates $(s,z)$ of that plane, this is the parabola $z=s^2$ with vertex at the origin, opening upward. The result is the same for every angle $\varphi$; for example, $\varphi=0$ gives the section $y=0$ with $z=x^2$, and $\varphi=\frac{\pi}{2}$ gives the section $x=0$ with $z=y^2$.

**Why this is a natural choice.** The second property says that the surface is rotationally symmetric about the $z$-axis, so its equation should depend on $x$ and $y$ only through $x^2+y^2$. The third property says that the profile in any vertical plane through the axis is a parabola with vertex at the origin, which is exactly $z=s^2$ with $s^2=x^2+y^2$. More generally, every surface $z=a(x^2+y^2)$ with $a>0$ has all three properties; $a=1$ is the simplest.

Other surfaces fail at least one property. For the cone $z=\sqrt{x^2+y^2}$ the vertical sections through the axis are pairs of half-lines, not parabolas. For a sphere touching the plane $z=0$ at the origin, the circles stop growing above the center of the sphere.

## Verification

- At $z=4$: the point $(2,0,4)$ satisfies $2^2+0^2=4$, and so does $(0,-2,4)$, so the cross-section is the circle of radius $2$.
- In the vertical plane $y=x$ ($\varphi=\frac{\pi}{4}$): the point $(1,1,2)$ satisfies $1+1=2$, and its distance from the $z$-axis is $s=\sqrt2$, with $s^2=2=z$, so it lies on the parabola $z=s^2$.
- At $z=0$: only $(0,0,0)$ satisfies $x^2+y^2=0$.
