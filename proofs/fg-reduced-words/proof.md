# Proof

Existence in (a) and all of (b) are bookkeeping. The content is
uniqueness: a word can usually be reduced in several orders, and it is not
obvious that every order ends at the same place. The proof avoids
comparing orders. It lets words act on something and reads the reduced
word off the action.

## Every word is equivalent to a reduced word

If a word is not reduced, it contains a pair $s s^{-1}$; delete it. Each
deletion shortens the word by two letters, so after finitely many
deletions no such pair is left, and the result is a reduced word
equivalent to the one we started with.

## At most one reduced word

Let $R$ be the set of all reduced words. For a letter
$s \in X \cup X^{-1}$ define a map $\lambda_s : R \to R$ by

$$\lambda_s(w) = \begin{cases} s w & \text{if } w \text{ does not begin with } s^{-1}, \\ w' & \text{if } w = s^{-1} w'. \end{cases}$$

In the first case $sw$ is reduced, because $w$ is and the new junction is
not a pair $s s^{-1}$. In the second case $w'$ is a piece of a reduced
word. So $\lambda_s$ does map $R$ to $R$.

**Claim 1: $\lambda_{s^{-1}} \circ \lambda_s$ is the identity of $R$.**
Take $w \in R$.

- If $w$ does not begin with $s^{-1}$, then $\lambda_s(w) = sw$, which
  begins with $s = (s^{-1})^{-1}$. So $\lambda_{s^{-1}}$ deletes that
  letter and returns $w$.
- If $w = s^{-1} w'$, then $\lambda_s(w) = w'$. Since $w$ is reduced, $w'$
  does not begin with $s$. So $\lambda_{s^{-1}}$ puts $s^{-1}$ in front of
  $w'$ and returns $w$.

Applying the claim to the letter $s^{-1}$ gives
$\lambda_s \circ \lambda_{s^{-1}} = \mathrm{id}$ as well. In particular
every $\lambda_s$ is a bijection of $R$.

For a word $u = s_1 s_2 \cdots s_n$ put

$$\Lambda(u) = \lambda_{s_1} \circ \lambda_{s_2} \circ \cdots \circ \lambda_{s_n},$$

with $\Lambda$ of the empty word equal to the identity.

**Claim 2: equivalent words have the same $\Lambda$.** An elementary move
inserts or deletes a pair $s s^{-1}$ in the word, hence inserts or deletes
$\lambda_s \circ \lambda_{s^{-1}}$ in the composite. By Claim 1 that is
the identity, so the composite does not change.

**Claim 3: if $w$ is reduced, then $\Lambda(w)$ sends the empty word to
$w$.** Write $w = s_1 \cdots s_n$ and apply the maps from the right.
First $\lambda_{s_n}$ sends the empty word to $s_n$. Suppose we have
reached $s_{i+1} \cdots s_n$. It begins with $s_{i+1}$, and
$s_{i+1} \neq s_i^{-1}$ because $w$ is reduced, so $\lambda_{s_i}$ puts
$s_i$ in front. After $n$ steps we have $w$.

Now let $w$ and $w'$ be equivalent reduced words. By Claim 2,
$\Lambda(w) = \Lambda(w')$, and by Claim 3

$$w = \Lambda(w)(\varnothing) = \Lambda(w')(\varnothing) = w'.$$

This proves (a).

## The group structure

If $u$ is equivalent to $u'$ and $v$ to $v'$, then $uv$ is equivalent to
$u'v'$: do the moves that turn $u$ into $u'$ inside the first half, then
the moves that turn $v$ into $v'$ inside the second. So the class of $uv$
depends only on the classes of $u$ and $v$, and multiplication on $F(X)$
is well defined.

It is associative because concatenation of strings is. The class of the
empty word is an identity. The class of $s_1 \cdots s_n$ has the class of
$s_n^{-1} \cdots s_1^{-1}$ as inverse: in

$$s_1 \cdots s_n \, s_n^{-1} \cdots s_1^{-1}$$

delete the middle pair $s_n s_n^{-1}$, then $s_{n-1} s_{n-1}^{-1}$, and so
on down to the empty word; the product in the other order is handled the
same way. $\blacksquare$

**Remark.** Claims 1 and 2 say that $\Lambda$ is a homomorphism from
$F(X)$ to the group of permutations of $R$, and Claim 3 says it is
injective. The free group was shown to be what it should be by exhibiting
it as a group of permutations. The same device proves the normal form
theorem for free products ([**proof/fg-free-product-normal-form**](https://matsek-fer.github.io/library/proofs/fg-free-product-normal-form/)).
