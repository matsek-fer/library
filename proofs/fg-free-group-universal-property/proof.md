# Proof

## Existence

Extend $f$ to all letters by $f(x^{-1}) = f(x)^{-1}$, and for a word
$u = s_1 \cdots s_n$ put

$$\tilde\varphi(u) = f(s_1) f(s_2) \cdots f(s_n) \in H,$$

with $\tilde\varphi$ of the empty word equal to $e$.

An elementary move inserts or deletes a pair $s s^{-1}$ in $u$. In the
product this inserts or deletes $f(s) f(s^{-1}) = e$, so
$\tilde\varphi$ takes the same value on equivalent words. Hence it
defines a map $\varphi : F(X) \to H$ on equivalence classes.

For two words, $\tilde\varphi(uv) = \tilde\varphi(u)\tilde\varphi(v)$,
because the product for $uv$ is the product for $u$ followed by the
product for $v$. Multiplication in $F(X)$ is concatenation, so $\varphi$
is a homomorphism, and $\varphi(\iota(x)) = f(x)$ by definition.

## Uniqueness

Let $\psi : F(X) \to H$ be any homomorphism with $\psi \circ \iota = f$.
Then $\psi(\iota(x)^{-1}) = f(x)^{-1}$, and every element of $F(X)$ is a
product $s_1 \cdots s_n$ of letters, so

$$\psi(s_1 \cdots s_n) = f(s_1) \cdots f(s_n) = \varphi(s_1 \cdots s_n).$$

So $\psi = \varphi$. $\blacksquare$

## The bijection

The map $\varphi \mapsto \varphi \circ \iota$ is defined for every
homomorphism; that needs no proof, it is a composite of two maps.
Existence says it is surjective, uniqueness says it is injective.

## Proof of the corollary

Let $(F', \iota')$ be another group with a map $\iota' : X \to F'$ that
has the same property. Applying the property of $F(X)$ to $\iota'$ gives a
homomorphism $\alpha : F(X) \to F'$ with $\alpha \circ \iota = \iota'$,
and applying the property of $F'$ to $\iota$ gives
$\beta : F' \to F(X)$ with $\beta \circ \iota' = \iota$.

Then $\beta \circ \alpha$ is a homomorphism $F(X) \to F(X)$ with
$(\beta \circ \alpha) \circ \iota = \iota$. So is the identity. By
uniqueness, $\beta \circ \alpha = \mathrm{id}$. In the same way
$\alpha \circ \beta = \mathrm{id}$. So $\alpha$ is an isomorphism, and it
is the only isomorphism compatible with $\iota$ and $\iota'$, again by
uniqueness. $\blacksquare$
