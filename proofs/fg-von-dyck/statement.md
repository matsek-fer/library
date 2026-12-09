# Von Dyck's theorem

Let $X$ be a set and $R$ a set of words in the letters $x^{\pm 1}$, viewed
as elements of the free group $F(X)$. Let $N$ be the **normal closure** of
$R$: the smallest normal subgroup of $F(X)$ containing $R$. The group
**presented by generators $X$ and relators $R$** is

$$\langle X \mid R \rangle = F(X)/N.$$

Write $\bar x$ for the image of $x \in X$. A relation $u = v$ in a
presentation stands for the relator $u v^{-1}$.

**Theorem (von Dyck).** Let $H$ be a group and $f : X \to H$ a map. Suppose
every relator holds in $H$: for each $r = s_1 \cdots s_n \in R$,

$$f(s_1) f(s_2) \cdots f(s_n) = e, \qquad \text{where } f(x^{-1}) = f(x)^{-1}.$$

Then there is exactly one homomorphism
$\bar\varphi : \langle X \mid R \rangle \to H$ with
$\bar\varphi(\bar x) = f(x)$ for all $x \in X$. If $f(X)$ generates $H$,
then $\bar\varphi$ is surjective.

In words: to map a presented group somewhere, send the generators to
elements that satisfy the relations.
