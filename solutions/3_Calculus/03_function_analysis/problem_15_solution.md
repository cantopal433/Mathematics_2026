## Question

For the function

$$
f(x)=x^3-3x
$$

the derivative was correctly computed as

$$
f'(x)=3(x-1)(x+1).
$$

However, a student wrote the following conclusion:

> The derivative is positive between its zeros and negative outside them. Therefore, the function is decreasing on $(-\infty,-1)\cup(1,\infty)$, increasing on $(-1,1)$, has a local minimum at $x=-1$, and a local maximum at $x=1$.

1. Without differentiating again, explain why merely identifying the zeros of the derivative does not justify the stated sign chart, and find the error in the student's reasoning.
2. Construct the correct sign chart for $f'(x)$.
3. Give the correct intervals of monotonicity and the character of the extrema.
4. In each of the three intervals, choose one simple test point and show that the sign of the derivative confirms your classification.

## Solution

**1. Why the zeros alone do not justify the sign chart, and the error.** The zeros $x=-1$ and $x=1$ only show **where** the sign of $f'$ can change. They do not say **which** sign the derivative has on each interval; that has to be determined separately. The student assumed the signs without checking them, and assumed them wrongly.

Even without differentiating again, the form of the derivative shows the correct signs. The expression $3(x-1)(x+1)=3x^2-3$ is a quadratic with a **positive** leading coefficient $3$, so its graph is an upward parabola. An upward parabola is negative between its zeros and positive outside them, which is exactly the opposite of what the student wrote. Because of this reversed sign chart, all the student's conclusions about monotonicity and the type of the extrema are also reversed.

There is a second, smaller error: monotonicity should be stated separately on each interval, not on the union $(-\infty,-1)\cup(1,\infty)$.

**2. Correct sign chart for $f'(x)=3(x-1)(x+1)$.**

| interval | $(-\infty,-1)$ | $(-1,1)$ | $(1,\infty)$ |
|---|---|---|---|
| sign of $x+1$ | $-$ | $+$ | $+$ |
| sign of $x-1$ | $-$ | $-$ | $+$ |
| sign of $f'(x)$ | $+$ | $-$ | $+$ |

**3. Monotonicity and extrema.**

- $f$ is increasing on $(-\infty,-1]$,
- $f$ is decreasing on $[-1,1]$,
- $f$ is increasing on $[1,\infty)$.

At $x=-1$ the derivative changes from $+$ to $-$, so there is a **local maximum**:

$$
f(-1)=(-1)^3-3\cdot(-1)=-1+3=2.
$$

At $x=1$ the derivative changes from $-$ to $+$, so there is a **local minimum**:

$$
f(1)=1-3=-2.
$$

The student had these two classifications swapped.

**4. Test points.**

| interval | test point | $f'(\mathrm{test\ point})$ | sign | conclusion |
|---|---|---|---|---|
| $(-\infty,-1)$ | $x=-2$ | $3\cdot(-3)\cdot(-1)=9$ | $+$ | increasing |
| $(-1,1)$ | $x=0$ | $3\cdot(-1)\cdot1=-3$ | $-$ | decreasing |
| $(1,\infty)$ | $x=2$ | $3\cdot1\cdot3=9$ | $+$ | increasing |

Each test point confirms the classification in part 3. Since $f'$ is continuous and has no other zeros, its sign is the same on the whole interval as at the test point.

## Verification

Function values agree with the corrected analysis: $f(-2)=-8+6=-2<f(-1)=2$, so $f$ rises up to $x=-1$; $f(0)=0$ lies between $f(-1)=2$ and $f(1)=-2$, so $f$ falls on $[-1,1]$; and $f(2)=8-6=2>f(1)=-2$, so $f$ rises again after $x=1$. The local maximum value $2$ is larger than the local minimum value $-2$, as it must be for a cubic with this shape.
