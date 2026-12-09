# Solution

## The first group

Let $G = \langle a, b \mid ab = ba \rangle$.

**A homomorphism to $\mathbb{Z} \times \mathbb{Z}$.** In
$\mathbb{Z} \times \mathbb{Z}$ the elements $(1, 0)$ and $(0, 1)$ commute.
By von Dyck's theorem there is a homomorphism

$$\varphi : G \to \mathbb{Z} \times \mathbb{Z}, \qquad \varphi(a) = (1, 0), \quad \varphi(b) = (0, 1).$$

It is surjective because $(1, 0)$ and $(0, 1)$ generate.

**Every element of $G$ is $a^i b^j$.** An element of $G$ is a product of
letters $a^{\pm 1}, b^{\pm 1}$. From $ab = ba$ it follows that $a^{-1}$
and $b^{-1}$ commute with $a$ and $b$ as well. So the letters can be
reordered, all powers of $a$ first, giving $a^i b^j$ with
$i, j \in \mathbb{Z}$.

**$\varphi$ is injective.** If $g = a^i b^j$ and $\varphi(g) = (0, 0)$,
then $(i, j) = (0, 0)$, so $g = e$.

So $\varphi$ is an isomorphism.

## The second group

Let $G = \langle a, b \mid a^m = e,\ b^n = e,\ ab = ba \rangle$. In
$\mathbb{Z}/m\mathbb{Z} \times \mathbb{Z}/n\mathbb{Z}$ the elements
$(1, 0)$ and $(0, 1)$ commute, $m \cdot (1, 0) = 0$ and
$n \cdot (0, 1) = 0$. So von Dyck's theorem gives a surjective
homomorphism

$$\varphi : G \to \mathbb{Z}/m\mathbb{Z} \times \mathbb{Z}/n\mathbb{Z}, \qquad a \mapsto (1, 0), \quad b \mapsto (0, 1).$$

As before every element of $G$ is $a^i b^j$, and now $a^m = e$ and
$b^n = e$ let us take $0 \le i < m$ and $0 \le j < n$. So $G$ has at most
$mn$ elements. A surjection from a set with at most $mn$ elements onto a
set with exactly $mn$ elements is a bijection. So $\varphi$ is an
isomorphism. $\blacksquare$

**The pattern.** Both halves were needed. The relations gave an upper
bound: every element has the shape $a^i b^j$. They cannot tell whether
different shapes are different elements. The homomorphism to a group we
know gave the lower bound.
