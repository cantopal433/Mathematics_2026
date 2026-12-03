## Question

Consider

$$
\frac{x^2}{9}+\frac{y^2}{4}+\frac{z^2}{16}=1.
$$

Give the semiaxis lengths, describe the cross-section $z=0$, and explain how the cross-sections $z=c$ change for $|c|<4$.

## Solution

The equation has the canonical form

$$
\frac{x^2}{a^2}+\frac{y^2}{b^2}+\frac{z^2}{c^2}=1
$$

of an ellipsoid centered at the origin.

**Semiaxes.** The denominators are the squares of the semiaxis lengths:

$$
a=3\ \ (\mathrm{along}\ x),\qquad b=2\ \ (\mathrm{along}\ y),\qquad c=4\ \ (\mathrm{along}\ z).
$$

So the ellipsoid meets the axes at $(\pm3,0,0)$, $(0,\pm2,0)$ and $(0,0,\pm4)$, and it is most elongated in the $z$-direction.

**Cross-section $z=0$.** Substituting $z=0$:

$$
\frac{x^2}{9}+\frac{y^2}{4}=1.
$$

This is an ellipse in the $xy$-plane with semiaxes $3$ along the $x$-axis and $2$ along the $y$-axis. It is the largest horizontal cross-section.

**Cross-sections $z=c$ for $|c|<4$.** Here $c$ denotes the height of the cutting plane. Substituting $z=c$ and moving the $z$-term to the right:

$$
\frac{x^2}{9}+\frac{y^2}{4}=1-\frac{c^2}{16}.
$$

For $|c|<4$ the right-hand side $k=1-\frac{c^2}{16}$ satisfies $0<k\le1$. Dividing by $k$ gives

$$
\frac{x^2}{9k}+\frac{y^2}{4k}=1,
$$

which is an ellipse with semiaxes

$$
3\sqrt{1-\frac{c^2}{16}}\qquad\mathrm{and}\qquad 2\sqrt{1-\frac{c^2}{16}}.
$$

So every horizontal cross-section is an ellipse with the same shape (the ratio of its semiaxes is always $3:2$), but its size depends on the height:

- at $c=0$ the ellipse is largest, with semiaxes $3$ and $2$,
- as $|c|$ grows towards $4$, the factor $\sqrt{1-\frac{c^2}{16}}$ decreases and the ellipses shrink,
- at $|c|=4$ the cross-section degenerates to a single point, $(0,0,4)$ or $(0,0,-4)$,
- for $|c|>4$ the right-hand side is negative and the cross-section is empty.

## Verification

For $c=2$: $k=1-\frac{4}{16}=\frac34$, so the semiaxes are $3\sqrt{\frac34}=\frac{3\sqrt3}{2}$ and $2\sqrt{\frac34}=\sqrt3$. The point $\left(\frac{3\sqrt3}{2},0,2\right)$ should lie on the ellipsoid:

$$
\frac{27/4}{9}+0+\frac{4}{16}=\frac34+\frac14=1.
$$

The equation holds, confirming the size of the cross-section at this height.
