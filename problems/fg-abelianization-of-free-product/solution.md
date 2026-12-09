# Solution

## (a) The abelianization and its property

**$[G, G]$ is normal.** A conjugate of a commutator is a commutator:

$$x[g, h]x^{-1} = [xgx^{-1}, xhx^{-1}].$$

So conjugation by $x$ maps the generating set of $[G, G]$ into itself,
hence maps $[G, G]$ into itself.

**$G^{\mathrm{ab}}$ is abelian.** For $g, h \in G$ we have
$ghg^{-1}h^{-1} \in [G, G]$, so $gh$ and $hg$ lie in the same coset:
$\pi_G(g)\pi_G(h) = \pi_G(h)\pi_G(g)$.

**The factoring property.** Let $f : G \to C$ with $C$ abelian. Then

$$f([g, h]) = f(g)f(h)f(g)^{-1}f(h)^{-1} = e,$$

so every commutator lies in $\ker f$, and therefore
$[G, G] \subseteq \ker f$. Hence $\bar f(g[G, G]) = f(g)$ is a
well-defined homomorphism with $\bar f \circ \pi_G = f$. It is the only
one, because $\pi_G$ is surjective: the values of $\bar f$ are forced.

## (b) The abelianization of $A * B$

Write $G = A * B$ with inclusions $\iota_A, \iota_B$, and
$Q = A^{\mathrm{ab}} \times B^{\mathrm{ab}}$. By the universal property of
the free product there is a homomorphism $q : G \to Q$ with

$$q(\iota_A(a)) = (\pi_A(a), e), \qquad q(\iota_B(b)) = (e, \pi_B(b)).$$

It is surjective: its image contains all $(u, e)$ and all $(e, v)$, and
these generate $Q$.

**$(Q, q)$ has the factoring property of (a).** Let $f : G \to C$ be a
homomorphism to an abelian group. By (a) applied to $A$ and to $B$,

$$f \circ \iota_A = f_A \circ \pi_A, \qquad f \circ \iota_B = f_B \circ \pi_B$$

for homomorphisms $f_A : A^{\mathrm{ab}} \to C$ and
$f_B : B^{\mathrm{ab}} \to C$. Define

$$\bar f : Q \to C, \qquad \bar f(u, v) = f_A(u)\,f_B(v).$$

This is a homomorphism because $C$ is abelian:

$$\bar f(uu', vv') = f_A(u)f_A(u')f_B(v)f_B(v') = f_A(u)f_B(v) \cdot f_A(u')f_B(v').$$

The homomorphisms $\bar f \circ q$ and $f$ agree on $\iota_A(A)$ and on
$\iota_B(B)$, which generate $G$, so $\bar f \circ q = f$. And
$\bar f$ is the only such homomorphism because $q$ is surjective.

**Two groups with the factoring property are isomorphic.** $Q$ is
abelian, so (a) gives $\bar q : G^{\mathrm{ab}} \to Q$ with
$\bar q \circ \pi_G = q$. And $G^{\mathrm{ab}}$ is abelian, so the
property of $Q$ gives $\bar\pi : Q \to G^{\mathrm{ab}}$ with
$\bar\pi \circ q = \pi_G$. Then

$$\bar\pi\,\bar q\,\pi_G = \bar\pi\,q = \pi_G, \qquad \bar q\,\bar\pi\,q = \bar q\,\pi_G = q.$$

Since $\pi_G$ and $q$ are surjective, $\bar\pi\bar q = \mathrm{id}$ and
$\bar q\bar\pi = \mathrm{id}$. So

$$(A * B)^{\mathrm{ab}} \cong A^{\mathrm{ab}} \times B^{\mathrm{ab}}.$$

## (c) Two applications

An isomorphism $G \to G'$ maps commutators to commutators, so it maps
$[G, G]$ onto $[G', G']$ and induces an isomorphism
$G^{\mathrm{ab}} \cong G'^{\mathrm{ab}}$. So isomorphic groups have
isomorphic abelianizations.

A cyclic group is abelian, so it is its own abelianization. By (b),

$$(\mathbb{Z}/m\mathbb{Z} * \mathbb{Z}/n\mathbb{Z})^{\mathrm{ab}} \cong \mathbb{Z}/m\mathbb{Z} \times \mathbb{Z}/n\mathbb{Z}.$$

**The two free products are different.** For $(m, n) = (2, 3)$ the
abelianization has 6 elements, for $(2, 2)$ it has 4. So
$\mathbb{Z}/2\mathbb{Z} * \mathbb{Z}/3\mathbb{Z}$ and
$\mathbb{Z}/2\mathbb{Z} * \mathbb{Z}/2\mathbb{Z}$ are not isomorphic.

**When is it cyclic?** Let $d = \gcd(m, n)$.

- If $d = 1$, the element $(1, 1)$ has order
  $\operatorname{lcm}(m, n) = mn$, so the group of order $mn$ is cyclic.
- If $d > 1$, every element $(u, v)$ satisfies
  $\operatorname{lcm}(m, n) \cdot (u, v) = 0$, and
  $\operatorname{lcm}(m, n) = mn/d < mn$. So no element has order $mn$,
  and the group is not cyclic. $\blacksquare$
