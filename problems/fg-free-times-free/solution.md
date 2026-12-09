# Solution

Let $P = F(X) * F(Y)$ with inclusions $\iota_1 : F(X) \to P$ and
$\iota_2 : F(Y) \to P$. Define a map of sets

$$j : X \cup Y \to P, \qquad j(x) = \iota_1(x) \ \ (x \in X), \qquad j(y) = \iota_2(y) \ \ (y \in Y).$$

This is well defined because $X$ and $Y$ are disjoint.

## $(P, j)$ has the universal property of $F(X \cup Y)$

Let $G$ be a group and $f : X \cup Y \to G$ a map of sets. We must show
that there is exactly one homomorphism $h : P \to G$ with
$h \circ j = f$.

**Existence.** By the universal property of $F(X)$, the restriction
$f|_X$ extends to a homomorphism $\varphi_1 : F(X) \to G$; likewise
$f|_Y$ extends to $\varphi_2 : F(Y) \to G$. By the universal property of
the free product there is a homomorphism $h : P \to G$ with
$h \circ \iota_1 = \varphi_1$ and $h \circ \iota_2 = \varphi_2$. For
$x \in X$,

$$h(j(x)) = h(\iota_1(x)) = \varphi_1(x) = f(x),$$

and the same for $y \in Y$.

**Uniqueness.** Let $h'$ be another homomorphism with
$h' \circ j = f$. Then $h' \circ \iota_1$ is a homomorphism
$F(X) \to G$ that agrees with $f$ on $X$. So is $\varphi_1$. By
uniqueness in the universal property of $F(X)$,
$h' \circ \iota_1 = \varphi_1$. In the same way
$h' \circ \iota_2 = \varphi_2$. By uniqueness in the universal property
of the free product, $h' = h$.

## The isomorphism

Let $\iota : X \cup Y \to F(X \cup Y)$ be the inclusion of the
generators. Both $(F(X \cup Y), \iota)$ and $(P, j)$ have the universal
property of a free group on $X \cup Y$.

Applying it to $F(X \cup Y)$ and the map $j$ gives a homomorphism
$\alpha : F(X \cup Y) \to P$ with $\alpha \circ \iota = j$. Applying it
to $P$ and the map $\iota$ gives $\beta : P \to F(X \cup Y)$ with
$\beta \circ j = \iota$.

Then $\beta\alpha$ is a homomorphism from $F(X \cup Y)$ to itself with
$\beta\alpha \circ \iota = \iota$. The identity is another. By
uniqueness $\beta\alpha = \mathrm{id}$. In the same way
$\alpha\beta = \mathrm{id}_P$. So $\alpha$ is an isomorphism.

## Ranks add

Take $X$ with $m$ elements and $Y$ with $n$ elements, disjoint. Then
$F_m * F_n \cong F(X) * F(Y) \cong F(X \cup Y)$, and $X \cup Y$ has
$m + n$ elements. $\blacksquare$

**Remark.** Nothing in the argument used what the elements of these
groups look like. It says that the "free group" construction turns a
disjoint union of sets into a free product of groups: both are
coproducts, and the construction preserves them.
