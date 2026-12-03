## Question

Compare

$$
z=x^2+y^2
$$

and

$$
z=x^2-y^2.
$$

For each surface, describe the cross-sections $x=0$, $y=0$, and $z=c$, then make a qualitative sketch.

## Solution

**Surface 1: $z=x^2+y^2$ (elliptic paraboloid).**

- Cross-section $x=0$: $z=y^2$, a parabola in the $yz$-plane opening upward, with vertex at the origin.
- Cross-section $y=0$: $z=x^2$, a parabola in the $xz$-plane opening upward, with vertex at the origin.
- Cross-section $z=c$: $x^2+y^2=c$. For $c>0$ this is a circle with center on the $z$-axis and radius $\sqrt c$; for $c=0$ it is the single point $(0,0,0)$; for $c<0$ it is empty, because $x^2+y^2\ge0$.

Since $z=x^2+y^2\ge0$, the whole surface lies above the $xy$-plane, and the origin is its lowest point.

**Surface 2: $z=x^2-y^2$ (hyperbolic paraboloid).**

- Cross-section $x=0$: $z=-y^2$, a parabola in the $yz$-plane opening **downward**.
- Cross-section $y=0$: $z=x^2$, a parabola in the $xz$-plane opening **upward**.
- Cross-section $z=c$: $x^2-y^2=c$. For $c>0$ this is a hyperbola with vertices $(\pm\sqrt c,0)$ on the $x$-axis; for $c<0$ it is a hyperbola with vertices $(0,\pm\sqrt{-c})$ on the $y$-axis; for $c=0$ it is the pair of lines $y=x$ and $y=-x$, because $x^2-y^2=(x-y)(x+y)$.

**Comparison.** In both surfaces the cross-section $y=0$ is the same upward parabola $z=x^2$. The difference is the sign in front of $y^2$. In the first surface the cross-section $x=0$ also opens upward, so the surface rises in every direction from the origin. In the second surface it opens downward, so the surface rises along the $x$-axis and falls along the $y$-axis.

**Qualitative sketches.**

- $z=x^2+y^2$: a **bowl** with its lowest point at the origin, opening upward around the $z$-axis. Horizontal slices are circles that grow as the height increases, and vertical slices through the $z$-axis are upward parabolas.
- $z=x^2-y^2$: a **saddle**. Along the $x$-axis the surface curves upward like $z=x^2$, and along the $y$-axis it curves downward like $z=-y^2$. The origin is a saddle point: it is a minimum along the $x$-direction and a maximum along the $y$-direction. Above the $xy$-plane the level curves are hyperbolas opening along the $x$-axis, below it they open along the $y$-axis, and at height $0$ they are the two crossing lines $y=\pm x$.

## Verification

Sample points on the first surface: $(1,1,2)$ gives $1+1=2$, and it lies on the level circle $x^2+y^2=2$ of radius $\sqrt2$.

Sample points on the second surface: $(2,1,3)$ gives $4-1=3$, so it lies on the level hyperbola $x^2-y^2=3$; the point $(0,1,-1)$ gives $0-1=-1$, which lies on the downward parabola $z=-y^2$; and $(1,1,0)$ gives $1-1=0$, which lies on the line $y=x$ in the level $z=0$.
