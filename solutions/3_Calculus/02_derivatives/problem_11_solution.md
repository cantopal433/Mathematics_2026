## Question

Using only

$$
f'(x)=\lim_{h\to0}\frac{f(x+h)-f(x)}h,
$$

find the derivative of $f(x)=x^2$. Compare the result with the power rule and indicate where the limit is used in the calculation.

## Solution

**The difference quotient.** For $f(x)=x^2$ and $h\ne0$:

$$
\frac{f(x+h)-f(x)}h=\frac{(x+h)^2-x^2}h=\frac{x^2+2xh+h^2-x^2}h=\frac{2xh+h^2}h.
$$

Because $h\ne0$, the factor $h$ can be canceled:

$$
\frac{2xh+h^2}h=2x+h.
$$

**The limit.** Only now is the limit taken:

$$
f'(x)=\lim_{h\to0}(2x+h)=2x.
$$

**Where the limit is used.** All steps before the last one are algebra valid for each fixed $h\ne0$; the difference quotient is the slope of a secant line through the points with $x$-coordinates $x$ and $x+h$. Substituting $h=0$ directly into the original quotient would give $\frac00$, which has no meaning. Canceling $h$ is allowed only because the definition of the limit considers $h\ne0$. The limit $h\to0$ is used in the final step, where the secant slopes $2x+h$ approach the tangent slope $2x$.

**Comparison with the power rule.** The power rule $\left(x^n\right)'=nx^{n-1}$ with $n=2$ gives $2x$, the same result. The definition explains where the rule comes from, while the rule gives the result immediately.

## Verification

At $x=3$ the difference quotients are $2\cdot3+h$: for $h=0.1$ this is $6.1$, for $h=0.01$ it is $6.01$, and they approach $f'(3)=6$.
