Shows that free groups on finite sets of different sizes are not
isomorphic, so the rank of a finitely generated free group is an
invariant of the group. The intended proof never touches words.

Technique: find an isomorphism invariant that the universal property
computes. The number of homomorphisms to Z/2 is invariant under
isomorphism (precompose with the isomorphism) and equals 2^|X| for F(X),
because homomorphisms out of a free group are arbitrary maps on the
basis. Abstract principle: distinguish objects by counting maps into a
fixed test object; this is the same move as comparing dimensions of
vector spaces via Hom(V, F_2), and in fact it computes the dimension of
the abelianization mod 2.

Common failure modes: trying to compare bases directly, or arguing that
an isomorphism must send generators to generators (it need not: a free
group has many bases); invoking "obviously more generators means a
bigger group" although F(a,b) contains free subgroups of every rank;
forgetting to justify that the count of homomorphisms is an invariant.
