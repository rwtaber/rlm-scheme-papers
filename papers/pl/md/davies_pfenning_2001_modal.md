# A Modal Analysis of Staged Computation

Rowan Davies

and

Frank Pfenning

Carnegie Mellon University


We show that a type system based on the intuitionistic modal logic S4 provides an expressive
framework for specifying and analyzing computation stages in the context of typed λ-calculi and
functional languages. We directly demonstrate the sense in which our λ□→e -calculus captures staging, and also give a conservative embedding of Nielson & Nielson’s two-level functional language
in our functional language Mini-ML, thus proving that binding-time correctness is equivalent to

modal correctness on this fragment. In addition, Mini-ML can also express immediate evaluation

and sharing of code across multiple stages, thus supporting run-time code generation as well as
partial evaluation.


Categories and Subject Descriptors: F.4.1 [Mathematical Logic and Formal Languages]:
Mathematical Logic—lambda calculus and related systems, modal logic, proof theory; F.3.3 [Logics and Meanings of Programs]: Studies of Program Constructs—type structure; F.3.2 [Logics
and Meanings of Programs]: Semantics of Programming Languages—partial evaluation; D.3.3

[Programming Languages]: Language Constructs and Features


General Terms: Languages,Theory


Additional Key Words and Phrases: Staged computation, binding times, run-time code generation


## 1. INTRODUCTION


Dividing a computation into separate stages is a common informal technique for
the derivation of algorithms [Jørring and Scherlis 1986]. For example, instead of
directly matching strings against a regular expression we may first compile the regular expression into a finite automaton and then execute the same automaton on
different strings. Because significant efficiency gains can often be realized, there is


This is an extended and revised version of the conference paper [Davies and Pfenning 1996].
This work was sponsored in part by the National Science Foundation under grant CCR-9619832
and by the Advanced Research Projects Agency (ARPA) under Order No. 8313.
The first author was partly supported by a Hackett Studentship from the University of Western
Australia. Part of this work was completed during a visit by the first author to BRICS
(Basic Research in Computer Science, Centre of the Danish National Research Foundation).
Address: 5000 Forbes Ave, Pittsburgh, Pennsylvannia 15213-3891


Permission to make digital or hard copies of part or all of this work for personal or classroom use is
granted without fee provided that copies are not made or distributed for profit or direct commercial
advantage and that copies show this notice on the first page or initial screen of a display along
with the full citation. Copyrights for components of this work owned by others than ACM must
be honored. Abstracting with credit is permitted. To copy otherwise, to republish, to post on
servers, to redistribute to lists, or to use any component of this work in other works, requires prior
specific permission and/or a fee. Permissions may be requested from Publications Dept, ACM
Inc., 1515 Broadway, New York, NY 10036 USA, fax +1 (212) 869-0481, or permissions@acm.org.


a substantial body of work concerned with the automation of staged computation.
Partial evaluation (see, for example, [Jones et al. 1993]) divides the computation
into two stages based on the early availability of some function arguments. In practice this appears most successful when supported by binding-time analysis [Gomard
and Jones 1991], which statically determines which parts of a computation may be
carried out in the first phase, and which parts remain to be done in the second
phase.
It often takes considerable ingenuity to write programs in such a way that they
exhibit proper binding-time separation, that is, that the computation intended
to occur when the early arguments become available can in fact be carried out.
From a programmer’s point of view it is therefore desirable to declare the expected
binding-time separation and obtain constructive feedback when the computation
may not be staged as expected. This suggests that the binding-time properties of
a function should be expressed in a prescriptive type system, and that bindingtime analysis should be a form of type checking. The work on two-level functional
languages [Nielson and Nielson 1992] and some work on partial evaluation (for
example, [Gomard and Jones 1991]) shows that this view is indeed possible.
Up to now these type systems have been motivated algorithmically, that is, they
are explicitly designed to support specialization of a function to its early arguments.
In this paper we show that they can also be motivated logically, and that the proper
logical system for expressing computation stages is the intuitionistic variant of the
modal logic S4 [Prawitz 1965]. This observation immediately gives rise to a natural
generalization of standard binding-time analysis by allowing multiple computation
stages, initiation of successor stages, and sharing of code across multiple stages.
Such extensions are normally considered external issues. For example, Jones [Jones
1992] describes a typed framework for such concepts, but only at the level of operations on whole programs. Our framework instead provides these operations
within the language of programs. This makes our approach particularly relevant
to run-time code generation, where specialization takes place when the program is
executed. Indeed, the authors and others have designed and implemented an extension of ML based on the type system described here which generates and executes
abstract machine code at run time [Wickline et al. 1998; Wickline et al. 1998].
One of our conclusions is that when we extend the Curry-Howard isomorphism
between proofs and programs from intuitionistic logic to the intuitionistic modal
logic S4 we obtain a natural and logical explanation of computation stages. The
isomorphism relates proofs in modal logic to functional programs which manipulate
program fragments for later stages. Each world in the Kripke semantics of modal
logic corresponds to a stage in the computation, and a term of type A corresponds
to code to be executed in a future stage of the computation. The modal restrictions
imposed on terms of type A guarantee that a function of type B → A can carry
out all computation concerned with its argument while generating the residual code
of type A.
We begin by considering λ□→e, a modal λ-calculus based on a natural-deduction
formulation of intuitionistic modal S4. The presentation is new, but draws on ideas
in [Bierman and de Paiva 1996; Pfenning and Wong 1995; Girard 1993].
We then construct a functional language Mini-ML□e by augmenting λ□→e with a
fixpoint operator, natural numbers, and pairs and endow it with a natural call-by-value operational semantics along the lines of Mini-ML [Cl´ement et al. 1986].
Mini-ML□e can be somewhat awkward because it often requires a broad syntactic
structuring of the program to directly reflect staging. This simplifies the study of
staging properties of Mini-ML□e, but it also makes it difficult to directly relate it to
previous work on staged languages, such as two-level languages [Nielson and Nielson
1992]. We thus consider a more implicit formulation of S4 motivated by its Kripke
semantics following [Martini and Masini 1996; Pfenning and Wong 1995] and then
augment it as before to form Mini-ML□. With some syntactic sugar, Mini-ML□
is intended to serve as the basis for a conservative extension of ML with practical
means to express and check staging of computation. The operational semantics of
Mini-ML□ is given by a type-preserving translation to Mini-ML□e whose correctness
is not entirely trivial. This translation also describes the first phase of a plausible
compilation strategy for Mini-ML□ for run-time code generation.

We then exhibit a simple full and faithful embedding of Nielson & Nielson's two-level language [Nielson and Nielson 1992] in Mini-ML□, providing further evidence
that Mini-ML□ provides an intuitively appealing, technically correct, and logically
motivated view of staged computation.


## 2. A MODAL λ-CALCULUS

In this section we present the modal λ-calculus λ□→e . We start by directly motivating the calculus in terms of “manipulation of code” and relate this to modal logic.
We then present typing rules based on a natural deduction system for modal S4,
give β and η rules for the modal operator, and show that they satisfy subject reduction and expansion, respectively. We also demonstrate the relationship between
λ□→e and computation staging via two theorems. We assume some familiarity with
logical concepts such as modal logic, natural deduction, and the Curry-Howard isomorphism. We refer the reader to some of our recent work [Pfenning and Davies
2000] for a more basic discussion of these concepts for and to Chellas [Chellas 1980]
for an introduction to modal logic.


### 2.1 Natural Deduction for Validity


A common feature of many forms of staged computation is the manipulation of
code. Macro expanders and partial evaluators typically manipulate source expressions, run-time code generators typically manipulate object code or some form of
intermediate code. To show how such manipulation of code may be accounted for
in a typed framework, we start with a typed λ-calculus and introduce a new type
constructor, where A represents code of type A. This type remains abstract in
the sense that we do not commit ourselves to a particular way of implementing it.
In this way our type system can support diverse applications.
Next we have to decide which operations should be supported on code. First, we
should be able to manipulate an arbitrary closed expression as code. This suggests
a constructor box where box E : A if E : A in the empty context. This is
essentially the modal rule of necessitation. The second means of constructing code
is by substitution: we can substitute code for a free variable appearing in code to
obtain code. In a meaningful type system such substitution must be “hygienic” and
rename bound variables if necessary to avoid capture. The restriction that we can
only substitute code (and not arbitrary expressions) into code is reflected exactly


in one of Prawitz’s variants of the modal necessitation rule [Prawitz 1965]: we can
infer that box E : A from E : A if all hypotheses of the latter derivation are of
the form x : B. This means that every free variable x in E must have a type of
the form B. Prawitz’s elimination rule allows us to infer A from A. In terms of
the functional interpretation, this suggest evaluation: we execute the code of type
A to obtain a value of type A.
Unfortunately, the natural deduction formulation of modal logic based on these
two rules does not obey subject reduction, as noticed by Prawitz himself and demonstrated by the following derivation:


```
A ⊢ A


B, B → A, A ⊢ A


B, B → A ⊢ A → A


B, B → A ⊢ B → A B, B → A ⊢ B


B, B → A ⊢ A


B, B → A ⊢ A
```


This derivation contains a redex at the outermost level, due to the introduction
and then elimination of →. Attempting to reduce this redex yields the following,
which violates the restriction on Prawitz’s necessitation rule:


```
B, B → A ⊢ B → A B, B → A ⊢ B


B, B → A ⊢ A


B, B → A ⊢ A
```

We can trace the difficulty to the global side-condition on the necessitation rule
which requires assumptions to be of a particular form. If we express this condition
directly on the level of the judgments, we are led to a different system which does
satisfy subject reduction and other properties desirable for a system of natural
deduction. To this end, we introduce two basic judgments on propositions, “A is
true” and “A is valid”. We have hypotheses expressing that certain propositions
are true and others are valid. We write


(A1, . . ., Am); (B1, . . ., Bn) ⊢ [e] C


to express


Under the hypothesis that A1, . . ., Am are valid and B1, . . ., Bn are true,
C is true.


Since our main goal is the analysis of the Curry-Howard isomorphism between
proofs and programs, we label the hypotheses and annotate C with a proof term
E.

```
(u1:A1, . . ., um:Am); (x1:B1, . . ., xn:Bn) ⊢ [e] E : C
```

Here and throughout this paper, we presuppose that that all variables labelling
hypotheses are distinct.
Taking the functional view for a moment, we think of u1, . . ., um as variables ranging over code and x1, . . ., xn as variables ranging over values which may occur free in
the expression E. Generally, we write ∆for a context u1:A1, . . ., um:Am declaring


modal variables u (also called code variables) and Γ for a context x1:B1, . . ., xn:Bn
declaring ordinary variables x (also called value variables).
But how do we conclude that A is valid? In informal terms, A is valid if it is true
under all possible interpretations. In other words, its derivation may not depend
on any hypotheses about the truth of propositions. That is, we judge that C is
valid under the hypothesis that A1, . . ., Am are valid if

```
(A1, . . ., Am); · ⊢ [e] C
```

or, with proof terms,

```
(u1:A1, . . ., um:Am); · ⊢ [e] E : C
```


With respect to our functional interpretation, this means that E contains only free
code variables, but no free value variables.
We now develop the inference rules characterizing the judgments and then introduce the logical connectives. First we have

```
x:A in Γ
 ovar
∆; Γ ⊢ [e] x : A
```

since we can conclude that A is true from the hypothesis that A is true. But it is
certainly also the case that A is true if A is valid.


```
u:A in ∆
 mvar
∆; Γ ⊢ [e] u : A
```

The transition from a judgment of validity to that of truth corresponds on the
functional side to a transition from code to value. We will use this later to encode
evaluation.
Second, we consider the substitution principles which are derived from the nature
of the hypothetical judgments. In purely logical terms: if we have a derivation
showing that C is true from the hypothesis that A is true, then we can substitute
an actual derivation establishing the truth of A for all uses of the hypothesis. This
results in a derivation for the truth of C which no longer depends on the hypothesis.
With proof terms, the substitution principle for ordinary hypotheses reads:


```
Ordinary Substitution Principle
If ∆; Γ ⊢ [e] E1 : A and ∆; (Γ, x:A, Γ ′ ) ⊢ [e] E2 : B
then ∆; (Γ, Γ ′ ) ⊢ [e] [E1/x]E2 : B.
```


Similarly, we should be able to substitute a derivation demonstrating the validity
of A for all uses of the hypothesis that A is valid.


```
Modal Substitution Principle
If ∆; · ⊢ [e] E1 : A and (∆, u:A, ∆ ′ ); Γ ⊢ [e] E2 : B
then (∆, ∆ ′ ); Γ ⊢ [e] [E1/u]E2 : B.
```


It is critical here that A is valid and not just true, which should be obvious from
what is said above. Therefore, we must require ∆; · ⊢ [e] E1 : A rather than just
∆; Γ ⊢ [e] E1 : A (which would be unsound).
Eventually, when our system is complete, we have to prove the validity of the
two substitution principles to verify that there is no mistake in the design of our


rules. Similar guiding properties of hypothetical judgments are exchange (the order
of hypotheses should not matter), weakening (hypotheses need not be used) and
contraction (hypotheses may be used more than once). All of these are proved in
Section 2.4.
The next step is to introduce the logical connectives and operators. In natural deduction, these are characterized by introduction and elimination rules which
must match in an appropriate way. One of the underlying principles of natural deduction is that connectives should be orthogonal to each other: each introduction
or elimination rule should refer only to the connective whose meaning we define.
We first discuss this using the familiar implication (or function type, under the
Curry-Howard corrspondence). We want to express that A → B should be true if
B is true under the hypothesis that A is true.


```
∆; (Γ, x:A) ⊢ [e] E : B
 → I
∆; Γ ⊢ [e] λx:A. E : A → B
```

Note that ∆is not affected—validity does not enter the considerations for this
connective. On proof terms, this rule explicitly introduces the function which maps
proofs of A to proofs of B.
Conversely, if we know that A → B is true then B should be true under hypothesis
A. So if we also know that A is true, we can conclude that B must be true.


```
∆; Γ ⊢ [e] E2 : A → B ∆; Γ ⊢ [e] E1 : A
 → E
∆; Γ ⊢ [e] E2 E1 : B
```

On proof terms, this applies the function E2 which maps proofs of A to proofs of
B to the given proof E1 of A.
How do we know the introduction and elimination rules match and thus define
a meaningful connective? We should verify two conditions: local soundness and
local completeness. Local soundness ensures that we cannot gain information by
introducing a connective and then immediately eliminating it—we must already
be able to make the same judgment without the detour. This guarantees that the
elimination rules are not too strong. Local completness ensures that we can recover
all information present in a connective: there is some way to apply the elimination
rules so we can reconstitute a proof of the original proposition using its introduction
rules. This guarantees that the elimination rules are not too weak.
On proof terms, local soundness and completeness are witnessed by local reduction and expansion, taking advantage of the substitution principles.


```
 D2
 ∆; Γ, x:A ⊢ [e] E2 : B
 → I D1
∆; Γ ⊢ [e] (λx:A. E2) : A → B ∆; Γ ⊢ [e] E1 : A
 → E
∆; Γ ⊢ [e] (λx:A. E2) E1 : B

 =⇒

D2 ′
∆; Γ ⊢ [e] [E1/x]E2 : B
```


Here, D2 ′ [is constructed by substitution of][ D][1] [into][ D][2][, as indicated in the dis-]
cussion of the (ordinary) substitution principle. On proof terms we have ordinary
β-reduction. Local completeness is witnessed by η-expansion.


D
∆; Γ ⊢ [e] E : A → B [=][⇒]


D ′ ovar

∆; Γ, x:A ⊢ [e] E : A → B ∆; Γ, x:A ⊢ [e] x : A
→ E
∆; Γ, x:A ⊢ [e] E x : B
→ I
∆; Γ ⊢ [e] (λx:A. E x) : A → B


Here, D ′ is constructed by weakening from D (we add the unused hypothesis
x:A), which has no effect on the proof term E. On proof terms, therefore, we have
ordinary η-expansion.
Next we consider the modal operator. A should be true if A is valid. Written
as an inference rule:

```
∆; · ⊢ [e] E : A
 □I
∆; Γ ⊢ [e] box E : A
```

Note how the premise enforces that A is valid by requiring the ordinary context
to be empty. On proof terms this means that only modal variables from ∆can
occur free in E.
The corresponding elimination is not straightforward. For example, Prawitz’s
rule from above which concludes A from A is locally sound but not complete.
Intuitively, this should be clear because we are losing information when we make
the step from “ A is true” to “A is true”. An alternative rule which concludes
“A is valid” from “ A is true” is unsound, because the judgment that A is true
may actually depend on hypotheses about the truth of other propositions.
Instead we reason as follows: if A is true under some hypotheses, then any
judgment we make under the additional hypothesis that A is valid, must in fact be
evident.

```
∆; Γ ⊢ [e] E1 : □A (∆, u:A); Γ ⊢ [e] E2 : B
 □E
∆; Γ ⊢ [e] let box u = E1 in E2 : B
```

Thus the elimination rule for introduces a modal hypothesis and the corresponding term construct has the form of a let. From the functional point of view,
E1 represents a value of type A containing some code. This code is accessible in
E2 with the name u. Local soundness and completeness with this construction are
easily verified. Local soundness is guaranteed by the reduction


```
 D1
 ∆; · ⊢ [e] E1 : A
 □I D2
∆; Γ ⊢ [e] box E1 : □A (∆, u:A); Γ ⊢ [e] E2 : B
 □E
∆; Γ ⊢ [e] let box u = box E1 in E2 : B

 =⇒

D2 ′
∆; Γ ⊢ [e] [E1/u]E2 : B
```


where D2 ′ [is the derivation constructed by substitution as indicated in the modal]
substitution principle.
The expansion below demonstrates local completness, since the result of the
elimination rule applied to a derivation of A contains enough information to reconstitute a derivation of A.


```
D D
∆; Γ ⊢ [e] E : □A =⇒ ∆; Γ ⊢ [e] E : □A
 mvar
 (∆, u:A); · ⊢ [e] u : A
 □I
 (∆, u:A); Γ ⊢ [e] box u : □A
 □E
 ∆; Γ ⊢ [e] let box u = E in box u : □A
```


Other standard logical connectives such as negation, conjunction, disjunction,
universal and existential quantification can be defined by introduction and elimination rules in a similar manner to implication—they do not need to directly interact
with the modal hypotheses. Since we are in the intuitionistic setting, the modal
possibility operator A cannot be defined via negation. It can be characterized directly by introduction and elimination rules which are locally sound and complete,
but only if we introduce a new judgment “A is possibly true”, as we demonstrate
in [Pfenning and Davies 2000]. We do not show the details here since it does not
directly concern our main objective.
Our presentation simplifies that of the modal λ-calculus λ□→e from [Bierman and
de Paiva 1996; Pfenning and Wong 1995] by eliminating the need for simultaneous
substitution while preserving subject reduction. It is inspired by sequent calculi
proposed by Andreoli [Andreoli 1992] for linear logic and by Girard [Girard 1993]
for LU. Wadler [Wadler 1993] has formulated a linear λ-calculus with two contexts,
which shares some features with our calculus. The methodolgy we followed is based
on that of Martin-L¨of [Martin-L¨of 1996], and is described in more detail in [Pfenning
and Davies 2000]. One novel feature of our methodology is is normative use of local
soundness and completeness as witnessed by β-reduction and η-expansion. Note
that only β-reduction has computational significance, while η-expansion internalizes
an extensionality principle.
The elimination construct for allows us to bind a variable u in ∆to code of
type A, written as let box u = E1 in E2. Evaluation of code, certainly one of the
most fundamental operations, is then definable by


```
eval ≡ (λx:□A. let box u = x in u) : □A → A.
```


Here, and from now on, we associate more strongly than → to avoid excessive
parentheses. Note that the opposite coercion, λx:A. box x, cannot be well-typed,
since x is an arbitrary argument and will not necessarily be bound to code. Furthermore, it violates the concept of stage separation since x is an “early” argument
which we refer to “late”, that is, inside box. Here are two other examples of
modal propositions and proofs from which the natural deductions can be easily
reconstructed.

```
⊢ [e] λx:□(A → B). λy:□A. let box u = x in let box v = y in box (u v)
 : □(A → B) → (□A → □B)

⊢ [e] λx:□A. let box u = x in box box u
 : □A → □□A
```


Note that the first law holds in all modal logics, while the second and eval above
correspond to reflexivity and transitivity of the accessibility relation between worlds
in the Kripke semantics [Kripke 1963] in axiomatic formulations of modal logics.


### 2.2 Syntax


We now summarize the system of natural deduction for S4 and its properties.


```
Types A ::= a | A1 → A2 | □A
Terms E ::= x | λx:A. E | E1 E2 |
 u | box E | let box u = E1 in E2
Ordinary Contexts Γ ::= · | Γ, x:A
Modal Contexts ∆ ::= · | ∆, u:A
```


We use A, B for types, a for base types, x for ordinary variables and u for modal
variables assuming that any variable can be declared at most once in a context.
Bound variables may be renamed tacitly, and leading ·’s may be omitted from
contexts. We write [E ′ /x]E (and similarly for modal variables) for the result of
substituting E ′ for x in E, renaming bound variables as necessary in order to avoid
the capture of free variables in E ′ .


### 2.3 Typing Rules

```
∆; Γ ⊢ [e] E : A E has type A in modal context ∆ and ordinary context Γ.
```

Our system has the property that a valid term has a unique type and typing
derivation, except for possibly unused hypotheses.
**λ-calculus Fragment**

```
x:A in Γ
 ovar
∆; Γ ⊢ [e] x : A

∆; (Γ, x:A) ⊢ [e] E : B
 → I
∆; Γ ⊢ [e] λx:A. E : A → B

∆; Γ ⊢ [e] E1 : B → A ∆; Γ ⊢ [e] E2 : B
 → E
∆; Γ ⊢ [e] E1 E2 : A
```


**Modal Fragment**

```
u:A in ∆
 mvar
∆; Γ ⊢ [e] u : A

∆; · ⊢ [e] E : A
 □I
∆; Γ ⊢ [e] box E : □A

∆; Γ ⊢ [e] E1 : □A (∆, u:A); Γ ⊢ [e] E2 : B
 □E
∆; Γ ⊢ [e] let box u = E1 in E2 : B
```


### 2.4 Reduction and Expansion


The notions of β-reduction and η-expansion are fundamental to the λ-calculus. The
preservation of types under β-reduction is the functional analog of local soundness


for rules of natural deduction; the preservation of types under η-expansion is the
functional analog of local completeness. But first we need to verify the characteristic properties of hypothetical judgments: exchange, weakening, contraction, and
substitution.


#### Lemma 1 (Structural Properties of Contexts).


```
(1) If (∆1, u:A, v:B, ∆2); Γ ⊢ [e] E : C then (∆1, v:B, u:A, ∆2); Γ ⊢ [e] E : C.
(2) If ∆; (Γ1, x:A, y:B, Γ2) ⊢ [e] E : C then ∆; (Γ1, y:B, x:A, Γ2) ⊢ [e] E : C.
(3) If ∆; Γ ⊢ [e] E : C then (∆, u:A); Γ ⊢ [e] E : C.
(4) If ∆; Γ ⊢ [e] E : C then ∆; (Γ, x:A) ⊢ [e] E : C.
(5) If (∆, u:A, v:A); Γ ⊢ [e] E : C then (∆, w:A); Γ ⊢ [e] [w/u][w/v]E : C.
(6) If ∆; (Γ, x:A, y:A) ⊢ [e] E : C then ∆; (Γ, z:A) ⊢ [e] [z/x][z/y]E : C.
```


#### Proof. By straightforward inductions over the structure of the given derivations. Recall the global assumption that each variable is declared at most once in
a context, and that bound variables may be renamed tacitly.


#### Lemma 2 (Substitution).


```
(1) If ∆; Γ ⊢ [e] E1 : A and ∆; (Γ, x:A, Γ ′ ) ⊢ [e] E2 : B
 then ∆; (Γ, Γ ′ ) ⊢ [e] [E1/x]E2 : B.
(2) If ∆; · ⊢ [e] E1 : A and (∆, u:A, ∆ ′ ); Γ ⊢ [e] E2 : B
 then (∆, ∆ ′ ); Γ ⊢ [e] [E1/u]E2 : B.
```

#### Proof. By straightforward inductions on the typing derivations for E2.


The β-reductions and η-expansions on proof terms used in the preceding section
to verify local soundness and completeness are summarized below.


(λx:A. E2) E1 −→β [E1/x]E2
β
let box u = box E1 in E2 −→ [E1/u]E2


η
E : A → B −→ λx:A. E x
η
E : A −→ let box u = E in box u


We now validate these rules by showing that they satisfy subject reduction.


#### Theorem 3 (Subject Reduction and Expansion).


β
(1) If ∆; Γ ⊢ [e] E : A and E −→ E ′ then ∆; Γ ⊢ [e] E ′ : A.

η
(2) If ∆; Γ ⊢ [e] E : A and E : A −→ E ′ then ∆; Γ ⊢ [e] E ′ : A.


#### Proof. In the case of a reduction we first apply inversion (i.e consider the possible final inferences in the derivation) and then use the substitution properties to
obtain the result. In the case of an expansion we directly construct the typing
derivation for the expanded term.


We will not discuss commuting conversions for the E rule here, since they are
not particularly relevant to our intended application. Similarly, we will not present
a formal proof of strong normalization, although this is easy to obtain by an embedding into the ordinary simply-typed λ-calculus.


### 2.5 Staged Computation

We now show the relationship between λ□→e and staged computation. It is our intention that those parts of a term enclosed by a box constructor should be considered
“uninterpreted code”. Thus, when we construct a computational interpretation of
λ□→e based on β-reduction, it is appropriate to omit the congruence rule for box.
We have the judgment:


E −→ E ′ E reduces to E ′


This judgment is defined by the following rules.


→ β
(λx:A. E2)E1 −→ [E1/x]E2


β
let box u = box E1 in E2 −→ [E1/u]E2


E −→ E ′
cong lam
λx:A. E −→ λx:A. E ′


E1 −→ E1 ′
cong app1
E1E2 −→ E1 ′ E[2]


E2 −→ E2 ′
cong app2
E1E2 −→ E1E2 ′


E1 −→ E1 ′
cong letbox1
let box u = E1 in E2 −→ let box u = E1 ′ [in][ E][2]


E2 −→ E2 ′
cong letbox2
let box u = E1 in E2 −→ let box u = E1 in E2 ′


We write −→ [∗] for the reflexive and transitive closure of −→.


#### Theorem 4 (Subject Reduction with Congruences).
If ∆; Γ ⊢ [e] E : A and E −→ [∗] E ′ then ∆; Γ ⊢ [e] E ′ : A.


#### Proof. By a simple induction on the derivation of E −→ [∗] E ′, using subject
reduction (Theorem 3) for the base cases.


To demonstrate the relationship between this reduction relation and computation staging, we roughly follow the binding-time correctness criteria described by
Palsberg [Palsberg 1993]. Palsberg presented a modular proof of correctness for
binding-time analyses based on two-level languages, such as those studied in [Go


mard and Jones 1991]. The first criterion is consistency, namely that static reduction of a well-annotated term cannot “go wrong”. In our case, well-annotated means
well-typed, and the above subject reduction theorem corresponds roughly to the
property of not “going wrong”. To make the correspondence more evident, we can
simply note that a well-typed term cannot contain the “wrong” forms (box E1 ′ [)][ E] 2 ′
and let box u = (λx:A. E1 ′ [)][ in][ E] 2 ′ [.]
The second criterion for binding-time correctness is that when a stage is complete,
no subterm occurrences that are marked as eliminable remain. In our case, the
subterm occurrences in the scope of a box constructor are code to be executed at
a later stage and are therefore considered persistent; all other term occurrences are
considered eliminable. Completing a stage means reducing a term until it can not
be further reduced by the rules of the judgment E −→ E ′ . We call such terms
irreducible to avoid confusion with subtly different notions such as head-normal
form or weak head-normal form. Note that an irreducible term could still contain
a “redex” in the traditional sense underneath a box constructor. Since we only
evaluate closed terms, the following theorem expresses that our language satisfies
the second critierion for binding-time correctness.


#### Theorem 5 (Eliminability). If ·; · ⊢ [e] E : A and E −→ [∗] E ′ and E ′ is irreducible, then E ′ contains no eliminable term occurrences.


#### Proof. By subject reduction, ·; · ⊢ [e] E ′ : A. By inversion, and the fact that E ′

is irreducible, E ′ must have the form box E0 ′ [for some][ E] 0 ′ [. Therefore all subterm]
occurrences in E ′ are in the scope of a box constructor and hence persistent.


Thus, it appears that Palsberg’s two properties both follow relatively easily from
subject reduction for λ□→e . However, there is still more to consider, because it is
possible that eliminable subterms could reduce to persistent terms. This is ruled out
syntactically in the two-level language studied by Palsberg, but in our case we need
to show this explicitly. To argue about “images under reduction” we temporarily
extend λ□→e with labels.


```
Terms E ::= · · · | E [l]
```

Labels have no impact on typing and can be reduced away.


```
∆; Γ ⊢ [e] E : A
 LB
∆; Γ ⊢ [e] E [l] : A
```


unlabel
E [l] −→ E


Recall that there is no congruence rule for box so that the rule unlabel can not
be applied to a label in the scope of a box constructor.
Now suppose E1 and E2 differ only in that some subterms of E1 have been
labelled in E2. Then typing and reduction correspond between E1 and E2. That
is, ∆; Γ ⊢ [e] E1 : A iff ∆; Γ ⊢ [e] E2 : A, and E1 −→ [∗] E1 ′ [iff][ E][2][ −→][∗] E 2 ′ [where][ E] 1 ′


and E2 ′ [differ only in their labelling. This allows us to trace the “images under]
reduction” of eliminable parts of an unlabelled term by labelling all persistent
subterm occurrences. The following theorem then expresses that only persistent
parts of a term can yield persistent images. Here, for every subterm occurrence of
the form E [l], both E and E [l] are considered to be labelled with l. No other subterm
occurrences are considered labelled.


#### Theorem 6 (Persistence). If ∆; Γ ⊢ [e] E : A, all persistent subterm occurrences of E are labelled with l, and E −→ E ′, then all persistent subterm occurrences of E ′ are labelled with l.


#### Proof. By induction on the derivation of E −→ E ′ .
Case:


→ β
(λx:A. E2)E1 −→ [E1/x]E2


The result follows because the modal restriction in the typing rules does not allow
x to appear in E2 in a position enclosed by a box constructor. Formally, this case
requires an auxiliary induction on E2.
Case:


β
let box u = box E1 in E2 −→ [E1/u]E2


The result follows because every subterm in E1 is labelled with l.
Case:
E2 −→ E2 ′
cong letbox2
let box u = E1 in E2 −→ let box u = E1 in E2 ′


The result follows immediately by the induction hypothesis.
The other congruence cases are similar. If there were a congruence for box, that
case would fail.
Case:


unlabel
E [l] −→ E


The result is immediate, since E is not enclosed by box and therefore not persistent.


Interpreted as a statement about code manipulation during evaluation, this theorem says that we can never construct code from terms which were not originally
code. This is one of the essential properties of λ□→e which makes it a suitable basis
for languages allowing explicit code manipulation.
There is a dual property to persistence which is also enforced syntactically in the
languages studied by Palsberg, namely that the eliminable parts of terms in the
result of reduction only appear as the images of the eliminable parts of the original


term. It is an important aspect of λ□→e is that it does not have this property, as
shown by the counterexample:


let box u = box E in u −→ E


E appears in a persistent (or code) position on the left, but in an eliminable
(or value) position on the right. From the point of view of code manipulation it
is easy to explain why this is allowed. In the languages we are interested in, the
code representation for E can be evaluated to return a value for E, which stands
in contrast to the languages studied by Palsberg.
Evaluation of code is expressed in λ□→e by occurrences of code variables u which
are not enclosed by a box constructor. From a logical point of view, such instances
correspond exactly to proofs which depend on the reflexivity of the Kripke reachability relation for modal S4. If we modify the rules to disallow such instances, we
obtain the modal logic K4 and a corresponding modal λ-calculus which is somewhat closer to the two-level languages studied by Palsberg. If we also remove the
transitivity of reachability from K4, we obtain the modal logic K and a corresponding modal λ-calculus which removes another feature of λ□→e that is not present in
two-level languages, namely the ability to substitute code directly into code which
is itself part of a code expression. So the following function from λ□→e would no
longer be well-typed.


```
(λx:□A. let box u = box E in box box u) : □A → □□A
```


Allowing this feature in λ□→e seems reasonable and useful, though perhaps not
as important as the inclusion of evaluation of code. We will come back to languages based on modal K later in Section 6, where we will briefly explain an exact
correspondence between such languages and multi-level generalizations of two-level
languages.


## 3. MODAL MINI-ML: EXPLICIT FORMULATION


This section presents Mini-MLe [, a language that combines some elements of Mini-]

ML [Cl´ement et al. 1986] with the λ□→e -calculus of the previous section. For the
sake of simplicity Mini-MLe [is explicitly typed. ML-style or explicit polymorphism]

can also be added in a straightforward manner; we omit the details here in order
to concentrate on the essential issues.
We present an operational semantics for the language, and demonstrate some
basic properties such as type preservation. We also demonstrate the strong staging
properties of the language. In the description of the operational semantics we
choose the usual device of representing values (including code) by corresponding
source expressions. This may be refined in different ways for lower-level semantics
describing, for example, run-time code generation or partial evaluation.


### 3.1 Syntax


```
Types A ::= nat | A1 → A2 | A1 × A2 | 1 | □A
Terms E ::= x | λx:A. E | E1 E2
 | u | box E | let box u = E1 in E2
 | ⟨E1, E2⟩ | fst E | snd E
 | ⟨⟩
 | z | s E | (case E1 of z ⇒ E2 | s x ⇒ E3)
 | fix x:A. E
Ordinary Contexts Γ ::= · | Γ, x:A
Modal Contexts ∆ ::= · | ∆, u:A
```


This language extends the one in the previous section, and we continue to use
the conventions introduced in that section.


### 3.2 Typing Rules


Our typing rules for the Mini-ML fragment of the explicit language are completely
standard, and we follow the previous section for the modal fragment.


```
∆; Γ ⊢ [e] E : A E has type A in modal context ∆ and ordinary context Γ.
```

**Functions**

```
x:A in Γ
 tpe ovar
∆; Γ ⊢ [e] x : A

∆; (Γ, x:A) ⊢ [e] E : B
 tpe lam
∆; Γ ⊢ [e] λx:A. E : A → B

∆; Γ ⊢ [e] E1 : B → A ∆; Γ ⊢ [e] E2 : B
 tpe app
∆; Γ ⊢ [e] E1 E2 : A
```

**Code** / **Products**

```
∆; Γ ⊢ [e] E1 : □A (∆, u:A); Γ ⊢ [e] E2 : B
 tpe let box
∆; Γ ⊢ [e] let box u = E1 in E2 : B

∆; Γ ⊢ [e] E1 : A1 ∆; Γ ⊢ [e] E2 : A2
 tpe pair
∆; Γ ⊢ [e] ⟨E1, E2⟩ : A1 × A2

u:A in ∆
 tpe mvar
∆; Γ ⊢ [e] u : A

∆; · ⊢ [e] E : A
 tpe box
∆; Γ ⊢ [e] box E : □A

∆; Γ ⊢ [e] E : A1 × A2
 tpe fst
∆; Γ ⊢ [e] fst E : A1

∆; Γ ⊢ [e] E : A1 × A2
 tpe snd
∆; Γ ⊢ [e] snd E : A2

 tpe unit
∆; Γ ⊢ [e] ⟨⟩ : 1
```

**Natural Numbers**

```
 tpe z
∆; Γ ⊢ [e] z : nat

∆; Γ ⊢ [e] E : nat
 tpe s
∆; Γ ⊢ [e] s E : nat

∆; Γ ⊢ [e] E1 : nat ∆; Γ ⊢ [e] E2 : A ∆; (Γ, x:nat) ⊢ [e] E3 : A
 tpe case
∆; Γ ⊢ [e] (case E1 of z ⇒ E2 | s x ⇒ E3) : A
```

**Recursion**

```
∆; Γ, x:A ⊢ [e] E : A
 tpe fix
∆; Γ ⊢ [e] fix x:A. E : A
```


As before, there is only one rule which introduces variables into the modal context
(here called tpe let box).


### 3.3 Operational Semantics


The Mini-ML fragment of our system has a standard call-by-value operational semantics. For the modal part, we represent code for E simply by box E, making
the least commitment concerning lower-level implementations.


```
Values V ::= λx:A. E | ⟨V1, V2⟩ | ⟨⟩ | z | s V | box E
```


We evaluate let box x = E1 in E2 by substituting the code generated by evaluating
E1 for x in E2 and then evaluating E2. The code generated by E1 may then be
evaluated during the evaluation of E2 as necessary. On the λ-calculus and modal
fragments our semantics corresponds to a reduction strategy for λ□→e .


E → V Expression E evaluates to value V .


Functions


ev lam
λx:A. E → λx:A. E

E1 → λx. E1 ′ E2 → V2 [V2/x]E1 ′ → V
ev app
E1 E2 → V


Code


ev box
box E → box E


E1 → box E1 ′ [E1 ′ [/u]]E[2] → V[2]
ev let box
let box u = E1 in E2 → V2


Products
E1 → V1 E2 → V2 ev pair
⟨E1, E2⟩ →⟨V1, V2⟩


E →⟨V1, V2⟩
ev fst
fst E → V1


E →⟨V1, V2⟩
ev snd
snd E → V2


Natural Numbers


ev z
z → z


ev unit
⟨⟩ →⟨⟩


E → V
ev s
s E → s V


E1 → z E2 → V
ev case z
(case E1 of z ⇒ E2 | s x ⇒ E3) → V

E1 → s V1 ′ [V1 ′[/x]]E[3] → V
ev case s
(case E1 of z ⇒ E2 | s x ⇒ E3) → V


Recursion

[fix x. E/x]E → V
ev fix
fix x. E → V


The structural and substitution properties for λ□→e extend to Mini-ML□e in a

completely straightforward way, and we will make use of it below. We restate only
the substitution lemma.


#### Lemma 7 (Substitution).


```
(1) If ∆; Γ ⊢ [e] E1 : A and ∆; (Γ, x:A, Γ ′ ) ⊢ [e] E2 : B
 then ∆; (Γ, Γ ′ ) ⊢ [e] [E1/x]E2 : B.
(2) If ∆; · ⊢ [e] E1 : A and (∆, u:A, ∆ ′ ); Γ ⊢ [e] E2 : B
 then (∆, ∆ ′ ); Γ ⊢ [e] [E1/u]E2 : B.
```

#### Proof. By straightforward inductions on the typing derivations for E2.


#### Theorem 8 (Determinacy and Type Preservation).


(1) If E → V then V is a value.
(2) If E → V and E → V [ˆ] then V = V [ˆ] (modulo renaming of bound variables).
(3) If E → V and ·; · ⊢ [e] E : A then ·; · ⊢ [e] V : A.


#### Proof. By inductions over the structure of the derivation D of E → V . The
cases for the non-modal part are completely standard. The cases for ev box are trivial and those for ev let box are straightforward for value soundness and determinacy.
We thus show only the ev let box case in the proof of type preservation.


Case:

D1 D2

D = E1 → box E1 ′ [E1 ′ [/u]]E[2] → V[2]

ev let box
let box u = E1 in E2 → V2
·; · ⊢ [e] E1 : B and
u:B; · ⊢ [e] E2 : A by inversion
·; · ⊢ [e] box E1 ′ [:] B by ind. hyp.
·; · ⊢ [e] E1 ′ [:][ B] by inversion
·; · ⊢ [e] [E1 ′ [/u]]E[2][ :][ A] by substitution lemma
·; · ⊢ [e] V2 : A by ind. hyp.


Since our semantics for Mini-MLe [is a the natural extension of a reduction strat-]

egy for λ□→e, the staging correctness results in Section 2 carry over to Mini-ML□e.


Since our semantics for Mini-ML


egy for λe, the staging correctness results in Section 2 carry over to Mini-ML□e.

We now briefly discuss the staging captured in Mini-MLe [in informal terms.]

Suppose that ·; · ⊢ [e] E : A and E → V . By value soundness and type preservation we have V ≡ box E ′ . Thus the result consists only of residual code to be
executed in the next stage. Further, by the modal restrictions, only terms enclosed
by box constructors are ever substituted into other box constructors. As a result,
the parts of the original program E not enclosed by any box constructor can be
designated eliminable (static) since they will not appear in the residual code E ′ .
Further, the body of a box constructor can be considered persistent (dynamic)
in the sense that we do not evaluate underneath the box constructor. The only
way for evaluation to proceed to the body of the box constructor is by using the
variable bound by a let box elimination construct to indicate where the delayed
computation should be performed.


### 3.4 Examples


The following functions demonstrate the interaction between products and . They
correspond to proofs in a modal logic with conjunction, since products and conjunction are related by the Curry-Howard isomorphism.


```
λx:(□A) × (□B). let box u1 = fst x in let box u2 = snd x in box ⟨u1, u2⟩
 : (□A) × (□B) → □(A × B)

λx:□(A × B). let box u = x in ⟨box fst u, box snd u⟩
 : □(A × B) → (□A) × (□B)
```


We now define the power function in Mini-MLe [in such a way that it has type]

nat → (nat → nat), assuming a closed term times:nat → nat → nat (definable in
the Mini-ML fragment in the standard way).


```
power ≡ fix p:nat → □(nat → nat).
 λn:nat. case n
 of z ⇒ box (λx:nat. s z)
 | s m ⇒ let box q = p m in
 box (λx:nat. times x (q x))
```


The type nat → (nat → nat) expresses that power evaluates everything that
depends on the first argument of type nat (the exponent) and returns residual code
of type (nat → nat). Indeed, we calculate with our operational semantics:


power z → box (λx:nat. s z)
power (s z) → box (λx:nat. times x ((λx:nat. s z)x))
power (s (s z)) → box (λx:nat. times x
((λx:nat. times x ((λx:nat. s z)x))x))


Modulo some trivial redices of variables for variables, this is the result we would
expect from the partial evaluation of the power function.


### 3.5 Implementation Issues


The operational semantics of Mini-MLe [may be implemented by a translation into]

pure Mini-ML, by the mapping:


A → 1 → A
box E → λx:1. E (where x not free in E)
let box u = E1 in E2 → (λx:1 → A. [x ⟨⟩/u]E2) E1 (where x not in free E2)


It may then appear that the modal fragment of Mini-MLe [is redundant. Note,]

however, that the type 1 → A does not express any binding-time properties, while

A does. It is precisely this distinction which makes Mini-MLe [interesting: The]

type checker will reject programs which may execute correctly, but for which the
desired binding-time separation is violated. Without the modal operator, this property cannot be expressed and consequently not checked.
A more efficient implementation method would be to interpret A as a datatype
representing code that calculates a value of type A. The representation must support substitution of one code fragment into another, as required by the ev let box
rule. If the code is machine code, this naturally leads to the idea of templates, as
used in run-time code generation (see [Keppel et al. 1993]). For many applications
this code would instead be source expressions or some intermediate language, thus
allowing optimization after code substitution, as in partial evaluation [Jones et al.
1993]. In our own experiments in run-time code generation [Wickline et al. 1998;
Wickline et al. 1998], following ideas in [Leone and Lee 1994; Lee and Leone 1996],
expressions of type A are compiled into generating extensions which emit machine
code at run-time and then jump to it to effect evaluation. References to free code
variables then represent calls from one generator to another.


4. A KRIPKE-STYLE MODAL λ-CALCULUS


The modal logic in Section 2 was motivated by the goal to capture validity. A valid
proposition is one with a closed proof term, and closed proof terms correspond to
code which can be explicitly manipulated and safely evaluated.
In this section we construct a modal logic based on Kripke’s multiple-world interpretation of modal logic [Kripke 1963]. A world corresponds to a stage of computation during evaluation. A value computed at a given stage of computation
is available in all accessible stages, according to the accessibility relation between
worlds of the Kripke semantics. Subtly different modal logics arise, depending on
the properties of the accessibility relation between worlds. They are captured by


structural rules built into the elimination rule for necessity ( E). In its most general form, we exactly capture validity and thereby the intuitionistic modal logic S4
presented in Section 2.
Our rules constitute a simplification of the system λ□→ in [Pfenning and Wong
1995] and [Davies and Pfenning 1996]. In particular we have replaced the structural
rule pop by a more general form of elimination which can be motivated from the
perspective of pure natural deduction.
We prove the correctness of our system by relating it to the natural deduction
system for S4 presented in Section 2 via two translations between proof terms.
In Section 5 we extend this formulation of modal logic to Mini-ML, which leads

to a staged programming style akin to Lisp’s quasiquote, unquote, and eval.
Instead of giving a direct operational semantics for this language we present a
type preserving compilation to the explicit language from Section 3. We give an
embedding of a two-level language [Nielson and Nielson 1992] into our language in
Section 6.


### 4.1 A Kripke-Style Natural Deduction System


In Kripke’s interpretation of modal logic, the truth of a proposition is relativized
to a world. Modal operators allow us to reason about the truth of a proposition
in all worlds accessible from the current world. Imposing laws on the accessibility
relation between worlds (such as reflexivity, transitivity, or symmetry) leads to
different modal logics. A world in the sense of Kripke is represented by a context
of hypotheses containing propositions we know to be true in this world. Based on
this intuition, our main judgment has the form


Γ1; Γ2; . . . ; Γn ⊢ [i] A


which expresses that A is true in the current world Γn. Furthermore, Γ1 represents
hypotheses true in some initial world, Γ2 represents hypotheses true in an arbitrary
world reachable from Γ1, and so on.
From the functional point of view, Γi binds variables available at stage i of the
computation, where the proof term assigned to A may be executed at stage n.
We refer to Γ1; . . . ; Γn as the world stack or context stack since worlds are related
to contexts by the Curry-Howard isomorphism. Note that there will always be at
least one context in the context stack: the current world. We abbreviate (a possibly
empty) context stack by Ψ.
As in Section 2 we now systematically develop a system of natural deduction for
this judgment which includes proof terms. First, only the hypotheses in the current
world are available to derive the conclusion.

```
x:A in Γ
 var
Ψ; Γ ⊢ [i] x : A
```

The substitution principle applies to arbitrary worlds, as long as we establish
truth in the appropriate world.


```
Substitution Principle
If Ψ; Γ ⊢ [i] M1 : A and Ψ; (Γ, x:A, Γ ′); Ψ ′ ⊢ [i] M2 : C
then Ψ; (Γ, Γ ′); Ψ ′ ⊢ [i] [M1/x]M2 : C.
```


In the special case that Ψ ′ is empty, the current worlds in both given derivations
coincide. We will formally demonstrate this property of the system later.
There are two kinds of structural properties. First, we have exchange, weakening
and contraction within each world in the world stack. We will not formally restate
this. Second, depending on the properties of the accessibility relation, we might
have some structural properties on the world stack. In K we have none. If we add
reflexivity of the accessibility relation, we reason as follows: If we have a jugdment


Ψ; Γ; Γ ′ ; Ψ ′ ⊢ [i] M : C


then Γ ′ contains hypotheses assumed to be true in an arbitrary world accessible
from Γ. But Γ itself is accessible from Γ (by reflexivity), so C should still be true
if we join Γ and Γ ′ .


Ψ; (Γ, Γ ′ ); Ψ ′ ⊢ [i] M ′ : C


Whether M ′ is different from M depends on how much information is present in
the term itself, as we shall see later. We refer to this as modal fusion.
For example, omitting proof terms, we read the judgment


(A → B); A ⊢ [i] B


as


If (A → B) is true in some world w1 and A is true in an arbitrary
world w2 reachable from w1, then B is true in w2.


If we assume reflexivity of the accessibility relation, we know that w1 is accessible
from w1, so we can infer from the above by replacing w2 with w1:


If (A → B) is true in w1 and A is true in w1 then B is true in w1.


In symbolic form, we write this as


(A → B), A ⊢ [i] B


which is exactly the result of fusion applied to the first judgment.
Next we add transitivity. Consider once again


Ψ; Γ; Γ ′ ; Ψ ′ ⊢ [i] M : C.


Then if we add an arbitrary world accessible from Γ from which Γ ′ can be reached,
the judgment should continue to hold, because Γ ′ is still accessible from Γ by
transitivity.


Ψ; Γ; ·; Γ ′ ; Ψ ′ ⊢ [i] M ′ : C


Again, M ′ may be identical to M or it can be directly created from M, depending
how much information we represent in proof terms. We refer to this property as
modal weakening. Note that by ordinary weakening, the new interposed world may
also contain arbitrary assumptions without invalidating the judgment.
Now we define the connectives via their introduction and elimination rules. Implication only affects the current world and is similar to what we have presented in
Section 2.


```
Ψ; (Γ, x:A) ⊢ [i] M : B
 → I
Ψ; Γ ⊢ [i] λx:A. M : A → B

Ψ; Γ ⊢ [i] M : A → B Ψ; Γ ⊢ [i] N : A
 → E
Ψ; Γ ⊢ [i] M N : B
```


Local soundness and completeness also works as before. The corresponding operations on proof terms are the familiar β-reduction and η-expansion.
Recall that A should be true in the current world if A is true in every reachable world. Since we have no information about the reachable worlds, we have no
hypotheses about the truth of propositions in this world. Hence the introduction
rule reads

```
Ψ; Γ; · ⊢ [i] M : A
 □I
Ψ; Γ ⊢ [i] box M : □A
```

The corresponding elimination rule states that if A is true in the current world,
A must be true in every reachable world. Which worlds are reachable depends, of
course, on the accessibility relation for the modal logic under consideration. In its
most general form (S4), the elimination rule reads


```
Ψ; Γ ⊢ [i] M : □A
 □E
Ψ; Γ; Γ1; . . . ; Γn ⊢ [i] unboxn M : A
```

Note that Γ1 is always accessible from Γ, so in K we only have unbox1. The worlds
Γ2, . . ., Γn are accessible from Γ only because of transitivity, so in modal logic with
transitivity we also have unboxn for n > 1. Γ is accessible from itself in a modal
logic whose accessibility relation is reflexive, so there we also have unbox0.
Next we consider local soundness and completeness of the rules for the modal
operator. Recall that soundness requires that an introduction rule followed by an
elimination rule can be reduced to a direct derivation of the judgment.


D
Ψ; Γ; · ⊢ [i] M : A

I
Ψ; Γ ⊢ [i] box M : A

E
Ψ; Γ; Γ1; . . . ; Γn ⊢ [i] unboxn (box M ) : A


D ′
=⇒

Ψ; Γ; Γ1; . . . ; Γn ⊢ [i] M ′ : A


where D ′ and M ′ exist by the structural properties of world stacks (modal fusion
in the case that n = 0, ordinary weakening in the case the n = 1, and ordinary
weakening and n − 1 applications of modal weakening in the case that n > 1).


Local completeness is a bit simpler. We have the following η-expansion:


D
Ψ; Γ ⊢ [i] M : A [=][⇒]


D
Ψ; Γ ⊢ [i] M : A

E
Ψ; Γ; · ⊢ [i] unbox1 M : A

I
Ψ; Γ ⊢ [i] box (unbox1 M ) : A


We postpone a formal discussion of the rules for β-reduction and η-expansion on
terms to Section 4.4.
There are two simple and consistent variations on this system.
The first arises from an analysis of local completeness: one can see that only
unbox1 is necessary. The others (which are locally sound!) have been incorporated
so that we need no explicit structural rules. However, unbox1 plus explicit rules for
modal fusion and weakening also make a sensible system with the same derivable
judgments. For our purposes, a formulation without explicit structural rules is
preferable, since it allows more compact programs and a simpler meta-theory.
In the second variant we replace the constructor unboxn simply by unbox. This
would mean that M ′ = M in the local reduction for, and terms remain invariant
under structural transformation of contexts. This more streamlined presentation
of the calculus is not appropriate for our application, since the the index n in a
term unboxnM constructor determines the stage at which M is to be evaluated.
Without the index, this would be ambiguous and depend on the typing derivation.
In other words, the system would not be coherent.


### 4.2 Syntax


We summarize the syntax of the pure fragment.


```
Types A ::= a | A1 → A2 | □A
Terms M ::= x | λx:A. M | M1 M2 | box M | unboxn M
Contexts Γ ::= · | Γ, x:A
Context Stacks Ψ ::= ⊙ | Ψ; Γ
```


Here and subsequently we write ⊙ for the empty context stack to avoid possible
confusion with the empty context.


### 4.3 Natural Deduction Judgment

We summarize the rules defining the main judgment, Ψ; Γ ⊢ [i] M : A as motivated
and developed in Section 4.1.


x:A in Γ
var
Ψ; Γ ⊢ [i] x : A


Ψ; (Γ, x:A) ⊢ [i] M : B
→ I
Ψ; Γ ⊢ [i] λx:A. M : A → B


Ψ; Γ ⊢ [i] M : A → B Ψ; Γ ⊢ [i] N : A
→ E
Ψ; Γ ⊢ [i] M N : B


Ψ; Γ; · ⊢ [i] M : A

I
Ψ; Γ ⊢ [i] box M : A


Ψ; Γ ⊢ [i] M : A

E
Ψ; Γ; Γ1; . . . ; Γn ⊢ [i] unboxn M : A


4.4 Properties of the Kripke-style λ-calculus


Structural transformations change the nature of the proof term by relabelling indices to the unbox constructor. Such a relabelling is also necessary to write out
the rules for β-reduction and η-expansion We define {n/m}M inductively on the
structure of M .


{n/m}x = x
{n/m}λx:A. M = λx:A. {n/m}M
{n/m}M1 M2 = ({n/m}M1) ({n/m}M2)
{n/m}box M = box {n/m + 1}M

unboxp {n/m − p}M for p < m
{n/m}unboxpM = unboxp+n−1 M for p ≥ m


This operation now allows us to state the substitution and structural transformation properties.


#### Lemma 9 (Modal Structural Transformation).
If Ψ; Γ0; ∆1; · · · ; ∆m ⊢ [i] M : A then Ψ; Γ0; · · · ; (Γn, ∆1); · · · ; ∆m ⊢ [i] {n/m}M : A.


#### Proof. By induction over the structure of the given derivation D of


Ψ; Γ0; ∆1; . . . ; ∆m ⊢ [i] M : A


In each case except for E we immediately apply the induction hypothesis and
reconstruct an appropriate derivation from the results. In the case of E we distinguish two subcases.
Case:


D =


D1
Ψ; Γ0; ∆1; . . . ; ∆m−p ⊢ [i] M1 : A

E
Ψ; Γ0; ∆1; . . . ; ∆m ⊢ [i] unboxpM1 : A


for p < m. Then


Ψ; Γ0; . . . ; (Γn, ∆1); . . . ; ∆m−p ⊢ [i] {n/m − p}M1 : A by ind. hyp.
Ψ; Γ0; . . . ; (Γn, ∆1); . . . ; ∆m ⊢ [i] unboxp{n/m − p}M1 : A by rule E
Ψ; Γ0; . . . ; (Γn, ∆1); . . . ; ∆m ⊢ [i] {n/m}unboxpM1 : A by definition of {n/m}


Case:


D =


D1
Ψ ′ ; Θp−m ⊢ [i] M1 : A

E
Ψ ′ ; Θp−m; . . . ; Θ0; ∆1; . . . ∆m ⊢ [i] unboxpM1 : A


for p ≥ m where Ψ = Ψ ′ ; . . . ; Θ1 and Θ0 = Γ0. Then

Ψ ′ ; Θp−m; . . . ; Θ0; Γ1; . . . ; (Γn, ∆1); . . . ∆m ⊢ [i] unboxp+n−1M1 : A
by rule E applied to D1
Ψ; Γ0; . . . ; (Γn, ∆1); . . . ; ∆m ⊢ [i] {n/m}unboxpM1 : A
by definition of Ψ, Θ0 and {n/m}.


The system also satisfies the usual structural properties of exchange, weakening
and contraction in each of the contexts in the context stack. We only state the
substitution property formally.


#### Lemma 10 (Substitution).
If Ψ; Γ ⊢ [i] M1 : A and Ψ; (Γ, x:A, Γ ′ ); Ψ ′ ⊢ [i] M2 : C then Ψ; (Γ, Γ ′ ); Ψ ′ ⊢ [i] [M1/x]M2 :
C.


#### Proof. By induction over the structure of the derivation of Ψ; (Γ, x:A, Γ ′ ); Ψ ′ ⊢ [i]

M2 : C.


Then we have the rules of β-reduction and η-expansion, corresponding to local
reduction and expansion in natural deduction.


(λx:A. M ) N −→β [N/x]M
M : A1 → A2 −→η λx:A1. M x

β
unboxn (box M ) −→{n/1}M
M : A −→η box (unbox1 M )


#### Theorem 11 (Subject Reduction and Expansion).


(1) If Ψ; Γ ⊢ [i] M : A and M −→β M ′ then Ψ; Γ ⊢ [i] M ′ : A.

(2) If Ψ; Γ ⊢ [i] M : A and M : A −→η M ′ then Ψ; Γ ⊢ [i] M ′ : A


#### Proof. In each case we apply inversion to the given typing derivation. For
subject reduction we then either use modal structural transformation (Lemma 9) or
substitution (Lemma 10). For subject expansion we directly construct a derivation
of the conclusion, using weakening if necessary.


### 4.5 Environments and Environment Stacks


In order to prove that the explicit (see Section 2) and implicit (Kripke style) formulations of S4 correspond, we need to develop some properties of environments and
environment stacks. Roughly, an environment provides definitions for the modal
variables available at a particular stage of the computation, while an environment
stack extends this to all stages of a computation.


We define environments and stacks which bind patterns of the form box u to
explicit terms E.


```
Environments ρ ::= · | ρ, box u = E
Environment Stacks R ::= ⊙ | R; ρ
```


The translations between the λ-calculi based on validity and multiple worlds
require us to relate context pairs ∆; Γ to context stacks Ψ. This is achieved by the
following typing judgments for environments and environment stacks. The latter
ties in the context stacks of the implicit system. We use Θ to range over modal
contexts.
∆; Γ ⊢ [e] ρ : Θ Environment ρ matches Θ in contexts ∆and Γ
Ψ |= [e] R : ∆Environment stack R matches ∆in context stack Ψ


tpv empty
∆; Γ ⊢ [e] - : ·


∆; Γ ⊢ [e] ρ : Θ (∆, Θ); Γ ⊢ [e] E : A
tpv bind
∆; Γ ⊢ [e] (ρ, box u = E) : (Θ, u:A)


tpr empty
Ψ |= [e] ⊙ : ·


Ψ |= [e] R : ∆ ∆; Γ ⊢ [e] ρ : Θ
tpr env
Ψ; Γ |= [e] (R; ρ) : (∆, Θ)


These rules are equivalent to the following non-inductive ones, which are given
here to aid the reader:
∀1 ≤ i ≤ n. ∆, u1:A1, . . ., ui−1:Ai−1; Γ ⊢ [e] Ei : Ai
tpv bind n
∆; Γ ⊢ [e] (box u1 = E1, . . ., box un = En) : (u1:A1, . . ., un:An)


∀1 ≤ i ≤ n. (Θ1, . . ., Θi−1); Γi ⊢ [e] ρi : Θi
tpr env n
Ψ; Γ1; . . . ; Γn |= [e] (⊙; ρ1; . . . ; ρn) : (Θ1, . . ., Θn)


We will tacitly use weakening for typing of environment stacks, which directly
follows from weakening on the typing judgment for the explicit modal λ-calculus.
We also need to use the following property.


#### Lemma 12 (Environment Extension).
If Ψ; Γ |= [e] (R; ρ) : ∆ and ∆; Γ ⊢ [e] E : A then Ψ; Γ |= [e] (R; ρ, box u = E) : (∆, u:A).


#### Proof. By inversion on the derivation for (R; ρ) followed by a straightforward
application of the typing rules for environments and environment stacks.


### 4.6 Translation from Explicit System


In this section we show that if A is true in the explicit system then A is also
true in the implicit system. We show this by giving a translation on proof terms.


The difficulty in defining and proving the correctness of this translation lies in
the relation between the modal and ordinary contexts on the explicit side and the
context stack on the implicit side. This relationship can be maintained via the
environment stacks defined in the preceding section.


R; ρ - E → M Expression E translates to M in environment stack R; ρ


This judgment is defined by the following rules.


tx ovar
R; ρ - x → x


R; ρ - E → M
tx lam
R; ρ - λx:A. E → λx:A. M


R; ρ - E1 → M1 R; ρ - E2 → M2 tx app
R; ρ - E1 E2 → M1 M2


R; ρ; · - E → M
tx box
R; ρ - box E → box M


R; ρ, box u = E1 - E2 → M

tx letbox
R; ρ - let box u = E1 in E2 → M


R; ρ ′ n


R; ρn - E → M

tx mvar
R; (ρ ′ n [,][ box][ u][ =][ E, ρ][′′] n [);][ · · ·] [;][ ρ][0] - u → unboxnM


- u → unboxnM


#### Theorem 13 (Translation from Explicit System).
Given Ψ; Γ |= [e] (R; ρ) : ∆ and ∆; Γ ⊢ [e] E : A.


(1) There is a unique M such that R; ρ - E → M .
(2) Whenever R; ρ - E → M then Ψ; Γ ⊢ [i] M : A.


#### Proof. Proposition 1 is proven by induction on the multiset extension of the
subterm ordering of expressions in R; ρ and E. For the case of a modal variable u
we need to use the typing assumption to guarantee that tx mvar applies, that is,
that the environment stack contains an appropriate definition of u.
#### Proposition 2 is proven by induction on the structure of the derivation of R; ρ E → M, applying inversion to the given typing derivations. In the case of modal
variables u we have an auxiliary induction on the world index n.
We now show the proof of Proposition 2 in more detail. We assume we are given
derivations


V E T
and and
Ψ; Γ |= [e] (R; ρ) : ∆ ∆; Γ ⊢ [e] E : A R; ρ - E → M


We proceed by induction on the structure of T, applying inversion to the typing
derivations as needed in order to construct a derivation


D
Ψ; Γ ⊢ [i] M : A


Case:

tx ovar
T = R; ρ - x → x


∆; Γ ⊢ [e] x : A by assumption
x:A in Γ by inversion
Ψ; Γ ⊢ [i] x : A by rule var


Case:

T2

T = R; ρ - E2 → M2

tx lam
R; ρ - λx:A1. E2 → λx:A1. M2
∆; Γ ⊢ [e] λx:A1. E2 : A by assumption
∆; Γ, x:A1 ⊢ [e] E2 : A2 and A = A1 → A2 by inversion
Ψ; Γ, x:A1 |= [e] (R; ρ) : ∆ by assumption and weakening
Ψ; Γ, x:A1 ⊢ [i] M2 : A2 by ind. hyp.
Ψ; Γ ⊢ [i] λx:A1. M2 : A1 → A2 by rule → I


Case: tx app is straightforward.
Case:

T1

T = R; ρ; · - E1 → M1

tx box
R; ρ - box E1 → box M1
∆; Γ ⊢ [e] box E1 : A by assumption
∆; · ⊢ [e] E1 : A1 and A = A1 by inversion
Ψ; Γ |= [e] (R; ρ) : ∆ by assumption
∆; · ⊢ [e] - : · by tpv empty
Ψ; Γ; · |= [e] (R; ρ; ·) : ∆ by tpr env
Ψ; Γ; · ⊢ [i] M1 : A1 by ind. hyp.
Ψ; Γ ⊢ [i] box M1 : A1 by I


Case:


T = R; ρ, box u = E1 - E2 → M2

tx letbox
R; ρ - let box u = E1 in E2 → M2
∆; Γ ⊢ [e] let box u = E1 in E2 : A by assumption
∆; Γ ⊢ [e] E1 : A1 and
(∆, u:A1); Γ ⊢ [e] E2 : A by inversion
Ψ; Γ |= [e] (R; ρ) : ∆ by assumption
Ψ; Γ |= [e] (R; ρ, box u = E1) : (∆, u:A1) by Lemma 12
Ψ; Γ ⊢ [i] M2 : A by ind. hyp.


T =


T1
R; ρ, box u = E1


Case:


T =


Rn; ρ ′ n - E ′ → M ′

tx mvar
Rn; (ρ ′ n [,][ box][ u][ =][ E]′[, ρ][′′] n [);][ · · ·] [;][ ρ][0] - u → unboxnM ′


T1
Rn; ρ ′ n - E


- u → unboxnM ′


∆; Γ ⊢ [e] u : A by assumption
u : A in ∆ by inversion
Ψ0; Γ0 |= [e] Rn; (ρ ′ n [,][ box][ u][ =][ E]′[, ρ][′′] n [);][ · · ·] [;][ ρ][0][ : ∆]
for Ψ0 = Ψ, Γ0 = Γ and ρ0 = ρ by assumption
∆= ∆0, Θ0,
Ψ0 |= [e] Rn; (ρ ′ n [,][ box][ u][ =][ E]′[, ρ][′′] n [);][ · · ·] [;][ ρ][1] [: ∆][0][, and]
∆0; Γ0 ⊢ [e] ρ0 : Θ0 by inversion
Ψi−1 = Ψi; Γi,
∆i−1 = ∆i, Θi,
Ψi |= [e] Rn; (ρ ′ n [,][ box][ u][ =][ E]′[, ρ][′′] n [);][ · · ·] [;][ ρ][i][+1] [: ∆][i][, and]
∆i; Γi ⊢ [e] ρi : Θi by inversion for i = 1, . . ., (n − 1)
Ψn−1 = Ψn; Γn,
∆n−1 = ∆n, Θn,
Ψn |= [e] Rn : ∆n, and
∆n; Γn ⊢ [e] (ρ ′ n [,][ box][ u][ =][ E]′[, ρ][′′] n [) : Θ][n] by further inversion
Θn = Θ ′ n [, u][:][A]′[,][ Θ][′′] n [,]
∆n; Γn ⊢ [e] ρ ′ n [: Θ] n ′ [and]
(∆n, Θ ′ n [); Γ][n] [⊢][e][ E]′[ :] A ′ by further inversion
A ′ = A since u : A in ∆= ∆n, Θn, . . ., Θ0 is unique
Ψn; Γn |= [e] (Rn; ρ ′ n [) : (∆][n][,][ Θ]′ n [)] by rule tpr env
Ψn; Γn ⊢ [i] M ′ : A by ind. hyp.
Ψn; Γn; . . . ; Γ0 ⊢ [i] unboxnM ′ : A by rule E


A special case of is this theorem is the translation of a whole, well typed term:
if ·; · ⊢ [e] E : A then there exists a unique M such that ⊙; · - E → M, and further
we have that ⊙; · ⊢ [i] M : A.


### 4.7 Translation to Explicit System


To show that every proposition judged true in the implicit system is also true in
the explicit system, we give another type-preserving translation on proof terms.
This translation is the core of the compilation function we consider in Section 5.4.
Again, the difficulty lies mainly in relating the context stack of the implicit system
to the modal and ordinary contexts of the explicit systems.
The translation recursively extracts terms inside unboxn constructors and binds
their translation to new variables, bound with a let box outside the n [th] enclosing
box constructor. Variables thus bound occur exactly once.
We abstract over an environment by means of nested let box expressions.


```
Let(·)(E) = E
Let(ρ, box u = E ′)(E) = Let(ρ)(let box u = E ′ in E)
```


We require a few straightforward properties of environments, but we explicitly state
only the derived typing rule for environment abstractions.


∆; Γ ⊢ [e] ρ : Θ (∆, Θ); Γ ⊢ [e] E : B
tpi env
∆; Γ ⊢ [e] Let(ρ)(E) : B


The merge operation R1 | R2 on environment stacks appends corresponding
environments. We assume that the domains of the environments in R1 and R2 are
disjoint so that the resulting environment stack is valid.


```
⊙ | R2 = R2
R1 | ⊙ = R1
(R1; ρ1) | (R2; ρ2) = (R1 | R2); (ρ1, ρ2)
```


The translation is defined by the judgment


M → R - E M compiles to term E under stack R


It is defined by the following rules.


tr var
x →⊙ - x


M → R - E
tr lam
λx:A. M → R - λx:A. E


M1 → R1


- E1 M2 → R2


R1 - E1 M2 → R2 - E2 tr app

M1 M2 → (R1 | R2) - E1 E2


M →⊙ - E
tr box0
box M →⊙ - box E


M → (R; ρ) - E
tr box1
box M → R - Let(ρ)(box E)


M → R - E
tr unbox0
unbox0 M → R - let box u = E in u


M → R - E
tr unbox1
unboxn+1 M → R; (box u = E); · ; . . . ; · - u

n


The tr app rule is restricted to context stacks R1 and R2 with disjoint domains.
This can always be achieved by renaming of variables in the derivations of the two
premisses.


#### Theorem 14 (Translation to Explicit System).


(1) For any M there exist unique R and E such that M → R - E.

(2) If M → R - E and Ψ; Γ ⊢ [i] M : A then for some ∆ we have Ψ |= [e] R : ∆ and
∆; Γ ⊢ [e] E : A.


#### Proof. Proposition 1 is straightforward, since the translation is defined structurally on M with unique results (modulo renaming of bound variables, of course),
except in the case of box M, where exactly one of tr box0 and tr box1 apply.
#### Proposition 2 follows by induction on the structure of the derivation T of M →
R - E. The proof requires a few simple lemmas such as weakening for ⊢ [e] and some
immediate properties of R1 | R2 and Let(ρ)(E) which we do not state here explicitly.
We omit the cases for the non-modal constructors, which are straightforward.


Case:


T =


T1
M1 →⊙ - E1
tr box0
box M1 →⊙ - box E1


Ψ; Γ ⊢ [i] box M1 : A by assumption
Ψ; Γ; · ⊢ [i] M1 : A1 and A = A1 by inversion
Ψ; Γ |= [e] ⊙ : ∆1 and
∆1; · ⊢ [e] E1 : A1 for some ∆1 by ind. hyp.
∆1 = · by inversion
Ψ |= [e] ⊙ : · by tpr empty
·; Γ ⊢ [e] box E1 : A1 by I


The last two lines are the desired conclusions for ∆= ·.
Case:


T =


T1
M1 → (R; ρ) - E1
tr box1
box M1 → R - Let(ρ)(box E1)


Ψ; Γ ⊢ [i] box M1 : A by assumption
Ψ; Γ; · ⊢ [i] M1 : A1 and A = A1 by inversion
Ψ; Γ |= [e] (R; ρ) : ∆1 and
∆1; · ⊢ [e] E1 : A1 for some ∆1 by ind. hyp.
Ψ |= [e] R : ∆ ′ 1 [and]
∆ ′ 1 [; Γ][ ⊢][e][ ρ][ : Θ and ∆][1][ = ∆]′ 1 [,][ Θ] by inversion
(∆ ′ 1 [,][ Θ); Γ][ ⊢][e][ box][ E][1] [:] A1 by rule I
∆ ′ 1 [; Γ][ ⊢][e][ Let(][ρ][)(][box][ E][1][) :] A1 by rule tpi env

Now we have the desired conclusions with ∆= ∆ ′ 1 [.]
Case:


T =


T1
M1 → R - E1
tr unbox0
unbox0 M1 → R - let box u = E1 in u


Ψ; Γ ⊢ [i] unbox0 M1 : A by assumption
Ψ; Γ ⊢ [i] M1 : A by inversion
Ψ |= [e] R : ∆1 and
∆1; Γ ⊢ [e] E1 : A for some ∆1 by ind. hyp.
(∆1, u:A); Γ ⊢ [e] u : A by rule tpe mvar
∆1; Γ ⊢ [e] let box u = E1 in u : A by rule E


Now we have the desired conclusions with ∆= ∆1.
Case:


T =


T1
M1 → R - E1
tr unbox1
unboxn+1 M1 → R; (box u = E1); ·; . . . ; · - u

n


Ψ; Γ ⊢ [i] unboxn+1 M1 : A by assumption
Ψ ′ ; Γ ′ ⊢ [i] M1 : A and Ψ = Ψ ′ ; Γ ′ ; Γ1; . . . ; Γn by inversion
Ψ ′ |= [e] R : ∆1 and
∆1; Γ ′ ⊢ [e] E1 : A for some ∆1 by ind. hyp.
∆1; Γ ′ ⊢ [e] - : · by rule tpv empty
∆1; Γ ′ ⊢ [e] (box u = E1) : (u : A) by rule tpv bind
Ψ ′ ; Γ ′ |= [e] (R; box u = E1) : (∆1, u:A) by rule tpr env
Ψ ′ ; Γ ′ ; Γ1; . . . ; Γn |= [e] (R; box u = E; ·; . . . ; ·) : (∆1, u:A)
by n applications of tpr env
(∆1, u:A); Γ ⊢ [e] u : A by tpe mvar


Now we have the desired conclusions for ∆= ∆1, u:A.


A special case of is this theorem is the translation of a whole, well typed term:
if ⊙; · ⊢ [i] M : A then there exists a unique E such that M →⊙ - E, and further
we have that ·; · ⊢ [e] E : A. Here, the emptiness of the context stack forces the
environment stack to be empty.


## 5. MODAL MINI-ML: IMPLICIT FORMULATION


We now define Mini-ML, an “implicit” formulation of modal Mini-ML generalizing

the λ-calculus core from the preceding section. The main advantage of this system
over the explicit language is that altering the staging of a computation in a given
program often only requires the insertion or deletion of modal constructors. In
contrast, Mini-ML [requires that the structure of the program exactly mirror the]


We now define Mini-ML


contrast, Mini-MLe [requires that the structure of the program exactly mirror the]

staging, since the only way to refer to results from a previous stage is via code
variables. Using let (a derived form in our fragment) to bind code variables we can
still express staging more explicitly in Mini-ML if we prefer; it is now a matter of


still express staging more explicitly in Mini-ML if we prefer; it is now a matter of

style rather than a property enforced in the language.
Another motivation for Mini-ML is that it can be directly related to the two


Another motivation for Mini-ML is that it can be directly related to the two
level λ-calculus (see Section 6) which would be much more difficult for Mini-MLe

due to the different syntactic structuring required. Further, Mini-ML is very simi


due to the different syntactic structuring required. Further, Mini-ML is very simi
lar to the quasi-quoting and eval mechanisms in LISP, which are relatively intuitive
in practice. We believe that with some syntactic sugar along the lines of Scheme’s
backquote and comma notation (as in the regular expression example in Section
7.3), Mini-ML is a practical and theoretically well-founded basis for an extension


7.3), Mini-ML is a practical and theoretically well-founded basis for an extension

of Standard ML. Indeed, experience with the two languages PML [Wickline et al.
1998] and Meta-ML [Taha and Sheard 1997; Taha et al. 1998; Moggi et al. 1999]
indicates that such languages are indeed practical.
It may be helpful to consider the modal fragment of the implicit language to be
a statically typed analog to the quasiquote mechanism in Scheme. Then box corresponds to quasiquote (‘) and unbox1 to unquote (,). unbox0 corresponds to
eval. More generally, unboxn corresponds to a generalized unquote which splices
a quoted expression into a context with n levels of quasi-quoting. Note however
that this analogy can also sometimes be misleading, and the actual behavior of
code is closer to the quotations of a “semantically rationalized dialect” of Lisp
called 2-Lisp [Smith 1984].
The operational semantics of the new system is given in terms of a type-preserving
compilation to Mini-ML [which is a straightforward extension of the translation in]


e [which is a straightforward extension of the translation in]


Section 4.7.
For some applications, such as emulating the two-level λ-calculus, weaker modal
logics such as K are sufficient, as described in Section 6.4.


### 5.1 Syntax


We extend the logic to the core of a programming language as in Section 3.


```
Types A ::= nat | A1 → A2 | A1 × A2 | 1 | □A
Terms M ::= x | λx:A. M | M1 M2
 | box M | unboxn M
 | ⟨M1, M2⟩ | fst M | snd M
 | ⟨⟩
 | z | s M | (case M1 of z ⇒ M2 | s x ⇒ M3)
 | fix x:A. M
Contexts Γ ::= · | Γ, x:A
Context Stacks Ψ ::= ⊙ | Ψ; Γ
```


### 5.2 Typing Rules

In this section we present typing rules for Mini-ML using context stacks. The

typing judgment has the form:


```
Ψ; Γ ⊢ [i] M : A Term M has type A in local context Γ under stack Ψ.
```


Intuitively, each element Γ ′ of the context stack Ψ corresponds to a computation
stage. The variables declared in Γ ′ are the ones whose values will be available during
the corresponding evaluation phase. When we encounter a term box M during
typing we enter a new evaluation stage, since M will be frozen during evaluation
of the current stage. In this new phase, we are not allowed to refer to variables
of the prior phases, since they may not be available when box M is unfrozen
using unboxn. Thus, variables may only be looked up in the current context Γ
(rule tpi var) which is initialized as empty when we enter the body of a box (rule
tpi box). However, code generated in the current or earlier stages may be used,
which is represented by the rule tpi unbox.
**Functions**

```
x:A in Γ
 tpi var
Ψ; Γ ⊢ [i] x : A

Ψ; (Γ, x:A) ⊢ [i] M : B
 tpi lam
Ψ; Γ ⊢ [i] λx:A. M : A → B

Ψ; Γ ⊢ [i] M : A → B Ψ; Γ ⊢ [i] N : A
 tpi app
Ψ; Γ ⊢ [i] M N : B
```

**Code**

```
Ψ; Γ; · ⊢ [i] M : A
 tpi box
Ψ; Γ ⊢ [i] box M : □A

Ψ; Γ ⊢ [i] M : □A
 tpi unbox
Ψ; Γ; Γ1; . . . ; Γn ⊢ [i] unboxn M : A
```


**Products**

```
Ψ; Γ ⊢ [i] M1 : A1 Ψ; Γ ⊢ [i] M2 : A2
 tpi pair
Ψ; Γ ⊢ [i] ⟨M1, M2⟩ : A1 × A2

Ψ; Γ ⊢ [i] M : A1 × A2
 tpi fst
Ψ; Γ ⊢ [i] fst M : A1

Ψ; Γ ⊢ [i] M : A1 × A2
 tpi snd
Ψ; Γ ⊢ [i] snd M : A2

 tpi unit
Ψ; Γ ⊢ [i] ⟨⟩ : 1
```

**Natural Numbers**

```
 tpi z
Ψ; Γ ⊢ [i] z : nat

Ψ; Γ ⊢ [i] M : nat
 tpi s
Ψ; Γ ⊢ [i] s M : nat

Ψ; Γ ⊢ [i] M1 : nat Ψ; Γ ⊢ [i] M2 : A Ψ; (Γ, x:nat) ⊢ [i] M3 : A
 tpi case
Ψ; Γ ⊢ [i] (case M1 of z ⇒ M2 | s x ⇒ M3) : A
```

**Recursion**

```
Ψ; (Γ, x:A) ⊢ [i] M : A
 tpi fix
Ψ; Γ ⊢ [i] fix x:A. M : A
```


The reductions and expansions from Section 4 remain valid in this extended
setting, as do the structural rules.


### 5.3 Examples in Implicit Form

We now show how we can define the power function in Mini-ML with a different

syntactic structure than in Mini-ML [, though still with type][ nat][ →] (nat → nat).


We now show how we can define the power function in Mini-ML


e [, though still with type][ nat][ →] (nat → nat).


```
power ≡ fix p:nat → □(nat → nat).
 λn:nat. case n
 of z ⇒ box (λx:nat. s z)
 | s m ⇒ box (λx:nat. times x (unbox1 (p m) x))
```


As another example, we show how to define a function of type nat → nat that
returns a box’ed copy of its argument:


```
liftnat ≡ fix f:nat → □nat.
 λx:nat. case x
 of z ⇒ box z
 | s x ′ ⇒ box (s (unbox1 (f x ′)))
```


A similar term of type A → A that returns a box’ed copy of its argument exists
exactly when every → in A is enclosed by a . This justifies the inclusion of the
lift primitive for base types in two-level languages such as in [Gomard and Jones


1991], and it seems natural to include such a primitive in a realistic extension of
our language, as in [Wickline et al. 1998].


### 5.4 Compilation to Explicit Language

We do not define an operational semantics for Mini-ML directly; instead we de
pend upon a translation to Mini-ML [. This extends the translation given in Sec-]


We do not define an operational semantics for Mini-ML


pend upon a translation to Mini-MLe [. This extends the translation given in Sec-]

tion 4.7 in a straightforward way. We prefer this to a direct operational semantics
on the implicit language since the translation should be identical to what a compiler
would perform. We omit the obvious rules.
As an example of the compilation, it maps the definition of power from Section 5.3
to the one in Section 3.4. Note that the restructuring achieved by the compiler is
similar to a staging transformation [Jørring and Scherlis 1986].
The operational semantics induced by the translation is different from some obvious ones defined directly on Mini-ML . In [Martini and Masini 1996], for example, a


ous ones defined directly on Mini-ML . In [Martini and Masini 1996], for example, a

simple reduction semantics is introduced for a system similar to the pure fragment
of our implicit system. It does not reflect staging, and is instead used to prove
a Church-Rosser theorem and strong normalization for a pure modal λ-calculus.
Similarly, in [Pfenning and Wong 1995] an algorithm for converting pure modal
λ-terms in implicit form to long normal form is given and proven correct. This
algorithm bears no resemblance to the staged computation achieved via Mini-ML□e.

We also have constructed a direct operational semantics for Mini-ML generaliz


We also have constructed a direct operational semantics for Mini-ML generaliz
ing [Hatcliff 1995] that does capture staging, but prefer the compilation because
it makes operational properties more evident. In particular, proving staging theorems for Mini-ML directly would be much harder than taking advantage of the


orems for Mini-ML directly would be much harder than taking advantage of the

type-preserving compilation and proving the properties for Mini-ML [.]


e [.]


## 6. A TWO-LEVEL LANGUAGE


In this section we define Mini-ML2, a two-level functional language very close to the
one described in [Nielson and Nielson 1992]. We then define a simple translation
into Mini-ML and prove that binding-time correctness in Mini-ML2 is equivalent


into Mini-ML and prove that binding-time correctness in Mini-ML2 is equivalent

to modal correctness of the translation in Mini-ML .


to modal correctness of the translation in Mini-ML .

A two-level language captures staging by explicitly annotating each occurrence of
a term constructor as compile-time (often called static) or run-time (often called dynamic). Traditionally, expression constructors which can be evaluated at compiletime are overlined, those which cannot be evaluated until run-time are underlined.
The process of annotating each term constructor in an expression is called bindingtime analysis. Of course, not every possible annotation is valid. For example, the
expression


```
λx:nat. case x of z ⇒ z | s y ⇒ s z
```


is not binding-time correct, since x is not available until run-time, while the case
statement is annotated to be executed at compile time, which is not possible.
We will not discuss binding-time analysis in this paper, only show how the resulting two-level terms are related to modal Mini-ML in its multiple-world formulation
from Section 5.
Our language differs slightly from [Nielson and Nielson 1992] in that we inject
all run-time types into compile-time types, instead of just function types. This


follows [Gomard and Jones 1991], where there is no such restriction. Also, we find
it convenient to divide the variables and contexts into run-time and compile-time.
All other differences to [Nielson and Nielson 1992] are due to minor differences
between their underlying language and Mini-ML. Note that modal Mini-ML can
accommodate arbitrary levels (not just two) and additional term operations (such as
evaluation), so the two-level language we introduce in this section will be embedded
into a relatively modest fragment of modal Mini-ML.


### 6.1 Syntax


```
Run-time Types τ ::= nat | τ1 → τ2 | τ1 × τ2 | 1
Compile-time Types σ ::= nat | σ1 → σ2 | σ1 × σ2 | 1 | τ

Terms e ::= x | λx:τ. e | e1 @ e2
 | fix x:τ. e
 | ⟨ e1, e2 ⟩ | fst e | snd e
 | z | s e
 | (case e1 of z ⇒ e2 | s x ⇒ e3)
 | ⟨⟩
 | y | λy:σ. e | e1 @ e2
 | fix y:σ. e
 | ⟨ e1, e2 ⟩ | fst e | snd e
 | ⟨⟩
 | z | s e
 | (case e1 of z ⇒ e2 | s y ⇒ e3)
Run-time Contexts Γ ::= · | Γ, x:τ
Compile-time Contexts ∆ ::= · | ∆, y:σ
```


As a simple example we consider the two-level version of the power function.


```
power ≡ fix p : nat → (nat → nat).
 λn : nat. case n
 of z ⇒ (λx:nat. s z)
 | s m ⇒ (λx:nat. times @ x @ ((p @ m) @ x))
```


Recall that times is a curried function for multiplication represented as a closed
term for simplicity. The type indicates that power takes a natural number as
a compile-time argument and computes a residual run-time function from nat to
nat. Otherwise the structure is very similar to the power function in its implicit
formulation from Section 5.3. As we will see in Section 6.3 we can translate this to
Mini-ML by inserting a box constructor when an immediate subexpression of a

compile-time term (overlined) is a run-time term (underlined). Conversely, when a
compile-time term appears as an immediate subexpression of a run-time term we
insert an unbox1 constructor. It is easy to see that in this example we obtain the
power function in implicit form, exactly as in Section 5.3:


```
power ≡ fix p:nat → □(nat → nat).
 λn:nat. case n
 of z ⇒ box (λx:nat. s z)
 | s m ⇒ box (λx:nat. times x (unbox1 (p m) x))
```


### 6.2 Typing Rules


The typing rules of the two-level λ-calculus simultaneously verify staging and standard type-correctness, just as our explicit and implicit systems. We have two
judgments:


```
∆; Γ ⊢ [r] e : τ expression e has run-time type τ
∆ ⊢ [c] e : σ expression e has compile-time type σ
```


A compile-time expression can never depend on a run-time variable. Therefore,
compile-time typing depends only on a compile-time context. A run-time expression
may have embedded compile-time subexpressions and therefore carries compile-time
variables (in ∆) as well as run-time variables in Γ.
**Functions**

```
x:τ in Γ
 tpr var
∆; Γ ⊢ [r] x : τ

∆; (Γ, x:τ2) ⊢ [r] e : τ
 tpr lam
∆; Γ ⊢ [r] λx:τ2. e : τ2 → τ
```

**Products**

```
∆; Γ ⊢ [r] e1 : τ2 → τ ∆; Γ ⊢ [r] e2 : τ2
 tpr app
∆; Γ ⊢ [r] e1 @ e2 : τ

∆; Γ ⊢ [r] e1 : τ1 ∆; Γ ⊢ [r] e2 : τ2
 tpr pair
∆; Γ ⊢ [r] ⟨ e1, e2 ⟩ : τ1 × τ2

∆; Γ ⊢ [r] e : τ1 × τ2
 tpr fst
∆; Γ ⊢ [r] fst e : τ1

∆; Γ ⊢ [r] e : τ1 × τ2
 tpr snd
∆; Γ ⊢ [r] snd e : τ2

 tpr unit
∆; Γ ⊢ [r] ⟨⟩ : 1
```

**Natural Numbers**

```
 tpr z
∆; Γ ⊢ [r] z : nat

∆; Γ ⊢ [r] e : nat
 tpr s
∆; Γ ⊢ [r] s e : nat

∆; Γ ⊢ [r] e1 : nat ∆; Γ ⊢ [r] e2 : τ ∆; (Γ, x : nat) ⊢ [r] e3 : τ
 tpr case
∆; Γ ⊢ [r] (case e1 of z ⇒ e2 | s x ⇒ e3) : τ
```


**Recursion**

```
∆; (Γ, x:τ) ⊢ [r] e : τ
 tpr fix
∆; Γ ⊢ [r] fix x:τ. e : τ
```

**Phase Transitions**

```
∆ ⊢ [c] e : τ
 down
∆; Γ ⊢ [r] e : τ

∆; · ⊢ [r] e : τ
 up
∆ ⊢ [c] e : τ
```

**Functions** / **Products**

```
∆ ⊢ [c] e1 : σ2 → σ ∆ ⊢ [c] e2 : σ2
 tpc app
∆ ⊢ [c] e1 @ e2 : σ

∆ ⊢ [c] e1 : σ1 ∆ ⊢ [c] e2 : σ2
 tpc pair
∆ ⊢ [c] ⟨ e1, e2 ⟩ : σ1 × σ2

y:σ in ∆
 tpc var
∆ ⊢ [c] y : σ

∆, y:σ2 ⊢ [c] e : σ
 tpc lam
∆ ⊢ [c] λy:σ2. e : σ2 → σ

∆ ⊢ [c] e : σ1 × σ2
 tpc fst
∆ ⊢ [c] fst e : σ1

∆ ⊢ [c] e : σ1 × σ2
 tpc snd
∆ ⊢ [c] snd e : σ2

 tpc unit
∆ ⊢ [c] ⟨⟩ : 1
```

**Natural Numbers**

```
 tpc z
∆ ⊢ [c] z : nat

∆ ⊢ [c] e : nat
 tpc s
∆ ⊢ [c] s e : nat
```

**Recursion**

```
∆ ⊢ [c] e1 : nat ∆ ⊢ [c] e2 : σ ∆, y : nat ⊢ [c] e3 : σ
 tpc case
∆ ⊢ [c] (case e1 of z ⇒ e2 | s y ⇒ e3) : σ

∆, y:σ ⊢ [c] e : σ
 tpc fix
∆ ⊢ [c] fix y:σ. e : σ
```


Note that we remove run-time assumptions at the down rule, while in [Nielson
and Nielson 1992] this is done later at the up rule, via a rule like:

∆; · ⊢ [r] e : τ up
∆; Γ ⊢ [c] e : τ


Our change is justified since, by the structure of their rules, such assumptions can
never be used in the compile-time deduction in between.


### 6.3 Translation to Implicit Language

The translation to Mini-ML is now very simple. We translate both run-time

and compile-time Mini-ML fragments directly, and insert, box and unbox1 to
represent the changes between phases. We define two mutually recursive functions
to do this: ∥· ∥ is the run-time translation and | · | is the compile-time translation.
We overload this notation by using it for types, terms, and contexts. We write e
and e to match any term whose top constructor matches the phase annotation.
Type Translation


∥nat∥ = nat |nat| = nat
∥τ1 → τ2∥ = ∥τ1∥→∥τ2∥ |σ1 → σ2| = |σ1| →|σ2|
∥τ1 × τ2∥ = ∥τ1∥× ∥τ2∥ |σ1 × σ2| = |σ1| × |σ2|
∥1∥ = 1 |1| = 1
|τ | = ∥τ ∥


Term Translation
∥x∥ = x |y| = y
∥λx:τ. e∥ = λx:∥τ ∥. ∥e∥ |λy:σ. e| = λy:|σ|. |e|
∥e1 @ e2∥ = ∥e1∥∥e2∥ |e1 @ e2| = |e1| |e2|
∥fix x:τ. e∥ = fix x:∥τ ∥. ∥e∥ |fix y:σ. e| = fix y:|σ|. |e|
∥⟨ e1, e2 ⟩∥ = ⟨∥e1∥, ∥e2∥⟩ |⟨ e1, e2 ⟩| = ⟨|e1|, |e2|⟩
∥fst e∥ = fst ∥e∥ |fst e| = fst |e|
∥snd e∥ = snd ∥e∥ |snd e| = snd |e|
∥⟨⟩∥ = ⟨⟩ |⟨⟩| = ⟨⟩
∥z∥ = z |z| = z
∥s e∥ = s ∥e∥ |s e| = s |e|


∥case e1 of z ⇒ e2 | s x ⇒ e3∥ =
case ∥e1∥ of z ⇒∥e2∥ | s x ⇒∥e3∥


|case e1 of z ⇒ e2 | s y ⇒ e3| =
case |e1| of z ⇒|e2| | s y ⇒|e3|


∥e∥ = unbox1 |e| |e| = box ∥e∥


Context Translation
∥· ∥ = · | · | = ·
∥Γ, x:τ ∥ = ∥Γ∥, x:∥τ ∥ |∆, y:σ| = |∆|, y:|σ|


### 6.4 Equivalence of Binding Time Correctness and Modal Correctness


In this section we show that binding-time correctness is equivalent to modal correctness of the translation to Mini-ML . Note that even though we use ∆and Γ


rectness of the translation to Mini-ML . Note that even though we use ∆and Γ

to denote contexts, the implicit language Mini-ML employs context stacks, where


to denote contexts, the implicit language Mini-ML employs context stacks, where

⊙; Γ1; . . . ; Γn is abbreviated as Γ1; . . . ; Γn.


#### Theorem 15 (Conservative Embedding).


(1) If ∥e∥ = M then:
(a) if ∆; Γ ⊢ [r] e : τ then |∆|; ∥Γ∥⊢ [i] M : ∥τ ∥;
(b) if |∆|; ∥Γ∥⊢ [i] M : A then |∆|; ∥Γ∥⊢ [r] e : τ with ∥τ ∥ = A.


(2) If |e| = M then:
(a) if ∆ ⊢ [c] e : σ then |∆| ⊢ [i] M : |σ|;
(b) if |∆| ⊢ [i] M : A then ∆ ⊢ [c] e : σ with |σ| = A.


#### Proof. By simultaneous induction on the definitions of ∥e∥ and |e|. Note that
we can take advantage of strong inversion properties, since we have exactly one
typing rule for each term constructor in Mini-ML and Mini-ML2, plus the up and

down rules to connect the ⊢ [c] and ⊢ [r] judgments.
We only show the two cases involving the up and down rules since all others are
easy.
Case: ∥e∥ = unbox1 |e|, part 1a.


∆; Γ ⊢ [r] e : τ assumption
∆ ⊢ [c] e : τ by inversion (rule down)
|∆| ⊢ [i] |e| : ∥τ ∥ by i.h. 2a
|∆|; ∥Γ∥⊢ [i] unbox1 |e| : ∥τ ∥ by rule tpi unbox


Case: ∥e∥ = unbox1 |e|, part 1b.

|∆|; ∥Γ∥⊢ [i] unbox1 |e| : ∥τ ∥ assumption
|∆| ⊢ [i] |e| : ∥τ ∥ by inversion (rule tpi unbox)
∆ ⊢ [c] e : τ by i.h. 2b
∆; Γ ⊢ [r] e : τ by rule down


Case: |e| = box ∥e∥, part 2a.


∆ ⊢ [c] e : τ assumption
∆; · ⊢ [r] e : τ by inversion (rule up)
|∆|; · ⊢ [i] ∥e∥ : ∥τ ∥ by i.h. 1a
|∆| ⊢ [i] box ∥e∥ : ∥τ ∥ by rule tpi box


Case: |e| = box ∥e∥, part 2b.


|∆| ⊢ [i] box ∥e∥ : ∥τ ∥ assumption
|∆|; · ⊢ [i] ∥e∥ : ∥τ ∥ by inversion (rule tpi box)
∆; · ⊢ [r] e : τ by i.h. 1b
∆ ⊢ [c] e : τ by rule up


The translation and proof can be easily generalized from a two-level language to
a B-level language [Nielson and Nielson 1992] with an infinite linear ordering. In
this case the image of the translation on well-typed terms is exactly the fragment
Mini-MLK [, where][ unbox][n] [is restricted to][ n][ = 1. This fragment corresponds to a]

weaker modal logic, K, in which we drop the assumption in S4 that the accessibility
relation is reflexive and transitive [Martini and Masini 1996], and which we discussed
briefly in Section 2. Thus a corollary of the generalized theorem is that Mini-MLK

is equivalent to an infinite linear B-level language, since the translation is then a
bijection which preserves correctness of typing. If we further restrict Mini-MLK [so]

that rule tpi box is only allowed when we have exactly one context in the context
stack, then we obtain an exact correspondance with the two-level language, but
this does not seem correspond to a previously studied logic.


## 7. EXAMPLES


We now present some standard examples from partial evaluation to illustrate the
expressiveness of our language Mini-ML . We use let x = E1 in E2 to introduce

(non-polymorphic) top-level definitions; it may be considered syntactic sugar for
(λx:A. E2) E1.


7.1 Ackermann’s Function


We now present a program for calculating Ackermann’s function that specializes to
the first argument. It is based on the following program:


```
fix acker:nat → nat → nat.
 λm:nat. case m
 of z ⇒ λn:nat. s n
 | s m ′ ⇒ λn:nat. case n
 of z ⇒ acker m ′ (s z)
 | s n ′ ⇒ acker m ′ (acker m n ′)
```


Now, if we attempt to directly insert the modal constructors to divide this program into two stages, we get the following:


```
fix acker:nat → □(nat → nat).
 λm:nat. case m
 of z ⇒ box (λn:nat. s n)
 | s m ′ ⇒ box (λn:nat. case n
 of z ⇒ (unbox1 (acker m ′)) (s z)
 | s n ′ ⇒ (unbox1 (acker m ′))((unbox1(acker m)) n ′))
```


Unfortunately, when applied to the first argument, this function generally will not
terminate. This is a common problem in partial evaluation, and the usual solution
is to employ memoization during specialization, which works for many programs.
Here we will simply note that the problem in this case is a recursive call to acker m
while calculating acker m, which can be removed by adding an additional fixpoint
as follows.


```
fix acker:nat → □(nat → nat).
 λm:nat. case m
 of z ⇒ box (λn:nat. s n)
 | s m ′ ⇒ box (fix ackm. λn:nat.
 case n
 of z ⇒ (unbox1 (acker m ′)) (s z)
 | s n ′ ⇒ (unbox1 (acker m ′)) (ackm n ′))
```


This function will always terminate. The recursive applications appearing inside unbox1 constructors are evaluated when the first argument is given. The
compilation of this function to Mini-MLe [makes this more explicit:]


```
fix acker:nat → □(nat → nat).
 λm:nat. case m
 of z ⇒ box (λn:nat. s n)
 | s m ′ ⇒ let box f = acker m ′ in
 let box g = acker m ′ in
 box (fix ackm. λn:nat.
 case n of z ⇒ f (s z)
 | s n ′ ⇒ g (ackm n ′))
```


Notice that acker m ′ is unnecessarily calculated twice. This would be avoided if
memoization was employed during the compilation or if we had explicitly bound a
variable to the result of this computation.


### 7.2 Inner Products


In [Gl¨uck and Jørgensen 1995] the calculation of inner products is given as an
example of a program with more than two phases. We now show how this example
can be coded in Mini-ML . We assume a data type vector in the example, along

with a function sub:nat → vector → nat to access the elements of a vector.
Then, the inner product example without staging is expressed in Mini-ML as
follows:


```
fix ip:nat → vector → vector → nat.
 λn:nat. case n
 of z ⇒ λv:vector. λw:vector. z
 | s n ′ ⇒ λv:vector. λw:vector.
 plus (times (sub n v) (sub n w))
 (ip n ′ v w)
```


We add in, box and unboxi to obtain a function with three computation
stages which is shown in Figure 1. We assume a function liftnat as defined earlier
and a function sub ′ :nat → (vector → nat) which is a specializing version of sub,
that perhaps precomputes some pointer arithmetic based on the array index. We
first define a staged version times ′ of times which avoids the multiplication in the
specialization if the first argument is zero. This will speed up application of iprod ′

to its third argument, particularly in the case that the second argument is a sparse
vector.


let times ′ : (nat → (nat → nat)) =
box (λm:nat. case m
of z ⇒ box (λn:nat. z)
| s m ′ ⇒ box (λn:nat. times n (unbox1 (liftnat m))))
in let iprod ′ = fix ip:nat → (vector → (vector → nat)).
λn:nat. case n
of z ⇒ box (λv:vector. box (λw:vector. z))
| s n ′ ⇒ box (λv:vector. box (λw:vector.
plus (unbox1 (unbox1 times ′ (unbox1 (sub ′ n) v))
(unbox2 (sub ′ n) w))
(unbox1 (unbox1 (ip n ′ ) v) w)))
in let iprod3 : vector → (vector → nat) = unbox0(iprod ′ 3)
in let iprod3a : vector → nat = unbox0 (iprod3 [7, 0, 9])
in let iprod3b : vector → nat = unbox0 (iprod3 [7, 8, 0])
in . . .


Fig. 1. Staged code for inner product.


The last three lines show how to execute the result of a specialization using
unbox0 (corresponding to eval in Lisp). Also, the occurrence of unbox2 indicates
code used at the third stage but generated at the first. These two aspects could
not be expressed within the multi-level language in [Gl¨uck and Jørgensen 1995].
Note the erasure of the unboxi and box constructors in iprod ′ leaves the unstaged code, except that we used a different version of multiplication. The operational semantics of the two programs is of course quite different.


### 7.3 Regular Expression Matching


We now present a program for regular expression matching that specializes to a
particular regular expression. We use the full Standard ML language, augmented
with our modal constructors. Our program is based on the non-specializing one
in Figure 2, which makes use of a continuation function that is called with the remaining input if the current matching succeeds. We assume the following datatype
declaration:


```sml
datatype regexp
 = Empty
 | Plus of regexp * regexp
 | Times of regexp * regexp
 | Star of regexp
 | Const of string
```


Note that there is a recursive call to acc (Star(r)) in the case for acc (Star(r))
which we can transform using a local definition, similar to the fix introduced in
the Ackermann function example. This must be done so that specialization with
respect to the regular expression terminates. The resulting code for this case is:


```sml
| acc (Star(r)) k s =
 let fun accStar k s =
 k s orelse
 acc r
 (fn ss => if s = ss then false
```


(* val acc : regexp -> (string list -> bool) -> (string list -> bool) *)

fun acc (Empty) k s = k s

| acc (Plus(r1,r2)) k s = acc r1 k s orelse

acc r2 k s

| acc (Times(r1,r2)) k s =

acc r1 (fn ss => acc r2 k ss) s

| acc (Star(r)) k s =

k s orelse

acc r (fn ss => if s = ss then false

else acc (Star(r)) k ss) s

| acc (Const(str)) k (x::s) =

(x = str) andalso k s

| acc (Const(str)) k (nil) = false


(* val accept : regexp -> (string list -> bool) *)

fun accept r s =

acc r (fn nil => true | (x::l) => false) s


Fig. 2. Unstaged regular expression matcher


else accStar k ss)
s
in
accStar k s
end


Then, we can add in modal constructors to get the staged program in Figure 3
with the following types (using [A] here to represent A, following the syntax of
PML [Wickline et al. 1998])


```
val acc2: regexp -> [(string list -> bool) -> (string list -> bool)]
val accept2: regexp -> [string list -> bool]
```


These types indicate that the required staging is achieved by the program. Inserting the modal constructors requires breaking up the function arguments, but is
otherwise relatively straightforward. We use ‘ for box and ^ for unbox1. More
generally, we suggest using ^n for unboxn.
We can now use our compilation to the explicit language Mini-MLe [to get an]

equivalently staged program. We can then further translate to a program in pure
Standard ML, which is staged in the same way, but without the modal annotations,
as shown in Figure 4. It is unnecessary to replace [A] by unit -> A in this case,
since the code constructor (‘) is only applied to values. We show this program only
to demonstrate the staging described by the the modal annotated program. The
program in Mini-MLe [has the potential to be more efficient, since optimized code]

can be generated by a sophisticated implementation.


## 8. RELATED WORK

Our modal λ□→e -calculus is originally based on the modal λ-calculus presented by
Bierman and de Paiva [Bierman and de Paiva 1996] and used by Pfenning and


(* val acc2 : regexp -> [(string list -> bool) -> (string list -> bool)] *)

fun acc2 (Empty) = ‘ fn k => fn s => k s

| acc2 (Plus(r1,r2)) = ‘ fn k => fn s =>

^(acc2 r1) k s orelse

^(acc2 r2) k s

| acc2 (Times(r1,r2)) = ‘ fn k => fn s =>

^(acc2 r1) (fn ss => ^(acc2 r2) k ss) s

| acc2 (Star(r)) = ‘ fn k => fn s =>

let fun acc2Star k s =

k s orelse

^(acc2 r)

(fn ss => if s = ss then false

else acc2Star k ss)

s

in

acc2Star k s

end

| acc2 (Const(str)) = ‘ fn k =>

(fn (x::ss) =>

(x = ^(lift_string str))

andalso k ss

| nil => false)


(* val accept2 : regexp -> [string list -> bool] *)

fun accept2 r = ‘ fn s =>

^(acc2 r) (fn nil => true | (x::l) => false) s


Fig. 3. Modally staged regular expression matcher


Wong [Pfenning and Wong 1995], who call it the “explicit system”. Our calculus
avoids the use of simultaneous substitution by using both a modal context and an
ordinary one, following the sequent calculi proposed by Andreoli [Andreoli 1992]
for linear logic and by Girard [Girard 1993] for LU. The result is similar to the
linear λ-calculus formulated by Wadler [Wadler 1993]. In separate work reported
in [Pfenning and Davies 2000] we show how our calculus and associated natural
deduction system can be carefully constructed following the methodology of MartinL¨of [Martin-L¨of 1996] and also show how to account for modal possibility using two
forms of conclusion.
The language Mini-ML□e is constructed by combining λ□→e and Mini-ML [Cl´ement
et al. 1986]. The language Mini-ML□ is based on the "implicit" modal λ-calculus


et al. 1986]. The language Mini-ML is based on the “implicit” modal λ-calculus

presented in [Pfenning and Wong 1995], which uses a stack of ordinary contexts
rather than two contexts. Mini-ML avoids the pop structural rule of [Pfenning


rather than two contexts. Mini-ML avoids the pop structural rule of [Pfenning

and Wong 1995], which is difficult to motivate from the point of view of natural deduction, by instead removing contexts from the stack at the E rule. The
compilation from Mini-ML to Mini-MLe [is inspired by one direction of the proof]

of equivalence between the two calculi given in [Pfenning and Wong 1995]. Systems similar to the implicit modal λ-calculus of [Pfenning and Wong 1995] have


to Mini-ML


```sml
(* val acc3 : regexp -> (string list -> bool) -> (string list -> bool) *)
fun acc3 (Empty) = (fn k => fn s => k s)
 | acc3 (Plus(r1,r2)) =
 let val a1 = acc3 r1
 val a2 = acc3 r2
 in
 (fn k => fn s => a1 k s orelse a2 k s)
 end
 | acc3 (Times(r1,r2)) =
 let val a1 = acc3 r1
 val a2 = acc3 r2
 in
 (fn k => fn s => a1 (fn ss => a2 k ss) s)
 end
 | acc3 (Star(r1)) =
 let val a1 = acc3 r1
 fun acc3Star k s =
 k s orelse
 a1 (fn ss => if s = ss then false
 else acc3Star k ss)
 s
 in
 (fn k => fn s => acc2 k s)
 end
 | acc3 (Const(str)) =
 (fn k => (fn (x::s) => (x = str) andalso k s
 | nil => false))

(* val accept3 : regexp -> (string list -> bool) *)
fun accept3 r =
 acc3 r (fn nil => true | (x::l) => false)
```


Fig. 4. Pure SML staged regular expression matcher


been proposed by Martini and Masini [Martini and Masini 1996], who introduce a
simple reduction semantics, and Bourghuis [Borghuis 1994], who considers modal
pure type systems. None of the prior work on modal λ-calculi has considered the
relationship to computation staging.
Partly motivated by a previous version of the current paper [Davies and Pfenning 1996], Goubault-Larrecq [Goubault-Larrecq 1996; Goubault-Larrecq 1997] has
proposed a formulation of modal λ-calculi using explicit substitutions. While this
system has some interesting properties as a calculus, in particular giving a finer
grained analysis of reduction and equality, it is unclear how this is relevant to the
design of a programming language with staging primitives.
Despite some superficial similarities, our code types are quite different from
Moggi’s computational types based on monads [Moggi 1989; Moggi 1991] which
only distinguish values from computations and do not allow expression of stage


separation. Moreover, our intended implementation of code is intensional, since we
wish to allow refinements of our semantics to optimize code, while Moggi’s computations are extensional with evaluation as the only operation. In other work [Pfenning
and Davies 2000] we have been able to explain computational types cleanly in our
framework via a combination of the intuitionistic possibility operator and necessity. This follows an earlier suggestion by Kobayashi [Kobayashi 1997] and a related
investigation by Benton, Bierman and de Paiva [Benton et al. 1998] who establish
a connection between the computational λ-calculus and lax logic [Fairtlough and
Mendler 1997].
Another application of a modal λ-calculus to capture intensionality is reported
in [Despeyroux et al. 1997]. This differs from our application in that it provides
a primitive recursion construct for examining terms with types of the form A.
It also captures extensionality as given by the local expansions, thus obtaining a
calculus suitable as a meta-logical framework, that is, a logical framework in which
we can reason about the specified logics. The modal operator here serves to avoid
the usual paradoxes which would arise if we incorrectly identify an expression with
its denotation.
A further applicaiton of modal λ-calculi is to capture complexity classes such as
polynomial-time computation [Hofmann 1998; Hofmann 2000] by restricting recursion to terms with types of the form A.
We have shown how some standard examples of specialization can be expressed in
Mini-ML . More complicated examples might require more advanced techniques to


Mini-ML . More complicated examples might require more advanced techniques to

achieve the desired staging, such as the binding-time improvements used in partial
evaluation. Memoizing when generating code is another useful technique used in
partial evaluation, and [Wickline et al. 1998] shows how this technique can be programmed in a language with modal types. In general, we expect that any program
that can be sucessfully partially evaluated should be able to be manually staged by
the programmer in a language based on Mini-ML, although more experiments need


the programmer in a language based on Mini-ML, although more experiments need

to be conducted to determine how practical this is for large programs. See [Birkedal
and Welinder 1993] for a description of a realistic partial evaluator for Standard
ML and [Jones et al. 1993] for an overview of standard techniques and examples of
partial evaluation.
One possible criticism of our languages is that they only manipulate closed code
during execution, which restricts the staging that can be expressed compared to
the two-level languages used in partial evaluation such as that proposed by Gomard
and Jones [Gomard and Jones 1991]. This is solved in Mini-ML by λ-abstracting


and Jones [Gomard and Jones 1991]. This is solved in Mini-ML by λ-abstracting

code expressions over their free variables, and then later generating an application
to the actual variables. This results in a number of variable for variable β-redices in
the generated code in our examples. Of course, a lower level implementation could
reduce these redices for efficiency, but this is not reflected in the language semantics.
From a practical point of view, the reason for only treating closed code is that we
need to be able to evaluate code without danger of encountering unbound variables.
This is in contrast to the binding-time languages used in partial evaluation, which
allow manipulation of code containing free variables, but do not support evaluation
of code as a construct within the language. Instead, evaluation of the result of
partial evaluation is an external operation applied only to whole programs, the
properties of which have been studied separately by Jones [Jones 1992].


In other work [Davies 1996], one of the present authors has shown that the ⃝
(“next”) operator from non-branching temporal logic exactly models the looser correctness criterion used in partial evaluation. Interestingly, the resulting languages
are unsound when general references or value carrying exceptions are added, since
these features allow a code expression with free variables to escape the binders
for those variables. The language with ⃝ corresponds closely to Mini-MLK [(see]

Section 6.4) except that it has the looser correctness criterion. Logically in
Mini-ML [exactly corresponds to][ ⃝] [in][ branching][ temporal logic, so the looser cri-]


Mini-MLK [exactly corresponds to][ ⃝] [in][ branching][ temporal logic, so the looser cri-]

terion is exactly captured by the move from branching to non-branching temporal
logic.


Taha and Sheard [Taha and Sheard 1997] have directly constructed a language
similar to Mini-ML which allows manipulation of code with free variables as well

as type-safe evaluation, but their original design proved to be unsound in that free
variables may be encountered during evaluation. This is fixed in [Taha et al. 1998],
resulting in a language called Meta-ML which is sound in the absence of references
and exceptions, but it seems more operationally, rather than logically motivated.
More recent work on Meta-ML has concentrated on an idealized language [Moggi
et al. 1999] and makes direct use of the results in the previous version of this
paper [Davies and Pfenning 1996] as well as [Davies 1996].


Taha and Sheard [Taha and Sheard 1997] have directly constructed a language
similar to Mini-ML which allows manipulation of code with free variables as well


Over the last few years there has been a lot of interest in run-time code generation
in high-level languages. Engler, Hsieh and Kaashoek [Engler et al. 1996] describe
an extension of the progamming language C called ‘C (pronounced “tick C”) which
uses similar mechanisms to Mini-ML to achieve computation staging. However,


uses similar mechanisms to Mini-ML to achieve computation staging. However,

the type system lacks the modal restriction on variables, so it allows variables to
be used when their values are not available, which may result in incorrect results
or runtime errors. Consel and No¨el [Consel and No¨el 1996] describe a system called
Tempo which allows both partial evaluation and run-time code generation for the
C language. Standard binding-time analysis techniques are used, along with separate annotations to describe where run-time specialization should be done. These
annotations roughly correspond to the unbox0 construct in Mini-ML, while the


annotations roughly correspond to the unbox0 construct in Mini-ML, while the

annotations resulting from the binding-time analysis roughly correspond to the box
and unbox1 constructs, although the restriction of Mini-ML to closed code means


and unbox1 constructs, although the restriction of Mini-ML to closed code means

that this correspondence is not exact. Leone and Lee [Leone and Lee 1994; Lee and
Leone 1996] describe a small ML-like language and a corresponding implementation
called Fabius which treats curried functions as run-time code generators, using a
new form of binding-time analysis. The staging achieved is quite different to that
obtained using ordinary binding-time analysis, and one of the original motivations
for the current work was to allow a formal characterization of this staging. Fabius
also uses a very fast form of run-time code generation called deferred compilation.


Deferred compilation has also recently been used by Wickline, Lee and Pfenning [Wickline et al. 1998] as an implementation technique for a language based
on Mini-MLe [called PML which includes most of core SML and performs run-time]

code generation based on modal types. The extension to core SML was very smooth
even though the language includes polymorphism, datatypes, references and arrays.
A simple compiler for this language has been completed, and work is continuing on
improved implementations.


Deferred compilation has also recently been used by Wickline, Lee and Pfenning [Wickline et al. 1998] as an implementation technique for a language based
on Mini-ML [called PML which includes most of core SML and performs run-time]


## 9. CONCLUSION AND FUTURE WORK


In this paper we have proposed a logical interpretation of binding times and staged
computation in terms of the intuitionistic modal logic S4. We first presented the
λ□→e -calculus, and formally demonstrated the sense in which it captures staging.
We then extended this to the explicit language Mini-MLe [(including recursion,]

natural numbers, and products) and presented its natural operational semantics.
We continued by defining an implicit language Mini-ML which might serve as the


We continued by defining an implicit language Mini-ML which might serve as the

core for an extension of a language with the complexity of Standard ML, and which
is syntactically similar to both Lisp’s backquote and comma notation, as well as
the languages used in partial evaluation. The operational semantics of Mini-ML

is given by a type-preserving compilation to Mini-MLe [. Further, Mini-ML] gener
alizes Nielson & Nielson’s two-level functional language [Nielson and Nielson 1992]
which is demonstrated by a conservative embedding theorem, an important technical result of this paper.
Our approach provides a general, logically motivated framework for staged computation that includes aspects of both partial evaluation and run-time code generation. As such it allows efficient code to be generated within a declarative style
of programming, and provides an automatic check that the intended staging is
achieved.
Our investigation remains at a relatively abstract level, thus providing a general
framework in which various staging mechanisms may be studied from a new point of
view. We implemented the original interpreter for Mini-ML in the logic program


is given by a type-preserving compilation to Mini-ML


e [. Further, Mini-ML]


view. We implemented the original interpreter for Mini-ML in the logic program
ming language Elf [Pfenning 1991], thus allowing us to perform small experiments
at this abstract level. Concrete instances such as partial evaluation, run-time code
generation, or macro expansion will require some additional considerations for their
effective use and efficient implementation. The application to run-time code generation appears particularly promising and is described in more detail, including an
extended example, in work by the current authors in conjunction with Wickline and
Lee [Wickline et al. 1998]. We hope that future design and implementation work
will lead to a practical full-scale programming language with computation staging
based on modal types.


ACKNOWLEDGMENTS

The work described here has benefited from discussions with too many colleagues
to acknowledge them here individually. We would like to particularly thank Olivier
Danvy, Peter Lee, Philip Wickline and the anonymous referees for numerous fruitful
discussions and suggestions.


REFERENCES


Andreoli, J.-M. 1992. Logic programming with focusing proofs in linear logic. Journal of
Logic and Computation 2, 3, 197–347.

Benton, P. N., Bierman, G. M., and de Paiva, V. C. V. 1998. Computational types from
a logical perspective. Journal of Functional Programming 8, 2 (March), 177–193.

Bierman, G. and de Paiva, V. 1996. Intuitionistic necessity revisited. Technical Report
CSRP-96-10 (June), School of Computer Science, University of Birmingham.

Birkedal, L. and Welinder, M. 1993. Partial evaluation of Standard ML. Master’s thesis,
University of Copenhagen, Department of Computer Science. Available as Technical Report


DIKU-report 93/22.

Borghuis, T. 1994. Coming to Terms with Modal Logic: On the Interpretation of Modalities in Typed λ-calculus. Ph. D. thesis, Eindhoven University of Technology.

Chellas, B. 1980. Modal Logic: an Introduction. Cambridge University Press, Cambridge
and New York.

Cl´ement, D., Despeyroux, J., Despeyroux, T., and Kahn, G. 1986. A simple applicative language: Mini-ML. In Proceedings of the 1986 Conference on LISP and Functional
Programming (LFP’86) (1986), pp. 13–27. ACM Press.

Consel, C. and No¨el, F. 1996. A general approach for run-time specialization and its
application to C. In Proceedings of the 23rd Annual ACM SIGPLAN-SIGACT Symposium
on Principles of Programming Languages (POPL’96) (Jan. 1996), pp. 145–156.

Davies, R. 1996. A temporal-logic approach to binding-time analysis. In E. Clarke Ed.,
Proceedings of the Eleventh Annual Symposium on Logic in Computer Science (LICS’96)
(July 1996), pp. 184–195.

Davies, R. and Pfenning, F. 1996. A modal analysis of staged computation. In Proceedings
of the 23rd Annual ACM SIGPLAN-SIGACT Symposium on Principles of Programming
Languages (POPL’96) (Jan. 1996), pp. 258–270.

Despeyroux, J., Pfenning, F., and Sch¨urmann, C. 1997. Primitive recursion for higherorder abstract syntax. In R. Hindley Ed., Proceedings of the Third International Conference on Typed Lambda Calculus and Applications (TLCA’97) (Nancy, France, April 1997),
pp. 147–163. Springer-Verlag LNCS 1210. An extended version is available as Technical
Report CMU-CS-96-172, Carnegie Mellon University.

Engler, D. R., Hsieh, W. C., and Kaashoek, M. F. 1996. ‘C: A language for high-level,
efficient, and machine-independent dynamic code generation. In Proceedings of the 23rd
Annual ACM SIGPLAN-SIGACT Symposium on Principles of Programming Languages
(POPL’96) (Jan. 1996), pp. 131–144.

Fairtlough, M. and Mendler, M. 1997. Propositional lax logic. Information and Computation 137, 1 (Aug.), 1–33.

Girard, J.-Y. 1993. On the unity of logic. Annals of Pure and Applied Logic 59, 201–217.

Gl¨uck, R. and Jørgensen, J. 1995. Efficient multi-level generating extensions for program
specialization. In S. Swierstra and M. Hermenegildo Eds., Programming Languages,
Implementations, Logics and Programs (PLILP’95) (Sept. 1995), pp. 259–278. SpringerVerlag LNCS 982.

Gomard, C. and Jones, N. 1991. A partial evaluator for the untyped lambda-calculus.
Journal of Functional Programming 1, 1 (January), 21–69.

Goubault-Larrecq, J. 1996. On computational interpretations of the modal logic S4,
parts I–III. Technical Reports 1996-33,34,35, Institut f¨ur Logik, Komplexit¨at und Deduktionssysteme, Universit¨at Karlsruhe, Karlsruhe, Germany.

Goubault-Larrecq, J. 1997. On computational interpretations of the modal logic S4 IIIb. confluence, termination of the λevQH-calculus. Technical Report 3164 (May), INRIA,
France.

Hatcliff, J. 1995. Mechanically verifying the correctness of an offline partial evaluator.
In M. Hermenegildo and S. Swierstra Eds., Proceedings of the 7th International Symposium on Programming Languages: Implementations, Logics and Programs (PLILP’95)
(Utrecht, The Netherlands, September 1995), pp. 279–298. Springer-Verlag LNCS 982.

Hofmann, M. 1998. A mixed modal/linear lambda calculus with applications to BellantoniCook safe recursion. In M. Nielsen and W. Thomas Eds., Computer Science Logic
(CSL’97): Annual Conference of the EACSL (Selected Papers) (Aarhus, Denmark, Aug.
1998), pp. 275–294. Springer-Verlag LNCS 1414.

Hofmann, M. 2000. Programming languages capturing complexity classes. ACM SIGACT
News 31, 1 (March), 31–42.

Jones, N. D. 1992. Efficient algebraic operations on programs. In M. Nivat, C. Rattray, T. Rus, and G. Scollo Eds., Algebraic Methodology and Software Technology (AMAST’91): Proc. of the Second International Conference, pp. 393–420. London:


Springer. A version appears as a chapter in [Jones et al. 1993].

Jones, N. D., Gomard, C., and Sestoft, P. 1993. Partial Evaluation and Automatic
Program Generation. Prentice Hall International, International Series in Computer Science.

Jørring, U. and Scherlis, W. L. 1986. Compilers and staging transformations. In Conference Record of the Thirteenth Annual ACM Symposium on Principles of Programming
Languages (POPL’86) (St. Petersburg Beach, Florida, Jan. 1986), pp. 86–96.

Keppel, D., Eggers, S. J., and Henry, R. R. 1993. A case for runtime code generation.
Technical Report TR 93-11-02 (Nov.), Department of Computer Science and Engineering,
University of Washington.

Kobayashi, S. 1997. Monad as modality. Theoretical Computer Science 175, 29–74.

Kripke, S. A. 1963. Semantic analysis of modal logic. I: Normal propositional calculi.
Zeitschrift f¨ur Mathematische Logik und Grundlagen der Mathematik 9, 67–96.

Lee, P. and Leone, M. 1996. Optimizing ML with run-time code generation. In Proceedings
of the ACM SIGPLAN Conference on Programming Language Design and Implementation
(PLDI’96) (Philadelphia, Pennsylvania, May 1996), pp. 137–148.

Leone, M. and Lee, P. 1994. Lightweight run-time code generation. In Proceedings of the
Workshop on Partial Evaluation and Semantics-based Program Manipulation (PEPM’94)
(Orlando, Florida, June 1994). An earlier version appears as Carnegie Mellon School of
Computer Science Technical Report CMU-CS-93-225, November 1993.

Martin-L¨of, P. 1996. On the meanings of the logical constants and the justifications of
the logical laws. Nordic Journal of Philosophical Logic 1, 1, 11–60.

Martini, S. and Masini, A. 1996. A computational interpretation of modal proofs. In
H. Wansing Ed., Proof theory of Modal Logics, pp. 213–241. Kluwer. Workshop proceedings.

Moggi, E. 1989. Computational lambda calculus and monads. In Proceedings of the Fourth
Symposium on Logic in Computer Science (LICS’89) (Asilomar, California, June 1989),
pp. 14–23. IEEE Computer Society Press.

Moggi, E. 1991. Notions of computation and monads. Information and Computation 93, 1,
55–92.

Moggi, E., Taha, W., Benaissa, Z.-E.-A., and Sheard, T. 1999. An idealized MetaML:
Simpler, and more expressive. In Proceedings of the European Symposium on Programming
(Amsterdam, March 1999), pp. 193–207.

Nielson, F. and Nielson, H. R. 1992. Two-Level Functional Languages. Cambridge University Press.

Palsberg, J. 1993. Correctness of binding time analysis. Journal of Functional Programming 3, 3 (July), 347–363.

Pfenning, F. 1991. Logic programming in the LF logical framework. In G. Huet and
G. Plotkin Eds., Logical Frameworks (1991), pp. 149–181. Cambridge University Press.

Pfenning, F. and Davies, R. 2000. A judgmental reconstruction of modal logic. Mathematical Structures in Computer Science. To appear.

Pfenning, F. and Wong, H.-C. 1995. On a modal λ-calculus for S4. In S. Brookes and
M. Main Eds., Proceedings of the Eleventh Conference on Mathematical Foundations of
Programming Sematics (MFPS’95) (New Orleans, Louisiana, March 1995). Available as
Electronic Notes in Theoretical Computer Science, Volume 1, Elsevier.

Prawitz, D. 1965. Natural Deduction. Almquist & Wiksell, Stockholm.

Smith, B. C. 1984. Reflection and semantics in Lisp. In Proceedings of the Eleventh Annual
ACM Symposium on Principles of Programming Languages (POPL’84) (Salt Lake City,
Utah, January 1984), pp. 23–35. ACM Press.

Taha, W., Benaissa, Z.-E.-A., and Sheard, T. 1998. Multi-stage programming: Axiomatization and type safety. In Proceedings of the International Colloquium on Automata,
Languages, and Programming (ICALP’98) (July 1998), pp. 918–929.

Taha, W. and Sheard, T. 1997. Multi-stage programming with explicit annotations. In
Proceedings of the ACM SIGPLAN Symposium on Partial Evaluation and Semantics Based
Program Manipulation (PEPM’97) (June 1997), pp. 203–217.


Wadler, P. 1993. A taste of linear logic. In Mathematical Foundations of Computing Science (MFCS’93) (Gdansk, Aug. 1993), pp. 185–210. Springer-Verlag LNCS 711. Invited
Talk.

Wickline, P., Lee, P., and Pfenning, F. 1998. Run-time code generation and modal-ML.
In K. D. Cooper Ed., Proceedings of the ACM SIGPLAN Conference on Programming
Language Design and Implementation (PLDI’98) (Montreal, Canada, June 1998), pp. 224–
235. ACM Press.

Wickline, P., Lee, P., Pfenning, F., and Davies, R. 1998. Modal types as staging specifications for run-time code generation. ACM Computing Surveys 30, 3es (Sept.).


