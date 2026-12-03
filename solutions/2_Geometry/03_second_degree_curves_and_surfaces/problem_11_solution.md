## Question

Compare

$$
x^2+y^2-z^2=1
$$

and

$$
x^2+y^2-z^2=-1.
$$

For several values $z=c$, check whether the cross-section exists and what its radius is. Based on this, describe qualitatively the difference between the surfaces and make sketches.

## Solution

**Cross-sections $z=c$.** Substituting $z=c$ and moving $c^2$ to the right-hand side:

$$
\mathrm{Surface\ 1:}\quad x^2+y^2=1+c^2,\qquad\qquad \mathrm{Surface\ 2:}\quad x^2+y^2=c^2-1.
$$

An equation $x^2+y^2=R$ describes a circle of radius $\sqrt R$ centered on the $z$-axis when $R>0$, a single point when $R=0$, and no points when $R<0$, because $x^2+y^2\ge0$.

For surface 1 the right-hand side $1+c^2$ is always at least $1$, so every cross-section exists. For surface 2 the right-hand side $c^2-1$ is negative for $|c|<1$, zero for $|c|=1$, and positive for $|c|>1$.

| $c$ | surface 1: $x^2+y^2=1+c^2$ | surface 2: $x^2+y^2=c^2-1$ |
|---|---|---|
| $0$ | circle, radius $1$ | no points ($x^2+y^2=-1$) |
| $\pm\frac12$ | circle, radius $\frac{\sqrt5}{2}\approx1.12$ | no points ($x^2+y^2=-\frac34$) |
| $\pm1$ | circle, radius $\sqrt2\approx1.41$ | single point $(0,0,\pm1)$ |
| $\pm2$ | circle, radius $\sqrt5\approx2.24$ | circle, radius $\sqrt3\approx1.73$ |
| $\pm3$ | circle, radius $\sqrt{10}\approx3.16$ | circle, radius $\sqrt8\approx2.83$ |

**Qualitative difference.** Both equations contain $x$ and $y$ only through $x^2+y^2$, so both surfaces are rotationally symmetric about the $z$-axis, and every horizontal cross-section is a circle (or a point, or empty).

- **Surface 1** is a **hyperboloid of one sheet**. It has cross-sections at every height, so it is one connected surface. Its narrowest part is the circle of radius $1$ at $z=0$ (the "waist"), and it widens symmetrically upward and downward, like a cooling tower.
- **Surface 2** is a **hyperboloid of two sheets**. It has no points for $-1<z<1$, so it splits into two separate pieces: an upper one starting at the vertex $(0,0,1)$ and a lower one starting at $(0,0,-1)$. Each piece opens away from the $xy$-plane like a bowl.

For large $|c|$ both radii, $\sqrt{c^2+1}$ and $\sqrt{c^2-1}$, are close to $|c|$. So far from the origin both surfaces approach the same cone $x^2+y^2=z^2$, one from outside and the other from inside.

**Sketches.** Each surface is drawn as seen from slightly above, with a few horizontal cross-sections (flattened circles) and the outline given by the cross-section $x=0$.

Surface 1, $x^2+y^2-z^2=1$:

```text
                :z
            ..........
    **.......   :    .......**
     ..         :          ..
      ......................
        ***     :      ***
          **    :     **
           *##########*
           *###########
          **    :     **
         **     :      **
       *..................*
     ....       :        ....
    *....       :        ....*
        ..................
                :

Legend:
  #  narrowest cross-section z=0: circle of radius 1 (the "waist")
  .  cross-sections z=-2 and z=2: circles of radius sqrt(5)
  *  outline = cross-section x=0: hyperbola y^2 - z^2 = 1
  :  the z-axis; the surface is ONE connected piece
```

Surface 2, $x^2+y^2-z^2=-1$:

```text
              ...z..
      ......... :  .........
     *.*        :         *.*
      ......................
         ****   :    ****
            ****o*****
                :
                :
                :
                :
             ***o****
          ****  :   ****
        ..................
     *...       :        ...*
      ....      :       ....
         ................

Legend:
  o  vertices (0,0,1) and (0,0,-1): cross-sections z=1 and z=-1 are single points
  .  cross-sections z=-2.4 and z=2.4: circles of radius sqrt(4.76), about 2.18
  *  outline = cross-section x=0: hyperbola z^2 - y^2 = 1
  :  the z-axis; there are NO points with -1 < z < 1, so the surface has TWO pieces
```

## Verification

Points from the table satisfy the equations:

- surface 1: $(1,0,0)$ gives $1+0-0=1$, and $(\sqrt5,0,2)$ gives $5+0-4=1$,
- surface 2: $(0,0,1)$ gives $0+0-1=-1$, and $(\sqrt3,0,2)$ gives $3+0-4=-1$.

For surface 2 at $z=0$, the equation would require $x^2+y^2=-1$, which has no real solutions, confirming the gap between the two sheets.
