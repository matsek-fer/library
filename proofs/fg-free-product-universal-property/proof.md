# Proof

## Uniqueness

The images $\iota_A(A)$ and $\iota_B(B)$ generate $A * B$, and $h$ is
prescribed on both. A homomorphism is determined by its values on a
generating set.

## Existence

Write $\varphi$ for $f$ on elements of $A$ and for $g$ on elements of
$B$. For a normal form $w = (g_1, \ldots, g_k)$ put

$$\pi(w) = \iota(g_1) \cdots \iota(g_k) \in A * B, \qquad \theta(w) = \varphi(g_1) \cdots \varphi(g_k) \in C,$$

both equal to the identity for the empty form. By the normal form theorem
every element of $A * B$ is $\pi(w)$ for exactly one $w$, so

$$h(\pi(w)) = \theta(w)$$

defines a map $h : A * B \to C$. The work is to show that it is a
homomorphism.

**Step 1: $h(\iota_A(a)\,p) = f(a)\,h(p)$ for all $a \in A$ and
$p \in A * B$.** Let $w$ be the normal form of $p$. Split it into a head
$u \in A$ and a tail $w_0$: if $w$ begins with a syllable of $A$, that
syllable is $u$ and $w_0$ is the rest; otherwise $u = e$ and $w_0 = w$.
Either way $w_0$ is empty or begins in $B$, and

$$\pi(w) = \iota_A(u)\,\pi(w_0), \qquad \theta(w) = f(u)\,\theta(w_0).$$

Then $\iota_A(a)\,p = \iota_A(au)\,\pi(w_0)$. Let $w'$ be $w_0$ with $au$
in front if $au \neq e$, and $w_0$ itself if $au = e$. It is a normal
form, and $\pi(w') = \iota_A(au)\,\pi(w_0)$, so it is the normal form of
$\iota_A(a)\,p$. Therefore

$$h(\iota_A(a)\,p) = \theta(w') = f(au)\,\theta(w_0) = f(a)\,f(u)\,\theta(w_0) = f(a)\,h(p).$$

The third equality is where $f$ being a homomorphism is used: it covers
merging $a$ into the first syllable and cancelling it, in one line.

In the same way $h(\iota_B(b)\,p) = g(b)\,h(p)$ for $b \in B$.

**Step 2: $h(qp) = h(q)h(p)$ for all $q, p$.** Write $q$ as a product of
$n$ elements of $\iota_A(A) \cup \iota_B(B)$ and induct on $n$. For
$n = 0$ there is nothing to prove, since $h(e) = e$. If
$q = \iota(c)\,q'$ with $q'$ a product of $n - 1$ such elements, then by
Step 1, twice, and the induction hypothesis,

$$h(\iota(c)\,q'p) = \varphi(c)\,h(q'p) = \varphi(c)\,h(q')\,h(p) = h(\iota(c)\,q')\,h(p).$$

**Step 3: the two triangles commute.** Taking $p = e$ in Step 1 gives
$h(\iota_A(a)) = f(a)$, and likewise $h(\iota_B(b)) = g(b)$.
$\blacksquare$

## Proof of the corollary

Let $(P, j_A, j_B)$ be another group with homomorphisms from $A$ and $B$
that has the same property. The property of $A * B$ applied to
$(j_A, j_B)$ gives $\alpha : A * B \to P$ with
$\alpha \circ \iota_A = j_A$ and $\alpha \circ \iota_B = j_B$. The
property of $P$ applied to $(\iota_A, \iota_B)$ gives
$\beta : P \to A * B$ the other way.

The composite $\beta \circ \alpha$ is a homomorphism from $A * B$ to
itself that agrees with the identity after $\iota_A$ and after
$\iota_B$. By uniqueness it is the identity. In the same way
$\alpha \circ \beta = \mathrm{id}_P$. So $\alpha$ is an isomorphism, and
it is the only one compatible with the four maps.

The property is word for word the definition of a coproduct of $A$ and
$B$ in the category of groups. $\blacksquare$
