# Solution

The idea is called *ping-pong*: find two disjoint sets such that the
powers of $A$ throw one into the other and the powers of $B$ throw it
back. A word in $A$ and $B$ then moves a whole set off itself, so it
cannot be the identity.

## The table

Let the matrices act on column vectors in $\mathbb{R}^2$ and put

$$U = \{(x, y) : |x| > |y|\}, \qquad V = \{(x, y) : |x| < |y|\}.$$

These sets are disjoint and non-empty.

**Powers of $A$.** For every integer $n$,

$$A^n = \begin{pmatrix} 1 & 2n \\ 0 & 1 \end{pmatrix}.$$

For $n \ge 0$ this is an induction, and for $n < 0$ it follows because
the matrix with entry $-2n$ is the inverse of the one with entry $2n$. So
$A^n(x, y) = (x + 2ny,\ y)$.

Let $n \neq 0$ and $(x, y) \in V$, so $|x| < |y|$. Since $|n| \ge 1$,

$$|x + 2ny| \ \ge\ 2|n||y| - |x| \ \ge\ 2|y| - |x| \ >\ |y|.$$

So $A^n(x, y) \in U$:

$$A^n(V) \subseteq U \qquad \text{for every } n \neq 0.$$

**Powers of $B$.** In the same way
$B^n(x, y) = (x,\ 2nx + y)$, and for $n \neq 0$ and $|x| > |y|$ we get
$|2nx + y| \ge 2|x| - |y| > |x|$. So

$$B^n(U) \subseteq V \qquad \text{for every } n \neq 0.$$

## Words that begin and end with a power of $A$

Let $w$ be a non-empty reduced word in $A^{\pm 1}, B^{\pm 1}$. Group
equal neighbouring letters into powers. Because $w$ is reduced, $A$ never
stands next to $A^{-1}$ and $B$ never next to $B^{-1}$, so $w$ becomes an
alternating product of powers of $A$ and powers of $B$ with **non-zero**
exponents. For example $A^{-1}A^{-1}BAB^{-1} = A^{-2}B^{1}A^{1}B^{-1}$.

Suppose first that $w$ begins and ends with a power of $A$:

$$w = A^{n_1} B^{m_1} A^{n_2} \cdots B^{m_{r-1}} A^{n_r}, \qquad r \ge 1.$$

Apply it to a vector $v \in V$, reading from the right. $A^{n_r}$ sends
$v$ into $U$; then $B^{m_{r-1}}$ sends the result into $V$; and so on.
The last map applied is $A^{n_1}$, which sends a vector of $V$ into
$U$. So

$$w(V) \subseteq U.$$

Since $V$ is non-empty and disjoint from $U$, the matrix $w$ moves some
vector, so $w \neq I$.

## All other words

Every other non-empty reduced word is conjugate, by a power of $A$, to a
word of the type just treated. A conjugate of $I$ is $I$, so that is
enough.

- **$w = B^m \cdots B^l$** (begins and ends with a power of $B$; possibly
  a single power). Then $A w A^{-1} = A\,B^m \cdots B^l\,A^{-1}$ begins
  and ends with a non-zero power of $A$.
- **$w = B^m \cdots A^n$.** Take $k \neq 0, n$. Then
  $A^k w A^{-k} = A^k\,B^m \cdots A^{n-k}$, with $k \neq 0$ and
  $n - k \neq 0$.
- **$w = A^n \cdots B^m$.** Take $k \neq 0, -n$. Then
  $A^k w A^{-k} = A^{n+k} \cdots B^m\,A^{-k}$, with $n + k \neq 0$ and
  $-k \neq 0$.

In each case the conjugate is an alternating product with non-zero
exponents that begins and ends with a power of $A$, so it is not $I$,
and neither is $w$.

## Conclusion

No non-empty reduced word in $A^{\pm 1}, B^{\pm 1}$ is the identity
matrix. Equivalently, the homomorphism $F(a, b) \to \langle A, B \rangle$
with $a \mapsto A$, $b \mapsto B$, which is surjective by definition, is
injective. So $\langle A, B \rangle$ is free with basis $\{A, B\}$.
$\blacksquare$

**Remark.** The exponent 2 matters. With
$\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ and
$\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$ the estimate fails, and
those two matrices generate all of $\operatorname{SL}_2(\mathbb{Z})$,
which is not free: it contains elements of finite order.
