## Question

On $[0,2\pi]$, find the intervals of monotonicity and the extrema of

$$
f(x)=\sin x+\cos x.
$$

Include the endpoints of the interval and compare the function values at the critical points and at the endpoints.

## Solution

**Derivative and critical points.**

$$
f'(x)=\cos x-\sin x.
$$

On $[0,2\pi]$:

$$
\cos x-\sin x=0\quad\Longleftrightarrow\quad \tan x=1\quad\Longleftrightarrow\quad x=\frac{\pi}{4}\ \ \mathrm{or}\ \ x=\frac{5\pi}{4}.
$$

(Points with $\cos x=0$ are not solutions, because then $\sin x=\pm1\ne0$.)

**Sign of $f'$ and monotonicity.** Using $f'(x)=\sqrt2\cos\left(x+\frac{\pi}{4}\right)$:

| interval | $\left[0,\frac{\pi}{4}\right)$ | $\left(\frac{\pi}{4},\frac{5\pi}{4}\right)$ | $\left(\frac{5\pi}{4},2\pi\right]$ |
|---|---|---|---|
| sign of $f'$ | $+$ | $-$ | $+$ |
| $f$ | increasing | decreasing | increasing |

For example, $f'(0)=1>0$, $f'(\pi)=-1<0$, and $f'(\frac{3\pi}{2})=0+1=1>0$.

**Values at the critical points and endpoints.**

| $x$ | $0$ | $\frac{\pi}{4}$ | $\frac{5\pi}{4}$ | $2\pi$ |
|---|---|---|---|---|
| $f(x)$ | $1$ | $\sqrt2\approx1.414$ | $-\sqrt2\approx-1.414$ | $1$ |

**Extrema.**

- Global maximum $\sqrt2$ at $x=\frac{\pi}{4}$, where $f'$ changes from $+$ to $-$.
- Global minimum $-\sqrt2$ at $x=\frac{5\pi}{4}$, where $f'$ changes from $-$ to $+$.
- The endpoints are local (one-sided) extrema: at $x=0$ the function starts increasing, so $f(0)=1$ is a local minimum; at $x=2\pi$ the function has been increasing, so $f(2\pi)=1$ is a local maximum. Both endpoint values $1$ lie between $-\sqrt2$ and $\sqrt2$, so they are not global extrema.

Comparing all four values confirms that the largest value on $[0,2\pi]$ is $\sqrt2$ and the smallest is $-\sqrt2$.

## Verification

The identity $\sin x+\cos x=\sqrt2\sin\left(x+\frac{\pi}{4}\right)$ gives the same result: the sine reaches its maximum $1$ when $x+\frac{\pi}{4}=\frac{\pi}{2}$, that is $x=\frac{\pi}{4}$, and its minimum $-1$ when $x+\frac{\pi}{4}=\frac{3\pi}{2}$, that is $x=\frac{5\pi}{4}$.
