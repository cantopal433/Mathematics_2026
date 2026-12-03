## Question

For

$$
\frac{x^2}{16}-\frac{y^2}{9}=1,
$$

find the intercepts with the $x$-axis, the asymptotes, and make a sketch. Explain why the asymptotes describe the behavior of the curve far from the center.

## Solution

The equation has the canonical form

$$
\frac{x^2}{a^2}-\frac{y^2}{b^2}=1,\qquad a=4,\quad b=3,
$$

of a hyperbola centered at the origin. The positive term contains $x$, so the branches open left and right.

**Intercepts with the $x$-axis.** Setting $y=0$ gives $\frac{x^2}{16}=1$, so $x=\pm4$. The intercepts (vertices) are $(4,0)$ and $(-4,0)$. There are no intercepts with the $y$-axis, because $x=0$ would give $-\frac{y^2}{9}=1$, which is impossible.

**Asymptotes.**

$$
y=\pm\frac{b}{a}x=\pm\frac34x.
$$

**Why the asymptotes describe the behavior far from the center.** Solving the equation for $y$:

$$
y^2=9\left(\frac{x^2}{16}-1\right)\quad\Longrightarrow\quad y=\pm\frac34\sqrt{x^2-16}=\pm\frac34|x|\sqrt{1-\frac{16}{x^2}}.
$$

When $|x|$ is large, the fraction $\frac{16}{x^2}$ is close to $0$, so the square root is close to $1$ and $y$ is close to $\pm\frac34x$. More precisely, the vertical gap between the curve and the asymptote is

$$
\frac34\left(|x|-\sqrt{x^2-16}\right)=\frac34\cdot\frac{16}{|x|+\sqrt{x^2-16}},
$$

which tends to $0$ as $|x|\to\infty$. So far from the center the branches become almost indistinguishable from the asymptotes, although they never touch them.

**Sketch.** First draw the two lines $y=\frac34x$ and $y=-\frac34x$ through the origin. The right branch starts at the vertex $(4,0)$ and opens to the right, approaching the asymptotes from inside the region between them; the left branch is its mirror image, starting at $(-4,0)$. Both branches are symmetric about the $x$-axis, and the region near the $y$-axis contains no points of the curve.

## Verification

For $x=5$: $y^2=9\left(\frac{25}{16}-1\right)=\frac{81}{16}$, so $y=\pm\frac94$. Checking the point $\left(5,\frac94\right)$:

$$
\frac{25}{16}-\frac{81/16}{9}=\frac{25}{16}-\frac{9}{16}=1.
$$

At $x=5$ the asymptote gives $\frac34\cdot5=\frac{15}{4}$, which is larger than $\frac94$, consistent with the branch lying between the asymptotes.
