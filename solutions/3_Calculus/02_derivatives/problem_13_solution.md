## Question

For

$$
f(x)=e^{\sin(x^2)}
$$

compute the derivative. First write the layers

$$
x\longrightarrow x^2\longrightarrow \sin(x^2)\longrightarrow e^{\sin(x^2)}
$$

and explain why differentiation moves through them in the reverse order.

## Solution

**The layers.**

$$
x\longrightarrow x^2\longrightarrow \sin(x^2)\longrightarrow e^{\sin(x^2)}.
$$

The innermost operation is squaring, then the sine is applied, and the exponential is applied last.

**Differentiation from the outside in.** Each layer is differentiated with its own argument kept unchanged, and the results are multiplied:

- outermost layer $e^w$ with $w=\sin(x^2)$: derivative $e^{\sin(x^2)}$,
- middle layer $\sin v$ with $v=x^2$: derivative $\cos(x^2)$,
- innermost layer $x^2$: derivative $2x$.

Multiplying:

$$
f'(x)=e^{\sin(x^2)}\cdot\cos(x^2)\cdot2x=2x\cos(x^2)\,e^{\sin(x^2)}.
$$

**Why the reverse order.** When the function is evaluated, the operations are applied from the inside out, and the last one applied is the exponential. When differentiating, the chain rule $(g\circ h)'=g'(h)\cdot h'$ first takes the derivative of the outermost function $g$, evaluated at the unchanged inner expression, and then multiplies by the derivative of the inner part. Applied repeatedly, this peels the layers from the outside in, the reverse of the order of evaluation. Each layer contributes one factor: its rate of change with respect to the layer below it.

## Verification

At $x=1$ the formula gives $2\cos1\cdot e^{\sin1}\approx2\cdot0.5403\cdot2.3198\approx2.5068$. The difference quotient with $h=10^{-6}$ gives $2.5068$.
