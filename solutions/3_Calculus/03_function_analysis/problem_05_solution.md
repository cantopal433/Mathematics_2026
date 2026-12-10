## Question

Analyze the monotonicity and extrema of

$$
f(x)=xe^{-x}.
$$

Also examine the behavior as $x\to\infty$ and explain how the limit affects the shape of the graph on the right-hand side.

## Solution

**Domain and sign.** The function is defined on $\mathbb R$. Since $e^{-x}>0$, the sign of $f$ is the sign of $x$: negative for $x<0$, zero at $x=0$, positive for $x>0$.

**Derivative.** By the product rule, with $(e^{-x})'=-e^{-x}$:

$$
f'(x)=1\cdot e^{-x}+x\cdot(-e^{-x})=(1-x)e^{-x}.
$$

Since $e^{-x}>0$, the sign of $f'$ is the sign of $1-x$:

- $f'(x)>0$ for $x<1$: $f$ is increasing on $(-\infty,1]$,
- $f'(x)<0$ for $x>1$: $f$ is decreasing on $[1,\infty)$.

**Extremum.** At $x=1$ the derivative changes from $+$ to $-$, so $f$ has a maximum

$$
f(1)=\frac1e\approx0.368.
$$

It is the global maximum, because $f$ increases on the whole interval to the left of $1$ and decreases on the whole interval to the right.

**Behavior as $x\to\infty$.**

$$
\lim_{x\to\infty}xe^{-x}=\lim_{x\to\infty}\frac{x}{e^x}=0,
$$

because the exponential $e^x$ grows faster than any power of $x$. So the line $y=0$ is a horizontal asymptote on the right.

**Effect on the shape of the graph.** On the right-hand side the function is positive and decreasing after the maximum, and it tends to $0$. So the graph rises to the peak $(1,\frac1e)$, then falls and approaches the $x$-axis from above without ever reaching it. The decrease slows down: the second derivative $f''(x)=(x-2)e^{-x}$ changes sign at $x=2$, where the graph changes from concave down to concave up. On the left, $f(x)\to-\infty$ as $x\to-\infty$.

```text
     ^ y
     |
     |      (1, 1/e) maximum
     |    M
     | ********
     | *      *I*(2, 2/e^2) inflection
     |**        ****
     |*            *****        approaches y=0 from above
     **                ********                             x
-----*------------------------****************-------------->
     *
    **
    *|
    *|
    *|
   **|
   * |
   * |
   * |

Legend:
  M  global maximum (1, 1/e), about (1, 0.368)
  I  inflection point (2, 2/e^2), about (2, 0.271)
  the graph passes through the origin, goes to -inf as x -> -inf,
  and approaches the x-axis from above as x -> +inf
```

## Verification

$f'(1)=0$, and the values $f(0)=0$, $f(1)\approx0.368$, $f(2)=2e^{-2}\approx0.271$, $f(5)=5e^{-5}\approx0.034$ increase up to $x=1$ and then decrease towards $0$.
