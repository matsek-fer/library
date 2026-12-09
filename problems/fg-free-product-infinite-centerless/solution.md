# Solution

## (a) $ab$ has infinite order

For $n \ge 1$,

$$(ab)^n = a \cdot b \cdot a \cdot b \cdots a \cdot b$$

is a sequence of $2n$ non-identity syllables taken alternately from $A$
and $B$. That is a normal form of length $2n > 0$, and the normal form of
the identity is the empty one. By uniqueness $(ab)^n \neq e$ for every
$n \ge 1$. So $ab$ has infinite order, and $A * B$ is infinite.

## (b) The centre is trivial

Let $z \neq e$, with normal form $g_1 g_2 \cdots g_k$, $k \ge 1$. The two
factors play symmetric roles, so we may assume $g_1 \in A$. Choose
$b \in B$ with $b \neq e$; this is possible because $B$ is non-trivial.
We show $bz \neq zb$.

**The element $bz$.** Since $g_1 \in A$, the sequence
$b, g_1, \ldots, g_k$ alternates. So it is the normal form of $bz$: it
has length $k + 1$ and its first syllable lies in $B$.

**The element $zb$.** Look at the last syllable $g_k$.

- If $g_k \in A$, then $g_1, \ldots, g_k, b$ is the normal form of
  $zb$. It has length $k + 1$, and its first syllable $g_1$ lies in $A$.
- If $g_k \in B$, then $zb = g_1 \cdots g_{k-1}(g_k b)$, and the last two
  factors merge into one element of $B$. If $g_k b \neq e$ this is a
  normal form of length $k$; if $g_k b = e$ it is one of length
  $k - 1$.

In the first case the normal forms of $bz$ and $zb$ begin in different
factors; in the second they have different lengths. By uniqueness
$bz \neq zb$ in both cases.

So no element other than $e$ is central. $\blacksquare$
