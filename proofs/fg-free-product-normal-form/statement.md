# The free product and its normal form

Let $A$ and $B$ be groups, regarded as disjoint sets. A **normal form** is
a finite sequence

$$(g_1, g_2, \ldots, g_k), \qquad k \ge 0,$$

in which every $g_i$ is a non-identity element of $A$ or of $B$, and
neighbours $g_i$, $g_{i+1}$ come from different groups. The $g_i$ are
called **syllables**, and $k$ is the **length**. The empty sequence is the
normal form of length $0$.

**Theorem.** There is a group $A * B$ with homomorphisms
$\iota_A : A \to A * B$ and $\iota_B : B \to A * B$ such that every
element of $A * B$ can be written as

$$\iota(g_1)\,\iota(g_2) \cdots \iota(g_k)$$

for exactly one normal form $(g_1, \ldots, g_k)$, where $\iota$ means
$\iota_A$ or $\iota_B$ according to where $g_i$ lives. The identity
corresponds to the empty normal form.

In particular $\iota_A$ and $\iota_B$ are injective, their images generate
$A * B$ and meet only in the identity. The group $A * B$ is the **free
product** of $A$ and $B$. One usually drops $\iota$ and writes an element
as $g_1 g_2 \cdots g_k$.

The theorem is used almost always in one direction: a non-empty normal
form is never the identity, and two different normal forms are different
elements.
