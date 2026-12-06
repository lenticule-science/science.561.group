---
title: "The Adjoint Structure of Predication on Bilattice-Valued Fibers"
summary: "Lambek residuation on the twist product 2⊗2 gives an extend/restrict adjunction on four-valued fibers, a decidable modal calculus, and a linear-logic reading."
date-created: 2026-03-30
type: paper
status: draft
tags: [bilattices, residuation, hyperdoctrines, linear-logic, twist-products, paraconsistent-logic]
abstract: "Lambek showed that predicate-argument combination in categorial grammar is a residuation, and Lawvere identified a related adjunction pattern in categorical logic. This paper instantiates residuation on the free bounded distributive bilattice 2⊗2, the four-valued algebra of Belnap, using the twist-product residuation of Busaniche and Cignoli. The result is a pair of operations, extending (a fusion) and restricting (an implication), with an adjunction a ⊙ p ≤ q iff p ≤ (a ⇒ q), proved in Lean 4 for the twist product of any residuated lattice (`TwistProduct.fuse_leT_iff` in TwistProductResiduation.lean) and tabulated on all 64 triples of 2⊗2. The fiber algebras of the predicates of a system of subject-predicate-object triples form a contravariant functor on predicates and support maps into bounded distributive bilattices, with the adjunction in every fiber and with left and right adjoints to reindexing in both orders. Negation exchanges the truth meet and join, so the inversion of a predicate is a signed support map, and conjunction is an operation of the fiber. Each predicate is a four-valued Kripke frame whose box and diamond are those of Jung and Rivieccio; extending along a predicate is left adjoint to restricting along its converse, and local and global consequence over all predicate frames are decidable by a translation into classical multimodal logic and filtration. On the consistent sub-algebra {⊥, t, f} the extend/restrict pair is the tensor and linear implication of linear logic, via the Chu construction. Both operations restrict to the three post-closure values true, false and both. We characterize iterated dynamics on the four-element algebra by computation."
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
  jung2014: { type: paper-conference, title: "Four-valued modal logic: Kripke semantics and duality", author: [{family: Jung, given: Achim}, {family: Rivieccio, given: Umberto}], editor: [{family: Galatos, given: Nikolaos}, {family: Kurz, given: Alexander}, {family: Tsinakis, given: Constantine}], issued: {date-parts: [[2014]]}, container-title: "TACL 2013. Sixth International Conference on Topology, Algebra and Categories in Logic", collection-title: "EPiC Series in Computing", volume: "25", publisher: EasyChair, page: "120-124", DOI: "10.29007/12bb" }
  jung2012: { type: article-journal, title: "Priestley duality for bilattices", author: [{family: Jung, given: Achim}, {family: Rivieccio, given: Umberto}], issued: {date-parts: [[2012]]}, container-title: "Studia Logica", volume: "100", issue: "1-2", page: "223-252", DOI: "10.1007/s11225-012-9376-0" }
  jakl2025: { type: article, title: "Four imprints of Belnap's useful four-valued logic in computer science", author: [{family: Jakl, given: Tomáš}], issued: {date-parts: [[2025]]}, container-title: "arXiv", number: "2503.20679", URL: "https://arxiv.org/abs/2503.20679" }
---

# The Adjoint Structure of Predication on Bilattice-Valued Fibers

Predication has an adjoint structure: combining a subject with a predicate (extending) has a right partner that tests and restricts. On the four-valued bilattice $\mathbf{2}\otimes\mathbf{2}$ this pair is the twist-product fusion $\odot$ and residual $\Rightarrow$, which satisfy $a\odot p\leq_t q \iff p\leq_t(a\Rightarrow q)$. The pair lifts to the fiber of every predicate of a system of subject-predicate-object triples. The fibers form a contravariant functor with quantifiers along every support map, each predicate is a four-valued Kripke frame with a decidable modal calculus, and the consistent part reads as multiplicative linear logic.

This is a 561 Group research paper. The finite algebraic facts below are given by enumeration of the four-element algebra and, for the adjunction, by the Lean 4 theorem named under Theorem 1. Theorem 2, Propositions 1 to 7 and Corollaries 1 and 2 are proved in the text, and each step names the definition, the earlier result or the Lean declaration it uses. The linear-logic statement is a cited theorem of another author.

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

The general form is the Lean 4 theorem `Obsmetrologia.Order.TwistProduct.fuse_leT_iff` in `Obsmetrologia/Calculus/Logic/TwistProductResiduation.lean` (obsmetrologia library, math-science section). It is stated for the twist product of any integral commutative `ResiduatedLattice` (unit equal to top) as `leT (fuse a b) c ↔ leT a (imp b c)`, with `fuse` and `imp` the operations $\odot$ and $\Rightarrow$ of Theorem 1; `fuse_comm` in the same file gives commutativity of $\odot$, so this is the form above. The same file proves `FOUR := TwistProduct Two` isomorphic to `Charge` (`FOUR.four_is_twist_two`) and `FOUR.unit_ne_tTop`, the unit $(1,1)=\top$ differing from the truth-top $(1,0)=t$. On `Charge` the adjunction is `Obsmetrologia.chargeFuse_tle_iff`, `Charge.TLE (chargeFuse a b) c ↔ Charge.TLE a (chargeImp b c)`, and on the alphabet `Obsmetrologia.Order.TwistProduct.fourTensor_leT_iff` (both in `Calculus/Logic/LinearLogicChu.lean`). The fiber operations are `Obsmetrologia.Fibration.fusion` and `Obsmetrologia.Fibration.residual` (`Language/Positing/Fibration.lean`), the cell-by-cell transport of `TwistProduct.fuse` and `TwistProduct.imp` along `FOUR ≅ Charge`; Corollary 1 is `Obsmetrologia.Fibration.fusion_leT_iff`, which applies `chargeFuse_tle_iff` at each cell.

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

Let $\mathcal{S}$ be a system of subject-predicate-object triples over a set $E$ of entities, each triple carrying one value in $\{\bot,t,f,\top\}$. For a predicate $p$ occurring in $\mathcal{S}$, its **fiber** collects all triples using $p$:

$$\mathrm{Fib}(p)=\{\langle s,o,v\rangle:\langle s,p,o\rangle\in\mathcal{S}\text{ with value }v\}.$$

The **support** of $p$ is $E_p=\{(s,o):\langle s,p,o\rangle\in\mathcal{S}\}\subseteq E\times E$. The map $\langle s,o,v\rangle\mapsto(s,o)$ is a bijection from $\mathrm{Fib}(p)$ to $E_p$, and the values of the triples are a function $v_p:E_p\to\{\bot,t,f,\top\}$. The **fiber algebra** $A_p$ is the set of functions from $E_p$, equally from $\mathrm{Fib}(p)$, to the four values, with $\wedge_k,\vee_k,\wedge_t,\vee_t,\sim,\odot,\Rightarrow$ and the four constants applied at each pair. The function $v_p$ is one element of $A_p$.

**Lemma 1 (fiber algebras).** Each $A_p$ is a bounded distributive bilattice with negation: it is a bounded lattice under $\leq_k$ and under $\leq_t$, the twelve distributive laws $a\circ(b\ast c)=(a\circ b)\ast(a\circ c)$ hold for distinct $\circ,\ast\in\{\wedge_k,\vee_k,\wedge_t,\vee_t\}$, and $\sim$ satisfies $\sim\sim a=a$, $\sim(a\wedge_k b)=\sim a\wedge_k\sim b$, $\sim(a\vee_k b)=\sim a\vee_k\sim b$, $\sim(a\wedge_t b)=\sim a\vee_t\sim b$ and $\sim(a\vee_t b)=\sim a\wedge_t\sim b$.

*Proof.* Each property is an identity between terms in the operations. The operations of $A_p$ act at each pair, so an identity holds in $A_p$ when it holds in the four-element algebra. There, commutativity, associativity, idempotence, absorption and the bound laws of both orders, the twelve distributive laws and the five negation laws hold on every input (recomputed with `python3 -I` over $\{0,1\}^2$ with $\wedge_k=(x\wedge z,y\wedge v)$, $\vee_k=(x\vee z,y\vee v)$, $\wedge_t=(x\wedge z,y\vee v)$, $\vee_t=(x\vee z,y\wedge v)$ and $\sim(x,y)=(y,x)$). The library has them on `Charge`, among them `Charge.meetK_joinK_distrib`, `Charge.meetT_joinK_distrib`, `Charge.negate_negate`, `Charge.negate_leK` and `Charge.negate_leT`. $\square$

For predicates $q$ and $p$, a **support map** from $q$ to $p$ is a function $r:E_q\to E_p$. Its **reindexing** is $r^*:A_p\to A_q$, $r^*(w)=w\circ r$. A pair has four index maps in the library (`Obsmetrologia.Generators.IndexMap`): the identity $(s,o)\mapsto(s,o)$, the converse $(s,o)\mapsto(o,s)$, the subject projection $(s,o)\mapsto(s,s)$ and the object projection $(s,o)\mapsto(o,o)$. An index map restricts to a support map from $q$ to $p$ when it carries $E_q$ into $E_p$. The identity does so exactly when $E_q\subseteq E_p$. This is *specialization*, one predicate restricting to another: the map of claims $q\mapsto p$ keeps the pair (`PredicationCell.specialize`), and its reindexing restricts a function on $E_p$ to $E_q$.

Let $\mathcal{C}$ be the category whose objects are the predicates of $\mathcal{S}$ and whose morphisms $q\to p$ are the support maps that are restrictions of index maps. The identity index map restricts to the identity of each $E_p$, and index maps compose to index maps (`IndexMap.comp`, `IndexMap.apply_comp`), so $\mathcal{C}$ is a category. Every morphism of $\mathcal{C}$ is a specialization, a converse, a subject projection or an object projection. Let $\mathbf{BiLat}$ be the category of bounded distributive bilattices with negation and of maps that preserve $\wedge_k,\vee_k,\wedge_t,\vee_t,\sim$ and the four constants.

**Theorem 2 (fiber functor).** The assignment $F(p)=A_p$, $F(r)=r^*$ is a contravariant functor $F:\mathcal{C}^{\mathrm{op}}\to\mathbf{BiLat}$, and each $r^*$ preserves $\odot$ and $\Rightarrow$. The same formulas give a contravariant functor $X\mapsto\{\bot,t,f,\top\}^X$ on the category of all sets and functions.

*Proof.* (1) Each $A_p$ is an object of $\mathbf{BiLat}$ by Lemma 1. (2) Let $r:E_q\to E_p$ be a function, $\ast$ one of the six binary operations, $w,w'\in A_p$ and $x\in E_q$. Then

$$r^*(w\ast w')(x)=(w\ast w')(r(x))=w(r(x))\ast w'(r(x))=r^*(w)(x)\ast r^*(w')(x)=\bigl(r^*(w)\ast r^*(w')\bigr)(x),$$

by the definition of $r^*$, the definition of $\ast$ in $A_p$ at the pair $r(x)$, the definition of $r^*$ again and the definition of $\ast$ in $A_q$ at $x$. The same four steps give $r^*(\sim w)=\sim r^*(w)$ and $r^*(c)=c$ for each constant $c$. So $r^*$ is a morphism of $\mathbf{BiLat}$ that preserves $\odot$ and $\Rightarrow$. (3) For the identity of $E_p$, $\mathrm{id}^*(w)=w\circ\mathrm{id}=w$. (4) For $s:E_u\to E_q$ and $r:E_q\to E_p$, $(r\circ s)^*(w)=w\circ(r\circ s)=(w\circ r)\circ s=s^*(r^*(w))$, so $F(r\circ s)=F(s)\circ F(r)$. Steps 2 to 4 use of $r$ and $s$ only that they are functions. $\square$

The library holds every predicate at the full support $E\times E$ and all fibers in the one type `Valuation`, the functions from cells $(s,p,o)$ to charges (`Obsmetrologia/Language/Positing/Fibration.lean`). A cell map $r:\mathrm{PredicationCell}\to\mathrm{PredicationCell}$ reindexes by `Valuation.reindex`, $r^*v=v\circ r$. Step 2 is `Obsmetrologia.Fibration.reindex_is_bilattice_homomorphism`, which shows that each `reindex r` preserves $\wedge_k,\vee_k,\wedge_t,\vee_t$, $\sim$, $\odot$ and $\Rightarrow$. Step 3 is `reindex_id` and step 4 is the contravariant `reindex_comp`; `fibration_grothendieck_transpose` bundles the three as the contravariant fiber functor. The four classes of morphism are the cell maps `converse`, `subjProj`, `objProj` and `specialize f` (the A2 theorems `generator_converse`, `generator_subjProj`, `generator_objProj`, `generator_specialize`).

### Negation and inversion

A predicate $q$ is the *inversion* of $p$ when it is the converse-and-negation of $p$: $E_q=\{(o,s):(s,o)\in E_p\}$ and $v_q(o,s)=\sim v_p(s,o)$. Let $\sigma:E_q\to E_p$ be the converse and $N:A_q\to A_q$ the negation at each pair, $N(w)=\sim\circ w$. Then $v_q=N(\sigma^*(v_p))$.

**Proposition 1 (negation).** (a) $N$ preserves $\wedge_k$, $\vee_k$, $\bot$ and $\top$, exchanges $\wedge_t$ with $\vee_t$ and $t$ with $f$, satisfies $N\circ N=\mathrm{id}$, and commutes with every reindexing: $N\circ r^*=r^*\circ N$. (b) When $E_q$ is non-empty, $N(w\wedge_t w')\neq N(w)\wedge_t N(w')$ for $w$ constant at $t$ and $w'$ constant at $f$, and $N(w\odot w)\neq N(w)\odot N(w)$ for $w$ constant at $\bot$.

*Proof.* (a) The first statements are the negation laws of Lemma 1 with $\sim t=f$, $\sim\bot=\bot$ and $\sim\top=\top$, at each pair. $N\circ r^*=r^*\circ N$ is step 2 of Theorem 2 for $\sim$. (b) At each pair, $\sim(t\wedge_t f)=\sim f=t$ and $\sim t\wedge_t\sim f=f\wedge_t t=f$. By property 3, $\bot\odot\bot=f$, so $\sim(\bot\odot\bot)=t$ and $\sim\bot\odot\sim\bot=\bot\odot\bot=f$. $\square$

So $N$ is an isomorphism from $A_q$ onto $A_q$ with $\wedge_t,\vee_t$ exchanged and $t,f$ exchanged. For non-empty $E_q$ it lies outside $\mathbf{BiLat}$, and since every reindexing preserves $\wedge_t$ (Theorem 2) it is the reindexing of no support map. This rules out the statement of the earlier sketch of Theorem 2 that inversion induces a bilattice homomorphism because pointwise negation is one. In the library (a) is `Fibration.negate_meetK`, `negate_joinK`, `negate_meetT`, `negate_joinT`, `negate_negate` and `reindex_negate`, and (b) is `negate_not_meetT_hom` and `negate_not_fusion_hom`. What holds for inversion is the following.

**Proposition 2 (signed support maps).** Let $\mathcal{C}^{\pm}$ have the objects of $\mathcal{C}$ and as morphisms $q\to p$ the pairs $(r,\varepsilon)$ of a morphism $r:q\to p$ of $\mathcal{C}$ and a sign $\varepsilon\in\{0,1\}$, with $(r,\varepsilon)\circ(s,\delta)=(r\circ s,\ \varepsilon+\delta\bmod 2)$. Then $F^{\pm}(r,\varepsilon)=N^{\varepsilon}\circ r^*$ is a contravariant functor from $\mathcal{C}^{\pm}$ to the bounded distributive lattices under $\leq_k$ with the involution $\sim$. The map $F^{\pm}(r,\varepsilon)$ preserves $\wedge_t$ and $\vee_t$ for $\varepsilon=0$ and exchanges them for $\varepsilon=1$. The inversion of $p$ is the morphism $(\sigma,1)$, its fiber map $N\circ\sigma^*$ carries $v_p$ to $v_q$, and two inversions compose to the identity.

*Proof.* $F^{\pm}(\mathrm{id},0)=\mathrm{id}$ by step 3 of Theorem 2. For $(s,\delta):u\to q$ and $(r,\varepsilon):q\to p$,

$$F^{\pm}\bigl((r,\varepsilon)\circ(s,\delta)\bigr)=N^{\varepsilon+\delta}\circ(r\circ s)^*=N^{\varepsilon+\delta}\circ s^*\circ r^*=N^{\delta}\circ s^*\circ N^{\varepsilon}\circ r^*=F^{\pm}(s,\delta)\circ F^{\pm}(r,\varepsilon),$$

by the definition of $F^{\pm}$ with $N\circ N=\mathrm{id}$, step 4 of Theorem 2, and $N\circ s^*=s^*\circ N$ (Proposition 1(a)). Each $N^{\varepsilon}\circ r^*$ preserves $\wedge_k$, $\vee_k$, $\sim$, $\bot$ and $\top$ by Theorem 2 and Proposition 1(a); on $\wedge_t$ and $\vee_t$ it acts as $r^*$ for $\varepsilon=0$ and as $r^*$ followed by the exchange of Proposition 1(a) for $\varepsilon=1$. With $\sigma':E_p\to E_q$ the converse, $(\sigma,1)\circ(\sigma',1)=(\sigma\circ\sigma',0)$ and $\sigma\circ\sigma'$ is the identity of $E_p$. $\square$

### Conjunction

A predicate $c$ is the *conjunction* of $p$ and $q$ when $E_c=E_p\cap E_q$ and $v_c(s,o)=v_p(s,o)\wedge_k v_q(s,o)$. The inclusions $E_c\subseteq E_p$ and $E_c\subseteq E_q$ are specializations $c\to p$ and $c\to q$ in $\mathcal{C}$. Write $\rho_p:A_p\to A_c$ and $\rho_q:A_q\to A_c$ for their reindexings. Then $v_c=\rho_p(v_p)\wedge_k\rho_q(v_q)$: conjunction is the operation $\wedge_k$ of the fiber $A_c$ applied to two reindexed elements.

**Proposition 3 (meet with a fixed element).** For $u\in A_c$ let $M_u:A_c\to A_c$, $M_u(w)=w\wedge_k u$. (a) $M_u$ preserves $\wedge_k,\vee_k,\wedge_t$ and $\vee_t$. (b) $M_u(\top)=u$, and $M_u$ commutes with $N$ exactly when $\sim u=u$, that is when $u$ takes only the values $\bot$ and $\top$. (c) For non-empty $E_c$ the map $m(w,w')=w\wedge_k w'$ on the product $A_c\times A_c$ has $m\bigl((\top,\bot)\vee_k(\bot,\top)\bigr)=\top$ and $m(\top,\bot)\vee_k m(\bot,\top)=\bot$.

*Proof.* (a) $a\wedge_k(b\wedge_k c)=(a\wedge_k b)\wedge_k(a\wedge_k c)$ by associativity, commutativity and idempotence, and the other three are distributive laws of Lemma 1. (b) $\top$ is the unit of $\wedge_k$. If $M_u\circ N=N\circ M_u$, then at $w=\top$, $u=M_u(N(\top))=N(M_u(\top))=N(u)$. If $N(u)=u$, then $N(M_u(w))=N(w)\wedge_k N(u)=M_u(N(w))$ by Proposition 1(a). The values fixed by $\sim$ are $\bot$ and $\top$. (c) $(\top\vee_k\bot)\wedge_k(\bot\vee_k\top)=\top\wedge_k\top=\top$ and $\top\wedge_k\bot=\bot$. $\square$

The map $M_{\rho_q(v_q)}\circ\rho_p:A_p\to A_c$ carries $v_p$ to $v_c$. By (a) and Theorem 2 it preserves the four lattice operations, which is the part of the earlier sketch that holds. It sends the constant $\top$ to $\rho_q(v_q)$ and commutes with negation exactly when $v_q$ takes only the values $\bot$ and $\top$ on $E_c$, so it is a morphism of $\mathbf{BiLat}$ exactly when $v_q$ is $\top$ on $E_c$. For $v_q$ constant at $t$ on a non-empty $E_c$ it sends $\sim t=f$ to $f\wedge_k t=\bot$, while $\sim(t\wedge_k t)=f$. By (c) the two-argument meet, as a map on the product $A_c\times A_c$, preserves $\wedge_k$ and fails to preserve $\vee_k$. In the library (a) is `Fibration.meetK_fixed_meetK`, `meetK_fixed_joinK`, `meetK_fixed_meetT` and `meetK_fixed_joinT`, and the computation at $t$ is `meetK_fixed_not_negate`. The four preservation laws of (a) also hold with $\wedge_t$ in place of $\wedge_k$ in $M_u$ (recomputed with `python3 -I`, 64 triples each).

### The adjunction in a fiber

**Corollary 1.** The adjunction $\odot\dashv\Rightarrow$ lifts to fibers. For $a,w,u\in A_p$, with $\leq_t$ taken at each pair,

$$a\odot w\leq_t u\iff w\leq_t(a\Rightarrow u),$$

and for every support map $r:E_q\to E_p$ the same equivalence holds in $A_q$ between $r^*(a\odot w)\leq_t r^*(u)$ and $r^*(w)\leq_t r^*(a\Rightarrow u)$. For each predicate, extending and restricting on $A_p$ are adjoint, and reindexing keeps the adjunction.

*Proof.* By the definitions of $\odot$ and $\leq_t$ in $A_p$, $a\odot w\leq_t u$ holds exactly when $a(x)\odot w(x)\leq_t u(x)$ at every $x\in E_p$. By Theorem 1 at $L=\mathbf{2}$ this is $w(x)\leq_t a(x)\Rightarrow u(x)$ at every $x$, which is $w\leq_t(a\Rightarrow u)$. For the second statement, $r^*(a\odot w)=r^*(a)\odot r^*(w)$ and $r^*(a\Rightarrow u)=r^*(a)\Rightarrow r^*(u)$ by Theorem 2, and the first statement applies in $A_q$ to $r^*(a)$, $r^*(w)$ and $r^*(u)$. $\square$

In the library these are `Obsmetrologia.Fibration.fusion_leT_iff`, `Valuation.leT (fusion v w) u ↔ Valuation.leT v (residual w u)`, and `Fibration.reindex_fusion_leT_iff`.

### Quantifiers along support maps

**Proposition 4 (quantifiers and Frobenius reciprocity).** Let $r:X\to Y$ be a function between sets and let $j$ be $k$ or $t$. For $u:X\to\{\bot,t,f,\top\}$ put

$$(\exists^{j}_r u)(y)=\bigvee\nolimits_{j}\{u(x):r(x)=y\},\qquad(\forall^{j}_r u)(y)=\bigwedge\nolimits_{j}\{u(x):r(x)=y\}.$$

(a) For every $w:Y\to\{\bot,t,f,\top\}$,

$$\exists^{j}_r u\leq_{j}w\iff u\leq_{j}r^*w,\qquad r^*w\leq_{j}u\iff w\leq_{j}\forall^{j}_r u.$$

Over a $y$ with no preimage, $\exists^k_r u=\bot$, $\forall^k_r u=\top$, $\exists^t_r u=f$ and $\forall^t_r u=t$. (b) $\exists^t_r(r^*w\odot u)=w\odot\exists^t_r u$, $\exists^t_r(r^*w\wedge_t u)=w\wedge_t\exists^t_r u$ and $\exists^k_r(r^*w\wedge_k u)=w\wedge_k\exists^k_r u$. (c) For $Y$ one point, $X$ empty and $w=\bot$, $\exists^k_r(r^*w\odot u)=\bot$ and $w\odot\exists^k_r u=\bot\odot\bot=f$.

*Proof.* (a) A set of values is a subset of a four-element bounded lattice, so it has a join and a meet in each order; the join of the empty set is the least element and its meet is the greatest. $\exists^j_r u\leq_j w$ holds exactly when $\bigvee_j\{u(x):r(x)=y\}\leq_j w(y)$ for every $y$. The join is the least upper bound, so this is $u(x)\leq_j w(y)$ for all $x$ and $y$ with $r(x)=y$, that is $u(x)\leq_j w(r(x))$ for all $x$, which is $u\leq_j r^*w$. The second equivalence is the same argument with meets and greatest lower bounds. (b) Fix a value $c$ and a set $Z$ of values. By Theorem 1, $c\odot\bigvee_t Z\leq_t q$ exactly when $\bigvee_t Z\leq_t c\Rightarrow q$, exactly when $z\leq_t c\Rightarrow q$ for all $z\in Z$, exactly when $c\odot z\leq_t q$ for all $z\in Z$. So $c\odot\bigvee_t Z=\bigvee_t\{c\odot z:z\in Z\}$, which for empty $Z$ is $c\odot f=f$ (property 2). At $y$, with $c=w(y)$ and $Z=\{u(x):r(x)=y\}$, this is the first equation. A set of values is finite, so the second and third equations follow from the distributive laws $c\wedge_t(a\vee_t b)=(c\wedge_t a)\vee_t(c\wedge_t b)$ and $c\wedge_k(a\vee_k b)=(c\wedge_k a)\vee_k(c\wedge_k b)$ of Lemma 1 with $c\wedge_t f=f$ and $c\wedge_k\bot=\bot$. (c) The empty join of $\leq_k$ is $\bot$, and $\bot\odot\bot=f$ by property 3. $\square$

The four adjunctions of (a) and the three equations of (b) were recomputed with `python3 -I` for every function from a set of at most two points to a set of one or two points; the equation of (b) for $\odot$ with $\exists^k$ in place of $\exists^t$ fails there. In the library the adjunctions of (a) are `Valuation.existsF_adjunction` and `Valuation.forallF_adjunction` for the knowledge order (`Language/Positing/Quantifying.lean`) and `Valuation.existsT_adjunction` and `Valuation.forallT_adjunction` for the truth order (`Language/Positing/Equality.lean`), for a cell map whose preimages are listed (`Valuation.FiniteFibration`). For the converse all three functors are `reindex converse` (`Valuation.converse_adjunction`).

With Proposition 4, $F$ carries the adjoints $\exists_r\dashv r^*\dashv\forall_r$ that Lawvere places on substitution [@lawvere1969; @lawvere1970], along every support map and in both orders. The adjunction $\odot\dashv\Rightarrow$ holds in every fiber and substitution keeps it (Corollary 1), and $\odot$ satisfies Frobenius reciprocity with the quantifier of the truth order. The paper calls $F$ with these adjoints the bilattice-valued hyperdoctrine of $\mathcal{S}$. It instantiates Maruyama's fibred algebraic semantics [@maruyama2021] for the specific case $\mathbf{2}\otimes\mathbf{2}$ over predicate-structured data.

## What follows from the structure?

### The modal calculus of a predicate and its decidability

A predicate is a four-valued relation on entities: $v_p$ gives a value to each pair of its support. Let $\pi_1,\pi_2:E_p\to E$ be $(s,o)\mapsto s$ and $(s,o)\mapsto o$, and let $\varphi:E\to\{\bot,t,f,\top\}$ be a four-valued property of entities. Reindexing along $\pi_2$, the residuated pair of $A_p$ against $v_p$, and the truth-order quantifiers of Proposition 4 along $\pi_1$ give two operators on properties:

$$\Box_p\varphi=\forall^t_{\pi_1}\bigl(v_p\Rightarrow\pi_2^*\varphi\bigr),\qquad\Diamond_p\varphi=\exists^t_{\pi_1}\bigl(v_p\odot\pi_2^*\varphi\bigr),$$

that is,

$$(\Box_p\varphi)(s)=\bigwedge\nolimits_t\{v_p(s,o)\Rightarrow\varphi(o):(s,o)\in E_p\},\qquad(\Diamond_p\varphi)(s)=\bigvee\nolimits_t\{v_p(s,o)\odot\varphi(o):(s,o)\in E_p\}.$$

**Proposition 5 (extending along a predicate is left adjoint to restricting along its converse).** Let $p^{\smile}$ be the converse of $p$: $E_{p^{\smile}}=\{(o,s):(s,o)\in E_p\}$ and $v_{p^{\smile}}(o,s)=v_p(s,o)$. For properties $\varphi,\psi$ of entities,

$$\Diamond_p\varphi\leq_t\psi\iff\varphi\leq_t\Box_{p^{\smile}}\psi.$$

*Proof.* $\Diamond_p\varphi\leq_t\psi$ holds exactly when $v_p\odot\pi_2^*\varphi\leq_t\pi_1^*\psi$ (Proposition 4(a), $\exists^t_{\pi_1}\dashv\pi_1^*$), exactly when $\pi_2^*\varphi\leq_t v_p\Rightarrow\pi_1^*\psi$ (Corollary 1), exactly when $\varphi\leq_t\forall^t_{\pi_2}(v_p\Rightarrow\pi_1^*\psi)$ (Proposition 4(a), $\pi_2^*\dashv\forall^t_{\pi_2}$). At an entity $o$ the last function is $\bigwedge_t\{v_p(s,o)\Rightarrow\psi(s):(s,o)\in E_p\}$, which is $(\Box_{p^{\smile}}\psi)(o)$ by the definition of $p^{\smile}$. $\square$

The equivalence was recomputed with `python3 -I` for the 256 four-valued relations on two entities and all pairs of properties (65,536 cases).

Jung and Rivieccio [@jung2014] define a four-valued Kripke model $\langle W,R,v\rangle$ with $R:W\times W\to\mathrm{FOUR}$ and $v:Fm\times W\to\mathrm{FOUR}$, and set

$$v(\Box\varphi,w)=\bigwedge\{R(w,w')\to v(\varphi,w'):w'\in W\},\qquad v(\Diamond\varphi,w)=\bigvee\{R(w,w')\ast v(\varphi,w'):w'\in W\},$$

with the meet and join of the truth order, the weak implication $x\supset y=t$ for $x\notin\{t,\top\}$ and $x\supset y=y$ for $x\in\{t,\top\}$, the strong implication $x\to y=(x\supset y)\wedge(\neg y\supset\neg x)$ and $x\ast y=\neg(y\to\neg x)$. A point $w$ satisfies $\varphi$ when $v(\varphi,w)\in\{t,\top\}$. The local consequence $\Gamma\vDash_l\varphi$ holds when in every model every point that satisfies $\Gamma$ satisfies $\varphi$, and the global consequence $\Gamma\vDash_g\varphi$ holds when in every model in which all points satisfy $\Gamma$ all points satisfy $\varphi$. Their language is $\langle\wedge,\vee,\supset,\to,\neg,t,\top\rangle$ with $\Box$, and $\Diamond\varphi$ is $\neg\Box\neg\varphi$. They describe the logic of these models as "the logic determined by the class of all Kripke frames where the accessibility relation as well as semantic valuations are four-valued".

**Proposition 6 (the frames of predicates are the four-valued Kripke frames).** (a) On the four values, $\to$ is $\Rightarrow$ and $\ast$ is $\odot$. (b) Let $\bar R_p:E\times E\to\{\bot,t,f,\top\}$ be $v_p$ on $E_p$ and $f$ elsewhere. Then $\Box_p$ and $\Diamond_p$ are the box and diamond of the frame $\langle E,\bar R_p\rangle$. (c) Every four-valued Kripke frame $\langle W,R\rangle$ with $W$ non-empty is $\langle E,\bar R_p\rangle$ for a system with one predicate.

*Proof.* (a) The two definitions give the tables of Theorem 1 on all 16 pairs each (recomputed with `python3 -I`). (b) For $(s,o)\notin E_p$, $\bar R_p(s,o)\Rightarrow\varphi(o)=f\Rightarrow\varphi(o)=t$, the unit of $\wedge_t$, and $\bar R_p(s,o)\odot\varphi(o)=f\odot\varphi(o)=f$, the unit of $\vee_t$ (row $f$ of the two tables; `Fibration.residual_of_tBot`, `Fibration.fusion_of_tBot`). So the meet and the join over all $o\in E$ equal those over the support. (c) Take $E=W$ and the triples $\langle w,p,w'\rangle$ with value $R(w,w')$ for all $w,w'\in W$. Then $E_p=W\times W$ and $\bar R_p=R$. $\square$

By Proposition 6 the frames of the predicates of triple systems are all the four-valued Kripke frames, so the consequence relations they determine are $\vDash_l$ and $\vDash_g$. An absent triple acts in $\Box_p$ and $\Diamond_p$ as a triple told false alone. On the frames with two points, $\Box t$ and $(\Box\varphi\wedge_t\Box\psi)\Rightarrow\Box(\varphi\wedge_t\psi)$ take a value in $\{t,\top\}$ at every point and every pair of properties, and $\Box\top$ and $\Box(\varphi\Rightarrow\psi)\Rightarrow(\Box\varphi\Rightarrow\Box\psi)$ take other values at some (recomputed with `python3 -I`); Jung and Rivieccio state the first two as axioms of their calculi and the last two as invalid.

**Proposition 7 (twist form).** For $R:W\times W\to\{\bot,t,f,\top\}$ let $R_1=\{(w,w'):R(w,w')\in\{t,\top\}\}$, the pairs told true, and $R_2=\{(w,w'):R(w,w')\in\{\bot,t\}\}$, the pairs with no told false. Write a property $\varphi$ as the pair $(\varphi^+,\varphi^-)$ of the sets of points where its first and its second coordinate is 1, and let $\Box_i,\Diamond_i$ be the classical box and diamond of $R_i$ on subsets of $W$. Then

$$\Box\varphi=\bigl(\Box_1\varphi^+\cap\Box_2(W\setminus\varphi^-),\ \Diamond_1\varphi^-\bigr),\qquad\Diamond\varphi=\bigl(\Diamond_1\varphi^+,\ \Box_1\varphi^-\cap\Box_2(W\setminus\varphi^+)\bigr),$$

and $R\mapsto(R_1,R_2)$ is a bijection from the four-valued relations on $W$ to the pairs of relations on $W$.

*Proof.* Write $R(w,w')=(R^+,R^-)$ and $\varphi(w')=(\varphi^+,\varphi^-)$ in coordinates. By the formula of Theorem 1 at $L=\mathbf{2}$,

$$R(w,w')\Rightarrow\varphi(w')=\bigl((R^+\to\varphi^+)\wedge(\varphi^-\to R^-),\ R^+\wedge\varphi^-\bigr)$$

(`Fibration.residual_pos`, `Fibration.residual_neg`). The meet $\wedge_t$ takes the meet of the first coordinates and the join of the second. So the first coordinate of $(\Box\varphi)(w)$ is 1 exactly when, for every $w'$, $R^+(w,w')=1$ implies $\varphi^+(w')=1$, and $\varphi^-(w')=1$ implies $R^-(w,w')=1$. The first condition is $w\in\Box_1\varphi^+$. The second, read contrapositively, says that $(w,w')\in R_2$ implies $w'\notin\varphi^-$, which is $w\in\Box_2(W\setminus\varphi^-)$. The second coordinate of $(\Box\varphi)(w)$ is 1 exactly when some $w'$ has $R^+(w,w')=1$ and $\varphi^-(w')=1$, which is $w\in\Diamond_1\varphi^-$. For the diamond,

$$R(w,w')\odot\varphi(w')=\bigl(R^+\wedge\varphi^+,\ (R^+\to\varphi^-)\wedge(\varphi^+\to R^-)\bigr)$$

(`Fibration.fusion_pos`, `Fibration.fusion_neg`), the join $\vee_t$ takes the join of the first coordinates and the meet of the second, and the same reading gives the second formula. $R$ is recovered from $(R_1,R_2)$ by $R^+=1$ exactly on $R_1$ and $R^-=0$ exactly on $R_2$. $\square$

Both formulas were recomputed with `python3 -I` for the 256 four-valued relations on two points and the 16 properties. The first is the representation $\Box\langle x,y\rangle=\langle\Box^1x\sqcap\Box^2(y'),\Diamond^1y\rangle$ that Jung and Rivieccio state for the algebras of their logic over a Boolean algebra with two box operators [@jung2014], and their passage from two relations to a four-valued one, $R(p,q)=t$ for $\langle p,q\rangle\in R_1\cap R_2$ and $R(p,q)=\top$ for $\langle p,q\rangle\in R_1\setminus R_2$, is the inverse of $R\mapsto(R_1,R_2)$. It holds in place of the formula $\Box(a^+,a^-)=(\Box_1(a^+),\Diamond_2(a^-))$ that this paper gave before as its reading of the twist-structure representation. On the frame with one point $w$, $R(w,w)=\bot$ and $\varphi(w)=f$, $(\Box\varphi)(w)=\bot\Rightarrow f=\bot$, while $R_1$ is empty, $R_2=\{(w,w)\}$, $\varphi^-=\{w\}$ and $(\Box_1\varphi^+,\Diamond_2\varphi^-)$ is $\top$ at $w$.

**Corollary 2 (decidability).** Let formulas be built from variables by $\wedge_k,\vee_k,\wedge_t,\vee_t,\sim,\odot,\Rightarrow,\supset$, the four constants, and a box $\Box_p$ and a diamond $\Diamond_p$ for each of finitely many predicate symbols $p$. A model is a non-empty set $E$ with a four-valued relation $R_p$ on $E$ for each predicate symbol and a value for each variable at each point; a triple system with the relations $\bar R_p$ of its predicates is such a model, and every model arises so, by the construction of Proposition 6(c) for each symbol. For a finite set $\Gamma$ of formulas and a formula $\varphi$ it is decidable whether $\Gamma\vDash_l\varphi$ and whether $\Gamma\vDash_g\varphi$, and a consequence that fails, fails in a finite model. With one predicate symbol and the language $\langle\wedge_t,\vee_t,\supset,\Rightarrow,\sim,t,\top,\Box\rangle$ these are the two consequence relations of Jung and Rivieccio.

*Proof.* *Translation.* Classical formulas are built from variables $x^+,x^-$, one pair for each variable $x$, by true, false, $\neg,\wedge,\vee$ and two boxes $\Box_{p,1},\Box_{p,2}$ for each predicate symbol; $\alpha\to\beta$ abbreviates $\neg\alpha\vee\beta$ and $\Diamond_{p,i}$ abbreviates $\neg\Box_{p,i}\neg$. Each formula $\psi$ is given two classical formulas $\psi^+$ and $\psi^-$:

| $\psi$ | $\psi^+$ | $\psi^-$ |
|---|---|---|
| $x$ | $x^+$ | $x^-$ |
| $\bot$ | false | false |
| $t$ | true | false |
| $f$ | false | true |
| $\top$ | true | true |
| $\sim\alpha$ | $\alpha^-$ | $\alpha^+$ |
| $\alpha\wedge_k\beta$ | $\alpha^+\wedge\beta^+$ | $\alpha^-\wedge\beta^-$ |
| $\alpha\vee_k\beta$ | $\alpha^+\vee\beta^+$ | $\alpha^-\vee\beta^-$ |
| $\alpha\wedge_t\beta$ | $\alpha^+\wedge\beta^+$ | $\alpha^-\vee\beta^-$ |
| $\alpha\vee_t\beta$ | $\alpha^+\vee\beta^+$ | $\alpha^-\wedge\beta^-$ |
| $\alpha\odot\beta$ | $\alpha^+\wedge\beta^+$ | $(\alpha^+\to\beta^-)\wedge(\beta^+\to\alpha^-)$ |
| $\alpha\Rightarrow\beta$ | $(\alpha^+\to\beta^+)\wedge(\beta^-\to\alpha^-)$ | $\alpha^+\wedge\beta^-$ |
| $\alpha\supset\beta$ | $\alpha^+\to\beta^+$ | $\alpha^+\wedge\beta^-$ |
| $\Box_p\alpha$ | $\Box_{p,1}\alpha^+\wedge\Box_{p,2}\neg\alpha^-$ | $\Diamond_{p,1}\alpha^-$ |
| $\Diamond_p\alpha$ | $\Diamond_{p,1}\alpha^+$ | $\Box_{p,1}\alpha^-\wedge\Box_{p,2}\neg\alpha^+$ |

For a model $M$ let $M^c$ be the classical Kripke model on $E$ with the two relations $R_{p,1},R_{p,2}$ of Proposition 7 for each $R_p$, and with $x^+$ and $x^-$ true at the points where the first and the second coordinate of the value of $x$ is 1. By induction on $\psi$, the value of $\psi$ at a point $e$ of $M$ has first coordinate 1 exactly when $\psi^+$ holds at $e$ in $M^c$, and second coordinate 1 exactly when $\psi^-$ does. The rows for variables and constants are the definition of $M^c$ and the table of values. The rows for $\sim,\wedge_k,\vee_k,\wedge_t,\vee_t$ are the coordinate definitions of these operations. The rows for $\odot$ and $\Rightarrow$ are the formulas of Theorem 1 at $L=\mathbf{2}$. The row for $\supset$ is its definition, $(x,y)\supset(z,v)=(x\to z,\ x\wedge v)$. The rows for $\Box_p$ and $\Diamond_p$ are Proposition 7. By the bijection of Proposition 7, $M\mapsto M^c$ is a bijection from the models to the classical Kripke models with two relations for each predicate symbol.

*Reduction.* A value is $t$ or $\top$ exactly when its first coordinate is 1, so $e$ satisfies $\psi$ in $M$ exactly when $\psi^+$ holds at $e$ in $M^c$. Hence $\Gamma\vDash_l\varphi$ holds exactly when in every classical model every point where all $\gamma^+$, $\gamma\in\Gamma$, hold has $\varphi^+$, and $\Gamma\vDash_g\varphi$ holds exactly when in every classical model where all $\gamma^+$ hold at all points, $\varphi^+$ holds at all points.

*Filtration.* Let $\Sigma$ be the set of subformulas of the $\gamma^+$ and of $\varphi^+$, with the boxes as the primitive modal operators; it is finite. Let $K$ be a classical model. Call two points equivalent when they satisfy the same formulas of $\Sigma$, and write $[w]$ for the class of $w$. Let $K'$ have the classes as its points, $[w]R'_{p,i}[u]$ when $w'R_{p,i}u'$ for some $w'\in[w]$ and $u'\in[u]$, and a variable of $\Sigma$ true at $[w]$ when it is true at $w$. $K'$ has at most $2^{n}$ points, $n$ the number of formulas in $\Sigma$. For $\chi\in\Sigma$, $\chi$ holds at $w$ in $K$ exactly when it holds at $[w]$ in $K'$, by induction on $\chi$. For a variable this is the definition of $K'$. For true, false, $\neg,\wedge,\vee$ it is the induction hypothesis. For $\Box_{p,i}\chi$: if it holds at $w$ and $[w]R'_{p,i}[u]$, take $w'\in[w]$ and $u'\in[u]$ with $w'R_{p,i}u'$; $\Box_{p,i}\chi$ is in $\Sigma$, so it holds at $w'$, so $\chi$ holds at $u'$, so at $u$ because $\chi\in\Sigma$, so at $[u]$ by the induction hypothesis. If it holds at $[w]$ and $wR_{p,i}u$, then $[w]R'_{p,i}[u]$, so $\chi$ holds at $[u]$ and, by the induction hypothesis, at $u$. So a point of $K$ where all $\gamma^+$ hold and $\varphi^+$ fails gives such a point of $K'$, and if all $\gamma^+$ hold at all points of $K$ and $\varphi^+$ fails at one, the same holds in $K'$.

*Decision.* Up to isomorphism there are finitely many classical models with at most $2^{n}$ points over the variables and boxes of $\Sigma$, and whether a formula holds at a point of a finite model is computed by recursion on the formula. Searching them for a model that refutes the consequence decides $\Gamma\vDash_l\varphi$ and $\Gamma\vDash_g\varphi$. A refuting classical model with finitely many points, with every other variable false and every other relation empty, is $M^c$ for a finite model $M$, and $M$ refutes the four-valued consequence. $\square$

The translation table was compared with direct evaluation by `python3 -I` on 4,000 random formulas of depth at most 3 over random models with at most 3 points, with 0 mismatches. For one system with finitely many entities, consequence over its own predicate frames is decided by evaluating $\Gamma$ and $\varphi$ at each of the finitely many assignments of values to their variables.

Rivieccio, Jung and Jansana [@rivieccio2017] introduce modal expansions of Belnap-Dunn four-valued logic interpreted in many-valued Kripke structures, generalize the twist-structure representation by topological duality for modal algebras, axiomatize by Hilbert-style calculi the least modal logic over the four-element Belnap lattice, and relate its algebraic models to the algebraic semantics of classical multi-modal logic. The abstract of the article (checked on the publisher's page, DOI 10.1093/logcom/exv038) concludes that both local and global consequence of the least four-valued modal logic have the finite model property and are decidable. The source consulted for the article is that abstract page; the semantic clauses used above are those of the conference abstract of Jung and Rivieccio [@jung2014], read in full. Corollary 2 proves the finite model property and decidability from those clauses, for the language extended by $\wedge_k$, $\vee_k$, $\bot$, $f$, $\odot$ and $\Diamond$ and by a box for each predicate.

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

- **Enumerated facts and general theorems.** Properties 1 through 6, Theorem 3 and the dynamics results are statements about a four-element (or three-element) algebra, established by enumeration. The laws of Lemma 1 and Proposition 6(a) rest on the same enumeration. Theorem 1 holds for arbitrary integral commutative residuated lattices by the cited theorems and, for the adjunction, by the Lean 4 declaration named under Theorem 1.
- **Theorem 2.** Theorem 2 holds for every support map, and Propositions 1 to 3 state what holds for inversion and conjunction. The library proves the case of full supports, with all fibers held in `Valuation`, for arbitrary cell maps (`Fibration.reindex_is_bilattice_homomorphism`, `fibration_grothendieck_transpose`), and the laws of Propositions 1 and 3 and Corollary 1 on that fiber. Lean statements of the category $\mathcal{C}$ over the supports $E_p$, of the signed category $\mathcal{C}^{\pm}$ and of the predicate category generated by the four classes of morphism are open. The library's `Obsmetrologia/Language/Positing/Hyperdoctrine.lean` constructs the reindexing, its knowledge-order Galois connection along a base bijection (`Valuation.galois_reindex`, which covers converse) and the Frobenius and Beck-Chevalley statements under converse and commuting-map hypotheses; `Quantifying.lean` and `Equality.lean` construct the quantifier adjoints $\exists_f\dashv f^*\dashv\forall_f$ of Proposition 4(a) for base maps whose preimages are listed. The non-injective subject and object projections have such a listing only over finitely many entities. Lean adjoints for base maps with infinite preimages, and Lean statements of Proposition 4(b), are open.
- **Cited results.** The Chu identification is the cited author's theorem, and it applies to the consistent sub-algebra of a Heyting twist product. The modal calculus the fiber functor yields is that of Propositions 5 to 7, and Corollary 2 proves its decidability from the semantic clauses of Jung and Rivieccio's conference abstract [@jung2014]. The journal article of Rivieccio, Jung and Jansana [@rivieccio2017] was read at its abstract; the comparison of its clauses and Hilbert calculi with Propositions 6 and 7 is open. An axiomatization of the calculus with a box for each predicate, and of the language with $\wedge_k$, $\vee_k$ and $\bot$, is open, and so are Lean statements of Propositions 5 to 7 and of Corollary 2. The Priestley-duality statement under Geometry above is the paper's reading of Jung and Rivieccio [@jung2012] (Studia Logica 100(1-2), 223-252, DOI 10.1007/s11225-012-9376-0).
- **Contrapositive.** Naive contrapositive fails on $\mathbf{2}\otimes\mathbf{2}$. The Nelson identity is the symmetry recovered here, proved on $\mathbf{2}\otimes\mathbf{2}$; for non-idempotent lattices it is open.
- **Beyond $\mathbf{2}$.** The concrete computations use the two-element parameter lattice. Steps 2 to 4 of Theorem 2 and Corollary 1 use only that the operations act at each pair and Theorem 1, so they hold for fibers valued in $L\otimes L$ for every integral commutative residuated lattice $L$. Lemma 1, Propositions 1 to 7 and Corollary 2 are proved here at $L=\mathbf{2}$. Which results lift to larger residuated lattices is open.
- **Fusion and Frobenius.** The fusion $\odot$ is non-integral: its unit $\top$ is not the truth-order top (`FOUR.unit_ne_tTop`). Earlier versions of this paper reported, from related work on the full hyperdoctrine, that Frobenius reciprocity for $\odot$ fails. Proposition 4 places the failure at the knowledge-order quantifier $\exists^k$, at $\bot\odot\bot=f$, and proves the equation for the truth-order quantifier $\exists^t$. Fusion and residual therefore live at the fiber-algebra layer with the truth-order adjoints $\exists^t_r\dashv r^*\dashv\forall^t_r$, and the modal operators of Proposition 5 are built from them.

## Related

- [Belnap four-valued logic](/belnap-four-valued-logic/)
- [What is a bilattice?](/bilattices-and-belnap-dunn-logic/)
- [Paraconsistent settling and comprehension](/paraconsistent-settling-and-comprehension/)
- [The Nelson identity on four-valued truth](/nelson-identity-on-four-valued-truth/)
- [Paraconsistent transfinite linear agent integration](/paraconsistent-transfinite-linear-agent-integration/)
- [Obsmetrologia: formal mathematics in Lean 4](/obsmetrologia-formal-mathematics-in-lean-4/)
- Sibling sites: [561.group](https://561.group/), [engineering.561.group](https://engineering.561.group/), [operations.561.group](https://operations.561.group/), [services.561.group](https://services.561.group/), [market.561.group](https://market.561.group/)
