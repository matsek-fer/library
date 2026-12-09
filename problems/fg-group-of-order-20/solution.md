# Solution

## At most 20 elements

Since $a^{-1} = a^4$ and $b^{-1} = b^3$, every element of $G$ is a product
of letters $a$ and $b$, with no inverses. The third relation says

$$ba = a^2 b.$$

Applying it $k$ times, $b a^k = a^{2k} b$ for all $k \ge 0$, and applying
that $j$ times,

$$b^j a^k = a^{2^j k}\, b^j \qquad (j, k \ge 0).$$

Let $S$ be the set of all elements of the form $a^i b^j$ with
$i, j \ge 0$. It contains $e$, $a$ and $b$, and it is closed under
multiplication:

$$a^i b^j \cdot a^k b^l = a^i \cdot a^{2^j k}\, b^j \cdot b^l = a^{\,i + 2^j k}\, b^{\,j + l}.$$

So $S$ contains every product of letters $a$ and $b$, that is $S = G$.
Using $a^5 = e$ and $b^4 = e$, every element is $a^i b^j$ with
$0 \le i < 5$ and $0 \le j < 4$. So

$$|G| \le 20.$$

This does not yet show that the 20 expressions are different elements.

## A model of order 20

Let $\alpha$ and $\beta$ be the permutations of $\mathbb{Z}/5\mathbb{Z}$

$$\alpha(x) = x + 1, \qquad \beta(x) = 2x.$$

($\beta$ is a permutation because $2$ is invertible modulo $5$, with
inverse $3$.) Check the relations, composing from right to left:

- $\alpha^5(x) = x + 5 = x$.
- $\beta^4(x) = 16x = x$.
- $\beta\alpha\beta^{-1}(x) = \beta(\alpha(3x)) = 2(3x + 1) = 6x + 2 = x + 2 = \alpha^2(x)$.

Let $H = \langle \alpha, \beta \rangle$. By von Dyck's theorem there is a
surjective homomorphism $\varphi : G \to H$ with
$\varphi(a) = \alpha$, $\varphi(b) = \beta$.

Now $\alpha^i\beta^j$ is the map $x \mapsto 2^j x + i$. For
$0 \le i < 5$ and $0 \le j < 4$ these are 20 different maps: the value at
$0$ gives $i$, and then the value at $1$ gives $2^j$, and the powers
$1, 2, 4, 3$ of $2$ modulo $5$ are different. So $|H| \ge 20$.

## Conclusion

We have $20 \le |H| \le |G| \le 20$, where the middle inequality holds
because $\varphi$ is surjective. So $|G| = 20$, and $\varphi$ is an
isomorphism.

$G$ is not abelian because $H$ is not:

$$\alpha\beta(0) = \alpha(0) = 1, \qquad \beta\alpha(0) = \beta(1) = 2. \qquad \blacksquare$$

**Remark.** $H$ is the group of all maps $x \mapsto cx + d$ of
$\mathbb{Z}/5\mathbb{Z}$ with $c \neq 0$, the affine group of the line
over the field with five elements.
