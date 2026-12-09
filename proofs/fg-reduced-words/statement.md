# Every element of a free group is exactly one reduced word

Let $X$ be a set, and let $X^{-1} = \{x^{-1} : x \in X\}$ be a disjoint set
of formal inverses, with $(x^{-1})^{-1} = x$. A **word** is a finite string
$s_1 s_2 \cdots s_n$ of letters $s_i \in X \cup X^{-1}$; the empty word is
allowed. A word is **reduced** if no letter stands next to its inverse.
An **elementary move** inserts or deletes a pair $s s^{-1}$ somewhere in a
word, and two words are **equivalent** if finitely many elementary moves
turn one into the other.

**Theorem.**

**(a)** Every word is equivalent to exactly one reduced word.

**(b)** Concatenation of words gives a well-defined multiplication on the
set $F(X)$ of equivalence classes, and with it $F(X)$ is a group, the
**free group on $X$**.

So an element of $F(X)$ can be named by its reduced word, and two reduced
words name the same element only if they are the same string.
