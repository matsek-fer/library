# Free times free is free

The free product $A * B$ of two groups comes with homomorphisms
$\iota_A : A \to A * B$, $\iota_B : B \to A * B$ and has this universal
property: for every group $C$ and every pair of homomorphisms
$f : A \to C$, $g : B \to C$ there is exactly one homomorphism
$h : A * B \to C$ with $h \circ \iota_A = f$ and $h \circ \iota_B = g$
([**proof/fg-free-product-universal-property**](https://matsek-fer.github.io/library/proofs/fg-free-product-universal-property/)). The free group $F(X)$ has
its own universal property: a homomorphism out of $F(X)$ is a free choice
of images of the elements of $X$
([**proof/fg-free-group-universal-property**](https://matsek-fer.github.io/library/proofs/fg-free-group-universal-property/)).

Let $X$ and $Y$ be disjoint sets. Prove that

$$F(X) * F(Y) \cong F(X \cup Y).$$

Deduce that $F_m * F_n \cong F_{m+n}$, where $F_k$ denotes a free group
of rank $k$.
