# Solution

Work inside the group and compute the commutator $aba^{-1}b^{-1}$ in two
ways.

**From the first relation.** Group it as $(aba^{-1})b^{-1}$ and use
$aba^{-1} = b^2$:

$$aba^{-1}b^{-1} = b^2 \cdot b^{-1} = b.$$

**From the second relation.** Group it as $a(ba^{-1}b^{-1})$. The second
relation gives $ba^{-1}b^{-1} = (bab^{-1})^{-1} = a^{-2}$, so

$$aba^{-1}b^{-1} = a \cdot a^{-2} = a^{-1}.$$

Comparing, $b = a^{-1}$.

Put this into the first relation. Its left side is
$a \cdot a^{-1} \cdot a^{-1} = a^{-1}$ and its right side is
$b^2 = a^{-2}$. So $a^{-1} = a^{-2}$, which gives $a = e$, and then
$b = a^{-1} = e$.

Both generators are trivial, so the group is trivial. $\blacksquare$

**Moral.** Each relation alone is harmless: $\langle a, b \mid aba^{-1} = b^2 \rangle$
is an infinite group. Together they destroy everything. You cannot read
the size of a group off the look of its presentation, which is why an
upper bound obtained from the relations always needs a lower bound from
somewhere else.
