# Solution

## (a) $B \cong T$

**A map $T \to B$.** Put $A = xyx$ and $C = xy$ in $B$. Then

$$C^3 = xy \cdot xy \cdot xy = (xyx)(yxy) = (xyx)(xyx) = A^2,$$

using the relation $yxy = xyx$ of $B$. So $A^2 = C^3$, and von Dyck gives
a homomorphism $\varphi : T \to B$ with $\varphi(a) = xyx$,
$\varphi(b) = xy$.

**A map $B \to T$.** Put $X = b^{-1}a$ and $Y = a^{-1}b^2$ in $T$. Then

$$XYX = b^{-1}a \cdot a^{-1}b^2 \cdot b^{-1}a = b^{-1} b^2 b^{-1} a = a,$$

$$YXY = a^{-1}b^2 \cdot b^{-1}a \cdot a^{-1}b^2 = a^{-1} b^2 b^{-1} b^2 = a^{-1}b^3 = a^{-1}a^2 = a,$$

using the relation $b^3 = a^2$ of $T$. So $XYX = YXY$, and von Dyck gives
a homomorphism $\psi : B \to T$ with $\psi(x) = b^{-1}a$,
$\psi(y) = a^{-1}b^2$.

**They are inverse to each other.** On the generators of $T$:

$$\psi\varphi(a) = \psi(x)\psi(y)\psi(x) = XYX = a, \qquad \psi\varphi(b) = \psi(x)\psi(y) = b^{-1}a \cdot a^{-1}b^2 = b.$$

On the generators of $B$:

$$\varphi\psi(x) = \varphi(b)^{-1}\varphi(a) = (xy)^{-1}(xyx) = x,$$

$$\varphi\psi(y) = \varphi(a)^{-1}\varphi(b)^2 = (xyx)^{-1}(xy)(xy) = x^{-1}y^{-1}x^{-1} \cdot xyxy = x^{-1}y^{-1} \cdot yxy = y.$$

A homomorphism that fixes a generating set is the identity, so
$\psi\varphi = \mathrm{id}_T$ and $\varphi\psi = \mathrm{id}_B$.

## (b) Infinite and non-abelian

**Infinite.** In $\mathbb{Z}$ put $x \mapsto 1$, $y \mapsto 1$. The
relation becomes $1 + 1 + 1 = 1 + 1 + 1$, so von Dyck gives a
homomorphism $B \to \mathbb{Z}$. It is surjective, so $B$ is infinite.

**Non-abelian.** In $S_3$ put $x \mapsto (1\,2)$, $y \mapsto (2\,3)$.
Composing from right to left,

$$(1\,2)(2\,3)(1\,2) = (1\,3) = (2\,3)(1\,2)(2\,3).$$

So the relation holds and von Dyck gives a homomorphism $B \to S_3$. Two
different transpositions generate $S_3$, so it is surjective. A group
with a non-abelian quotient is not abelian.

## (c) The centre and the quotient

**$z$ is central.** $z = a^2$ commutes with $a$. Also $z = b^3$, so it
commutes with $b$. An element that commutes with a generating set is
central. In particular $\langle z \rangle$ is a normal subgroup.

**The quotient.** Let $P = \langle a, b \mid a^2 = e,\ b^3 = e \rangle$;
to keep the two groups apart write $\bar a, \bar b$ for its generators.

In $P$ we have $\bar a^2 = e = \bar b^3$, so the relation of $T$ holds
and there is a homomorphism $\pi : T \to P$ with $a \mapsto \bar a$,
$b \mapsto \bar b$. Since $\pi(z) = \bar a^2 = e$, it factors through a
homomorphism

$$\bar\pi : T/\langle z \rangle \to P.$$

In $T/\langle z \rangle$ the images of $a$ and $b$ satisfy
$a^2 = z \equiv e$ and $b^3 = z \equiv e$. So there is a homomorphism

$$\sigma : P \to T/\langle z \rangle, \qquad \bar a \mapsto a\langle z \rangle, \quad \bar b \mapsto b\langle z \rangle.$$

The composites $\bar\pi\sigma$ and $\sigma\bar\pi$ fix the generators, so
they are identities, and $\bar\pi$ is an isomorphism.
$\blacksquare$

**Remark.** $B$ is the braid group on three strands, and $T$ is the group
of the trefoil knot. The quotient in (c) is the modular group
$\operatorname{PSL}_2(\mathbb{Z})$ ([**problem/fg-modular-group**](https://matsek-fer.github.io/library/problems/fg-modular-group/)).
