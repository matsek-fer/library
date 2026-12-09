Shows that the conjugates c_n = b^n a b^-n freely generate a subgroup of
infinite rank in the free group F(a,b), hence that F_2 contains free
subgroups of every finite rank. A standard example of how subgroups of
free groups behave unlike subspaces.

Technique: write a reduced word in the c_n out in the letters a, b; the
b-powers between consecutive a-letters are b^(n_{i+1} - n_i); either such
a power is non-trivial and separates the two a-letters, or the indices
agree and then reducedness forces equal exponents, so the a-letters never
cancel. Counting surviving a-letters shows the word is non-trivial.
Abstract principle: to prove a set is a free basis, find a feature of
each generator (here the single letter a) that survives all cancellation
with neighbours; this is the idea behind Nielsen-reduced sets and behind
the fact that the normal closure of a in F(a,b) is free on these
conjugates.

Common failure modes: forgetting that c_n^-1 has the same shape with a^-1
in the middle; ignoring the case n_{i+1} = n_i; believing rank must be
monotone under taking subgroups, as dimension is; deducing (b) without
saying why a reduced word in finitely many c_n is a reduced word in all
of them.
