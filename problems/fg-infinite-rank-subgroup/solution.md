# Solution

## (a) No reduced word in the $c_n$ is trivial

Note first that $c_n^{-1} = b^n a^{-1} b^{-n}$, so

$$c_n^{\varepsilon} = b^n a^{\varepsilon} b^{-n} \qquad (\varepsilon = \pm 1).$$

Take a non-empty reduced word in the $c_n$:

$$w = c_{n_1}^{\varepsilon_1} c_{n_2}^{\varepsilon_2} \cdots c_{n_k}^{\varepsilon_k}, \qquad k \ge 1,$$

where "reduced" means that we never have both $n_{i+1} = n_i$ and
$\varepsilon_{i+1} = -\varepsilon_i$. Writing it out in $a$ and $b$ and
merging the powers of $b$ at each junction,

$$w = b^{n_1} a^{\varepsilon_1} b^{\,n_2 - n_1} a^{\varepsilon_2} b^{\,n_3 - n_2} \cdots b^{\,n_k - n_{k-1}} a^{\varepsilon_k} b^{-n_k}.$$

Look at two consecutive letters $a^{\varepsilon_i}$ and
$a^{\varepsilon_{i+1}}$.

- If $n_{i+1} \neq n_i$, a non-trivial power of $b$ stands between them,
  so they are not adjacent.
- If $n_{i+1} = n_i$, they are adjacent, but then
  $\varepsilon_{i+1} = \varepsilon_i$ because $w$ is reduced in the
  $c_n$. So they are equal letters and do not cancel.

Hence the expression above, with the trivial powers of $b$ removed, is a
reduced word in $a, b$. It contains exactly $k \ge 1$ letters
$a^{\pm 1}$, so it is not the empty word, and $w \neq e$ by uniqueness of
reduced words.

In particular the $c_n$ are pairwise distinct, and the set
$\{c_n\}$ is a free basis of the subgroup it generates: a free group of
infinite rank inside $F(a, b)$.

## (b) Every finite rank

Fix $m \ge 1$ and let $H_m = \langle c_1, \ldots, c_m \rangle$. A
non-empty reduced word in $c_1, \ldots, c_m$ is in particular a non-empty
reduced word in all the $c_n$, so it is not $e$ by (a). So
$\{c_1, \ldots, c_m\}$ is a free basis of $H_m$, and $H_m$ is a free
group of rank $m$. $\blacksquare$

**Remark.** Free groups of different finite ranks are not isomorphic
([**problem/fg-rank-well-defined**](https://matsek-fer.github.io/library/problems/fg-rank-well-defined/)). So $F(a, b)$, of rank 2, contains
subgroups isomorphic to free groups of every rank, including ranks larger
than its own. Nothing like this happens for vector spaces or for free
abelian groups.
