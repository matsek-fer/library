Proof of the universal property of the free product of two groups: a
pair of homomorphisms f: A -> C, g: B -> C extends to exactly one
homomorphism A * B -> C, so A * B is the coproduct of groups and is
unique up to unique isomorphism (Hungerford's Theorem I.9.6 in content).

The proof uses only the normal form theorem. The map h is defined on an
element by multiplying the images of the syllables of its unique normal
form. The homomorphism property is reduced to one identity,
h(a p) = f(a) h(p) for a in A (and the same for B), proved with a
head/tail split of the normal form so that prepending, merging and
cancelling are one computation; an induction on the number of generators
in the left factor then gives multiplicativity. The corollary is the
standard two-arrows argument.

Techniques: defining a map via a normal form and then proving it is a
homomorphism by checking it against generators only; reducing a
three-case analysis to one by an appropriate decomposition; induction on
word length; uniqueness from a universal property. Abstract principle:
maps out of a coproduct are pairs of maps out of the pieces; compare the
direct sum for abelian groups and the disjoint union for sets.

Common failure modes: assuming the product-of-images formula is
obviously multiplicative (it is not: multiplying two normal forms can
merge or cancel syllables at the junction); confusing the free product
with the direct product, whose universal property points the other way;
forgetting that uniqueness of h needs the images of A and B to generate.
