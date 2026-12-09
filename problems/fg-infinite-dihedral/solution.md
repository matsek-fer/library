# Solution

Throughout, $t = ab$. Since $a^{-1} = a$ and $b^{-1} = b$, we have
$t^{-1} = ba$.

## (a) $ab$ has infinite order

Let $\alpha$ and $\beta$ be the permutations of $\mathbb{Z}$

$$\alpha(x) = -x, \qquad \beta(x) = 1 - x.$$

Both are their own inverse, so $\alpha^2 = \beta^2 = \mathrm{id}$, and by
von Dyck's theorem there is a homomorphism
$\varphi : G \to \operatorname{Sym}(\mathbb{Z})$ with
$\varphi(a) = \alpha$, $\varphi(b) = \beta$. Then

$$\varphi(t)(x) = \alpha(\beta(x)) = -(1 - x) = x - 1.$$

So $\varphi(t^n)$ is the translation $x \mapsto x - n$, which is not the
identity for $n \neq 0$. Hence $t^n \neq e$ for $n \neq 0$: the element
$ab$ has infinite order.

## (b) A list of all elements

**Every element is on the list.** An element of $G$ is a product of
letters $a$ and $b$ (no inverses are needed). Whenever two equal letters
are adjacent, delete them, using $a^2 = b^2 = e$. What remains alternates
between $a$ and $b$, so it is one of

$$(ab)^n, \qquad (ab)^n a, \qquad (ba)^n, \qquad (ba)^n b \qquad (n \ge 0).$$

The first two are $t^n$ and $t^n a$. The third is $t^{-n}$. For the
fourth, insert $aa = e$ at the end:
$(ba)^n b = (ba)^n b\,a\,a = (ba)^{n+1} a = t^{-(n+1)} a$. So every
element is $t^k$ or $t^k a$ for some $k \in \mathbb{Z}$.

**No element is on the list twice.** Apply $\varphi$ from (a):

$$\varphi(t^k)(x) = x - k, \qquad \varphi(t^k a)(x) = -x - k.$$

These permutations of $\mathbb{Z}$ are pairwise different: the first kind
are translations and the second kind are not, and within each kind the
value at $x = 0$ recovers $k$. So the elements $t^k$, $t^k a$
($k \in \mathbb{Z}$) are pairwise different.

**$\langle t \rangle$ is normal of index 2.** Conjugating by the
generators,

$$a t a^{-1} = a(ab)a = ba = t^{-1}, \qquad b t b^{-1} = b(ab)b = ba = t^{-1}.$$

So $a$ and $b$ normalize $\langle t \rangle$, and they generate $G$. By
the list, $G$ is the disjoint union of $\langle t \rangle$ and
$\langle t \rangle a$: two cosets.

## (c) The other presentation

Let $D = \langle r, s \mid s^2 = e,\ srs = r^{-1} \rangle$.

**A map $G \to D$.** In $D$ we have $s^2 = e$ and
$(sr)^2 = (srs)r = r^{-1}r = e$. By von Dyck there is a homomorphism
$\varphi' : G \to D$ with $a \mapsto s$, $b \mapsto sr$.

**A map $D \to G$.** In $G$ we have $a^2 = e$ and
$a(ab)a = ba = (ab)^{-1}$. By von Dyck there is a homomorphism
$\psi : D \to G$ with $s \mapsto a$, $r \mapsto ab$.

**They are inverse to each other.** On generators,

$$\psi\varphi'(a) = a, \qquad \psi\varphi'(b) = \psi(s)\psi(r) = a \cdot ab = b,$$

$$\varphi'\psi(s) = s, \qquad \varphi'\psi(r) = \varphi'(a)\varphi'(b) = s \cdot sr = r.$$

A homomorphism that fixes a generating set is the identity. So
$\varphi'$ is an isomorphism.

## (d) No free subgroup of rank 2

Suppose $K \le G$ is free of rank 2, with $u, v$ as in the statement.

Let $M = K \cap \langle t \rangle$. It is abelian, being a subgroup of a
cyclic group. The map $K \to G/\langle t \rangle$ has kernel $M$, and
$G/\langle t \rangle$ has order 2, so $M$ is a normal subgroup of $K$
with $K/M$ of order 1 or 2. In a group of order 1 or 2 every square is
trivial, so

$$u^2 \in M \qquad \text{and} \qquad v^2 \in M.$$

Since $M$ is abelian, $u^2 v^2 = v^2 u^2$, that is

$$u^2 v^2 u^{-2} v^{-2} = e.$$

But $u u v v u^{-1} u^{-1} v^{-1} v^{-1}$ is a non-empty reduced word in
$u, v$. That contradicts the assumption on $u$ and $v$.
$\blacksquare$

**Remark.** So $G$ is "almost abelian": it has an infinite cyclic
subgroup of index 2. Compare the group
$\langle a, b \mid a^2 = e,\ b^3 = e \rangle$, which looks similar and
does contain a free subgroup of rank 2
([**problem/fg-commutator-subgroup-free**](https://matsek-fer.github.io/library/problems/fg-commutator-subgroup-free/)).
