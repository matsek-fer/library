# Solution

## (a) Torsion is conjugate into a factor

Let $g \in A * B$ have finite order. Among all conjugates of $g$ choose
one of smallest length, and call it $h$, with normal form
$h = g_1 g_2 \cdots g_k$. Conjugate elements have the same order, so $h$
has finite order too. We show $k \le 1$; then $h$ is the identity or a
single syllable, so $h$ lies in $A$ or in $B$, and $g$ is conjugate to
it.

Suppose $k \ge 2$.

**Case 1: $g_1$ and $g_k$ lie in the same factor.** Conjugate by
$g_1$:

$$g_1^{-1}\,h\,g_1 = g_2 \cdots g_{k-1}\,(g_k g_1).$$

Here $g_k g_1$ is a single element of that factor. If it is not the
identity, this is a normal form of length $k - 1$; if it is the identity,
what remains is a normal form of length $k - 2$. Either way we have found
a conjugate of $g$ shorter than $h$, contradicting the choice of $h$.

**Case 2: $g_1$ and $g_k$ lie in different factors.** Then for every
$n \ge 1$ the sequence

$$g_1, \ldots, g_k,\ g_1, \ldots, g_k,\ \ldots,\ g_1, \ldots, g_k \qquad (n \text{ blocks})$$

alternates also at the junctions between blocks. So it is the normal form
of $h^n$, of length $nk > 0$, and $h^n \neq e$. That contradicts $h$
having finite order.

Both cases are impossible, so $k \le 1$.

## (b) Torsion-free factors

Let $A$ and $B$ be torsion-free and let $g \in A * B$ have finite order.
By (a), $g$ is conjugate to an element $c$ of $A$ or of $B$, and $c$ has
the same finite order as $g$. Since the factors are torsion-free,
$c = e$, hence $g = e$.

**Free groups.** Induct on the rank $n$. For $n = 0$ the group is
trivial, and $F_1 \cong \mathbb{Z}$ is torsion-free. For $n \ge 2$,
$F_n \cong F_{n-1} * \mathbb{Z}$ is a free product of two torsion-free
groups by the induction hypothesis, hence torsion-free.

## (c) Same abelianization, different groups

Write $C_n = \mathbb{Z}/n\mathbb{Z}$, and let $G_1 = C_6 * C_2$ and
$G_2 = (C_2 * C_3) * C_2$.

**Abelianizations.** A cyclic group is its own abelianization. So

$$G_1^{\mathrm{ab}} \cong C_6 \times C_2,$$

$$G_2^{\mathrm{ab}} \cong (C_2 * C_3)^{\mathrm{ab}} \times C_2 \cong (C_2 \times C_3) \times C_2 \cong C_6 \times C_2,$$

using $C_2 \times C_3 \cong C_6$. They are isomorphic.

**Orders of elements.** $G_1$ has an element of order 6: a generator of
the factor $C_6$, which embeds in the free product.

In $G_2$, let $g$ have finite order. By (a), applied to the free product
of $C_2 * C_3$ and $C_2$, the element $g$ is conjugate to an element of
$C_2 * C_3$ or of $C_2$. In the first case that element has finite order
too, so by (a) again, applied inside $C_2 * C_3$, it is conjugate to an
element of $C_2$ or of $C_3$. So in every case $g$ has the same order as
some element of $C_2$ or $C_3$: its order is 1, 2 or 3.

So $G_2$ has no element of order 6, and $G_1 \not\cong G_2$.
$\blacksquare$

**Remark.** The abelianization could not tell these two groups apart;
the orders of their torsion elements could. Different invariants see
different things.
