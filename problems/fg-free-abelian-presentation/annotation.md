First exercise in identifying a group given by generators and relations:
<a, b | ab = ba> is Z x Z, and adding a^m = b^n = e gives Z/m x Z/n. The
simplest instance of the two-bound method for presentations.

Techniques: von Dyck's theorem to get a surjection onto the expected
group (lower bound); rewriting with the relations to bring every element
to a normal shape a^i b^j (upper bound); injectivity read off from the
image of the normal shape in the infinite case, and a cardinality squeeze
in the finite case. Abstract principle: a presentation is identified by
a surjection onto a model plus a normal-form bound, and neither half is
enough alone.

Common failure modes: stopping after "every element is a^i b^j" and
declaring the group to be Z x Z without proving the a^i b^j are distinct;
forgetting that ab = ba implies commutation of the inverses; in the
finite case, overlooking that von Dyck requires checking all three
relations in the target.
