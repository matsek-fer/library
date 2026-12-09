Proof of the universal property of the free group F(X): every set map
from X to a group H extends to exactly one homomorphism F(X) -> H, so
Hom(F(X), H) is in bijection with Map(X, H), and the property pins F(X)
down up to unique isomorphism (Hungerford's Theorem I.9.2 in content).

Existence: evaluate a word letter by letter in H and check that the value
is invariant under inserting or deleting s s^-1, so it descends to
equivalence classes; multiplicativity is immediate because the product is
concatenation. Uniqueness: the letters generate. The corollary is the
standard two-arrows argument for objects defined by a universal property:
build maps in both directions and use uniqueness to see the composites
are identities.

Techniques: defining a map on a quotient by checking invariance on
representatives; "determined on generators"; uniqueness up to unique
isomorphism from a universal property. Abstract principle: the free
group is the left adjoint of the forgetful functor from groups to sets,
stated without the vocabulary. It is the tool behind counting
homomorphisms out of a free group, behind von Dyck's theorem, and behind
every proof that avoids manipulating words.

Common failure modes: stating the property without the word "unique"
(then it does not determine F(X)); thinking the converse direction, from
a homomorphism to a set map, needs proof (it is just restriction);
forgetting that the map on words must be checked on equivalent words
before it is a map on the group.
