# Solution

## (a) $\{a, ab\}$ is a basis of $F$

By the universal property of $F$ there are homomorphisms
$\varphi, \psi : F \to F$ with

$$\varphi(a) = a,\ \ \varphi(b) = ab, \qquad \psi(a) = a,\ \ \psi(b) = a^{-1}b.$$

Compute the composites on the generators:

$$\psi(\varphi(a)) = a, \qquad \psi(\varphi(b)) = \psi(a)\psi(b) = a \cdot a^{-1}b = b,$$

$$\varphi(\psi(a)) = a, \qquad \varphi(\psi(b)) = \varphi(a)^{-1}\varphi(b) = a^{-1} \cdot ab = b.$$

So $\psi \circ \varphi$ and $\varphi \circ \psi$ are homomorphisms
$F \to F$ that fix $a$ and $b$. The identity is another one, and a
homomorphism out of $F$ is determined by its values on $a$ and $b$. Hence
both composites are the identity and $\varphi$ is an automorphism of $F$.

Now let $\theta : F(p, q) \to F$ be the homomorphism with
$p \mapsto a$, $q \mapsto ab$, and let $\rho : F(p, q) \to F$ be the
renaming isomorphism $p \mapsto a$, $q \mapsto b$. Then $\theta$ and
$\varphi \circ \rho$ agree on $p$ and $q$, so
$\theta = \varphi \circ \rho$, a composite of two isomorphisms. That is
the statement that $F$ is free with basis $\{a, ab\}$.

## (b) $\{ab, ba\}$ is a basis of $H$

Write

$$P = ab, \quad P^{-1} = b^{-1}a^{-1}, \quad Q = ba, \quad Q^{-1} = a^{-1}b^{-1}.$$

Each is a reduced word of length 2 in $a, b$. Put two of them next to
each other. A cancellation at the junction needs the last letter of the
first word to be inverse to the first letter of the second:

| word | first letter | last letter |
| --- | --- | --- |
| $P$ | $a$ | $b$ |
| $P^{-1}$ | $b^{-1}$ | $a^{-1}$ |
| $Q$ | $b$ | $a$ |
| $Q^{-1}$ | $a^{-1}$ | $b^{-1}$ |

- After $P$ (ends in $b$) a cancellation needs a word starting with
  $b^{-1}$: only $P^{-1}$.
- After $P^{-1}$ (ends in $a^{-1}$) it needs a word starting with $a$:
  only $P$.
- After $Q$ (ends in $a$) it needs a word starting with $a^{-1}$: only
  $Q^{-1}$.
- After $Q^{-1}$ (ends in $b^{-1}$) it needs a word starting with $b$:
  only $Q$.

So a cancellation happens only between a word and its own inverse.

Now take a non-empty reduced word in $P$ and $Q$: a product
$g_1 g_2 \cdots g_k$, $k \ge 1$, of the four words above in which no
$g_i$ is followed by its inverse. Written out in $a$ and $b$ it has
$2k$ letters, and by the table nothing cancels at any junction. So it is
a reduced word of length $2k > 0$ in $F$, and therefore not $e$.

This shows that the surjective homomorphism $F(p, q) \to H$,
$p \mapsto ab$, $q \mapsto ba$, has trivial kernel: a non-trivial element
of the kernel would be a non-empty reduced word in $p, q$ whose image is
$e$. So $H$ is free with basis $\{ab, ba\}$.

## $H \neq F$

Let $\varepsilon : F \to \mathbb{Z}/2\mathbb{Z}$ be the homomorphism with
$\varepsilon(a) = \varepsilon(b) = 1$. Then
$\varepsilon(ab) = \varepsilon(ba) = 1 + 1 = 0$, so
$H \subseteq \ker\varepsilon$. But $\varepsilon(a) = 1$, so
$a \notin H$. $\blacksquare$

**Remark.** So a free group of rank 2 has a proper subgroup that is again
free of rank 2. Two elements can generate a free group of rank 2 without
generating the whole group.
