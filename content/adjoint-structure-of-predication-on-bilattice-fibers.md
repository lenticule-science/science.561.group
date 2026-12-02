---
title: "The Adjoint Structure of Predication on Bilattice-Valued Fibers"
summary: "Lambek residuation on the twist product 2⊗2 gives an extend/restrict adjunction on four-valued fibers, a decidable modal calculus, and a linear-logic reading."
date-created: 2026-03-30
type: paper
status: draft
tags: [bilattices, residuation, hyperdoctrines, linear-logic, twist-products, paraconsistent-logic]
abstract: "Lambek showed that predicate-argument combination in categorial grammar is a residuation, and Lawvere identified a related adjunction pattern in categorical logic. This paper instantiates residuation on the free bounded distributive bilattice 2⊗2, the four-valued algebra of Belnap, using the twist-product residuation of Busaniche and Cignoli. The result is a pair of operations, extending (a fusion) and restricting (an implication), with an adjunction a ⊙ p ≤ q iff p ≤ (a ⇒ q), proved in Lean 4 for the twist product of any residuated lattice (`TwistProduct.fuse_leT_iff` in TwistProductResiduation.lean) and tabulated on all 64 triples of 2⊗2. The adjunction lifts to a fiber functor over any system of subject-predicate-object triples, giving a bilattice-valued hyperdoctrine in Lawvere's sense. Using cited results, the resulting modal calculus is decidable, and on the consistent sub-algebra {⊥, t, f} the extend/restrict pair is the tensor and linear implication of linear logic, via the Chu construction. Both operations restrict to the three post-closure values true, false and both. We characterize iterated dynamics on the four-element algebra by computation."
keywords: [bilattice, residuated lattice, twist product, Lambek calculus, hyperdoctrine, Chu space, linear logic, four-valued logic]
math: true
references:
  lambek1958: { type: article-journal, title: "The mathematics of sentence structure", author: [{family: Lambek, given: Joachim}], issued: {date-parts: [[1958]]}, container-title: "American Mathematical Monthly", volume: "65", issue: "3", page: "154-170", DOI: "10.1080/00029890.1958.11989160" }
  lawvere1969: { type: article-journal, title: "Adjointness in foundations", author: [{family: Lawvere, given: F. William}], issued: {date-parts: [[1969]]}, container-title: "Dialectica", volume: "23", issue: "3-4", page: "281-296", DOI: "10.1111/j.1746-8361.1969.tb01194.x" }
  lawvere1970: { type: chapter, title: "Equality in hyperdoctrines and comprehension schema as an adjoint functor", author: [{family: Lawvere, given: F. William}], issued: {date-parts: [[1970]]}, container-title: "Applications of Categorical Algebra, Proceedings of Symposia in Pure Mathematics", volume: "17", publisher: "American Mathematical Society", page: "1-14" }
  frege1879: { type: book, title: "Begriffsschrift", author: [{family: Frege, given: Gottlob}], issued: {date-parts: [[1879]]}, publisher: "Louis Nebert" }
  belnap1977: { type: chapter, title: "A useful four-valued logic", author: [{family: Belnap, given: Nuel D.}], editor: [{family: Dunn, given: J. Michael}, {family: Epstein, given: George}], issued: {date-parts: [[1977]]}, container-title: "Modern Uses of Multiple-Valued Logic", publisher: "D. Reidel", page: "5-37", DOI: "10.1007/978-94-010-1161-7_2" }
  kalman1958: { type: article-journal, title: "Lattices with involution", author: [{family: Kalman, given: J. A.}], issued: {date-parts: [[1958]]}, container-title: "Transactions of the American Mathematical Society", volume: "87", issue: "2", page: "485-491", DOI: "10.1090/S0002-9947-1958-0095135-X" }
  fitting1991: { type: article-journal, title: "Bilattices and the semantics of logic programming", author: [{family: Fitting, given: Melvin}], issued: {date-parts: [[1991]]}, container-title: "Journal of Logic Programming", volume: "11", issue: "1-2", page: "91-116", DOI: "10.1016/0743-1066(91)90014-G" }
  fitting2006: { type: chapter, title: "Bilattices are nice things", author: [{family: Fitting, given: Melvin}], editor: [{family: Bolander, given: Thomas}, {family: Hendricks, given: Vincent F.}, {family: Pedersen, given: Stig Andur}], issued: {date-parts: [[2006]]}, container-title: "Self-Reference", collection-title: "CSLI Lecture Notes", collection-number: "178", publisher: "CSLI Publications", publisher-place: Stanford, page: "53-77" }
  avron1996: { type: article-journal, title: "The structure of interlaced bilattices", author: [{family: Avron, given: Arnon}], issued: {date-parts: [[1996]]}, container-title: "Mathematical Structures in Computer Science", volume: "6", issue: "3", page: "287-299", DOI: "10.1017/S0960129500001018" }
  arieliavron1996: { type: article-journal, title: "Reasoning with logical bilattices", author: [{family: Arieli, given: Ofer}, {family: Avron, given: Arnon}], issued: {date-parts: [[1996]]}, container-title: "Journal of Logic, Language and Information", volume: "5", issue: "1", page: "25-63", DOI: "10.1007/BF00215626" }
  busaniche2014: { type: article-journal, title: "The subvariety of commutative residuated lattices represented by twist-products", author: [{family: Busaniche, given: Manuela}, {family: Cignoli, given: Roberto}], issued: {date-parts: [[2014]]}, container-title: "Algebra Universalis", volume: "71", issue: "1", page: "5-22", DOI: "10.1007/s00012-014-0265-4" }
  chajda2021: { type: article-journal, title: "Adjoint operations in twist-products of lattices", author: [{family: Chajda, given: Ivan}, {family: Länger, given: Helmut}], issued: {date-parts: [[2021]]}, container-title: "Symmetry", volume: "13", issue: "2", number: "253", DOI: "10.3390/sym13020253" }
  galatos2007: { type: book, title: "Residuated Lattices: An Algebraic Glimpse at Substructural Logics", author: [{family: Galatos, given: Nikolaos}, {family: Jipsen, given: Peter}, {family: Kowalski, given: Tomasz}, {family: Ono, given: Hiroakira}], issued: {date-parts: [[2007]]}, publisher: Elsevier }
  maruyama2021: { type: article-journal, title: "Fibred algebraic semantics for a variety of non-classical first-order logics and topological logical translation", author: [{family: Maruyama, given: Yoshihiro}], issued: {date-parts: [[2021]]}, container-title: "Journal of Symbolic Logic", volume: "86", issue: "3", page: "1189-1213", DOI: "10.1017/jsl.2021.41" }
  rivieccio2017: { type: article-journal, title: "Four-valued modal logic: Kripke semantics and duality", author: [{family: Rivieccio, given: Umberto}, {family: Jung, given: Achim}, {family: Jansana, given: Ramon}], issued: {date-parts: [[2017]]}, container-title: "Journal of Logic and Computation", volume: "27", issue: "1", page: "155-199", DOI: "10.1093/logcom/exv038" }
  jung2012: { type: article-journal, title: "Priestley duality for bilattices", author: [{family: Jung, given: Achim}, {family: Rivieccio, given: Umberto}], issued: {date-parts: [[2012]]}, container-title: "Studia Logica", volume: "100", issue: "1-2", page: "223-252", DOI: "10.1007/s11225-012-9376-0" }
  jakl2025: { type: article, title: "Four imprints of Belnap's useful four-valued logic in computer science", author: [{family: Jakl, given: Tomáš}], issued: {date-parts: [[2025]]}, container-title: "arXiv", number: "2503.20679", URL: "https://arxiv.org/abs/2503.20679" }
---

# The Adjoint Structure of Predication on Bilattice-Valued Fibers

Predication has an adjoint structure: combining a subject with a predicate (extending) has a right partner that tests and restricts. On the four-valued bilattice $\mathbf{2}\otimes\mathbf{2}$ this pair is the twist-product fusion $\odot$ and residual $\Rightarrow$, which satisfy $a\odot p\leq_t q \iff p\leq_t(a\Rightarrow q)$. The pair lifts to every predicate over a system of subject-predicate-object triples, yielding a bilattice-valued hyperdoctrine, a decidable modal calculus and a reading as multiplicative linear logic.

This is a 561 Group research paper. The finite algebraic facts below are given by enumeration of the four-element algebra and, for the adjunction, by the Lean 4 theorem named under Theorem 1. The functoriality argument is a proof sketch. The decidability and linear-logic statements are cited theorems of other authors.

## What does it mean to say predication is a residuation?

Frege [@frege1879] treated a predicate as an unsaturated function: it takes a subject and returns a value. In a subject-predicate-object triple $\langle S,P,O\rangle$, the predicate $P$ combines $S$ and $O$ into an assertion.

Lambek [@lambek1958] formalized how such combination behaves. A product $\cdot$ on expressions admits exactly two residuals:

$$a\cdot b\leq c\iff b\leq a\backslash c\iff a\leq c/b.$$

The left residual $a\backslash c$ asks what must combine with $a$ on the right to land below $c$; the right residual $c/b$ asks the mirror question. The product has two argument positions, so there are exactly two residuals. Galatos, Jipsen, Kowalski and Ono [@galatos2007] show that residuated lattices are the algebraic home of this calculus. In the commutative case the two residuals coincide into one implication $\Rightarrow$, but the adjunction keeps two sides: a combining, generating, *extending* side and a testing, constraining, *restricting* side.

Lawvere [@lawvere1969] found a related pattern in categorical logic: on a hyperdoctrine, $\exists_f\dashv f^*\dashv\forall_f$, where $f^*$ is substitution along a morphism $f$, $\exists$ extends a predicate to a larger context and $\forall$ restricts it to where it holds universally. The two adjunctions are distinct theorems. Lambek's is a pair of residuals for a (possibly non-commutative) monoidal product on a poset, and Lawvere's is a chain of adjoints to base change along a morphism. They share a pattern in which the generative side is left adjoint to a restriction side. The paper instantiates that pattern on four-valued evidence.

## What is the four-valued bilattice as a twist product?

Belnap [@belnap1977] defined four epistemic states for a system receiving information from several sources: $\bot$ (no information), $t$ (told true), $f$ (told false), $\top$ (told both). Kalman [@kalman1958] introduced the twist-product construction for bounded distributive lattices, and Fitting [@fitting1991] extended it to bilattices. Avron [@avron1996] shows that each interlaced bilattice is equivalent, by the Ginsberg-Fitting construction, to a product of two bounded lattices (abstract, Cambridge Core record). The Lean library cites Avron's representation theorem in the form that a bounded bilattice is interlaced exactly when it is isomorphic to the twist product of a bounded lattice. In this representation each value is a pair $(a,b)\in\{0,1\}^2$ with a positive and a negative coordinate:

| Value | Pair | Reading |
|---|---|---|
| $\bot$ | $(0,0)$ | no evidence |
| $t$ | $(1,0)$ | positive evidence only |
| $f$ | $(0,1)$ | negative evidence only |
| $\top$ | $(1,1)$ | both |

The truth order $\leq_t$ puts $f$ at the bottom and $t$ at the top; the knowledge order $\leq_k$ puts $\bot$ at the bottom and $\top$ at the top. Following Fitting, the paper identifies this four-element algebra with the free bounded distributive bilattice on one generator [@fitting2006]. For an introduction to the two orders, see [What is a bilattice?](/bilattices-and-belnap-dunn-logic/).

## What is the residuated pair?

**Theorem 1** (Busaniche and Cignoli [@busaniche2014]; Chajda and Länger [@chajda2021], Theorem 1, who note that Busaniche and Cignoli introduced the operations in their Theorem 3.1, a particular case of Corollary 3.6 of Tsinakis and Wille, and who supply a proof of the adjointness). On the twist product $L\otimes L$ of any integral commutative residuated lattice $L$ with product $\cdot$ and residual $\to$, the operations

$$(x,y)\odot(z,v)=\bigl(x\cdot z,\ (x\to v)\wedge(z\to y)\bigr),$$

$$(x,y)\Rightarrow(z,v)=\bigl((x\to z)\wedge(v\to y),\ x\cdot v\bigr)$$

form a residuated pair with respect to the truth order:

$$a\odot p\leq_t q\iff p\leq_t(a\Rightarrow q).$$

The product $\odot$ is *extending*: it fuses positive evidence and cross-references each side's positive evidence against the other's negative evidence. The implication $\Rightarrow$ is *restricting*: it tests implication in both truth directions and combines negative evidence.

On $L=\mathbf{2}$ the operations can be tabulated. The following tables were regenerated from the formulas above (row operand first):

| $\odot$ | $\bot$ | $t$ | $f$ | $\top$ |
|---|---|---|---|---|
| $\bot$ | f | ⊥ | f | ⊥ |
| $t$ | ⊥ | t | f | t |
| $f$ | f | f | f | f |
| $\top$ | ⊥ | t | f | ⊤ |

| $\Rightarrow$ | $\bot$ | $t$ | $f$ | $\top$ |
|---|---|---|---|---|
| $\bot$ | t | t | ⊥ | ⊥ |
| $t$ | ⊥ | t | f | f |
| $f$ | t | t | t | t |
| $\top$ | ⊥ | t | f | ⊤ |

The adjunction holds on all 64 triples $(a,p,q)\in\{\bot,t,f,\top\}^3$. The tables and this count were recomputed with `python3 -I` from the formulas of Theorem 1 at $L=\mathbf{2}$ (product $x\cdot z=\min(x,z)$, residual $x\to z=1$ iff $x\leq z$, truth order $(x,y)\leq_t(z,v)$ iff $x\leq z$ and $v\leq y$): the printed tables equal the two tables above, and both $a\odot p\leq_t q\iff p\leq_t(a\Rightarrow q)$ and $a\odot p\leq_t q\iff a\leq_t(p\Rightarrow q)$ have 0 violations in 64 triples.

The general form is the Lean 4 theorem `Obsmetrologia.Order.TwistProduct.fuse_leT_iff` in `Obsmetrologia/Calculus/Logic/TwistProductResiduation.lean` (obsmetrologia library, math-science section). It is stated for the twist product of any integral commutative `ResiduatedLattice` (unit equal to top) as `leT (fuse a b) c ↔ leT a (imp b c)`, with `fuse` and `imp` the operations $\odot$ and $\Rightarrow$ of Theorem 1; `fuse_comm` in the same file gives commutativity of $\odot$, so this is the form above. The same file proves `FOUR := TwistProduct Two` isomorphic to `Charge` (`FOUR.four_is_twist_two`) and `FOUR.unit_ne_tTop`, the unit $(1,1)=\top$ differing from the truth-top $(1,0)=t$. On `Charge` the adjunction is `Obsmetrologia.chargeFuse_tle_iff`, `Charge.TLE (chargeFuse a b) c ↔ Charge.TLE a (chargeImp b c)`, and on the alphabet `Obsmetrologia.Order.TwistProduct.fourTensor_leT_iff` (both in `Calculus/Logic/LinearLogicChu.lean`). The fiber operations are `Obsmetrologia.Fibration.fusion` and `Obsmetrologia.Fibration.residual` (`Language/Positing/Fibration.lean`), the cell-by-cell transport of `TwistProduct.fuse` and `TwistProduct.imp` along `FOUR ≅ Charge`; Corollary 1 is `chargeFuse_tle_iff` applied at each cell.

### What algebraic properties hold?

The following are finite facts read off the tables above. Each was recomputed with `python3 -I` over the four pairs in $\{0,1\}^2$ with the operations of Theorem 1 at $L=\mathbf{2}$: properties 1 through 5 hold on every input, and property 6 fails on 6 of the 16 pairs $(a,b)$.

1. $\top$ is the identity for $\odot$: $\top\odot a=a$.
2. $f$ is absorbing for $\odot$: $f\odot a=f$.
3. $t$, $f$, $\top$ are idempotent under $\odot$; $\bot$ is not, since $\bot\odot\bot=f$.
4. $a\Rightarrow a=t$ for $a\in\{\bot,t,f\}$, and $\top\Rightarrow\top=\top$.
5. **Nelson identity.** For all $x,y$ in the algebra, with $\sim$ swapping the two coordinates and $\wedge_k$ the knowledge-order meet,
$$\bigl(x\Rightarrow(x\Rightarrow y)\bigr)\wedge_k\bigl(\sim y\Rightarrow(\sim y\Rightarrow\sim x)\bigr)=x\Rightarrow y.$$
6. **Contrapositive.** In general $\sim(a\odot b)\neq\ \sim b\Rightarrow\ \sim a$, and neither $\odot$ nor $\Rightarrow$ commutes with negation or with conflation (the operation swapping the roles of the two orders). For example, $\sim(t\odot t)=f$ but $\sim t\Rightarrow\sim t=f\Rightarrow f=t$.

Chajda and Länger [@chajda2021] also give a second adjoint pair on twist products of a bounded commutative residuated lattice with double negation (their Theorem 7), with $x'=x\to 0$:

$$(x,y)\odot'(z,v)=\bigl(x\cdot z,\ (y'\cdot v')'\bigr),\qquad (x,y)\Rightarrow'(z,v)=\bigl(x\to z,\ (y'\to v')'\bigr).$$

The Nelson-style strong implication $x\rightsquigarrow y=(x\supset y)\wedge(\sim y\supset\sim x)$, with weak implication $(a_+,a_-)\supset(b_+,b_-)=(a_+\to b_+,\ a_+\wedge b_-)$, is the implication of Jakl [@jakl2025], Section 2; over a Heyting algebra it equals the residual $\Rightarrow$ above, and the same formulas at $H=\mathbf{2}$ were checked by `python3 -I` on all 16 pairs. Property 5 says that negation-aware iterated implication holds even though naive contrapositive fails. The identity is treated in [The Nelson identity on four-valued truth](/nelson-identity-on-four-valued-truth/).

## How do the operations lift to predicate fibers?

Let $\mathcal{S}$ be a system of subject-predicate-object triples, each carrying a value in $\{\bot,t,f,\top\}$. For a predicate $p$ occurring in $\mathcal{S}$, its **fiber** collects all triples using $p$:

$$\mathrm{Fib}(p)=\{\langle s,o,v\rangle:\langle s,p,o\rangle\in\mathcal{S}\text{ with value }v\}.$$

Pointwise bilattice operations on functions from $\mathrm{Fib}(p)$ to the four values define a **fiber algebra** $A_p$. Since pointwise products of distributive bilattices are distributive [@fitting2006], each $A_p$ is a distributive bilattice.

Let $\mathcal{C}$ be the category whose objects are the predicates of $\mathcal{S}$, and whose morphisms are generated by three kinds of predicate relationship: *specialization* (one predicate restricts to another), *inversion* (one predicate is the converse-and-negation of another) and *composition* (one predicate is the pointwise conjunction of two others).

**Theorem 2 (fiber functor; proof sketch).** The assignment $p\mapsto A_p$ extends to a contravariant functor $\mathcal{F}:\mathcal{C}^{\mathrm{op}}\to\mathbf{BiLat}$ into bilattices and bilattice homomorphisms.

*Sketch.* Each generating morphism class must map to a bilattice homomorphism. Specialization induces restriction of valuations, which preserves pointwise operations. Inversion applies negation pointwise, a bilattice homomorphism [@fitting1991]. Composition applies the knowledge meet pointwise, which preserves bilattice structure because fibers are distributive. Identities map to identities; composites of specializations induce composed restrictions; two inversions compose to the identity. $\square$

The library mechanizes the strict cellwise form of this statement in `Obsmetrologia/Language/Positing/Fibration.lean`. Its base maps are the cellwise reindexings $r:\mathrm{PredicationCell}\to\mathrm{PredicationCell}$, generated by `converse`, `subjProj`, `objProj` and `specialize f` (the A2 theorems `generator_converse`, `generator_subjProj`, `generator_objProj`, `generator_specialize`). The reindexing $f^*v=v\circ r$ (`Valuation.reindex`) satisfies `reindex_id` and the contravariant `reindex_comp`, and `Obsmetrologia.Fibration.reindex_is_bilattice_homomorphism` shows that each `reindex r` preserves $\wedge_k,\vee_k,\wedge_t,\vee_t$, $\sim$, $\odot$ and $\Rightarrow$ pointwise; `fibration_grothendieck_transpose` bundles these as the contravariant fiber functor. The generators in the library are converse, subject projection, object projection and specialization; the inversion and composition classes of the sketch above are stated for the paper's category $\mathcal{C}$.

This makes $\mathcal{S}$ a bilattice-valued hyperdoctrine in the sense of Lawvere [@lawvere1970], and instantiates Maruyama's fibred algebraic semantics [@maruyama2021] for the specific case $\mathbf{2}\otimes\mathbf{2}$ over predicate-structured data.

**Corollary 1.** The adjunction $\odot\dashv\Rightarrow$ lifts to fibers: for each predicate, extending and restricting on $A_p$ are adjoint fiberwise.

## What follows from the structure?

### Decidability

Rivieccio, Jung and Jansana [@rivieccio2017] introduce modal expansions of Belnap-Dunn four-valued logic interpreted in many-valued Kripke structures, generalize the twist-structure representation by topological duality for modal algebras, axiomatize by Hilbert-style calculi the least modal logic over the four-element Belnap lattice, and relate its algebraic models to the algebraic semantics of classical multi-modal logic. The abstract of the article (checked on the publisher's page, DOI 10.1093/logcom/exv038) concludes that both local and global consequence of the least four-valued modal logic have the finite model property and are decidable. The source consulted is that abstract page; the reading of the modal operators as pairs of classical operators on the twist components, $\Box(a^+,a^-)=(\Box_1(a^+),\Diamond_2(a^-))$, is this paper's statement of the twist-structure representation, taken with the article's relation to classical multi-modal logic. Decidability therefore holds for the least four-valued modal logic over $\mathbf{2}\otimes\mathbf{2}$ (**Corollary 2**, a consequence of the cited theorem); for the modal calculus arising from the fiber functor it holds where that calculus is the least four-valued modal logic, or an axiomatic extension covered by the cited result.

### A linear-logic reading

Jakl [@jakl2025] (arXiv:2503.20679, version 1 of 26 March 2025) describes the Chu construction as exactly the twist-construction of bilattices. The universe of $\mathrm{Chu}(H,0)$ over a Heyting algebra $H$ is the set of pairs $a=(a_+,a_-)\in H\times H$ with $a_+\wedge a_-=0$, the consistent sub-algebra $\{\langle a_+,a_-\rangle : a_+\wedge a_-=0\}$ of $H\otimes H$. Jakl defines weak implication $(a_+,a_-)\supset(b_+,b_-)=(a_+\to b_+,\ a_+\wedge b_-)$, strong implication $x\rightsquigarrow y=(x\supset y)\wedge(\neg y\supset\neg x)$ and fusion $x*y=\neg(y\rightsquigarrow\neg x)$; his Lemma 3.1 states that for $a,b\in\mathrm{Chu}(H,0)$ the tensor is $a\otimes b=\neg(a\rightsquigarrow\neg b)=a*b$ and the linear implication is $a\multimap b=a\rightsquigarrow b$. Over a Heyting algebra the product of the residuated lattice is the meet, and at $H=\mathbf{2}$ these $*$ and $\rightsquigarrow$ equal the $\odot$ and $\Rightarrow$ tabulated above (checked with `python3 -I` on all 16 pairs). On the consistent sub-algebra the tensor of linear logic is therefore the fusion $\odot$ and linear implication $\multimap$ is $\Rightarrow$ (recorded in the 561-theory claim twist-product-chu-correspondence). Specializing to $H=\mathbf{2}$, the consistent sub-algebra of $\mathbf{2}\otimes\mathbf{2}$ is $\{\bot,t,f\}$, and it is $\mathrm{Chu}(\mathbf{2},0)$ as a residuated structure. The value $\top=\langle 1,1\rangle$ has $a_+\wedge a_-=1$ and lies outside the Chu carrier: the full twist product extends the linear-logic model to simultaneous positive and negative evidence.

**Corollary 3.** On the consistent sub-algebra, the extend/restrict adjunction on predicate fibers is the $\otimes\dashv\multimap$ adjunction of linear logic at the algebraic level. The consistent part of a bilattice-valued triple system is then a model of a fragment of linear logic in which the tracked resources are epistemic states.

The paper names the resulting object a *predication modal geometry*: a predicate-indexed Chu space over $(\mathbf{2},0)$, with the fiber functor factoring through the Chu category. The naming theorem takes the Chu identification above and Theorem 2 as inputs.

### Behaviour after closure

Under closure (iterating inference rules to a fixed point, in the sense of Fitting [@fitting1991]), $\bot$-valued assertions within scope are pushed upward in the knowledge order, so the effective algebra is $\{t,f,\top\}$.

**Theorem 3.** The set $\{t,f,\top\}$ is closed under both $\odot$ and $\Rightarrow$, contains the identity $\top$, and satisfies the adjunction with zero violations (exhaustive check on 27 triples; recomputed with `python3 -I` from the formulas of Theorem 1 at $L=\mathbf{2}$: closure under both operations holds, and 0 of 27 triples violate $a\odot p\leq_t q\iff p\leq_t(a\Rightarrow q)$). The consistent sub-algebra $\{\bot,t,f\}$ is likewise closed under both operations in that computation.

So the extend/restrict structure persists after closure. For how closure behaves as a process, see [Paraconsistent settling and comprehension](/paraconsistent-settling-and-comprehension/).

### Dynamics of iteration

By exhaustive computation on the four-element algebra: all orbits under iterated left-$\odot$ or left-$\Rightarrow$ reach fixed points in at most two steps (Proposition 8). Alternating $\odot$-by-$\bot$ and $\Rightarrow$-by-$\bot$ gives the period-2 oscillation $\bot\to f\to\bot\to f\to\cdots$ (Proposition 9).

Recomputed with `python3 -I` (formulas of Theorem 1 at $L=\mathbf{2}$): for each parameter $a\in\{\bot,t,f,\top\}$ and each start value, the orbits of $x\mapsto a\odot x$ and of $x\mapsto a\Rightarrow x$ reach a fixed point after at most 2 steps, and none cycles. For the alternating dynamics (apply $a\odot\cdot$ and $b\Rightarrow\cdot$ in turn, either operation first, $a,b$ and the start value each ranging over the four values, 128 sequences), 96 sequences become constant and 32 become periodic of period 2; every one of those 32 has $a,b\in\{\bot,f\}$. Besides $\bot\to f\to\bot\to\cdots$, they include $t\to\bot\to t\to\bot\to\cdots$ ($a=b=\bot$, $\odot$ first) and $t\to f\to t\to f\to\cdots$ ($a=b=f$, $\odot$ first).

### Geometry

The Priestley dual of $\mathbf{2}\otimes\mathbf{2}$ as a distributive bilattice is a discrete two-point space with a swap involution encoding negation [@jung2012], and in general the duals of bilattices are pairs of Priestley spaces linked by continuous order-preserving maps. The modal calculus of predication lives in these paired spaces.

## Why does it matter?

For a system that stores assertions with four-valued evidence, extend and restrict are the two ways to move between predicates: one builds, one checks. That they are adjoint means that checking a condition and building toward a goal are two descriptions of the same constraint, and that the usual machinery of weakest preconditions and refinement carries over to evidence that may be missing or conflicting. The cited linear-logic correspondence gives a resource-sensitive reading of the same operations. For the logic of the underlying values see [Belnap four-valued logic](/belnap-four-valued-logic/).

## Open problems

- **Enumerated facts and general theorems.** Properties 1 through 6, Theorem 3 and the dynamics results are statements about a four-element (or three-element) algebra, established by enumeration. Theorem 1 holds for arbitrary integral commutative residuated lattices by the cited theorems and, for the adjunction, by the Lean 4 declaration named under Theorem 1.
- **Theorem 2.** The functoriality argument checks the three generating morphism classes. The library proves the strict cellwise form (`Fibration.reindex_is_bilattice_homomorphism`, `fibration_grothendieck_transpose`) for arbitrary cellwise reindexings. A formal proof for the category $\mathcal{C}$ with the specialization, inversion and composition classes as defined above is open. The library's `Obsmetrologia/Language/Positing/Hyperdoctrine.lean` constructs the reindexing, its knowledge-order Galois connection along a base bijection (`Valuation.galois_reindex`, which covers converse) and the Frobenius and Beck-Chevalley statements under converse and commuting-map hypotheses; quantifier adjoints $\exists_f\dashv f^*\dashv\forall_f$ for arbitrary base maps, including the non-injective subject and object projections, belong to open work.
- **Cited results.** Decidability and the Chu identification are the cited authors' theorems, and they apply to fiber algebras that satisfy their hypotheses: the least four-valued modal logic over the four-element Belnap lattice for decidability, and the consistent sub-algebra of a Heyting twist product for Chu. Which modal calculus the fiber functor yields on fiber algebras (products of $\mathbf{2}\otimes\mathbf{2}$ over cells) is open. The Priestley-duality statement under Geometry above is the paper's reading of Jung and Rivieccio [@jung2012] (Studia Logica 100(1-2), 223-252, DOI 10.1007/s11225-012-9376-0).
- **Contrapositive.** Naive contrapositive fails on $\mathbf{2}\otimes\mathbf{2}$. The Nelson identity is the symmetry recovered here, proved on $\mathbf{2}\otimes\mathbf{2}$; for non-idempotent lattices it is open.
- **Beyond $\mathbf{2}$.** The concrete computations use the two-element parameter lattice. Which results lift to larger residuated lattices is open.
- **Fusion and Frobenius.** In related work on the full hyperdoctrine, Frobenius reciprocity for the fusion $\odot$ fails because $\odot$ is non-integral (its unit $\top$ is not the truth-order top). Fusion and residual therefore live at the fiber-algebra layer, beneath the hyperdoctrine's own adjoints.

## Related

- [Belnap four-valued logic](/belnap-four-valued-logic/)
- [What is a bilattice?](/bilattices-and-belnap-dunn-logic/)
- [Paraconsistent settling and comprehension](/paraconsistent-settling-and-comprehension/)
- [The Nelson identity on four-valued truth](/nelson-identity-on-four-valued-truth/)
- [Paraconsistent transfinite linear agent integration](/paraconsistent-transfinite-linear-agent-integration/)
- [Obsmetrologia: formal mathematics in Lean 4](/obsmetrologia-formal-mathematics-in-lean-4/)
- Sibling sites: [561.group](https://561.group/), [engineering.561.group](https://engineering.561.group/), [operations.561.group](https://operations.561.group/), [services.561.group](https://services.561.group/), [market.561.group](https://market.561.group/)
