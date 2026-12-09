# Solution

To multiply, write the words next to each other and cancel pairs
$s s^{-1}$ at the junction until none is left.

**$uv$.** The junction is $a^{-1} \cdot a$, which cancels; then $b^2$
meets $b^{-1}$ and one more pair cancels:

$$uv = ab^2a^{-1} \cdot ab^{-1}ab = ab^2 \cdot b^{-1}ab = abab.$$

**$vu$.** The junction is $b \cdot a$. Nothing cancels:

$$vu = ab^{-1}ab \cdot ab^2a^{-1} = ab^{-1}abab^2a^{-1}.$$

**$u^{-1}v$.** First $u^{-1} = (ab^2a^{-1})^{-1} = ab^{-2}a^{-1}$. Then

$$u^{-1}v = ab^{-2}a^{-1} \cdot ab^{-1}ab = ab^{-2} \cdot b^{-1}ab = ab^{-3}ab.$$

**$u^{100}$.** In $u \cdot u$ the junction $a^{-1} \cdot a$ cancels and
the powers of $b$ add up: $u^2 = ab^4a^{-1}$. By induction
$u^n = ab^{2n}a^{-1}$, because

$$u^n \cdot u = ab^{2n}a^{-1} \cdot ab^2a^{-1} = ab^{2n+2}a^{-1}.$$

So $u^{100} = ab^{200}a^{-1}$. This is just the rule
$(g h g^{-1})^n = g h^n g^{-1}$ with $g = a$ and $h = b^2$.

**Is $uv = vu$?** No. The words $abab$ and $ab^{-1}abab^2a^{-1}$ are both
reduced and they are different strings (they do not even have the same
length), so by uniqueness of the reduced word they are different elements
of $F(a, b)$. $\blacksquare$
