# Proof (via free groupoids)

The idea has three steps, and no word is ever reduced.

1. **A subgroup is a group of round trips.** Let $F$ act on the cosets
   $F/H$. Keeping track of *all* journeys between cosets, not only the round
   trips, gives a groupoid, and $H$ is the set of loops at one point.
2. **If $F$ is free, that groupoid is free** on the Schreier graph (one edge
   for each generator and each coset).
3. **Loops in a free groupoid on a connected graph form a free group**,
   with one generator for each edge outside a spanning tree.

**Conventions.** Composition is written right to left: if $a : x \to y$ and
$b : y \to z$ then $ba : x \to z$. Actions are left actions and $F/H$ is
the set of left cosets. In §3–§5 the identity of a group is written $1$.

## 1. Groupoids

A **groupoid** $\mathcal G$ has a set of **objects**, a set $\mathcal G(x,y)$
of **arrows** $a : x \to y$ for every two objects, and a composition
$(a : x \to y,\ b : y \to z) \mapsto ba : x \to z$, such that composition is
associative, every object $x$ has an identity arrow $1_x$, and every arrow
$a : x \to y$ has an inverse $a^{-1} : y \to x$ with $a^{-1}a = 1_x$ and
$aa^{-1} = 1_y$. A groupoid is **connected** if every $\mathcal G(x,y)$ is
non-empty. The **vertex group** at $x$ is $\mathcal G(x) := \mathcal G(x,x)$,
a group under composition — for arrows $x \to x$ the axioms are exactly the
group axioms. A groupoid with one object *is* a group, and from now on
every group is regarded as a one-object groupoid.

A **morphism** $\Phi : \mathcal G \to \mathcal K$ maps objects to objects and
arrows $x \to y$ to arrows $\Phi x \to \Phi y$, with
$\Phi(ba) = \Phi(b)\Phi(a)$. As for groups it preserves identities and
inverses, so on each vertex group it restricts to a group homomorphism, and
a morphism from $\mathcal G$ into a group $L$ is the same as an assignment
of an element of $L$ to every arrow, multiplicatively.

## 2. The action groupoid: a subgroup is a vertex group

Let a group $G$ act on a set $X$. The **action groupoid** $G \ltimes X$ has
the points of $X$ as objects; an arrow $x \to y$ is a pair $(g, x)$ with
$gx = y$ (the **label** of the arrow is $g$); composition is
$(h, gx)(g, x) = (hg, x)$.

It is a groupoid: identities are $(e, x)$, the inverse of $(g, x)$ is
$(g^{-1}, gx)$, and associativity is that of $G$. Note that $g$ and the
arrow $(g,x)$ are different objects: one group element gives a different
arrow at every point. Taking labels, $(g,x) \mapsto g$, is a morphism
$G \ltimes X \to G$. An arrow $(g,x)$ is a loop exactly when
$g \in \operatorname{Stab}_G(x)$, so **the label map is an isomorphism from
the vertex group at $x$ onto $\operatorname{Stab}_G(x)$**. And
$G \ltimes X$ is connected iff the action is transitive.

**Corollary 1.** Let $H \le G$, let $G$ act on $X = G/H$ and let $x_0$ be the
coset $H$. Then $G \ltimes X$ is connected and its vertex group at $x_0$ is
isomorphic to $H$ via the label map.

*Proof.* The action on cosets is transitive, and
$\operatorname{Stab}_G(x_0) = \{g : gH = H\} = H$. $\square$

So a question about the subgroup $H$ becomes a question about a vertex
group of a connected groupoid.

## 3. Free groupoids and the Schreier graph

A **graph** $\Gamma$ has a set $V$ of vertices, a set $E$ of edges and maps
$\operatorname{src}, \operatorname{tgt} : E \to V$; write $e : x \to y$. A
**step** is an edge walked forwards ($e^{+1}$) or backwards ($e^{-1}$), and a
**path** is a finite sequence of steps, each starting where the previous one
ended (the empty path at $x$ is allowed). A path is **reduced** if no step is
followed by the same edge in the opposite direction; $\Gamma$ is **connected**
if any two vertices are joined by a path.

A **graph morphism** $\varphi : \Gamma \to \mathcal K$ into a groupoid sends
each vertex $x$ to an object $\varphi(x)$ and each edge $e : x \to y$ to an
arrow $\varphi(e) : \varphi(x) \to \varphi(y)$; the **value** of a path
$(e_1^{\varepsilon_1}, \dots, e_n^{\varepsilon_n})$ is
$\varphi(e_n)^{\varepsilon_n} \cdots \varphi(e_1)^{\varepsilon_1}$ (the first
step walked stands on the right).

A groupoid $\mathcal G$ with $\operatorname{Ob} \mathcal G = V$ is **free on
$\Gamma$** (via a graph morphism $i : \Gamma \to \mathcal G$ that is the
identity on vertices) if for every groupoid $\mathcal K$ and every graph
morphism $\varphi : \Gamma \to \mathcal K$ there is exactly one morphism
$\Phi : \mathcal G \to \mathcal K$ with $\Phi \circ i = \varphi$. For a graph
with a single vertex and edge set $S$ this is exactly the definition of a
group free on $S$, because both sides say "every map $S \to L$ extends
uniquely to a homomorphism".

**Lemma 2 (the edges generate).** If $\mathcal G$ is free on $\Gamma$ via
$i$, every arrow of $\mathcal G$ is the value of a path in $\Gamma$.

*Proof.* The values of paths are closed under composition, inverses and
contain the identities, so they form a subgroupoid $\mathcal G'$ with the
same objects. Freeness applied to $i : \Gamma \to \mathcal G'$ gives
$r : \mathcal G \to \mathcal G'$ with $r \circ i = i$. Then the inclusion
composed with $r$, and the identity of $\mathcal G$, both extend $i$, so they
are equal, i.e. $\mathcal G' = \mathcal G$. $\square$

Now let $F = F(S)$ act on a set $X$. The **Schreier graph** $\Gamma(S, X)$
has vertex set $X$ and one edge $(s, x) : x \to sx$ for every $s \in S$ and
$x \in X$. Each edge is an arrow of $F \ltimes X$.

**Lemma 3.** If $F(S)$ acts transitively on $X$ then $\Gamma(S,X)$ is connected.

*Proof.* Given $x, y$ choose $w$ with $wx = y$ and write
$w = s_n^{\varepsilon_n} \cdots s_1^{\varepsilon_1}$ with $s_k \in S$ (the
elements of $S$ generate $F$). Apply the factors one at a time from the
right: a factor $s_k^{+1}$ moves along the edge $(s_k, x'_{k-1})$ forwards,
and a factor $s_k^{-1}$ moves along the edge $(s_k, x'_k)$ backwards. $\square$

**Theorem A.** If $F = F(S)$ acts on $X$, then $F \ltimes X$ is free on
$\Gamma(S, X)$.

*Proof.* Let $\varphi : \Gamma(S,X) \to \mathcal K$ be a graph morphism. We
must find exactly one way to define arrows
$\Phi(w, x) : \varphi(x) \to \varphi(wx)$ for *all* $w \in F$,
multiplicatively, with $\Phi(s,x) = \varphi(s,x)$. The idea is to pack all
the unknowns for one $w$ into an element of a *group*, and let the freeness
of $F$ do the work.

*An auxiliary group $W$.* Its elements are pairs $(\sigma, f)$, where
$\sigma$ is a permutation of $X$ and $f$ assigns to each $x$ an arrow
$f(x) : \varphi(x) \to \varphi(\sigma x)$ of $\mathcal K$. Multiply by
$$(\sigma', f')(\sigma, f) = \bigl(\sigma'\sigma,\; x \mapsto f'(\sigma x)\, f(x)\bigr),$$
which makes sense since $f(x)$ ends where $f'(\sigma x)$ starts. This is
associative (both bracketings of a triple product give
$x \mapsto f''(\sigma'\sigma x) f'(\sigma x) f(x)$), the identity is
$(\mathrm{id}, x \mapsto 1_{\varphi(x)})$, and the inverse of $(\sigma, f)$ is
$(\sigma^{-1}, x \mapsto f(\sigma^{-1}x)^{-1})$.

*Existence.* For $s \in S$ let $\sigma_s(x) = sx$. Since $F$ is free on $S$,
the map $s \mapsto (\sigma_s, x \mapsto \varphi(s,x))$ extends to a
homomorphism $\theta : F \to W$; write $\theta(w) = (\sigma_w, f_w)$. The first
components $w \mapsto \sigma_w$ and the action $w \mapsto (x \mapsto wx)$ are
two homomorphisms $F \to \operatorname{Sym}(X)$ agreeing on $S$, so by
uniqueness $\sigma_w(x) = wx$. Put $\Phi(w, x) := f_w(x)$. It is an arrow
$\varphi(x) \to \varphi(wx)$, it extends $\varphi$, and the second component
of $\theta(w'w) = \theta(w')\theta(w)$ reads
$\Phi(w'w, x) = \Phi(w', wx)\,\Phi(w, x)$, which says $\Phi$ is a morphism.

*Uniqueness.* If $\Phi'$ is another morphism extending $\varphi$, then
$w \mapsto (\sigma_w, x \mapsto \Phi'(w, x))$ is a homomorphism $F \to W$
(read the previous computation backwards) agreeing with $\theta$ on $S$, hence
equal to $\theta$; so $\Phi' = \Phi$. $\square$

(A direct proof would define $\Phi(w, x)$ through a word for $w$ and check
that cancelling $ss^{-1}$ changes nothing. The group $W$ absorbs this check.)

## 4. Vertex groups of free groupoids: spanning trees

A graph $T$ is a **tree** if for any two vertices there is exactly one
reduced path between them. A **spanning tree** of $\Gamma$ is a tree with
all the vertices of $\Gamma$ and some of its edges.

**Fact (existence).** Every connected graph has a spanning tree. Take a
maximal subtree (Zorn's lemma: a union of a chain of subtrees is a subtree).
If a vertex were missing, walk from the subtree to it; the first step leaving
the subtree adds a vertex and an edge and keeps the tree property,
contradicting maximality. For finite graphs, simply keep adding such edges.

**Fact (edge count).** A tree with $n < \infty$ vertices has $n - 1$ edges.
Fix a root $x_0$ and let $p_x$ be the reduced path from $x_0$ to $x$. For an
edge $e : x \to y$ of the tree, either $p_y$ is $p_x$ followed by $e^{+1}$ or
$p_x$ is $p_y$ followed by $e^{-1}$ (if $p_x$ does not end in $e^{-1}$,
appending $e^{+1}$ gives a reduced path to $y$; if it does, removing that step
gives one). So sending a vertex $x \ne x_0$ to the last edge of $p_x$ is a
bijection onto the edge set.

**Theorem B.** Let $\mathcal G$ be free on a connected graph $\Gamma$ via $i$,
let $x_0$ be a vertex and $T$ a spanning tree. For a vertex $x$ let
$\tau_x \in \mathcal G(x_0, x)$ be the value of $p_x$, and for an edge
$e : x \to y$ of $\Gamma$ put
$$c_e := \tau_y^{-1}\, i(e)\, \tau_x \in \mathcal G(x_0).$$
Then $c_e = 1$ for the edges of $T$, and $\mathcal G(x_0)$ is free on the set
of edges outside $T$, via $e \mapsto c_e$.

*Proof.* The arrow $c_e$ is a round trip: out along the tree to $x$, across
$e$, back along the tree from $y$.

1. *A retraction.* For an arrow $g : x \to y$ put
   $\rho(g) = \tau_y^{-1} g\, \tau_x \in \mathcal G(x_0)$. Then
   $\rho(h)\rho(g) = \tau_z^{-1} h\, \tau_y \tau_y^{-1} g\, \tau_x = \rho(hg)$,
   so $\rho$ is a morphism of $\mathcal G$ into the group $\mathcal G(x_0)$;
   $\rho(i(e)) = c_e$; and $\rho(g) = g$ on $\mathcal G(x_0)$ since
   $\tau_{x_0}$ is an identity.
2. *Tree edges are trivial.* For an edge $e : x \to y$ of $T$, by the edge-count
   fact either $\tau_y = i(e)\tau_x$ or $\tau_x = i(e)^{-1}\tau_y$. Both give
   $i(e)\tau_x = \tau_y$, so $c_e = 1$.
3. *The $c_e$ generate.* For $g \in \mathcal G(x_0)$ write (Lemma 2)
   $g = i(e_n)^{\varepsilon_n} \cdots i(e_1)^{\varepsilon_1}$. Applying
   $\rho$ gives $g = c_{e_n}^{\varepsilon_n} \cdots c_{e_1}^{\varepsilon_1}$,
   and the factors with $e_k$ in $T$ are $1$ by step 2.
4. *Universal property.* Let $L$ be a group and $\psi$ a map from the edges
   outside $T$ to $L$. Define a graph morphism $\varphi : \Gamma \to L$ by
   $\varphi(e) = \psi(e)$ outside $T$ and $\varphi(e) = 1$ on $T$. Freeness of
   $\mathcal G$ gives $\Phi : \mathcal G \to L$ extending $\varphi$. Each
   $\tau_x$ is a product of $i(e)^{\pm 1}$ with $e \in T$, so
   $\Phi(\tau_x) = 1$ and $\Phi(c_e) = \psi(e)$. Restricted to $\mathcal G(x_0)$
   this is a homomorphism with $c_e \mapsto \psi(e)$, and it is the only one
   because the $c_e$ generate. $\square$

## 5. Conclusion

Let $F = F(S)$, $H \le F$, $X = F/H$ and $x_0 = H$.

By Corollary 1, $\mathcal G = F \ltimes X$ is connected with vertex group
$\cong H$ at $x_0$. By Theorem A, $\mathcal G$ is free on the Schreier graph
$\Gamma(S,X)$, which is connected by Lemma 3, so it has a spanning tree $T$.
By Theorem B, $\mathcal G(x_0)$ is free on the edges outside $T$. Hence **$H$
is free.** Concretely, for a coset $x$ let $t_x \in F$ be the label of
$\tau_x$ (so $t_x H = x$ and $t_{x_0} = 1$; these are coset representatives
read off the tree). Labels multiply, so $H$ is free on the elements

$$t_{sx}^{-1}\; s\; t_x,\qquad \text{one for each edge } (s,x) \text{ outside } T$$

(the Schreier generators).

**Index formula.** If $F$ has finite rank $r$ and $[F:H] = n$, the Schreier
graph has $n$ vertices and $rn$ edges, and a spanning tree has $n - 1$ of
them. So $rn - (n-1) = 1 + n(r-1)$ edges lie outside the tree, and
$\operatorname{rk} H = 1 + n(r-1)$. $\blacksquare$

**Example.** Let $F = F(a,b)$ and let $H$ be the subgroup of words of even
length (the kernel of $a, b \mapsto 1 \in \mathbb Z/2$), of index $2$. The
cosets are $x_0 = H$ and $x_1 = aH$; both $a$ and $b$ swap them, so the
Schreier graph has two vertices and four edges. Take the tree consisting of
the single edge $(a, x_0)$; then $t_{x_0} = 1$, $t_{x_1} = a$, and the three
other edges give

| edge $(s,x)$ | $t_{sx}^{-1}\, s\, t_x$ |
|---|---|
| $(a, x_1)$ | $a^2$ |
| $(b, x_0)$ | $a^{-1} b$ |
| $(b, x_1)$ | $b a$ |

So $H$ is free of rank $3 = 1 + 2(2-1)$ on $a^2$, $a^{-1}b$, $ba$: a free
group of rank $2$ contains a free subgroup of rank $3$. For infinite index
the same proof applies: the kernel of $F(a,b) \to \mathbb Z^2$ has the
square grid as Schreier graph, infinitely many edges lie outside any
spanning tree, and the kernel is free of infinite rank.

**Remarks.** The proof is the topological one with the topology removed:
the Schreier graph is the covering graph of the bouquet of circles
corresponding to $H$, and $F \ltimes X$ is its fundamental groupoid. It
follows P. J. Higgins, *Categories and Groupoids*, and R. Brown, *Topology
and Groupoids*. For infinite graphs, the existence of a spanning tree uses
the axiom of choice, and some choice is unavoidable for the theorem itself.
