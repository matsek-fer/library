The classical ping-pong proof that the matrices (1 2; 0 1) and
(1 0; 2 1) generate a free subgroup of rank 2 in SL_2(Z) (Sanov's
subgroup).

Techniques: the ping-pong lemma, worked out by hand. Act on the plane;
take the two double cones |x| > |y| and |x| < |y|; show every non-zero
power of A maps the second into the first and every non-zero power of B
maps the first into the second, by the estimate |x + 2ny| >= 2|y| - |x|;
conclude that an alternating word beginning and ending with a power of A
maps one cone into the other and so is not the identity; reduce the
other three shapes of word to this one by conjugating with a suitable
power of A. Abstract principle: to show that a word in some
transformations is non-trivial, let the group act and track a set that
the word provably moves; this is how free subgroups are found in linear
groups (and the seed of the Tits alternative).

Common failure modes: proving the inclusion only for positive exponents;
handling only words that start and end with A and forgetting the other
shapes, or conjugating by a power that makes an end exponent zero;
forgetting that grouping letters into powers needs the word to be
reduced; trying the same sets for the matrices with entry 1 instead of
2, where the inequality is no longer strict.
