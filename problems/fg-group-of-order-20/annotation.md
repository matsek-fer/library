Identify the group <a, b | a^5, b^4, b a b^-1 = a^2> as a non-abelian
group of order 20 (the Frobenius group F_20, the affine group of Z/5).
The model exercise for the two-bound method on a non-abelian
presentation.

Techniques: rewriting with b a = a^2 b to bring every element to the
normal shape a^i b^j, giving the upper bound 20 (the set of such
shapes contains the generators and is closed under multiplication); realizing the relations by the affine
permutations x -> x + 1 and x -> 2x of Z/5; von Dyck's theorem to get a
surjection onto that model; counting the model's elements to get the
lower bound; transferring non-commutativity from the model. Abstract
principle: relations bound a presented group from above, a concrete
action bounds it from below, and a semidirect product Z/5 : Z/4 is
recognized by the conjugation action b a b^-1 = a^2 where 2 has order 4
modulo 5.

Common failure modes: concluding |G| = 20 from the normal shape alone
(the same-looking presentation with a different exponent can collapse);
choosing a model in which the third relation fails, for example
composing permutations in the wrong order; proving non-commutativity
inside the presentation without knowing that a b and b a are different
elements.
