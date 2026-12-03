## Question

Reduce

$$
4x^2+9y^2-16x+18y-11=0
$$

to canonical form. Give the center and semiaxis lengths. Check that substituting the coordinates of the center into the left-hand side gives a value consistent with the form you obtained.

## Solution

**Grouping and factoring.** The $x$-terms and $y$-terms are grouped, and the coefficients of the squares are factored out:

$$
4(x^2-4x)+9(y^2+2y)-11=0.
$$

**Completing the squares.**

$$
x^2-4x=(x-2)^2-4,\qquad y^2+2y=(y+1)^2-1.
$$

Substituting:

$$
4\left[(x-2)^2-4\right]+9\left[(y+1)^2-1\right]-11=0,
$$

$$
4(x-2)^2-16+9(y+1)^2-9-11=0,
$$

$$
4(x-2)^2+9(y+1)^2=36.
$$

**Canonical form.** Dividing by $36$:

$$
\frac{(x-2)^2}{9}+\frac{(y+1)^2}{4}=1.
$$

This is an ellipse with

$$
\mathrm{center}\ (2,-1),\qquad a=3\ \ (\mathrm{horizontal\ semiaxis}),\qquad b=2\ \ (\mathrm{vertical\ semiaxis}).
$$

It is the ellipse $\frac{x^2}{9}+\frac{y^2}{4}=1$ shifted by $2$ to the right and $1$ down.

## Verification

From the canonical form, the left-hand side of the original equation can be written as

$$
4x^2+9y^2-16x+18y-11=4(x-2)^2+9(y+1)^2-36.
$$

At the center $(2,-1)$ both squares vanish, so this expression should equal $-36$. Direct substitution into the original left-hand side gives

$$
4\cdot4+9\cdot1-16\cdot2+18\cdot(-1)-11=16+9-32-18-11=-36,
$$

which is consistent. As an additional check, the vertex $(5,-1)$ gives $100+9-80-18-11=0$, so it lies on the ellipse.
