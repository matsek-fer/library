English lecture notes that build Chebotarev's density theorem from the
ground up and prove it, for a reader who knows Galois theory, finite
fields and basic ring theory but no algebraic number theory. Ten numbered
sections, long for a blog: they are notes, with numbered definitions and
theorems and every proof folded under its statement.

What it teaches, in order: algebraic integers via the finiteness
criterion (a number is integral iff it preserves a finitely generated
Z-module), the ring of integers, trace, norm, discriminant and the
integral basis; rings of integers as Dedekind domains and unique
factorization of ideals (existence by inverting primes, "to contain is to
divide"), ideal norm and the class group; splitting of primes with
ramification index and residue degree, the identity sum e_i f_i = n,
Dedekind-Kummer, and "p ramifies iff p divides the discriminant" via the
trace form; the Galois action on primes, transitivity by a norm argument,
decomposition and inertia groups, the Frobenius element and its conjugacy
class, functoriality in towers, and Frobenius cycle type = factorization
pattern of a polynomial mod p; natural and Dirichlet density and the
statement of the theorem with its corollaries (Dirichlet's theorem on
primes in progressions, density of split primes and Bauer's theorem,
Frobenius's theorem on factorization patterns, an irreducible polynomial
has no root modulo a positive density of primes via Jordan's lemma); the
Dedekind zeta function and its simple pole, ray class groups and Hecke
L-functions; Artin reciprocity as the one black box, the factorization of
the zeta function of an abelian extension into L-functions, and
non-vanishing L(1, chi) != 0 from comparing poles; the proof, first for
abelian extensions by Dirichlet's character-orthogonality method, then
for a general group by Deuring's reduction to the cyclic extension over
the fixed field of one element, with a transfer lemma that counts
Frobenius elements through the centralizer.

The running example is x^3 - 2 with Galois group S_3: the primes 5, 7, 31
are worked by hand, and a table of counts up to 10^6 shows the shares
1/6, 1/2, 1/3. Cyclotomic fields and quadratic reciprocity appear as the
abelian prototypes.

Techniques: integrality through module-finiteness and determinants,
squeezing a ring between two lattices, Chinese remainder constructions of
elements with prescribed residues, counting a quotient ring two ways,
reduction of a number-field question to finite fields, orbit-stabilizer
and equivariance counting, taking logarithms of Euler products and
isolating the pole, character orthogonality to pick out one group
element, and reducing a nonabelian statement to cyclic subgroups.
Instantiates the principle that the statistics of an arithmetic object
over all primes are governed by a finite group, with each group element
getting an equal share.

What is taken on trust: Hecke's analytic continuation and Artin
reciprocity are stated and sketched, not proved; the natural-density
version and the route through Artin L-functions are only remarked on.
Proofs are sketches. Common confusions addressed: the norm of an element
versus the norm of an ideal, the Frobenius of a prime upstairs (an
element) versus downstairs (a conjugacy class), and natural versus
Dirichlet density.
