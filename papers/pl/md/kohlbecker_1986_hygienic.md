# Hygienic Macro Expansion

Eugene Kohlbecker, Daniel P. Friedman, Matthias Felleisen, Bruce Dubs

Computer Science Department

Lindley Hall 101 Indiana University Bloomington, Indiana 47405 USA

Abstract. Macro expansion in current Lisp systems is naive with respect to block structure. Every macro function can cause the capture of free user identifiers and thus corrupt intended bindings. We propose a change to the expansion algorithm so that macros will only violate the binding discipline when it is explicitly intended.

## 1. Problems with Macro Expansions

Lisp macro functions are powerful tools for the extension of language syntax. They allow programmers to add new syntactic constructs to a programming language. A programmer specifies a macro function which translates actual instances of a syntactic extension to core language expressions. This process can also be pyramided, i.e., macro functions may translate into an already extended language [5]. The defined set of macro functions is coordinated by a preprocessor, usually called a macro expander. The macro expander parses every user input. If the expander finds an instance of a syntactic extension, it applies the appropriate macro function. It repeats this process until an expression of the core language is obtained.

In most current Lisp systems the expander's task is confined to the process of finding syntactic extensions and replacing them by their expansions. This implies, in particular, that each macro function is responsible for the integrity of the program. For Lisp systems (and other languages with similar macro facilities) this means specifically that variable bindings must not be corrupted. This, however, is not as simple a task as it sounds.

Macro functions in Lisp generally act like the context filling operation in the λ-calculus [2], p.29. Given its textual parameters, a macro function places them into the appropriately labeled holes of some expansion pattern. Free identifiers in user code may unintentionally be captured by macro-generated bindings. For example, a macro function for or-expressions in Lisp may be understood as a transformation from patterns of the type

`(or exp₁ exp₂)`

to an expansion pattern like

`(let v [ ]₁ (if v v [ ]₂))`

In other words, the or-macro fills the hole [ ]ᵢ with (exp)ᵢ. An instance like (or nil v) is transcribed to (let v nil (if v v v)). This example reveals that the capturing of free user identifiers is dangerous. The expanded expression will always produce the value nil, independently of the value of the user identifier v, quite contrary to the expectations of a programmer.

The real danger of these erroneous macros is that they are treacherous. They work in all cases but one: when the user--or some other macro writer--inadvertently picks _the_ wrong identifier name.

Various techniques have been proposed to circumvent this _capturing problem,_ but they rely on the individual macro writer. If even one of the many macro writers is negligent, the macro system becomes unsafe. We claim that the task of safely renaming macro-generated identifiers is mechanical, it is essentially an α-conversion [2], p. 26, which is knowledgeable about the origin of identifiers. For these reasons we propose a change to the naive macro expansion algorithm which automatically maintains hygienic conditions during expansion time.

The rest of the paper is devoted to the presentation of the problem definition and the new algorithm. The second section describes our target programming language and its macro expander language. In the third section we discuss the naive macro expansion algorithm. Section 4 contains the hygienic expansion algorithm and a correctness theorem. In Section 5 we show how to extend the solution to cover important constructs of Lisp. The last section highlights the merits of the new algorithm and its implications for macro writers.

## 2. Language Considerations

A macro expander maps expressions from an extended programming language to an expression in a core language. Hence, our first consideration must be the source and target language of the expander.

The most important aspect of the target language with respect to the capturing problem is its lexical scoping mechanism. We have chosen to use the λ-calculus as it is the prototype of block structured programming languages. It is syntactically simple, yet contains all the required elements to make the case interesting, and has the right level of complexity. Furthermore, it is a fairly trivial task to generalize an algorithm for the λ-calculus to Common Lisp [6], Scheme [3], or Algol-like languages.

The variant of the λ-calculus we use as our target programming language is defined by the grammar:

```
Aterm ::= var
         | const
         | (lambda var Aterm)
         | (Aterm Aterm)
```

The characters "(", ")", and "lambda" are terminal symbols and are collectively referred to as the set of core tokens: _coretok_ = {(, ), lambda}. The set _const_ includes all constants commonly found in Lisp such as strings, vectors, numbers, closures, _etc._ The set _var_ is composed of Lisp symbols that are used as identifier names; it is disjoint from the set of core tokens.

# Variable and Constant Expressions

Variable and constant expressions stand for values as usual. Abstractions, _i.e.,_ lambda-expressions, represent procedures of one variable. The lambda-bound identifier--the parameter--can only be referred to within the abstraction body, _i.e._ identifiers are lexically scoped. We call the occurrence of a variable in the parameter part of a lambda-expression its _binding instance._ Applications correspond to function invocations.

The source language needs to be an extension of the target language. It must allow for one kind of an expression which is only specified in a rather general way. The concrete extension of _Aterm_ as defined by the individual macros will be specializations of this language. We refer to the source language as the language of syntax trees and define it inductively by:

```
stree ::= var
         | const
         | mstree
         | (lambda var stree)
         | (stree stree)
```

because it is in the syntactic scope of the case-extension.

The notion of occurrence reflects the fact that every sentence in the language of syntax trees has two interpretations. It may be considered as an element of the Aterm-language or as a proper syntactic extension. Since the expansion of a syntactic extension involves a rearrangement of (parts of) syntax trees in its syntactic scope, we can only be sure about the interpretation of an expression when it is not embedded in a syntactic extension. In the above example, the list (or z y) is in the first two cases a syntactic extension; in the third one, however, it only stands for a list with or in the first position and z and y in the rest of the list. The same is true if we replace the `or` by `lambda`.

A _syntactic transform function_ (∈ STF) is a macro function which is defined by the macro writer and which expands a particular class of syntactic extensions," e.g.,

The set _mstree_ is the sublanguage of _syntactic extensions._

We assume that instances of macro expressions are recognized by the presence of macro tokens, i.e. elements of a distinguished set _mactok._ Macro tokens can either be syntactic extensions by themselves or are the first component of an arbitrarily long syntax tree:

```
mstree ::= mactok | (mactok stree₁ ... streeₙ)
```

for all n > 0.

Since this syntax is ambiguous, we add the provision that an expression of the form (m s) with _m_ ∈ _mactok_ and _s_ ∈ _stree_ is a syntactic extension; it is not an application. See Figure 1 for a summary of the definitions.

## 3. The Naive Approach to Macro Expansion

Before we can describe the expansion algorithm which is currently employed in Lisp systems, we need to define some terminology. Recall that a possible form for a syntactic extension is:

`( mactok stree₁ ... streeₘ )`

The trees _stree₁_ through _streeₘ_ are called the _syntactic_ _scope_ of the extension.

We say a syntactic extension or any _Aterm-expression_ _occurs_ in a syntax tree if it is a subtree that is not nested within the syntactic scope of another syntactic extension. For example, the syntactic extension (or z y) occurs within the expression

```scheme
(lambda z (or z y)),
```

but it does not occur within

```scheme
(case tag (name (or z y)))
```

nor within

```scheme
(case tag (or z y))
```

the or-macro of Section 1. The result of applying a transform function to an occurrence of a syntactic extension is called a _transcription. A transcription step_ is the one-step expansion of a syntactic extension. Symbols which are introduced during a transcription step are referred to _as generated symbols._

The set of macros used during an expansion is a _syntax table_ (E ST). Applied to an occurrence of a syntactic extension it produces its transcription. It serves as a dispatcher and applies the appropriate transform function to its argument.

Equipped with these definitions, we can define the _expansion_ of a syntax tree with respect to a syntax table as the tree in which all occurrences of syntactic extensions are replaced by the expansions of their transcriptions. If the expansion process halts, the result of an expansion is a _Aterm,_ i.e., an expression of the core language. We have formalized these definitions in Figure 1.

The major problem with naive expansion is that it does not enforce the integrity of lexical bindings. This point was illustrated in Section 1 with the incorrect expansion of an or-expression. The example may suggest that one can simply rename all generated identifiers after each transcription step. But this impression is too simplistic. Generated identifiers may act as free variables which are to be captured by the user-supplied program context. They must not be renamed. On the other hand, since macro expansion is possibly pyramided it may also not be quite obvious after a transcription step which identifier is to be free and which one is to be bound. A final difficulty is that sometimes capturing is desired. Consider a loop-macro which transforms patterns of the form

```scheme
(loop (block))
```

by filling the expansion pattern

```scheme
((Y (lambda f (lambda e (f [ ](block))))) 1)
```

This fill-operation of contexts captures the free identifiers f and e in the expression (block). The capturing by f is almost certainly undesired, but the one by e may be quite useful. The identifier e is always bound to the result of the last iteration step, initially it is 1, and it might be necessary to have this value around. Given a protocol, which indicates this binding of e within the syntactic scope of loop for the macro user, one can imagine that the results of applying the macro function must capture free e's in

**Figure 1:** Naive macro expansion

**Syntactic Domains:**

```
c ∈ const       constant names,
v ∈ var         identifier names,
m ∈ mactok      macro tokens,
e ∈ mstree      macro expressions,
s ∈ stree       expressions.
```

**Syntax:**

```
s ::= c | v | e | (lambda v s) | (s₁ s₂),  s₁ ∉ mactok,
e ::= m | (m s₁ ... sₙ)  for n ≥ 0
```

# Semantic Domains

```
STF  = mstree → stree,
d ∈ ST = mstree → stree,
Aterm.
```

## Semantic Functions

```
t_naive : stree → ST → Aterm;

t_naive⟦c⟧     = λσ.c,
t_naive⟦v⟧     = λσ.v,
t_naive⟦e⟧     = λσ.t_naive⟦(σ e)⟧σ,
t_naive⟦(lambda v s)⟧ = λσ.(lambda v  t_naive⟦s⟧σ),
t_naive⟦(s₁ s₂)⟧     = λσ.(t_naive⟦s₁⟧σ  t_naive⟦s₂⟧σ).
```

(block) but must avoid the capturing of f's. The situation looks hopeless for a mechanized solution. Therefore, people have invented a variety of techniques which give the designer of the macro functions a mechanism for avoiding capture when required.

One of the common solutions to the capturing problem uses bizarre or freshly created identifier names for macro-generated bindings. Another solution involves the freezing---closing--of user-code at the right time in the correct environment [7]. It is clear that bizarre names only lower the probability of the problem occurrence, but do not eliminate it. The freshly created identifier approach works if the macro writer always specifies which identifiers are to be so considered. Freezing and thawing user-code is even more complicated since it has to be done in the right environment. All of these solutions suffer from the same drawback; the macro writer is responsible for their realization. If he is negligent, the macro is insidious.

In the next section we present an expansion algorithm which automatically resolves the problem and requires little modification to the conventional macro writing style. It relies on the fact that almost all generated identifiers are to be freshly created, and it allows exceptions from this default assumption when necessary.

## 4. Hygienic Macro Expansion

The capturing problem of the naive expansion algorithm is analogous to the substitution problem in the λ-calculus. When an expression M with free variables is to be substituted into an expression N, the binding variables of N must be different from the free ones in M. Put differently, bindings in N must not capture free variables in M. Kleene calls this condition "being-free-for"[4]; the term "hygiene condition" is a more informal but rather descriptive name for it [1].

So, what we want to impose on macro expansion is something like a hygiene condition. With a few exceptions, we do not want generated binding instances created by one transcription step to capture user-supplied variables or variables from some other transcription step. Thus, not taking intended capturings into account, we formulate the

**Hygiene Condition for Macro Expansion.** _Generated identifiers that become binding instances in the completely expanded program must only bind variables that are generated at the same transcription step._ _(HC/ME)_

From the λ-calculus, one knows that if the hygiene condition does not hold, it can be established by an appropriate number of α-conversions. That is also the basis of our solution. Ideally, α-conversions should be applied with every transformation step, but as we have discussed in the previous section, that is impossible. One cannot know in advance which macro-generated identifier will end up in a binding position. Hence, it is a quite natural requirement that one retains the information about the origin of an identifier. To this end, we combine the expansion algorithm with a tracking mechanism.

Tracking is accomplished with a time-stamping scheme. Time-stamps, sometimes called clock values, are simply non-negative integers. The domain of time-stamped variables _(tsvar)_ is isomorphic to the product of identifiers and non-negative integers. We sometimes refer to elements of _tsvar_ as tokens. The source and target language of the individual macros is extended to the language of time-stamped syntax trees. Time-stamped syntax trees are defined like syntax trees but instead of identifiers they include elements from the union of identifiers and tokens. The formal definition is shown in Figure 2.

Figure 3 contains functions which connect time-stamped domains with pure ones. The function $ takes a time-stamp as an argument and returns a function which injects identifiers into _tsvar_ with the given time-stamp. $₀ is the function which stamps an identifier with a 0. It will play a role in the treatment of intended capturings. The function [v/w] acts like a substitution: given a time-stamped w, a v, and a time-stamped _Aterm,_ it substitutes all free occurrences of w by v. We have omitted the formal definition of the domain of time-stamped Aterms but it is the subset of _tsstrees_ which do not contain syntactic extensions.

The new algorithm consists of four major phases; see Figure 4. It starts out by transforming the user-supplied stree into a time-stamped syntax tree. This is accomplished by the function T which parses the stree and stamps all identifier leaves with the function τ. For the initial pass, τ is the function $₀ = ($0). Then the real expansion process begins and the clock value is increased to 1.

As before, in the naive algorithm, the function t parses through _tsstree-expressions_ that are also Aterm-expressions. When it discovers a syntactic extension, it generates the appropriate transcription. But instead of immediately continuing, the algorithm first time-stamps all the macro-generated identifiers. Again, this time-stamping process is performed by the function T in cooperation with the function _($j),_ where j is the current clock value. Afterwards, the clock value is increased and the expansion continues.

The result of the function t is a time-stamped _Aterm._ It differs from the result of the naive algorithm. Wherever the naive result contained a variable, the modified result contains a corresponding time-stamped variable. For example, when the naive algorithm returned the tree

```scheme
(lambda z (lambda z ((f z) z)))
```

the modified result may appear as

```scheme
(lambda z:0 (lambda z:1 ((f:1 z:0) z:1)))
```

# Hygienic Macro Expansion

## 1. Introduction

This indicates that according to the HC/ME the naive algorithm would have gotten the bindings wrong.

The third phase of the modified algorithm replaces all bound, time-stamped identifiers by unstamped identifiers. It is important that we can tell when a token was generated. Tokens with different time-stamps came from different transcription steps, and this difference must be preserved. Since the expression is now a time-stamped _Aterm,_ α-conversions easily achieve the effect. The function A parses the term and applies the appropriate substitution function to lambda-abstractions. The above example would become something similar to

```scheme
(lambda a (lambda b ((f:1 a) b)))
```

The bindings are now as intended. The only remaining time-stamped identifiers correspond to free identifiers. Their meanings are determined by the identifier components and, hence, they must be unstamped. This is the task of the function U. It parses the tree and removes all time-stamps. The result of this fourth and last phase is a pure _Aterm:_

```scheme
(lambda a (lambda b ((f a) b)))
```

Before we can examine the similarities and differences between the results of the naive and hygienic expansion algorithm, we need to discuss the implications of the modified expander on the transform functions. Since we have changed the source and target languages of STFs, we should expect that transform functions must employ different functions. However, the change of languages is really a minor one. Indeed, if we consider time-stamped identifiers simply as a special kind of variable, the transform functions are not changed except that functions that need to know or compare identifier names must unstamp the appropriate token with the function U (or a respective restriction thereof). Thus, a syntax table σ for the naive expander _induces_ a syntax table σ' for the hygienic one in such a way that

for all S ∈ _tsmstree,_ σ(U⟦f⟧) = U⟦σ'(f)⟧.

## 2. Hygienic Macro Expansion (1)

### Syntactic Domains:

```
c ∈ const                        constant names,
v ∈ var,   w ∈ tsvar             (time-stamped) identifier names,
m ∈ mactok,                      macro tokens,
e ∈ mstree, f ∈ tsmstree         (time-stamped) macro expressions,
s ∈ stree,  t ∈ tsstree          (time-stamped) expressions.
```

We also refer to

```
x ∈ const ∪ var ∪ mactok ∪ coretok,
y ∈ const ∪ tsvar ∪ mactok ∪ coretok,
z ∈ coretok ∪ tsstree.
```

### Syntax:

```
s ::= c | v | e | (lambda v s) | (s₁ s₂),  s₁ ∉ mactok,
e ::= m | (m s₁ ... sₙ)  for n ≥ 0;

t ::= c | v | w | f | (lambda v t) | (t₁ t₂),  t₁ ∉ mactok,
f ::= m | (m t₁ ... tₙ)  for n ≥ 0
```

with the above restriction.

### Semantic Domains:

```
STF  = tsmstree → tsstree,
d ∈ ST = tsmstree → tsstree,
```

## 3. Hygienic Macro Expansion (2)

### Auxiliary Functions:

```
$: N → var → tsvar,    $ i v = v:i.
$₀: var → tsvar;       $₀ = $ 0.

[v/w]: tsvar × var → tsstree → tsstree
```

where the tsstrees are restricted to time-stamped Aterms;

```
[v/w]z           = z,
[v/w](lambda w t) = (lambda w t),       if w = w
                   (lambda w [v/w]t),    otherwise
[v/w](t₁ t₂)    = ([v/w]t₁  [v/w]t₂).
```

## 4. Hygienic Macro Expansion (3)

### Semantic Functions:

```
t_hyg: stree → ST → Aterm,
T: tsstree → (var → tsvar) → tsstree,
t: tsstree → ST → N → Aterm,

A: tsstree → tsstree,
```

with the domain restricted to time-stamped _Aterms,_

```
U: tsstree → stree;

t_hyg⟦s⟧σ = λe. A(U(t⟦T⟦s⟧$₀⟧σ j₀))   where j₀ = 1;

T⟦c⟧     = λτ.c,
T⟦v⟧     = λτ.τv,
T⟦(z₁ ... zₙ)⟧ = λτ.(T⟦z₁⟧τ ... T⟦zₙ⟧τ);

t⟦w⟧     = λσj.w,
t⟦f⟧     = λσj.t⟦T⟦(σ f)⟧($ j)⟧σ(j + 1),
t⟦(lambda w t)⟧ = λσj.(lambda w  t⟦t⟧σj)
t⟦(t₁ t₂)⟧     = λσj.(t⟦t₁⟧σj  t⟦t₂⟧σj);

A⟦v⟧     = v,
A⟦w⟧     = w,
A⟦(lambda w t)⟧ = (lambda v  A⟦[v/w]t⟧)
    where v is a fresh variable,
A⟦(t₁ t₂)⟧ = (A⟦t₁⟧ A⟦t₂⟧);

U⟦z⟧     = z,
U⟦v:i⟧   = v,
U⟦(z₁ ... zₙ)⟧ = (U⟦z₁⟧ ... U⟦zₙ⟧).
```

In other words, if we disregard the time-stamps, σ and the induced σ' generate the same results.

Another relationship that we have to consider is the one between _Aterms_ as generated by the naive and hygienic expander. It is clear that the hygienic expansion should work so that the resulting terms are the same _except_ for the bindings. These must respect the HC/ME.

We call this relation _structural equivalence_ and define it in the following way: Two _Aterms_ are structurally equivalent if they are equal after replacing all bound variables by the symbol X. Given the notions of induced syntax tables and structurally equivalent terms, we can formalize the difference between hygienic and naive macro expansion with:

**Theorem.** _Let σ be a syntax table and let σ' be the induced syntax table. Then, for all strees P, if t_naive⟦P⟧σ expands into a Aterm, then t_hyg⟦P⟧σ' expands into a structurally equivalent term which satisfies the hygiene condition for macro expansion._

**Proof.** The proof is structured according to the four phases of the function t_hyg.

_Step 1._--The result of T⟦P⟧$₀ is structurally equivalent to P; all identifiers have the 0 time-stamp. This claim can be verified by an induction on the structure of P.

_Step 2._--Call the output of Step 1 P₀. Then we can prove two statements about the relationship of t_naive⟦P⟧σ to t⟦P₀⟧σ'.

1) The two results are equal modulo the time-stamps,

i.e., t_naive⟦P⟧σ = U⟦t⟦P₀⟧σ'⟧. This proposition depends on the fact that σ' is induced by σ. It implies that the two results are structurally equivalent.

# Implementation of Hygienic Macro Expansion

## Step 3

We know from the previous step that the result of t is structurally equivalent to the result of t_naive and that all identifiers of the hygienic result have a unique time-stamp reflecting their origin. Hence, if we α-convert all lambda-expressions such that each time-stamped parameter is replaced by a fresh variable, the result satisfies the HC/ME and is also structurally equivalent to the input of A. This can easily be verified by showing that [v/w]z is a substitution function and that A otherwise preserves the structure.

## Step 4

The input to the last step is a term which satisfies the HC/ME and is structurally equivalent to the naively expanded program modulo time-stamps of free variables. It is a routine matter to prove by induction that the function U removes these time-stamps and leaves all other properties intact.

This concludes the proof.

Implementation Note. From the above discussion and proof one can deduce an important fact about the implementation of the time-stamping scheme. Time-stamped variables have two essential properties. First, they are unique with respect to the rest of the program. Second, they must contain a component which indicates the original name. Hence, one can use gensym'd atoms with a property "original-name". When they turn out to be bound variables, they can simply stay in place. If they are free, they are replaced by the original name. The functions/{ and/J have to be changed accordingly. End of Note

Now that we have a hygienic expansion algorithm, we can think about the implementation of exceptions to the HC/ME-rule. The exceptions which we have in mind should specify that certain "free identifiers" in a parameter to a transform function are captured by generated binding instances. The meaning of "free identifier," however, is not quite clear. To begin with, identifiers may occur in syntactic trees which are not expanded yet. Second, identifiers have time-stamps in the modified expander. We must ask whether we only want to consider identifiers with time-stamp 0--they are the user-supplied ones--or identifiers with all kinds of time-stamps.

The response to the first point is clear. If some identifier is to be captured, then it must be the one which survives as a free identifier until the input is completely expanded, no matter whether we can predict it or not. On the other hand, the second point cannot be resolved so easily. If we allowed capturing at all time-stamp levels, it would mean that there could be interaction of various syntactic extensions which are unpredictable. Since transform functions are all declared at the same level, _i.e.,_ there is no scoping as among lexically scoped procedures,

Moreover, all variables of a transcription step receive the same time-stamp which is unique with respect to the path from the root of the term to the occurrence of the respective syntactic extension. This follows from the fact that all transcriptions previous to the current one were time-stamped with a clock value of less than j--the current clock value. This statement is true for all syntactic extensions occurring in P₀. It is re-established by the time-stamping that immediately follows a transcription step. The variables in (σ'f) are either pure identifiers or tokens that already occurred in f. The pure ones are stamped with j and are thus distinguishable from all the previously generated identifiers. Afterwards the clock is advanced and all following expansions receive time-stamps at a higher level. As for applications, we know that syntactic extensions in the function and argument part cannot overlap. Hence, it is justified to continue the expansion process on both paths with the same clock value.

The interactions cannot be deduced from static expressions. This would render the situation worse than before. We have therefore decided that macros may only capture user-supplied identifiers. The decision should be reconsidered when a macro system is being designed which allows for the modularization of syntactic extensions, for example, by blocks in a lexically scoped language.

We modify the hygiene condition to reflect our decision:

## Modified Hygiene Condition for Macro Expansion

Generated _identifiers that become binding instances in the completely expanded program must only bind identifiers that are generated at the same transcription step or identifiers of the original user-input._

_(mHC/ME)_

The realization of this modified rule is simple. We provide the macro writer the function $₀ which generates identifiers with a 0 time-stamp. If the transform function places these tokens in a binding position, they capture all the corresponding user-supplied identifiers. It is easy to see that t_hyg together with this variation satisfies the above theorem for the mHC/ME.

## 5. Adding More Lisp Constructs

Although the λ-calculus is a prototypical example of a programming language, it is by no means a real-world language. Compared to Lisp it is rather sparse. It lacks assignment statements, conditional expressions, and quoted structures. When we wish to add to these core forms, we extend the set _coretok_ to include whatever symbols we choose to designate them. For example, _coretok_ might become

{(, ), lambda, set!, if, quote}.

Assignments and conditionals cause no problems at all because they are not binding constructs requiring special treatment by t. Hence, they are treated like Lisp applications with a slightly more elaborate syntactic structure.

Quoted atoms or lists need special treatment. The expander can only recognize syntactic forms not occurring in the syntactic scope of any macro expression. Structures which seem to occur inside the syntactic scope of an extension may get rearranged during the expansion process.

# Conclusion

The gains of the hygienic macro expander are clear. Macro writers can concentrate on the functional aspects of transform functions and need not worry about scope issues. Prohibiting the inadvertent capture of lexical identifiers has been an additional detail that the careful macro writer has had to remember. Furthermore, users find hygienic expansion more trustworthy. Careless macro writers will no longer surprise a user with unexpected bindings. While the user needs to know a semantics for the macro-expressions, he should not need to know that a particular macro accomplishes its goal by binding certain local, temporary identifiers.

For those bindings the macro writer wishes to make public, the algorithm requires a change in conventional macro writing style. We expect the writer to inform the macro system of his decision as well as to document it for the user. In the past, the writer has been able to rely on the expansion algorithm to effect his desired bindings.

We have found that macros requiring capturing identifiers are rarer than those that introduce local binding identifiers. Thus we have shifted the expander's default behavior from possibly capturing all identifiers to only capturing those explicitly designated, in summary, we have given the macro writer less to worry about. And we have assured the macro user that any identifiers he puts in a macro expression will have the bindings he expects.

A transform function must satisfy two new conditions:

(1) time-stamped identifiers must be mapped to identifier names with the function U in a situation where the name of an identifier is needed by a transform function;

(2) identifiers in the output of a transform function must be unstamped, generated by $₀, or time-stamp-equal to input identifiers.

The first refers to the situation in which a transform function takes some action that involves an actual identifier from the input. Such cases occur, for example, when different expansions are triggered by the presence of different identifiers in the user expression or when the transform function saves a piece of the input expression for some purpose other than actual expansion. The second means that we cannot allow spurious identifiers generated by the transform function which appear stamped but were not produced by $0 or contained in the input expression. We must be able to recognize our own time-stamps. We have found that these restrictions on transform functions are usually satisfied or that it requires little effort to adapt existing transform functions.

In conclusion, we feel that hygienic expansion makes the writing and use of macros easier. It is safer than naive expansion since the accidental capturing of identifiers that appear in user code cannot occur.

## Acknowledgements

Mitch Wand provided invaluable help in the presentation of these ideas. Guy Steele pointed out a slight generalization to our original solution. Eugene Kohlbecker is an IBM Graduate Fellow. This material is based on work supported by the National Science Foundation under grants DCR 85-01277 and MCS 83-03325.

## References

1. BARENDREGT, H. P. Introduction to the lambda calculus. _Nieuw Archief voor Wiskunde_ 4 (1984), 337-372.

2. BARENDREGT, H. P. _The Lambda Calculus: Its Syntax and Semantics Revised Edition._ North-Holland, Amsterdam, 1984.

3. CLINGER, W. D., (ED.). The revised revised report on Scheme. Joint Technical Report Indiana University and MIT Laboratory for Computer Science, 1985.

4. KLEENE, STEPHEN COLE. _Introduction to Metamathematics,_ Van Nostrand, New York, 1952.

5. MCILROY, M. DOUGLAS. Macro instruction extensions of compiler languages. _CACM_ 3, 4 (1960), 214-220.

6. STEELE, GUY L., JR. _Common Lisp: the Language._ Digital Press, 1984.

7. STEELE, GUY L., JR. AND GERALD J. SUSSMAN. The revised report on Scheme, a dialect of Lisp. Memo 452, MIT AI-Lab, 1978.

# Appendix

An Implementation in Scheme

> **Note:** The Scheme source code in this appendix is severely corrupted by OCR errors compounded by the two-column layout of the original PDF. The code below is preserved as-is from the OCR output but is not usable. Refer to the original PDF (Kohlbecker et al., 1986, pp. 159-161) for the actual implementation.

```scheme
;;; OCR-corrupted code follows -- see note above

(eetioe ehy I

(1--bda (s)

(ddine 8

(leabda (thmta)

(la~e (n)

(O (~ (((S ((T s) S-nuCht)) the?e) 1))))))

(lint (lame '0])

(1~* (v)
(let (ISle (auq v area)|)

(define T

(l~e (t)
(Zu~ta (tme)

(if In2m

(cond

[(etontc-uoa-v~r? t) t]

[(v~r~ t) (tn t)]

[mime (map (lambde (t) ((T ~) tau)) t)]))))

(cdr i-*o)
(let ([amy (pu~ v ":" I)])
(put amy 'or~tul-nm v)
(eetl Non

(couv nov) mmme))
nmv)))))))

(cou

(define E

(lmbda (t)

(lambda (~heta)

(define S-naught (8 0))

(l~e (j)
(coud

(d.~inm */*

[(cone? t) t]

[(~mp.dT t) t]

[(quote? t) t]

[(recto? t)

(1--bda (v w)

(lembdm (t)

(cond

(((1[ ((T O;ketm t)) (8 J))) thrace)

[(mtsnp,d? t) (it (*q? t w) v t)]

[(atoalc*not-stam~d? t) t]

[(quote? t) t]

[ (lambda? t)

(a~tdl J))]

[(lmtde? 1C)

' (UJeOa, (vat t)

(i~ (mqt v (vut))

.(((z (body t)) thmte) J))]

[ (app? t)

' (La.~mDA .w . (body t))
' (LI~DI, (vat t)

,((*/. 'v' v)

'(,(((K (~Un t)) theta) J)
```

```scheme
(define A
  ,((*/* v v) (trl t))))

(1--~ (t)
  (cou4
    (det/I.~ 'nmped?'
      [(v~r? t) t]
      [(atoalc-non-var? t) t]
      [(quote? t) t]
      [(lambda? t)
        '(l~Ixte' (w)
          (~ (m)~bol? v)
          (pt w 'ortrtasl-um))))
    (Zet (Iv (Smnsym (U (vLr t))
      (define nactok?
        (lambda (It)
          ":" "umv")])
      * (LAmDA . v
        (u4 (synbol? s)
          .(A ((*/* v (vat t))
            (lint • 'm~ctok))))
        (body t)))))
    [(app? t)
      (lnWm (c)
        (define coretok?
          '(.(a (~.n t))
            .(A (ere t)))])))
    (ua (symbol? c)
      (Set c 'corm?ok))))

(definm U
  (lmmbdm (t)
    (define quotm?
      (la~le (t)
        (cond
          [(e~oLtc-not-mtmnp*d? t) t]
          [(m~up*dT t)
            (and (pair? t)
              (,q? (c~r t) 'qU01~)
              (pair? (c~Lr t))
              (null? (cdeLr ~)))))

        (~et t 'orlsinel-a~)]
      [mZsm (map ~ t)])))

(define lamlxla?
  (deflne ST
    (l~a (t)
      (and (pair? t)
        (lamlxla (s)
          (eq? 'LkMBD~ (car t))
          (pair? (cd: t))
          (vat? (cad: t))
          (l~i~ (cdd: t))
          (null? (cdddr t))))))

(record-cue n
  (LET (1 • b) '((LJMBD& .I .b) .e)]
  [ZF (a b c) '(((el ,a) .b) .c)]
  [OR (a b) '(LET v .a (IF v v .b))]
  [NAIVB-OK (a b)
    (lot (Iv (8-aaqht 'v)))
    '(L~r .v .a (IF .v .v .b)))]
  [F~ (x) '(Wo;z .z)]
  [CASE (exp pair)
    (lot (Iv (8-aaqht 'v)))
    (define app?
      (lmbda (~)
        (and (pelt? t)
          '(LET v .axp
            (pair? (cdr t))
            (null? (cdd~ t)))))
      .(cadbr pair)
      false))]
  [else (alTer "ayatlx table: ao mtch" m)]))

(IF ((eq? v) (qUOTK .(car pair)))

(do~ine atomic-non-vat?
  (lambda (y)
    (or (coast? y)
      (sttmped? y)
      (mectok? y)
      (coretok? y))))

- - demonstration

((Ehy s ' (LET z (Ca a v) (NAIVE-Ca x v))) ST)

(define at omic-not-stamped?
  (lamt~la (x)
    (or (coast? x)
      (and (vat? x)
        (not (stamped? x)))
      (mactok? x)
      (coretok? x))))

1 (LET x:O (ca a:O v:O) (NAIVE-Ca x:O v:O))
2 (HAlVE-Cax:O v:O)
$ (LET v:O x:O (IF v:O v:O v:O))
4 (IF v:O v:O v:O)
4 (((el:4 v:O) v:O) v:O)
8 ((LANBDAv:O (((el:4 v:O) v:O) v:O)) x:O)

((Lk~Dk v:O (((el:4 v:O) v:O) v:O)) x:O)
2 (ca a:O v:O)
3 (LET v:2 a:O (IF v:2 v:2 v:O))
4 (It v:2 v:2 v:O)
4 (((Of:4 V:2) V:2) v:O)
S ((Lk~DAv:2 (((el:4 v:~) v:~) v:O)) a:O)
2 ((LM4BDAv:2 (((el:4 v:2) v:2) v:O)) a:O)

(define vat? s~mbol?)
(de~ine coast? amsber?)
(define vat cad:)
(define body cadd:)
(de, tan tun car)
(d~tne ~| cadr)

(put 'LAJqBDA 'corutok 'true)
(put 'QUOTE 'coretok 'true)
(pat 'LET 'mactok 'true)
(put 'IF 'nmctok 'true)
(put 'OK '~ctok 'true)
(put 'BAI~r~-oR 'l~ctok 'tz~le)
(pat 'FJi~E '~actok 't~le)
(put 'CJl~ 'mctok 'true)

1 (CASE (FAKE a:O) (QUOTEs:O))
2 (LET v:l (FAKKa:O)

I ((LkqBDAx:O

((LAKBDA v:O (((of:4 v:O) v:O) v:O)) x:O))
((LA~Dk v:2 (((el:4 v:2) v:2) v:O)) a:O))

((I~U4BDA x:nev

((LA~Dkv:nev (((el v:nev) v:nav) v:nev)) x:nev))
((~DA v:nev (((el v:nev) v:nev) v)) a))

((EhyS '(L~mDA a (CASE (FA~ Q) (QUOTe a)))) ST)

(deflne macro?
  (lamt~a (n)
    (record-caan m
      (LET (vat val body) true]
      [IF (a b c) true]
      [OK (a b) true]
      [NAIVE-OK (a b) true]
      [~tl~ (x) true]
      [CASE (a b) true]
      [else false])))

(ZF ((eq?:l v:l) (QUOlZQUO1~)) a:O false:l))
3 (IF ((oq?:l v:l) (qUOTE QUOTE)) a:O falan:l)
a (((el:3 ((oq?:l v:l) (QTJOTEqUOTE))) a:O) false:l)
3 (FAI~ a:O)
3 (qUOTE a:O)
2 ((LAI~DA v:l (((el:3 ((eq?:l v:l) ((NOTE QUOTE))) a:O)

false:l))
(qU011~ a:O))
1 ((LAI~DA v:l (((ef:$ ((eq?:l v:1) (qUOIE QUOTE))) a:O)

false:|))
((NOTE a:O))

(~DA a:neu
((~DAv:new

(((el ((~!? v:nev) (q~)l~ C~I'E))) a:nev) faloe))
(Quo1~ a)))
```