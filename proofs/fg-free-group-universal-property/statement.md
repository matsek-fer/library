# The universal property of a free group

Let $X$ be a set and $F(X)$ the free group on $X$: its elements are words
in the letters $x^{\pm 1}$ up to insertion and deletion of pairs
$s s^{-1}$, multiplied by concatenation
([**proof/fg-reduced-words**](https://matsek-fer.github.io/library/proofs/fg-reduced-words/)). Let $\iota : X \to F(X)$ send $x$ to the
one-letter word $x$.

**Theorem.** For every group $H$ and every map of sets $f : X \to H$ there
is exactly one homomorphism $\varphi : F(X) \to H$ with
$\varphi(\iota(x)) = f(x)$ for all $x \in X$.

Equivalently, restriction to the generators,

$$\operatorname{Hom}(F(X), H) \to \operatorname{Map}(X, H), \qquad \varphi \mapsto \varphi \circ \iota,$$

is a bijection: a homomorphism out of a free group is a free choice of
where the generators go.

**Corollary.** The pair $(F(X), \iota)$ is determined by this property up
to a unique isomorphism.
