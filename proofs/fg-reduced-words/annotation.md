Proof that the free group on a set exists and that each of its elements
is represented by exactly one reduced word (the normal form theorem for
free groups; Hungerford's Theorem I.9.1 in content, proved here by a
different route). The statement defines words, elementary insertions and
deletions of a pair s s^-1, and equivalence; the theorem has two parts:
uniqueness of the reduced representative, and the group structure on
equivalence classes under concatenation.

The proof is van der Waerden's permutation trick. Instead of showing that
different orders of cancellation agree (a confluence or diamond-lemma
argument), each letter is made to act on the set of reduced words by
"prepend, or cancel the first letter". One checks that a letter and its
inverse act as mutually inverse bijections, so the action of a word is
unchanged by elementary moves, and that a reduced word acting on the
empty word reproduces itself. Two equivalent reduced words therefore act
identically and must be equal.

Techniques: constructing a faithful action to prove a uniqueness or
non-triviality statement; invariants of a rewriting system; evaluating a
composite of maps on a base point. Abstract principle: to prove two
expressions are different elements of a group defined by generators and
relations, find something the group acts on and a point they move
differently. Prerequisite for the universal property of free groups, for
group presentations and von Dyck's theorem, and for every argument that
says "this reduced word is not the identity".

Common failure modes: believing that existence of a reduced form already
gives uniqueness; proving uniqueness by an unjustified "cancel in any
order"; forgetting to check that the prepend-or-cancel map sends reduced
words to reduced words, or that the two letters s and s^-1 really give
inverse maps (the second case uses that the word is reduced).
