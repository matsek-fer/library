A groupoid proof of the Nielsen–Schreier theorem that assumes no groupoid
background: groupoids are built from scratch, and no word is ever reduced or
cancelled. Tests/teaches: the universal property of a free group used as a
working tool rather than a definition to unpack (it is applied to an
auxiliary group of "permutation plus arrow-assignment" pairs to prove that
an action groupoid is free), realising a subgroup as a vertex group (the
stabilizer of a point in the action groupoid of G on G/H, so the subgroup
becomes the loops at one base point), the Schreier graph as the generating
graph, and contraction of a spanning tree to show that the loop group of a
free groupoid on a connected graph is free on the edges outside the tree.
Instantiates the principle that a subgroup problem can be turned into a
covering-space problem on a graph, where freeness is the statement that a
connected graph has a spanning tree, and that multiple base points (the
many objects of a groupoid) make the argument natural where a single base
point forces cancellation bookkeeping. Delivers the explicit Schreier
generators $t_{sx}^{-1} s\, t_x$, the index formula
$\operatorname{rk} H = 1 + n(r-1)$ from counting edges outside a tree, and a
worked example (even-length words in $F(a,b)$ are free on $a^2$, $a^{-1}b$,
$ba$). Common failures: confusing the group element $g$ with the arrow
$(g,x)$, ordering composition left-to-right when it is right-to-left,
forgetting that a free groupoid on a graph with several vertices is not a
group, and treating the spanning tree as a choice that matters (any tree
gives a basis; the basis depends on it). Difficulty 4 — requires comfort
with free groups via their universal property, cosets and group actions,
and tolerates no prior category theory; the argument is long but each step
is elementary. Natural complement to the coset-partition and orbit proofs
of Lagrange's theorem (proof/ga-lagrange-particija,
proof/ga-lagrange-djelovanje), which use the same action on cosets.
