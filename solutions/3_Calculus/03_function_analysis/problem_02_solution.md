## Question

For $f(x)=x^2-4x+1$, find the minimum using the derivative. Compare the result with the vertex form and explain why both approaches lead to the same point.

## Solution

**Using the derivative.**

$$
f'(x)=2x-4.
$$

The critical point is the solution of $f'(x)=0$:

$$
2x-4=0\quad\Longrightarrow\quad x=2.
$$

For $x<2$, $f'(x)<0$, so $f$ is decreasing; for $x>2$, $f'(x)>0$, so $f$ is increasing. Therefore $x=2$ gives the minimum (equivalently, $f''(x)=2>0$). The minimum value is

$$
f(2)=4-8+1=-3.
$$

The minimum point is $(2,-3)$, and since the function decreases before it and increases after it, it is the global minimum.

**Using the vertex form.** Completing the square:

$$
x^2-4x+1=(x-2)^2-4+1=(x-2)^2-3.
$$

Since $(x-2)^2\ge0$, with equality only for $x=2$, the smallest value is $-3$, attained at $x=2$. The vertex is $(2,-3)$.

**Why both approaches agree.** The vertex of a parabola is the only point where it stops falling and starts rising, so it is the only point with a horizontal tangent, which is exactly the condition $f'(x)=0$. In general, for $ax^2+bx+c$ the derivative $2ax+b$ vanishes at $x=-\frac{b}{2a}$, which is the same formula as the $x$-coordinate of the vertex obtained by completing the square. Here $-\frac{-4}{2}=2$.

## Verification

Nearby values are larger than the minimum: $f(1)=1-4+1=-2>-3$ and $f(3)=9-12+1=-2>-3$, symmetric around $x=2$.
