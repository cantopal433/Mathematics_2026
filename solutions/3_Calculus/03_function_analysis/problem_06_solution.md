## Question

Analyze the domain, zero, and monotonicity of

$$
f(x)=\ln x-x+1.
$$

Explain why the analysis must begin with the domain.

## Solution

**Domain first.** The logarithm $\ln x$ is defined only for $x>0$, so

$$
D_f=(0,\infty).
$$

The analysis must begin here, because every later step uses it. Outside the domain the function has no values, so there is nothing to analyze; the formula for $f'$ makes sense only for $x>0$; and when the sign of $f'(x)=\frac{1-x}{x}$ is determined, the denominator $x$ is positive only because $x$ belongs to the domain. Ignoring the domain could also produce false "solutions" with $x\le0$.

**Zero.** For $x=1$:

$$
f(1)=\ln1-1+1=0,
$$

so $x=1$ is a zero. The monotonicity below shows that it is the only one.

**Monotonicity.**

$$
f'(x)=\frac1x-1=\frac{1-x}x,\qquad x>0.
$$

Since $x>0$, the sign of $f'$ is the sign of $1-x$:

- $f'(x)>0$ for $0<x<1$: $f$ is increasing on $(0,1]$,
- $f'(x)<0$ for $x>1$: $f$ is decreasing on $[1,\infty)$.

**Maximum and uniqueness of the zero.** At $x=1$ the derivative changes from $+$ to $-$, so $f$ has a global maximum $f(1)=0$. Hence $f(x)<0$ for every $x\ne1$, and $x=1$ is the only zero. This proves the inequality $\ln x\le x-1$ for all $x>0$.

At the ends of the domain:

$$
\lim_{x\to0^+}(\ln x-x+1)=-\infty,\qquad \lim_{x\to\infty}(\ln x-x+1)=-\infty,
$$

since $x$ grows faster than $\ln x$.

## Verification

$f(\frac12)=\ln\frac12+\frac12\approx-0.193<0$, $f(2)=\ln2-1\approx-0.307<0$, and $f(1)=0$. Both neighbors are below the maximum value $0$.
