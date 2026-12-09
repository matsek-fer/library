# The universal property of a free product

Let $A$ and $B$ be groups and $A * B$ their free product, with the
inclusions $\iota_A : A \to A * B$ and $\iota_B : B \to A * B$. Recall the
normal form theorem ([**proof/fg-free-product-normal-form**](https://matsek-fer.github.io/library/proofs/fg-free-product-normal-form/)): every element
of $A * B$ is $\iota(g_1) \cdots \iota(g_k)$ for exactly one sequence of
non-identity elements $g_i$ taken alternately from $A$ and $B$.

**Theorem.** For every group $C$ and every pair of homomorphisms
$f : A \to C$ and $g : B \to C$ there is exactly one homomorphism
$h : A * B \to C$ with

$$h \circ \iota_A = f \qquad \text{and} \qquad h \circ \iota_B = g.$$

So a homomorphism out of $A * B$ is the same thing as a pair of
homomorphisms, one out of $A$ and one out of $B$.

**Corollary.** The triple $(A * B, \iota_A, \iota_B)$ is determined by this
property up to a unique isomorphism. In the language of categories,
$A * B$ is the coproduct of $A$ and $B$ in the category of groups.
