# Solution

## (a) One generator

A reduced word in the single letter $x$ cannot contain both $x$ and
$x^{-1}$: somewhere an $x$ would stand next to an $x^{-1}$. So the reduced
words are exactly

$$x^n = \underbrace{x \cdots x}_{n}, \qquad x^{-n} = \underbrace{x^{-1} \cdots x^{-1}}_{n}, \qquad n \ge 0,$$

one for each integer. Concatenating $x^m$ and $x^n$ and reducing gives
$x^{m+n}$. So $n \mapsto x^n$ is a bijection $\mathbb{Z} \to F(\{x\})$
that turns addition into multiplication: an isomorphism.

## (b) Two or more generators

Let $w \neq e$, written as a reduced word of length $\ell \ge 1$, and let
its first letter be $x_1^{\pm 1}$ with $x_1 \in X$. Since $|X| \ge 2$ we
can choose $y \in X$ with $y \neq x_1$. We show $yw \neq wy$.

**The word $yw$.** The first letter of $w$ is $x_1^{\pm 1}$, which is not
$y^{-1}$. So $yw$ is already reduced: it has length $\ell + 1$ and starts
with $y$.

**The word $wy$.** Look at the last letter of $w$.

- If it is not $y^{-1}$, then $wy$ is already reduced. It has length
  $\ell + 1$ and starts with the first letter of $w$, which is
  $x_1^{\pm 1} \neq y$.
- If it is $y^{-1}$, that letter cancels against $y$. What is left is $w$
  without its last letter, a reduced word of length $\ell - 1$.

In the first case the reduced words of $yw$ and $wy$ have different first
letters; in the second they have different lengths. Either way they are
different reduced words, so $yw \neq wy$ by uniqueness.

Hence no $w \neq e$ commutes with every element: the centre is
$\{e\}$. An abelian group is its own centre, and $F(X) \neq \{e\}$, so
$F(X)$ is not abelian. $\blacksquare$
