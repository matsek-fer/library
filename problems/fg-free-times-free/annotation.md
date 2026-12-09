Prove F(X) * F(Y) = F(X u Y) for disjoint X and Y, hence
F_m * F_n = F_{m+n}, using only universal properties.

Technique: show that the free product of the two free groups, with the
evident map from the union of the bases, satisfies the universal
property of the free group on the union: a set map splits into two, each
extends by the universal property of a free group, and the two
homomorphisms glue by the universal property of the free product;
uniqueness is traced back through both properties. Then the standard
argument that two objects with the same universal property are
isomorphic. Abstract principle: the free functor from sets to groups is
a left adjoint and therefore preserves coproducts (disjoint union goes
to free product); the solution is that statement unwound by hand.

Common failure modes: attempting a bijection between reduced words and
normal forms and then having to verify it is a homomorphism; proving
existence of the glued homomorphism but not its uniqueness, without
which the universal property is not established; forgetting to use
disjointness of X and Y when defining the map from the union.
