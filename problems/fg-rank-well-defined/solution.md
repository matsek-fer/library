# Solution

For a group $G$ let $n(G)$ be the number of homomorphisms
$G \to \mathbb{Z}/2\mathbb{Z}$.

**Isomorphic groups have the same $n$.** If $\alpha : G \to G'$ is an
isomorphism, then $\psi \mapsto \psi \circ \alpha$ is a map from
homomorphisms $G' \to \mathbb{Z}/2\mathbb{Z}$ to homomorphisms
$G \to \mathbb{Z}/2\mathbb{Z}$, and $\varphi \mapsto \varphi \circ \alpha^{-1}$
is its inverse. So $n(G) = n(G')$.

**For a free group, $n$ counts maps.** By the universal property, a
homomorphism $F(X) \to \mathbb{Z}/2\mathbb{Z}$ is the same thing as a map
of sets $X \to \mathbb{Z}/2\mathbb{Z}$: each map extends, and in exactly
one way. There are $2^{|X|}$ such maps. So

$$n(F(X)) = 2^{|X|}.$$

**Conclusion.** If $F(X) \cong F(Y)$, then $2^{|X|} = 2^{|Y|}$, and
therefore $|X| = |Y|$. $\blacksquare$

**Remark.** The number $|X|$ is called the *rank* of $F(X)$; the problem
shows it depends only on the group. The same proof works with any finite
group of order at least 2 in place of $\mathbb{Z}/2\mathbb{Z}$.
