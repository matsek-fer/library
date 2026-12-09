# The modular group is a free product

Let $\operatorname{SL}_2(\mathbb{Z})$ be the group of $2 \times 2$ integer
matrices of determinant 1, and

$$\operatorname{PSL}_2(\mathbb{Z}) = \operatorname{SL}_2(\mathbb{Z})/\{\pm I\}$$

the **modular group**. Let $\Omega = \mathbb{R} \setminus \mathbb{Q}$ be
the set of irrational numbers, and

$$S = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}, \qquad T = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}, \qquad U = ST = \begin{pmatrix} 0 & -1 \\ 1 & 1 \end{pmatrix}.$$

Write $s, t, u$ for the images of $S, T, U$ in
$\operatorname{PSL}_2(\mathbb{Z})$.

**(a)** For
$M = \begin{pmatrix} \alpha & \beta \\ \gamma & \delta \end{pmatrix} \in \operatorname{SL}_2(\mathbb{Z})$
and $z \in \Omega$ put

$$M \cdot z = \frac{\alpha z + \beta}{\gamma z + \delta}.$$

Prove that this is an action of $\operatorname{SL}_2(\mathbb{Z})$ on
$\Omega$ and that $M$ acts as the identity exactly when $M = \pm I$. So
$\operatorname{PSL}_2(\mathbb{Z})$ acts on $\Omega$ and only $e$ acts
trivially.

**(b)** Prove that $S^2 = U^3 = -I$, so that $s^2 = u^3 = e$. Check that
$s(z) = -1/z$, $u(z) = -1/(z + 1)$, $u^2(z) = -1 - 1/z$ and $su = t$,
where $t(z) = z + 1$.

**(c)** Prove that $\operatorname{SL}_2(\mathbb{Z}) = \langle S, T \rangle$.
Deduce $\operatorname{PSL}_2(\mathbb{Z}) = \langle s, u \rangle$.

**(d)** Let $P$ and $N$ be the sets of positive and of negative
irrationals. Prove that $s(P) \subseteq N$, $s(N) \subseteq P$, and that
$u(P)$ and $u^2(P)$ are *proper* subsets of $N$.

**(e)** Let $G = \mathbb{Z}/2\mathbb{Z} * \mathbb{Z}/3\mathbb{Z}$ be the
free product of a group $\langle a \rangle$ of order 2 and a group
$\langle b \rangle$ of order 3. Prove that $a \mapsto s$, $b \mapsto u$
defines an isomorphism $G \to \operatorname{PSL}_2(\mathbb{Z})$. You may
use the universal property and the normal form theorem of the free
product ([**proof/fg-free-product-universal-property**](https://matsek-fer.github.io/library/proofs/fg-free-product-universal-property/),
[**proof/fg-free-product-normal-form**](https://matsek-fer.github.io/library/proofs/fg-free-product-normal-form/)).

**(f)** Deduce that $ab$ has infinite order in $G$. Using that the
commutator subgroup of $G$ has index 6 and is free on $abab^2$ and
$ab^2ab$ ([**problem/fg-commutator-subgroup-free**](https://matsek-fer.github.io/library/problems/fg-commutator-subgroup-free/)), show that the
commutator subgroup of $\operatorname{PSL}_2(\mathbb{Z})$ has index 6 and
is free on the images of

$$\begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix} \qquad \text{and} \qquad \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}.$$
