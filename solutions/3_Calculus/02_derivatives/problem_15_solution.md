## Question

Choose one function from the problem set and a point $x_0$ at which the derivative exists. Compute $f'(x_0)$ exactly, and then calculate

$$
\frac{f(x_0+h)-f(x_0)}h
$$

for $h=1$, $0.1$, and $0.01$. Compare the values with $f'(x_0)$ and explain why the difference quotient approaching a single number is consistent with the definition of the derivative, while a few computations do not replace a limit argument.

## Solution

**Chosen function and point.** The function from Problem 10,

$$
f(x)=x^2-3x+1,\qquad x_0=2.
$$

**Exact derivative.** $f'(x)=2x-3$, so

$$
f'(2)=1.
$$

**Difference quotients.** With $f(2)=-1$:

$$
\frac{f(2+h)-f(2)}h=\frac{(2+h)^2-3(2+h)+1+1}h=\frac{h+h^2}h=1+h.
$$

| $h$ | $1$ | $0.1$ | $0.01$ |
|---|---|---|---|
| $\frac{f(2+h)-f(2)}h$ | $2$ | $1.1$ | $1.01$ |

**Comparison.** The values approach $f'(2)=1$, and the error is exactly $h$: it decreases by a factor of $10$ each time $h$ does. Each quotient is the slope of a secant line through the points $(2,-1)$ and $(2+h,f(2+h))$. As $h$ shrinks, the second point slides along the graph towards the first, and the secant approaches the tangent line, whose slope is $f'(2)$. This is exactly what the definition of the derivative describes.

**Why a few computations do not replace a limit argument.** The table shows only three values of $h$. The definition of the derivative concerns **all** sufficiently small $h$, both positive and negative, and no finite table can check them all. A function could behave differently for smaller $h$ (for example, oscillate), and numerical calculations are affected by rounding when $h$ is very small. The actual proof is the algebraic identity above: the quotient equals $1+h$ for every $h\ne0$, and $\lim_{h\to0}(1+h)=1$. The table only confirms this result numerically.

## Verification

Direct values: $f(3)=1$, so $\frac{f(3)-f(2)}{1}=2$; $f(2.1)=-0.89$, so $\frac{-0.89+1}{0.1}=1.1$; $f(2.01)=-0.9899$, so $\frac{-0.9899+1}{0.01}=1.01$. All three agree with the formula $1+h$.
