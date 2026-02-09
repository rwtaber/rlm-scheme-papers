# Operational Semantics for Multi-Language Programs

Jacob Matthews

University of Chicago

and

Robert Bruce Findler

University of Chicago


Abstract


Interoperability is big business, a fact to which .NET, the JVM, and COM can attest. Language designers are well aware of this, and they are designing programming languages that
reflect it — for instance, SML.NET, F#, Mondrian, and Scala all treat interoperability as
a central design feature. Still, current multi-language research tends not to focus on the
semantics of these features, but only on how to implement them efficiently. In this paper,
we attempt to rectify that by giving a technique for specifying the operational semantics of
a multi-language system as a composition of the models of its constituent languages. Our
technique abstracts away the low-level details of interoperability like garbage collection
and representation coherence, and lets us focus on semantic properties like type-safety,
equivalence, and termination behavior. In doing so it allows us to adapt standard theoretical techniques such as subject-reduction, logical relations, and operational equivalence for
use on multilanguage systems. Generally speaking, our proofs of properties in a multilanguage context are mutually-referential versions of their single language counterparts.
We demonstrate our technique with a series of strategies for embedding a Scheme-like
language into an ML-like language. We start by connecting very simple languages with a
very simple strategy, and work our way up to languages that interact in sophisticated ways
and have sophisticated features such as polymorphism and effects. Along the way, we
prove relevant results such as type-soundness and termination for each system we present
using adaptations of standard techniques.
Beyond giving simple expressive models, our studies have uncovered several interesting
facts about interoperability. For example, higher-order function contracts naturally emerge
as the glue to ensure that interoperating languages respect each other’s type systems. Our
models also predict that the embedding strategy where foreign values are opaque is as
expressive as the embedding strategy where foreign values are translated to corresponding
values in the other language, and we were able to experimentally verify this behavior using
PLT Scheme’s foreign function interface.


## 1. INTRODUCTION


A modern large-scale software system is likely written in a variety of languages: its core
might be written in Java, while it has specialized system interaction routines written in
C and a web-based user interface written in PHP. And even academic languages have
caught multi-language programming fever, due perhaps to temptingly large numbers of
pre-existing libraries written in other languages. This has prompted language implementors to target COM [Finne et al. 1999; Steckler 1999], Java Virtual Machine bytecode [Benton and Kennedy 1999; Odersky et al. 2005], and most recently Microsoft’s Common Lan

ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year, Pages 1– **??** .


guage Runtime [Benton et al. 2004; Meijer et al. 2001; Pinto 2003]. Furthermore, where
foreign function interfaces have historically been used in practice to allow high-level safe
languages to call libraries written in low-level unsafe languages like C (as was the motivation for the popular wrapper generator SWIG [Beazley 1996]), these new foreign function
interfaces are built to allow high-level, safe languages to interoperate with other highlevel, safe languages, such as Python with Scheme [Meunier and Silva 2003] and Lua with
OCaml [Ramsey 2003].
Since these embeddings are driven by practical concerns, the research that accompanies
them rightly focuses on the bits and bytes of interoperability — how to represent data in
memory, how to call a foreign function efficiently, and so on. But an important theoretical
problem arises, independent of these implementation-level concerns: how can we reason
formally about multi-language programs? This is a particularly important question for
systems that involve typed languages, because we have to show that the embeddings respect
their constituents’ type systems.
In this paper we present a simple method for giving operational semantics for multilanguage systems that are rich enough to model a wide variety of multi-language embedding strategies, and powerful enough that we have been able to use them for type soundness proofs, proofs by logical relation, and contextual equivalence proofs. Our technique
is based on simple constructs we call _boundaries_, which regulate both control flow and
value conversion between languages. We introduce boundaries through a series of calculi
in which we extend a simple ML-like language with the ability to interact in various ways
with a simple Scheme-like language.
In Section 2, we introduce those two constituent languages formally and connect them
using a primitive embedding where values in one language are opaque to the other. In
Section 3, we enrich that embedding into an embedding where boundaries use type information to transform values in one language into counterparts in the other language, and we
show that this embedding has an interesting connection to higher-order contracts. Section 4
shows two surprising relationships between the expressive power of these two embeddings.
In Section 5, we argue that our technique can model more realistic languages by adding
two different exception systems, each of which corresponds to existing programming language implementations. In Section 6, we consider non-parametric and parametric polymorphism, and in Section 7 we show how our treatment of parametric polymorphism also
applies to a more general class of non-type-directed conversions. Section 8 summarizes
related work and Section 9 concludes.


## 2. THE LUMP EMBEDDING


To begin, we pick two languages, give them formal models, and then tie those formal
models together. In the interest of focusing on interoperation rather than the special features of particular languages, we have chosen two simple calculi: an extended model of
the untyped call-by-value lambda calculus, which we use as a stand-in for Scheme, and
an extended model of the simply-typed lambda calculus, which we use as a stand-in for
ML (though it more closely resembles Plotkin’s PCF without fixpoint operators [Plotkin
1977]). Figures 1 and 2 present these languages in an abstract manner that we instantiate
multiple ways to model different forms of interoperability. One goal of this section is to
explain that figure’s peculiarities, but for now notice that aside from unusual subscripts
and font choices, the two language models look pretty much as they would in a normal
Felleisen-and-Hieb-style presentation [Felleisen and Hieb 1992].


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


**e** = **x** _|_ **v** _|_ ( **e e** ) _|_ ( _op_ **e e** ) _|_ ( `if0` **e e e** )
**v** = ( _λ_ **x** : _τ._ **e** ) _|_ ~~_n_~~
_op_ = + _| −_
_τ_ = **Nat** _| τ →_ _τ_
**x** = ML variables [distinct from Scheme variables]
**E** = [ ] _M |_ ( **E e** ) _|_ ( **v E** ) _|_ ( _op_ **E e** ) _|_ ( _op_ **v E** ) _|_ ( `if0` **E e e** )


Γ, **x** : _τ_ 1 _⊢M_ **e** : _τ_ 2
Γ, **x** : _τ ⊢M_ **x** : _τ_ Γ _⊢M_ ( _λ_ **x** : _τ_ 1 _._ **e** ) : _τ_ 1 _→_ _τ_ 2 Γ _⊢M_ ~~_n_~~ : **Nat**
Γ _⊢M_ **e** 1 : _τ_ 1 _→_ _τ_ 2 Γ _⊢M_ **e** 2 : _τ_ 1 Γ _⊢M_ **e** 1 : **Nat** Γ _⊢M_ **e** 2 : **Nat**
Γ _⊢M_ ( **e** 1 **e** 2) : _τ_ 2 Γ _⊢M_ ( _op_ **e** 1 **e** 2) : **Nat**

Γ _⊢M_ **e** 1 : **Nat** Γ _⊢M_ **e** 2 : _τ_ Γ _⊢M_ **e** 3 : _τ_
Γ _⊢M_ ( `if0` **e** 1 **e** 2 **e** 3) : _τ_


_E_ [(( _λ_ **x** : _τ._ **e** ) **v** )] _M_ _→_ _E_ [ **e** [ **v** _/_ **x** ]]
_E_ [(+ ~~_n_~~ 1 ~~_n_~~ 2 ~~)~~ ] _M_ _→_ _E_ ~~[~~ ~~_n_~~ 1 ~~+~~ ~~_n_~~ 2]
_E_ [( _−_ ~~_n_~~ 1 ~~_n_~~ 2 ~~)~~ ] _M_ _→_ _E_ [ _max_ ( _n_ 1 _−_ _n_ 2 _,_ 0)]
_E_ [( `if0` 0 **e** 1 **e** 2)] _M_ _→_ _E_ [ **e** 1]
_E_ [( `if0` ~~_n_~~ **e** 1 **e** 2)] _M_ _→_ _E_ [ **e** 2] (where _n ̸_ = 0)


Fig. 1. Core calculus for ML, primed for interoperability


To make the preparation more concrete, as we explain our presentation of the core calculi
we also simultaneously develop our first interoperation calculus, which we call the lump
embedding. In the lump embedding, ML can call Scheme functions with ML values as
arguments and receive Scheme values as results. However, ML sees Scheme values as
opaque lumps that cannot be used directly, only returned to Scheme; likewise ML values
are opaque lumps to Scheme. For instance, we allow ML to pass a function to Scheme and
then use it again as a function if Scheme returns it; but we do _not_ allow Scheme to use that
same value as a function directly or vice versa.
The lump embedding is a conveniently simple example, but it is worth attention for other
reasons as well. First, it represents a particularly easy-to-implement useful multi-language
system, achievable more or less automatically for any pair of programming languages so
long as both languages have some notion of expressions that yield values. Second, it corresponds to real multi-language systems that can be found “in the wild”: many foreign
function interfaces give C programs access to native values as pointers that C can only
return to the host language. For instance this is how stable pointers in the Haskell foreign function interface behave [Chakravarty 2002]. Third, even this embedding can add
expressive power to a pair of programming languages, as we show in Section 4.
Where possible, we have typeset all of the fragments of our ML language (and in particular the nonterminals) using a **bold font with serifs**, and all the fragments of our Scheme
language with a light sans-serif font. For instance, **e** means the ML expression nonterminal and e means the Scheme expression nonterminal. These distinctions are meaningful,
and throughout this paper we use them implicitly. We have not generally given language
terminals this treatment, because in our judgment it makes things less rather than more


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


e = x _|_ v _|_ (e e) _|_ ( _op_ e e) _|_ ( `if0` e e e) _|_ ( _pr_ e) _|_ ( `wrong` _str_ )
v = ( _λ_ x _._ e) _|_ ~~_n_~~
_op_ = + _| −_
_pr_ = `proc` ? _|_ `nat` ?
x = Scheme variables [distinct from ML variables]
E = [ ] _S |_ (E e) _|_ (v E) _|_ ( _op_ E e) _|_ ( _op_ v E) _|_ ( `if0` E e e) _|_ ( _pr_ E)


Γ, x : **TST** _⊢S_ e : **TST**
Γ, x : **TST** _⊢S_ x : **TST** Γ _⊢S_ ( _λ_ x _._ e) : **TST**

Γ _⊢S_ e1 : **TST** Γ _⊢S_ e2 : **TST** Γ _⊢S_ e1 : **TST** Γ _⊢S_ e2 : **TST**
Γ _⊢S_ (e1 e2) : **TST** Γ _⊢S_ ( _op_ e1 e2) : **TST**

Γ _⊢S_ e1 : **TST** Γ _⊢S_ e2 : **TST** Γ _⊢S_ e3 : **TST**
Γ _⊢S_ ( `if0` e1 e2 e3) : **TST**
Γ _⊢S_ e1 : **TST**
Γ _⊢S_ ( _pr_ e1) : **TST** Γ _⊢S_ ( `wrong` _str_ ) : **TST**


_E_ [(( _λ_ x _._ e) v)] _S_ _→_ _E_ [e[v _/_ x]]
_E_ [(v1 v2)] _S_ _→_ _E_ [ `wrong` “non-procedure”]
(where v1 _̸_ = _λ_ x _._ e)
_E_ [(+ ~~_n_~~ 1 ~~_n_~~ 2 ~~)~~ ] _S_ _→_ _E_ [ ~~_n_~~ 1 ~~+~~ ~~_n_~~ 2 ~~]~~
_E_ [( _−_ ~~_n_~~ 1 ~~_n_~~ 2 ~~)~~ ] _S_ _→_ _E_ [ _max_ ( _n_ 1 _−_ _n_ 2 _,_ 0)]
_E_ [( _op_ v1 v2)] _S_ _→_ _E_ [ `wrong` “non-number”]
(where v1 _̸_ = ~~_n_~~ or v2 _̸_ = ~~_n_~~ ~~)~~
_E_ [( `if0` 0 e1 e2)] _S_ _→_ _E_ [e1]
_E_ [( `if0` v e1 e2)] _S_ _→_ _E_ [e2] (where v _̸_ = 0)
_E_ [( `proc` ? ( _λ_ x _._ e))] _S_ _→_ _E_ [0]
_E_ [( `proc` ? v)] _S_ _→_ _E_ [1] (where v _̸_ = ( _λ_ x _._ e) for any x, e)
_E_ [( `nat` ? ~~_n_~~ )] _S_ _→_ _E_ [0]
_E_ [( `nat` ? v)] _S_ _→_ _E_ [1] (where v _̸_ = ~~_n_~~ for any _n_ )
_E_ [( `wrong` _str_ )] _S_ _→_ **Error** : _str_


Fig. 2. Core calculus for Scheme, primed for interoperability


clear. Occasionally we use a subscript instead of a font distinction in cases where the font
difference would be too subtle.
Figure 3 summarizes the extensions to Figures 1 and 2 to support the lump embedding,
and the next four subsections describe its syntax, type system, and operational semantics.


### 2.1 Syntax


The syntaxes of the two languages we use as our starting point are shown in Figures 1
and 2. On the ML side, we have taken the explicitly-typed lambda calculus and added
numbers (where ~~_n_~~ indicates the syntactic term representing the number _n_ ) and a few builtin primitives, including an `if0` form. On the Scheme side, we have taken an untyped
lambda calculus and added the same extensions plus some useful predicates and a `wrong`
form that takes a literal error message string.


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


**e** = _··· |_ ( _[τ]_ _MS_ e)
**v** = _··· |_ ( **[L]** _MS_ v)
_τ_ = _··· |_ **L**
**E** = _··· |_ ( _[τ]_ _MS_ E)


e = _··· |_ ( _SM_ _[τ]_ **e** )
v = _··· |_ ( _SM_ _[τ]_ **v** ) where _τ ̸_ = **L**


E = _··· |_ ( _SM_ _[τ]_ **E** )
_E_ = **E**


Γ _⊢S_ e : **TST** Γ _⊢M_ **e** : _τ_
Γ _⊢M_ ( _[τ]_ _MS_ e) : _τ_ Γ _⊢S_ ( _SM_ ~~_[τ]_~~ **e** ) : **TST**


_E_ [( _[τ]_ _MS_ ( _SM_ _[τ]_ **v** ))] _M →_ _E_ [ **v** ]
_E_ [( _[τ]_ _MS_ v)] _M →_ _E_ [ _[τ]_ _MS_ ( `wrong` “Bad value”)]
if _τ ̸_ = **L** and v _̸_ = ( _SM_ _[τ]_ **v** ) for any **v**
_E_ [( _SM_ **[L]** ( **[L]** _MS_ v))] _S →_ _E_ [v]


Fig. 3. Extensions to Figures 1 and 2 to form the lump embedding


To extend that base syntax with the ability to interoperate, we need a way of writing
down a program that contains both ML and Scheme code. While real systems typically do
this by somehow allowing the programmer to call predefined foreign-language functions
from shared libraries, we would rather keep our system more abstract than that. Instead, we
introduce syntactic _boundaries_ between ML and Scheme, which are cross-language casts
that indicate a switch of languages. We will use boundaries like these in all the systems we
present.
Concretely we represent a boundary as a new kind of expression in each language. To
the ML grammar, we add


**e** = _··· |_ ( _[τ]_ _MS_ e)


(think of MS as “ML-outside, Scheme-inside”) and to the Scheme grammar we add


e = _··· |_ ( _SM_ _[τ]_ **e** )


(think of SM as “Scheme outside, ML inside”) where the _τ_ on the ML side of each boundary indicates the type ML will consider its side of the boundary to be. These grammar
extensions are in Figure 3. [1]


### 2.2 Typing rules


In Figure 1, ML has a standard type system with the typing judgment _⊢M_ where numbers
have type **Nat** and functions have arrow types. Similarly, in Figure 2, Scheme has a trivial
type system with the judgment _⊢S_ that gives all closed terms the type **TST** (“the Scheme
type”).


1Our choice of representation allows a program term to represent finer-grained interoperability than real multilanguage systems typically let programmers write down (although intermediate states in a computation can typically reach all of the states our boundaries can express). We could impose restrictions on initial program terms to
make them correspond more directly to programs a programmer could type in, but this would just encumber us
without fundamentally changing the system.


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


In our lump embedding extension, we add a new type **L** (for “lump”) to ML and we
add a new rule to each typing judgment corresponding to the new syntactic forms. The
new Scheme judgment says that an ( _SM_ _[τ]_ **e** ) boundary is well-typed if ML’s type system
proves **e** has type _τ_ - that is, a Scheme program type-checks if it is closed and all its ML
subterms have the types the program claims they have. The new ML judgment says that
( _[τ]_ _MS_ e) has type _τ_ if e type-checks under Scheme’s typing system. In both cases, _τ_ can be
any type, not just **L** as one might expect. If _τ_ = **L** we are sending a native Scheme value
across the boundary (which will be a lump in ML); if _τ ̸_ = **L** we are sending an ML value
across the boundary (which will be a lump in Scheme).
In these typing judgments, Scheme rules use the same type environment that ML does.
We do that to allow ML expressions to refer to variables bound by ML (or vice versa)
even if they are separated by a sequence of boundaries (this is necessary to give types to
functions that use foreign arguments; we give an example of such a function in Section 2.4).
We assume that Scheme and ML variables are drawn from disjoint sets.


### 2.3 Evaluation contexts


We use Felleisen-and-Hieb-style context-sensitive reduction semantics to specify the operational semantics for our systems. In Figure 1, we define an evaluation context for ML ( **E** )
and one for Scheme (E). [2] We also use a third, unspecified evaluation context ( _E_ ) for the
definitions of the rewriting rules (whose precise role with respect to those rules is explained
below). Intuitively, _E_ corresponds to “whole program” evaluation contexts. A “whole program” is necessarily either a term in ML that might contain calls into Scheme or a term in
Scheme that might contain calls into ML; in either case, even though a reduction step compute some intermediate value using the foreign language’s rules, it cannot change whether
the overall program in which that computation takes place is written in ML or Scheme.
The formal reflection of that fact is that while a single program’s reduction sequence might
involve reduction rules drawn from both ML and Scheme, the overall evaluation context
in which those rules apply will never change; it will either be an ML context for the entire
sequence, or a Scheme context for the entire sequence. Since we have arbitrarily chosen to
model ML programs that can call into Scheme (rather than Scheme programs that call into
ML), our programs begin and end with ML and we take _E_ = **E** in Figure 3.
To allow evaluation of Scheme expressions embedded in ML expressions (and vice
versa), we must let ML evaluation contexts contain Scheme evaluation contexts and vice
versa. We do that by adding new context productions for boundaries:


**E** = _··· |_ ( _[τ]_ _MS_ E)
E = _··· |_ ( _SM_ _[τ]_ **E** )


Evaluation of an ML boundary proceeds by reducing its embedded Scheme expression in a
Scheme context, and evaluation of a Scheme boundary proceeds by reducing its embedded
ML expression in an ML context. To keep things clear, we also introduce two different
notations for holes: [ ] _M_ for holes in which an ML term is expected, and [ ] _S_ for holes in
which a Scheme term is expected.


2We have chosen, for both of the languages we are combining, to follow a call-by-value evaluation order; if we
wanted, say, our ML language to follow call-by-name evaluation order we could simply change the definition of
its evaluation contexts (and its corresponding function application rule) to yield a working system. That choice is
orthogonal to the rest of the development of this paper.


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


### 2.4 Reduction rules


The reduction rules in the core model are all reasonably standard, with a few peculiarities.
On the ML side, we allow subtraction of two numbers but floor all results at zero; this
is because we only allow natural numbers in the language. The Scheme side has a bit
more going on dynamically. Since Scheme has only a trivial type system, we add dynamic
checks to every appropriate form that reduce to `wrong` if they receive an illegal value. The
reduction rule for `wrong` itself discards the entire program context and aborts the program
with an error message.
To combine the languages, we might hope to just merge their sets of reductions together.
That does not quite work. The primary problem is that the “interesting parts” of the rules
have different domains and ranges: ML rules rewrite ML to ML, and Scheme rules rewrite
Scheme to Scheme or a distinguished error state. To define single reduction rule for a multilanguage system we must standardize on set of terms for the reduction relation to rewrite.
In particular, since _→_ rewrites whole programs to whole programs, and we have decided
that whole programs are written in ML, all of the relation’s cases must rewrite ML terms
to ML terms. Furthermore since Scheme reductions may abort the entire program with an
error, the range of the final type must include the distinguished error marker **Error** : str.
Concretely, to make Scheme rules operate on ML programs, we write Scheme’s rules to
apply to Scheme terms in arbitrary _top-level_ ( _E_ ) contexts. For symmetry, we give the same
treatment to ML terms.
A few examples may help further clarify why the top-level context is necessary for
Scheme and ML rules. Consider the ML context


( `if0` [ ] _M_ **e** 1 **e** 2)


This is a legal ML evaluation context to which we might expect ML reduction rules to
apply. But if we plug ( **[Nat]** _MS_ [ ] _S_ ) into the hole, we get the new context

( `if0` ( **[Nat]** _MS_ [ ] _S_ ) **e** 1 **e** 2)


This is still an ML evaluation context, not a Scheme evaluation context; it just happens that
its hole is a Scheme hole instead of an ML hole. Since we want Scheme reduction rules
to apply to terms in this hole, we must therefore allow Scheme reduction rules to apply to
ML contexts with Scheme holes.
To finish the lump embedding, all that remains is to specify the reduction rules and
values for the boundaries between languages. If an _MS_ boundary of type **L** has a Scheme
value inside, we consider the entire expression to be an ML value. Similarly, when an _SM_
boundary of a non-lump type has an ML value inside, we consider the whole expression
to be a Scheme value. In contrast, if an _MS_ boundary with a non-lump type has a Scheme
value in it, or when an _SM_ boundary of a lump type has an ML value inside, we expect
that inner value to be the foreign representation of a native value, and our reduction rules
should turn it back into a native value. We do that by cancelling matching boundaries,
shown in Figure 3’s reduction rules.
ML’s typing rules guarantee that values that appear inside ( _SM_ **[L]** **v** ) expressions will in
fact be lump values, so the _SM_ **[L]** reduction can safely restrict its attention to values of the
correct form. On the other hand, Scheme offers no guarantees, so the rule for eliminating
an _[τ]_ _MS_ boundary must apply whenever the Scheme expression is a value at all.
These additions give us a precise account of the behavior for lump embedding we described at the beginning of this section. To get a sense of how the calculus works, imagine


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


how a very simple foreign interface between ML and Scheme might actually look. Suppose
we have the following Scheme library:

```
(define add1 (lambda (x) (+ x 1)))
(define a-constant 3)

```

An ML program might interact with these definitions using a built-in `getSchemeValue`
function and make foreign function calls using a `foreignApply` function, like this:

```
val schemeAdd1 : Scheme = getSchemeValue("add1")
val schemeConst : Scheme = getSchemeValue("a-constant")
val resl : Scheme = foreignApply(schemeAdd1, schemeConst)

```

We can model this situation as follows, using boundaries to allow ourselves to write down
the Scheme computations and using **L** for the `Scheme` type: [3]


( **let** (( **fa** : **L** _→_ **L** _→_ **L** _._ ( _λ_ **f** : **L** _. λ_ **x** : **L** _._ ( **[L]** _MS_ (( _SM_ **[L]** **f** ) ( _SM_ **[L]** **x** ))))))
( **fa** ( **[L]** _MS_ ( _λ_ x _._ (+ x 1))))
( **[L]** _MS_ 3))
_→_ (( _λ_ **f** : **L** _. λ_ **x** : **L** _._ ( **[L]** _MS_ (( _SM_ **[L]** **f** ) ( _SM_ **[L]** **x** ))))
( **[L]** _MS_ ( _λ_ x _._ (+ x 1)))
( **[L]** _MS_ 3))
_→_ [2] **[ L]** _MS_ (( _SM_ **[L]** ( **[L]** _MS_ ( _λ_ x _._ (+ x 1)))( _SM_ **[L]** ( **[L]** _MS_ 3))))
_→_ **L** _MS_ (( _λ_ x _._ (+ x 1)) ( _SM_ **L** ( **L** _MS_ 3))))
_→_ **L** _MS_ (( _λ_ x _._ (+ x 1)) 3)
_→_ **L** _MS_ (+ 3 1)
_→_ **L** _MS_ 4


In the initial term of this reduction sequence, we define **fa** (for “foreign-apply”) using
just the built-in boundaries of our model as an ML function that takes two foreign values,
applies the first to the second in Scheme, and returns the result as a foreign value. We
model the two uses of `getSchemeValue` as direct uses of ML-to-Scheme boundaries, the
first containing a Scheme add-one function and the second the Scheme number 3. In two
computation steps, we plug in the Scheme function and its argument into the body of **fa** . In
that term there are two instances of ( _SM_ **[L]** ( **[L]** _MS_ v)) subterms, both of which are cancelled
in the next two computation steps. After those cancellations, the term is just a Scheme
application of the add-one function to 3, which reduces to the Scheme value 4.
If we try to apply an add-one function written directly in ML to the Scheme number 3
instead (and adjust **fa** ’s type to make that possible), we will end up with an intermediate
term like this:

( **[Nat]** _MS_ (( _SM_ **[Nat]** _[→]_ **[Nat]** ( _λ_ **x** : **Nat** _._ (+ **x** 1))) 3))
_→_ ( **[Nat]** _MS_ ( `wrong` “non-procedure”))
_→_ **Error** : non-procedure


Here, Scheme tries to apply the ML function directly, which leads to a runtime error since
it is illegal for Scheme to apply ML functions.
We cannot make the analogous mistake and try to apply a Scheme function in ML, since
terms like ( **[L]** _MS_ ( _λ_ x _._ (+ x 1))) 3 are ill-typed. The type system cannot protect us from


3In this example, we use **let** as a binding form though it is not in our language. We can expand it to the core
language we have defined so far using the “left-left-lambda” encoding ( **let** (( _f_ : _τ._ **e** 1)) **e** 2) = (( _λ f_ : _τ._ **e** 2) **e** 1).


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


mistakes such as ( **[Nat]** _[→]_ **[Nat]** _MS_ ( _λ_ x _._ (+ x 1))) 3, though. In this case ML expects Scheme
to produce a lump containing an ML value of type **Nat** _→_ **Nat** ; since Scheme produces a
native Scheme value instead, the term immediately steps to a runtime error.
The formulation of the lump embedding in Figure 3 allows us to prove type soundness
using the standard technique of preservation and progress. In this statement, notice we
permit the ML program **e** to reduce to an error even though a pure-ML program can never
do so; this is because a Scheme subterm within the ML term might cause an error itself.
The fact that Scheme is the only source of errors is implicit in this formulation, though,
because the only rules that actually rewrite a term into the explicit **Error** : str form we use
are Scheme reductions.


THEOREM 1. _If_ Γ _⊢M_ _**e**_ : _τ, then either_ _**e**_ _→_ _[∗]_ _**v**_ _,_ _**e**_ _→_ _[∗]_ **Error** _: str, or_ _**e**_ _diverges._


Before we can proceed to establishing preservation and progress, we need a few technical lemmas, all of which are standard: uniqueness of types, inversion, and replacement.
The proofs of the first two are entirely standard, but the replacement lemma requires a
slight generalization from its presentation in Wright and Felleisen [1994].


LEMMA 2. _If_ Γ _⊢M_ _**e**_ : _τ, then:_

_—If_ _**e**_ _[′]_ _is a subterm of_ _**e**_ _and_ Γ _[′]_ _⊢M_ _**e**_ _[′]_ : _τ_ _[′]_ _, then for all terms_ _**e**_ _[′′]_ _where_ Γ _[′]_ _⊢M_ _**e**_ _[′′]_ : _τ_ _[′]_ _,_
Γ _⊢M_ _**e**_ [ _**e**_ _[′]_ _/_ _**e**_ _[′′]_ ] : _τ._
_—If e_ _[′]_ _is a subterm of_ _**e**_ _and_ Γ _[′]_ _⊢S e_ _[′]_ : _**TST**_ _, then for all terms e_ _[′′]_ _where_ Γ _[′]_ _⊢S e_ _[′′]_ : _**TST**_ _,_
Γ _⊢M_ _**e**_ [ _e_ _[′]_ _/e_ _[′′]_ ] : _τ._


Given these we can show preservation:


LEMMA 3. _If ⊢M_ _**e**_ : _τ and_ _**e**_ _→_ _**e**_ _[′]_ _, then ⊢M_ _**e**_ _[′]_ : _τ._

PROOF. By cases on the reduction **e** _→_ **e** _[′]_ . With the above lemmas, the cases are entirely
standard except for the boundary reductions. We present only those.
**Case** _E_ [ _[τ]_ _[′]_ _MS_ ( _SM_ _[τ]_ _[′]_ **v** )] _→_ _E_ [ **v** ]
By premise and uniqueness of types, we have that Γ _⊢M_ ( _[τ]_ _[′]_ _MS_ ( _SM_ _[τ]_ _[′]_ **v** )) : _τ_ _[′]_ . By inversion
we have that Γ _⊢S_ ( _SM_ _[τ]_ _[′]_ **v** ) : **TST**, and by inversion again we have that Γ _⊢M_ **v** : _τ_ _[′]_ . Thus
by replacement, _E_ [ **v** ] has type _τ_ .
**Case** _E_ [( _[τ]_ _[′]_ _MS_ v)] _M →_ _E_ [( _[τ]_ _[′]_ _MS_ ( `wrong` “Bad value”))] where v _̸_ = ( _SM_ _[τ]_ _[′]_ **v** )
By premise and uniqueness of types, Γ _⊢M_ ( _[τ]_ _[′]_ _MS_ v) : _τ_ _[′]_ . A calculation shows that

( _[τ]_ _[′]_ _MS_ ( `wrong` “Bad value”)


also has type _τ_ _[′]_ in Γ, so by replacement

_E_ [( _[τ]_ _[′]_ _MS_ ( `wrong` “Bad value”))]


has type _τ_ .
**Case** _E_ [( _SM_ **[L]** ( **[L]** _MS_ v))] _S →_ _E_ [v]
By premise and uniqueness of types, we have that Γ _⊢S_ ( _SM_ **[L]** ( **[L]** _MS_ v)) : **TST** . By inversion
we have that Γ _⊢M_ ( **[L]** _MS_ v) : **L**, and by inversion again we have that Γ _⊢S_ v : **TST** . Thus
by replacement, _E_ [v] has type _τ_ .


To prove progress, we have to strengthen the statement of the lemma; we need to be
able to use induction on both ML’s and Scheme’s typing judgments, and we need to prove


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


the statement for all evaluation contexts because we have no notion of evaluating Scheme
programs in empty contexts.


LEMMA 4. _For all ML expressions_ _**e**_ _and Scheme expressions e, both of the following_
_hold:_


_(1) If_ _⊢M_ _**e**_ : _τ, then either_ _**e**_ _is an ML value or for all top-level evaluation contexts_
_E_ [ ] _M either there exists an_ _**e**_ _[′]_ _such that E_ [ _**e**_ ] _→_ _**e**_ _[′]_ _or E_ [ _**e**_ ] _→_ **Error** _: str for some error_
_message str._
_(2) If ⊢S e_ : _**TST**_ _, then either e is a Scheme value or for all top-level evaluation contexts_
_E_ [ ] _S either there exists an_ _**e**_ _[′]_ _such that E_ [ _e_ ] _→_ _**e**_ _[′]_ _or E_ [ _e_ ] _→_ **Error** _: str for some error_
_message str._


PROOF. By simultaneous induction on the structure of the typing derivation. Cases
generally make use of the the fact that we can compose contexts where the hole in the
outer context corresponds to the outermost language of the inner context, but are otherwise
straightforward. We show the most interesting case.


_⊢S_ e : **TST**
**Case**
_⊢M_ ( _[τ]_ _MS_ e) : _τ_ [:]

We must show that either ( _[τ]_ _MS_ e) is a value or that for an arbitrary top-level evaluation
context _E_ [ ] _M_, _E_ [( _[τ]_ _MS_ e)] reduces. If e is a Scheme value, then depending on _τ_ either the
entire expression is a value or one of the two reduction rules for _[τ]_ _MS_ boundaries directly
applies. If e is not a Scheme value, then by induction on (2) we have that for all evaluation
contexts with Scheme holes, e can reduce. The context _E_ [( _SM_ _[τ]_ [ ] _S_ )] is an ML evaluation
context with a Scheme hole; thus _E_ [( _SM_ _[τ]_ e)] reduces as required.


With these two lemmas established, Theorem 1 is nearly immediate:


PROOF. Combination of lemmas 3 and 4.


We should point out that because of the way we have combined the two languages,
type soundness entails that both languages are type-sound with respect to _their own_ type
systems — in other words, both single-language type soundness proofs are special cases.
So Theorem 1 makes a stronger claim than the claim that an interpreter written in ML
automatically forms a “type-sound” embedding because all ML programs must well-typed,
since the latter only establishes type-soundness with respect to one of the two involved
languages.


## 3. THE NATURAL EMBEDDING


The lump embedding is a useful starting point, but realistic multi-language systems offer
richer cross-language communication primitives. A more useful way to pass values between our Scheme and ML models, suggested many times in the literature ( _e.g._, [Benton
2005; Ramsey 2003; Ohori and Kato 1993]) is to use a type-directed strategy to convert
ML numbers to equivalent Scheme numbers and ML functions to equivalent Scheme functions (for some suitable notion of equivalence) and vice versa. We call this the natural
embedding.
We can quickly get at the essence of this strategy by extending the core calculi from
Figures 1 and 2, just as we did before to form the lump embedding. Again, we add new
syntax reduction rules to Figures 1 and 2 that pertain to boundaries. In this section we will


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


add _[τ]_ _MSN_ and _SMN_ _[τ]_ [boundaries, adding the subscript N (for “natural”) only to distinguish]
these new boundaries from lump boundaries from Section 2.
We will assume we can translate numbers from one language to the other, and give
reduction rules for boundary-crossing numbers based on that assumption:


_E_ [( _SMN_ **[Nat]** ~~_n_~~ ~~)~~ ] _S →_ _E_ ~~[~~ ~~_n_~~ ~~]~~
_E_ [( **[Nat]** _MSN_ ~~_n_~~ ~~)~~ ] _M →_ _E_ ~~[~~ ~~_n_~~ ~~]~~


In some multi-language settings, differing byte representations might complicate this task.
Worse, some languages may have more expansive notions of numbers than others — for
instance, the actual Scheme language treats many different kinds of numbers uniformly
(e.g., integers, floating-point numbers, arbitrary precision rationals, and complex numbers), whereas in the actual ML language these numbers are distinguished. More sophisticated versions of the above rules would address these problems — for a concrete example
involving paths and strings see Section 7.
We must be more careful with procedures, though. We cannot get away with just moving
the text of a Scheme procedure into ML or vice versa; aside from the obvious problem
that their grammars generate different sets of terms, ML does not even have a reasonable
equivalent for every Scheme procedure. Instead, for this embedding we represent a foreign
procedure with a proxy. We represent a Scheme procedure in ML at type _τ_ 1 _→_ _τ_ 2 by
a new procedure that takes an argument of type _τ_ 1, converts it to a Scheme equivalent,
runs the original Scheme procedure on that value, and then converts the result back to ML
at type _τ_ 2. For example, ( _[τ]_ [1] _[→][τ]_ [2] _MSN λ_ x _._ e) becomes ( _λ_ **x** : _τ_ 1 _._ _[τ]_ [2] _MSN_ (( _λ_ x _._ e)( _SMN_ _[τ]_ [1] **[x]** [)))][ and]
vice versa for Scheme to ML. Note that the boundary that converts the argument is an
_SMN_ _[τ]_ [1] [boundary, not an] _[ τ]_ [1] _[MS][N]_ [ boundary. The direction of conversion reverses for function]
arguments.
This would complete the natural embedding, but for one important problem: the system
has stuck states, since a boundary might receive a value of an inappropriate shape. Stuck
states violate type-soundness, and in an implementation they might correspond to segmentation faults or other undesirable behavior. As it turns out, higher-order contracts [Findler
and Felleisen 2002; Findler and Blume 2006] arise naturally as the checks required to
protect against these stuck states. We show that in the next three sections: first we add
dynamic guards directly to boundaries to provide a baseline, then show how to separate
them, and finally observe that these separated guards are precisely contracts between ML
and Scheme, and that since ML statically guarantees that it always lives up to its contracts,
we can eliminate their associated dynamic checks.


### 3.1 A simple method for adding error transitions


In the lump embedding, we can always make a single, immediate check that would tell us
if the value Scheme provided ML was consistent with the type ML ascribed to it. This is
no longer possible, since we cannot know if a Scheme function always produces a value
that can be converted to the appropriate type. Still, we can perform an optimistic check that
preserves ML’s type safety: when a Scheme value crosses a boundary, we only check its
first-order qualities — _i.e._, whether it is a number or a procedure. If it has the appropriate
first-order behavior, we assume the type ascription is correct and perform the conversion,
distributing into domain and range conversions as before. If it does not, we immediately
signal an error. This method works to catch all errors that would lead to stuck states; even
though it only checks first-order properties, the program can only reach a stuck state if


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


**e** = _··· |_ ( _[τ]_ _MSG_ e)
e = _··· |_ ( _GSM_ _[τ]_ **e** )


**E** = _··· |_ ( _[τ]_ _MSG_ E)
E = _··· |_ ( _GSM_ _[τ]_ **E** )


Γ _⊢S_ e : **TST** Γ _⊢M_ **e** : _τ_
Γ _⊢M_ ( _[τ]_ _MSG_ e) : _τ_ Γ _⊢S_ ( _GSM_ ~~_[τ]_~~ **e** ) : **TST**


_E_ [( _GSM_ **[Nat]** ~~_n_~~ )] _S →_ _E_ ~~[~~ ~~_n_~~ ]
_E_ [( _GSM_ _[τ]_ [1] _[→][τ]_ [2] **v** )] _S →_ _E_ [( _λ_ x _._ ( _GSM_ _[τ]_ [2] ( **v** ( _[τ]_ [1] _MSG_ x))))]
_E_ [( **[Nat]** _MSG_ ~~_n_~~ ~~)~~ ] _M →_ _E_ ~~[~~ ~~_n_~~ ]
_E_ [( **[Nat]** _MSG_ v)] _M →_ _E_ [ **[Nat]** _MSG_ ( `wrong` “Non-number”)]
v _̸_ = ~~_n_~~ for any _n_
_E_ [( _[τ]_ [1] _[→][τ]_ [2] _MSG_ ( _λ_ x _._ e))] _M →_ _E_ [( _λ_ **x** : _τ_ 1 _._ ( _[τ]_ [2] _MSG_ (( _λ_ x _._ e)( _GSM_ _[τ]_ [1] **x** ))))]
_E_ [( _[τ]_ [1] _[→][τ]_ [2] _MSG_ v)] _M →_ _E_ [( _[τ]_ [1] _[→][τ]_ [2] _MSG_ ( `wrong` “Non-procedure”))]
v _̸_ = _λ_ x _._ e for any x, e


Fig. 4. Extensions to Figure 1 and 2 to form the simple natural embedding


a value is used in such a way that it does not have the appropriate first-order properties
anyway.
To model this method, rather than adding the _SMN_ _[τ]_ [and] _[ τ][MS][N]_ [ constructs to our core lan-]
guages from Figures 1 and 2, we instead add “guarded” versions _GSM_ _[τ]_ and _[τ]_ _MSG_ (for
“guard, then SM boundary” and “MS boundary, then guard”) shown in Figure 4. These
rules translate values in the same way that _SMN_ _[τ]_ [and] _[ τ][MS][N]_ [ did before, but also detect con-]
crete, first-order witnesses to an invalid type ascription ( _i.e._, numbers for procedures or
procedures for numbers) and abort the program if one is found. We call the language
formed by these rules the simple natural embedding. We give its rules in Figure 4, but it
may be easier to understand how it works by reconsidering the examples we gave at the end
of Section 2. Each of those examples, modified to use the natural embedding rather than
the lump embedding, successfully evaluates to the ML number 4. Here is the reduction
sequence produced by the last of those examples, which was ill-typed before:


(( **[Nat]** _[→]_ **[Nat]** _MSG_ ( _λ_ x _._ (+ x 1))) 3)
_→_ (( _λ_ **x** _[′]_ : **Nat** _._ **[Nat]** _MSG_ (( _λ_ x _._ (+ x 1)) ( _GSM_ **[Nat]** **x** _[′]_ ))) 3)
_→_ ( **[Nat]** _MSG_ (( _λ_ x _._ (+ x 1)) ( _GSM_ **[Nat]** 3)))
_→_ ( **[Nat]** _MSG_ (( _λ_ x _._ (+ x 1)) 3))
_→_ ( **[Nat]** _MSG_ (+ 3 1))
_→_ ( **[Nat]** _MSG_ 4)
_→_ 4


ML converts the Scheme add-one function to an ML function with type **Nat** _→_ **Nat** by replacing it with a function that converts its argument to a Scheme number, feeds that number
to the original Scheme function, and then converts the result back to an ML number. Then
it applies this new function to the ML number 3, which gets converted to the Scheme num

ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


ber 3, run through the Scheme function, and finally converted back to the ML number 4,
which is the program’s final answer.
The method works at higher-order types because it applies type conversions recursively.
Consider this expression:

( [(] **[Nat]** _[→]_ **[Nat]** [)] _[→]_ **[Nat]** _MSN_ ( _λ_ f _._ ( `if0` (f 1) 2 f)))


Depending on the behavior of its arguments, the Scheme procedure may or may not produce a number. ML treats it as though it definitely had type ( **Nat** _→_ **Nat** ) _→_ **Nat**, and
wraps it to the ML value

( _λ_ **x** : **Nat** _→_ **Nat** _._ ( **[Nat]** _MSN_ (( _λ_ f _._ ( `if0` (f 1) 2 f)) ( _SMN_ **[Nat]** _[→]_ **[Nat]** **x** ))))


Whenever this value is applied to a function, that function is converted to a Scheme
value at type **Nat** _→_ **Nat** and the result is converted from Scheme to ML at type **Nat** . Thus
conversion in either direction works at a given type if it works in _both_ directions at all
smaller types. In this case, if f returns 0, then the surrounding `if0` will return 2, which
can be converted to the ML number 2 and the program can continue. If f returns a nonzero
value, then the surrounding `if0` will return f itself which cannot be converted to a number.
Thus the boundary will signal an error, halting the program.


THEOREM 5. _If ⊢M_ _**e**_ : _τ, then either_ _**e**_ _→_ _[∗]_ _**v**_ _,_ _**e**_ _→_ _[∗]_ **Error** _: str, or_ _**e**_ _diverges._


PROOF. By a standard argument along the lines of Theorem 1.


### 3.2 A refinement: guards


Adding dynamic checks to boundaries themselves is an expedient way to ensure type
soundness, but it couples the conceptually-unrelated tasks of converting values from one
language to another and signalling errors. In this subsection and the next, we pull these
two tasks apart and show that the boundaries we have defined implicitly contain FindlerFelleisen style higher-order contracts.
To decouple error-handling from value conversion, we separate the guarded boundaries
of the previous subsection into their constituent parts: boundaries and guards. These separated boundaries have the semantics of the _[τ]_ _MSN_ and _SMN_ _[τ]_ [boundaries we introduced at the]
beginning of this section. Guards will be new expressions of the form ( _G_ _[τ]_ e) that perform
all dynamic checks necessary to ensure that their arguments behave as _τ_ in the sense of the
previous subsection. In all initial terms, we will wrap every boundary with an appropriate
guard: ( _[τ]_ _MSN_ ( _G_ _[τ]_ e)) instead of ( _[τ]_ _MSG_ e) and ( _G_ _[τ]_ ( _SMN_ _[τ]_ **[e]** [))][ instead of][ (] _[GSM][τ]_ **[ e]** [)][.]
Figure 5 shows the rules for guards. An **Nat** guard applied to a number reduces to that
number, and the same guard applied to a procedure aborts the program. A _τ_ 1 _→_ _τ_ 2 guard
aborts the program if given a number, and if given a procedure reduces to a new procedure
that applies a _τ_ 1 guard to its input, runs the original procedure on that value, and then
applies a _τ_ 2 guard to the original procedure’s result. This is just like the strategy we use to
convert functions in the first place, but it doesn’t perform any foreign-language translation
by itself; it just distributes the guards in preparation for conversion later on.
The guard distribution rules for functions can move a guard arbitrarily far away from the
boundary it protects; if this motion ever gave a value the opportunity to get to a boundary
without first being blessed by the appropriate guard, the system would get stuck. We can
prove this never happens by defining a combined language that has _both_ guarded boundaries _GSM_ _[τ]_ and _[τ]_ _MSG_ and unguarded boundaries with separated guards _[τ]_ _MSN_, _SMN_ _[τ]_ [, and]


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


**e** = _··· |_ ( _[τ]_ _MSN_ e)
e = _··· |_ ( _G_ _[τ]_ e) _|_ ( _SMN_ _[τ]_ **[e]** [)]


**E** = _··· |_ ( _[τ]_ _MSN_ E)
E = _··· |_ ( _G_ _[τ]_ E) _|_ ( _SMN_ _[τ]_ **[E]** [)]

Γ _⊢S_ e : **TST**
Γ _⊢S_ ( _G_ _[τ]_ e) : **TST**

Γ _⊢S_ e : **TST** Γ _⊢M_ **e** : _τ_
Γ _⊢M_ ( _[τ]_ _MSN_ e) : _τ_ Γ _⊢S_ ( _SMN_ ~~_[τ]_~~ **[e]** [)][ :] _[ τ]_


_E_ [( _SMN_ **[Nat]** ~~_n_~~ ~~)~~ ] _S →_ _E_ ~~[~~ ~~_n_~~ ~~]~~
_E_ [( **[Nat]** _MSN_ ~~_n_~~ ~~)~~ ] _M →_ _E_ ~~[~~ ~~_n_~~ ~~]~~
_E_ [( _SMN_ _[τ]_ [1] _[→][τ]_ [2] **v** )] _S →_ _E_ [( _λ_ x _._ ( _SMN_ _[τ]_ [2] [(] **[v]** [(] _[τ]_ [1] _[MS][N]_ [ x][))))]]
_E_ [( _[τ]_ [1] _[→][τ]_ [2] _MSN_ ( _λ_ x _._ e))] _M →_ _E_ [( _λ_ **x** : _τ_ 1 _._ ( _[τ]_ [2] _MSN_ (( _λ_ x _._ e)( _SMN_ _[τ]_ [1] **[x]** [))))]]
_E_ [( _G_ **[Nat]** ~~_n_~~ ~~)~~ ] _S →_ _E_ ~~[~~ ~~_n_~~ ~~]~~
_E_ [( _G_ **[Nat]** v)] _S →_ _E_ [ `wrong` “Non-number”] (v _̸_ = ~~_n_~~ for any _n_ )
_E_ [( _G_ _[τ]_ [1] _[→][τ]_ [2] ( _λ_ x _._ e))] _S →_ _E_ [( _λ_ x _[′]_ _._ ( _G_ _[τ]_ [2] (( _λ_ x _._ e)( _G_ _[τ]_ [1] x _[′]_ ))))]
_E_ [( _G_ _[τ]_ [1] _[→][τ]_ [2] v)] _S →_ _E_ [ `wrong` “Non-procedure”] (v _̸_ = ( _λ_ x _._ e) for any x, e)


Fig. 5. Extensions to Figures 1 and 2 to form the separated-guards natural embedding


_G_ _[τ]_ ; _i.e._ the language formed by combining Figures 1 and 2 with Figures 4 and 5. In this
combined language, an argument by induction shows that guarded boundaries are observationally equivalent to guards combined with unguarded boundaries.
We start by defining an evaluation function for the combined language. For all closed
ML terms **e** such that _⊢M_ **e** : _τ_,

_evalN_ ( **e** ) = `proc` if **e** _→_ _[∗]_ _λ_ **x** : _τ._ **e**
_evalN_ ( **e** ) = _n_ if **e** _→_ _[∗]_ ~~_n_~~
_evalN_ ( **e** ) = **Error** : _s_ if **e** _→_ _[∗]_ **Error** : _s_


THEOREM 6. _evalN_ () _is a partial function._


PROOF. That _evalN_ () maps an input to at most one output follows from unique decomposition (Lemma 7 below). That it is not total follows from the existence of infinite
reduction chains in Scheme.


DEFINITION 1. _An_ instruction _is a term that appears syntactically on the left-hand side_
_of the →_ _reduction relation’s definition in Figures 1 and 2._


LEMMA 7.


_—For any term_ _**e**_ _, there exists at most one context_ _**E**_ _and instruction i such that_ _**e**_ = _**E**_ [ _i_ ] _._


_—For any term e, there exists at most one context E and instruction i such that e_ = _E_ [ _i_ ] _._


PROOF. By simultaneous induction on the structure of **e** and **e** .


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


Now we define program contexts **C** and C as the compatible closures of **e** and e, respectively. Holes in these contexts have names as in Section 2. Given those, we can define an
operational equivalence relation _≃_ in terms of the evaluator and contexts:


def
**e** 1 _≃_ **e** 2 _⇔∀_ **C** [ ] _M. evalN_ ( **C** [ **e** 1]) = _evalN_ ( **C** [ **e** 2])

def
e1 _≃_ e2 _⇔∀_ **C** [ ] _S. evalN_ ( **C** [e1]) = _evalN_ ( **C** [e2])


where **C** [ ] is a ML program context and the subscripts _M_ and _S_ indicate what type of hole
appears in it. We use ML contexts in both cases here because they are the top-level context
for programs. Notice that this formulation of contextual equivalence allows us to distinguish between different kinds of errors, and thus we believe is finer-grained than the more
typical formulation which only allows observation of termination versus non-termination.
The reason is that we have given our language no programmatic way to manipulate errors,
so there is no way to write a program that intercepts errors and loops on receiving error
message “a” but halts on receiving error message “b”. Nonetheless we believe our notion
of observational equivalence is the right one to use for this system, since even though a
_program_ cannot distinguish between two error messages we intend for a _user_ to be able to
do so (as the error message is printed onscreen, for example).


THEOREM 8. _For all Scheme expressions e and ML expressions_ _**e**_ _, the following propo-_
_sitions hold:_


(1) ( _[τ]_ _MSG e_ ) _≃_ ( _[τ]_ _MSN_ ( _G_ _[τ]_ _e_ ))
(2) ( _GSM_ _[τ]_ _**e**_ ) _≃_ ( _G_ _[τ]_ ( _SMN_ _[τ]_ _**[e]**_ [))]


The proof of this claim requires some technical lemmas. The first states that if two terms
are equivalent in any evaluation context, then they are equivalent in any context at all:


LEMMA 9. _If evalN_ ( _E_ [ _e_ 1]) = _evalN_ ( _E_ [ _e_ 2]) _for all E, then e_ 1 _≃_ _e_ 2 _._


PROOF. As in Felleisen et al. [1987].


Note that this also corresponds to Mason and Talcott’s “closed instantiations of uses”
(ciu) equivalence notion [Mason and Talcott 1991].
The second technical lemma states that if two terms uniquely reduce to terms that are
observationally equivalent, then they are equivalent themselves:


LEMMA 10. _If for all evaluation contexts E_ [ ] _, E_ [ _e_ 1] _→_ _[∗]_ _E_ [ _e_ _[′]_ 1 []] _[ (uniquely) and][ E]_ [ [] _[e]_ [2][]] _[ →][∗]_

_E_ [ _e_ _[′]_ 2 []] _[ (uniquely) and e][′]_ 1 _[≃]_ _[e]_ 2 _[′]_ _[, then e]_ [1] _[ ≃]_ _[e]_ [2] _[.]_

PROOF. Assume _e_ 1 _̸≃_ _e_ 2. Then there is some context _E_ _[′]_ [ ] such that _evalN_ ( _E_ _[′]_ [ _e_ 1])
produces a different result from _evalN_ ( _E_ _[′]_ [ _e_ 2]). But by premises, _E_ _[′]_ [ _e_ 1] _→_ _[∗]_ _E_ _[′]_ [ _e_ _[′]_ 1 []][ and]
_E_ _[′]_ [ _e_ 2] _→_ _[∗]_ _E_ _[′]_ [ _e_ _[′]_ 2 []][, and] _[ e][′]_ 1 _[≃]_ _[e]_ 2 _[′]_ [. By definition the evaluations of these two terms are the]
same. This is a contradiction.


With these lemmas established, we can prove the main theorem of interest.


PROOF. By Lemma 9, for each proposition it suffices to show that the two forms are
equivalent in any evaluation context _E_ [ ]. If **e** in (1) or e in (2) diverges or signals an error
when evaluated, then both sides of each equivalence do so as well. Thus it suffices to show
that the evaluation function produces identical results when **e** (or e) is a value **v** (or v) and
the entire expression appears in an evaluation context. We prove that by induction on _τ_ .


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


**Case** _τ_ = **Nat** : For (1): if v is the number ~~_n_~~ :


_E_ [( **[Nat]** _MSG_ ~~_n_~~ )] _→_ _E_ ~~[~~ ~~_n_~~ ~~]~~
_E_ [( **[Nat]** _MSN_ ( _G_ **[Nat]** ~~_n_~~ ))] _→_ _E_ [( **[Nat]** _MSN_ ~~_n_~~ ~~)~~ ] _→_ _E_ ~~[~~ ~~_n_~~ ]


If v is ( _λ_ x _._ e _[′]_ ), then


_E_ [( **[Nat]** _MSG_ ( _λ_ x _._ e _[′]_ ))] _→_ _E_ [( **[Nat]** _MSG_ ( `wrong` “Non-number”))] _→_ **Error** : Non-number
_E_ [( **[Nat]** _MSN_ ( _G_ **[Nat]** ( _λ_ x _._ e _[′]_ )))] _→_ _E_ [( **[Nat]** _MSN_ ( `wrong` “Non-number”))] _→_ **Error** : Non-number


For (2): the analogous argument applies, but by inversion we know that **v** must be a
natural number so the error case is impossible.
**Case** _τ_ = _τ_ 1 _→_ _τ_ 2: For (1): if v is ( _λ_ x _._ e _[′]_ ), then the left-hand side expression reduces as
follows:


_E_ [( _[τ]_ [1] _[→][τ]_ [2] _MSG_ ( _λ_ x _._ e _[′]_ ))] _→_ _E_ [( _λ_ **x** : _τ_ 1 _._ ( _[τ]_ [2] _MSG_ (( _λ_ x _._ e _[′]_ )( _GSM_ _[τ]_ [1] **x** ))))]


For the right-hand side:


_E_ [( _[τ]_ [1] _[→][τ]_ [2] _MSN_ ( _G_ _[τ]_ [1] _[→][τ]_ [2] ( _λ_ x _._ e _[′]_ )))]
_→_ (by guard reduction)
_E_ [( _[τ]_ [1] _[→][τ]_ [2] _MSN_ ( _λ_ x _[′]_ _.G_ _[τ]_ [2] (( _λ_ x _._ e _[′]_ )( _G_ _[τ]_ [1] x _[′]_ ))))]
_→_ (by boundary reduction)
_E_ [( _λ_ **x** _[′′]_ : _τ_ 1 _._ ( _[τ]_ [2] _MSN_ (( _λ_ x _[′]_ _.G_ _[τ]_ [2] (( _λ_ x _._ e _[′]_ )( _G_ _[τ]_ [1] x _[′]_ )))( _SMN_ _[τ]_ [1] **[x]** _[′′]_ [))))]]
_≃_ (by _βω_ [Sabry and Felleisen 1993])
_E_ [( _λ_ **x** _[′′]_ : _τ_ 1 _._ ( _[τ]_ [2] _MSN_ ( _G_ _[τ]_ [2] (( _λ_ x _._ e _[′]_ )( _G_ _[τ]_ [1] ( _SMN_ _[τ]_ [1] **[x]** _[′′]_ [))))))]]
_≃_ (by induction hypothesis 1)
_E_ [( _λ_ **x** _[′′]_ : _τ_ 1 _._ ( _[τ]_ [2] _MSN_ ( _G_ _[τ]_ [2] (( _λ_ x _._ e _[′]_ )( _GSM_ _[τ]_ [1] **x** _[′′]_ )))))]
_≃_ (by induction hypothesis 2)
_E_ [( _λ_ **x** _[′′]_ : _τ_ 1 _._ ( _[τ]_ [2] _MSG_ (( _λ_ x _._ e _[′]_ )( _GSM_ _[τ]_ [1] **x** _[′′]_ ))))]


If v is a number ~~_n_~~ ~~,~~ then


_E_ [( _[τ]_ [1] _[→][τ]_ [2] _MSG_ ~~_n_~~ ~~)~~ ] _→_ _E_ [( _[τ]_ [1] _[→][τ]_ [2] _MSG_ ( `wrong` “Non-procedure”))]
_→_ **Error** : Non-procedure


_E_ [( _[τ]_ [1] _[→][τ]_ [2] _MSN_ ( _G_ _[τ]_ [1] _[→][τ]_ [2] ~~_n_~~ ~~)~~ )] _→_ _E_ [( _[τ]_ [1] _[→][τ]_ [2] _MSN_ ( `wrong` “Non-procedure”))]
_→_ **Error** : Non-procedure


For (2): the analogous argument applies, with boundaries swapped in the final steps.
Also, again by inversion, we can rule out the case in which an error occurs.


From Theorem 8, we know that we can freely exchange any guarded boundary for an
unguarded boundary that is wrapped with an appropriate guard without affecting the program’s result. It follows that all programs in the separated-guard language that properly
wrap their boundaries with guards are well-behaved. The function _elabM_ () performs that


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


wrapping:


_elabM_ () : **e** _→_ **e**
...
_elabM_ (( _[τ]_ _MSN_ e)) = ( _[τ]_ _MSN_ ( _G_ _[τ]_ _elabS_ (e)))


_elabS_ () : e _→_ e
...
_elabS_ (( _SMN_ _[τ]_ [e][)) = (] _[G][ τ]_ [ (] _[SM]_ _N_ _[τ]_ _[elab][M]_ [(] **[e]** [)))]

(The missing cases in these definitions simply recur structurally on their inputs and otherwise leave them intact.)
Using _elabM_ () and _elabS_ () we can formulate a type soundness result for the natural,
separated guard embedding as a corollary of Theorem 8.


COROLLARY 11. _If_ _⊢M_ _**e**_ : _τ in the language formed by combining Figures 1, 2,_
_and 5 (i.e., the natural, separated guard language) and_ _**e**_ _contains no guards, then either_
_elabM_ ( _**e**_ ) _→_ _[∗]_ _**v**_ _, elabM_ ( _**e**_ ) _→_ _[∗]_ **Error** _: str, or elabM_ ( _**e**_ ) _diverges._


PROOF. If _⊢M_ **e** : _τ_, then _⊢M elabM_ ( **e** ) : _τ_ as well. By Theorem 8, _elabM_ ( **e** ) is
equivalent to a program in the simple natural embedding, and by Theorem 5 that program
is well-behaved. Thus, so is _elabM_ ( **e** ).


The restriction that **e** have no guards in corollary 11 is only necessary because Theorem 5
does not account for guards, so we need to be able to guarantee that we can eliminate every
guard using the equivalence of Theorem 8. This is purely technical — if we wanted to allow
programmers to use guards directly, we could reprove Theorem 5 with that extension.


### 3.3 A further refinement: contracts


While the guard strategy of the last subsection works, an implementation based on it would
perform many dynamic checks that are guaranteed to succeed. For instance, the term

( **[Nat]** _[→]_ **[Nat]** _MSN_ ( _G_ **[Nat]** _[→]_ **[Nat]** ( _λ_ x _._ x)))


reduces to

( _λ_ **x** : **Nat** _._ ( **[Nat]** _MSN_ ( _G_ **[Nat]** (( _λ_ x _._ x)( _G_ **[Nat]** ( _SMN_ **[Nat]** **x** ))))))


The check performed by the leftmost guard is necessary, but the check performed by the
rightmost guard could be omitted: since the value is coming directly from ML, ML’s type
system guarantees that the conversion will succeed.
We can refine our guarding strategy to eliminate those unnecessary checks. We split
guards into two varieties: Scheme-to-ML guards, written _GMS_ _[τ]_ [, and ML-to-Scheme guards,]
written _GSM_ _[τ]_ [. Their reduction rules are:]

_E_ [( _GMS_ **[Nat]** ~~_[n]_~~ ~~[)]~~ []] _[S]_ _→_ _E_ ~~[~~ ~~_n_~~ ~~]~~
_E_ [( _GMS_ **[Nat]** [v][)]] _[S]_ _→_ _E_ [( `wrong` “Non-number”)] (v _̸_ = ~~_n_~~ for any _n_ )
_E_ [( _GMS_ _[τ]_ [1] _[→][τ]_ [2] ( _λ_ x _._ e))] _S →_ _E_ [ _GMS_ _[τ]_ [2] [((] _[λ]_ [x] _[.]_ [e][)(] _[G]_ _SM_ _[ τ]_ [1] [x][))]]
_E_ [( _GMS_ _[τ]_ [1] _[→][τ]_ [2] v)] _S_ _→_ _E_ [( `wrong` “Non-function”)] (v _̸_ = ( _λ_ x _._ e) for any x, e)


_E_ [( _GSM_ **[Nat]** [v][)]] _[S]_ _→_ _E_ [v]
_E_ [( _GSM_ _[τ]_ [1] _[→][τ]_ [2] v)] _S_ _→_ _E_ [( _λ_ x _._ ( _GSM_ _[τ]_ [2] [(][v][(] _[G]_ _MS_ _[ τ]_ [1] [x][))))]]


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


The function cases are the interesting rules here. Since functions that result from Schemeto-ML guards are bound for ML, we check the inputs that ML will supply them using an
ML-to-Scheme guard; since the result of those functions will be Scheme values going
to ML, they must be guarded with Scheme-to-ML guards. ML-to-Scheme guards never
directly signal an error; they exist only to protect ML functions from erroneous Scheme
inputs. They put Scheme-to-ML guards on the arguments to ML functions but use MLto-Scheme guards on their results because those values will have come from ML. Because
Scheme-to-ML guards perform a first-order check that may signal an error, we also call
them “positive” guards in reference to their potential for positive blame in the sense of
higher-order contracts. Since ML-to-Scheme guards do not have such potential, but could
give rise to negative blame, we also call them negative guards.
This new system eliminates half of the first-order checks associated with the first separatedguard system, but maintains equivalence with the simple natural embedding system.


THEOREM 12. _For all ML expressions_ _**e**_ _and Scheme expressions e, both of the follow-_
_ing propositions hold:_


(1) ( _[τ]_ _MSG_ _e_ ) _≃_ ( _[τ]_ _MSN_ ( _GMS_ _[τ]_ _[e]_ [))]
(2) ( _GSM_ _[τ]_ _**e**_ ) _≃_ ( _GSM_ _[τ]_ [(] _[SM]_ _N_ _[τ]_ _**[e]**_ [))]


PROOF. As the proof of Theorem 8, _mutatis mutandis_ .


Similarly by defining _elabC,M_ () and _elabC,S_ () functions by analogy to the _elabM_ () and
_elabS_ () functions of the last section, inserting positive guards around _[τ]_ _MSN_ boundaries and
negative guards around _SMN_ _[τ]_ [boundaries, we can obtain the same type-soundness result for]
this system.


COROLLARY 13. _If_ _⊢M_ _**e**_ : _τ where_ _**e**_ _is a term in the natural, separated guard lan-_
_guage, then either elabC,M_ ( _**e**_ ) _→_ _[∗]_ _**v**_ _, elabC,M_ ( _**e**_ ) _→_ _[∗]_ **Error** _: str, or elabC,M_ ( _**e**_ ) _diverges._


PROOF. Combine Theorem 12 and Theorem 5 as in the proof of corollary 11.


As it happens, programmers can implement _GMS_ _[τ]_ [and] _[ G]_ _SM_ _[ τ]_ [directly in the language we]
have defined so far:


`G` **[Nat]** _MS_


`G` _[τ]_ _MS_ [1] _[→][τ]_ [2]


def
= ( _λ_ x _._ ( `if0` ( `nat` ? x)
x
( `wrong` “Non-number”)))

def
= ( _λ_ x _._ ( `if0` ( `proc` ? x)
( _λ_ y _._ ( `G` _[τ]_ _MS_ [2] [(][x][ (] `[G]` _SM_ _[τ]_ [1] [y][))))]
( `wrong` “Non-procedure”)))


def
`G` **[Nat]** _SM_ = ( _λ_ x _._ x)

def
`G` _SM_ _[τ]_ [1] _[→][τ]_ [2] = ( _λ_ x _. λ_ y _._ ( `G` _[τ]_ _MS_ [2] [(][x][ (] `[G]` _SM_ _[τ]_ [1] [y][))))]


Each of these implementations is operationally equivalent to the guard it implements.


THEOREM 14. _For all e and τ, both of the following hold:_


(1) `G` _[τ]_ _MS_ _[e][ ≃]_ _[G]_ _MS_ _[ τ]_ _[e]_
(2) `G` _[τ]_ _SM_ _[e][ ≃]_ _[G]_ _SM_ _[ τ]_ _[e]_


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


PROOF. As in the proof of Theorem 8, we show equivalence by induction on _τ_ where e
is a value and the term appears in an evaluation context; this suffices to prove the theorem
as stated.
**Case** _τ_ = **Nat** :
For (1): Suppose _E_ [ ] is some evaluation context in which e _→_ _[∗]_ v. The term _E_ [( `G` **[Nat]** _MS_ [v][)]]
reduces as follows:
_E_ [( `G` **[Nat]** _MS_ [v][)]]
_E_ [(( _λ_ x _._
( `if0` ( `nat` ? x)
x
( `wrong` “non-number”)))
v)]
_→_ _E_ [( `if0` ( `nat` ? v) v ( `wrong` “Non-number”))]


If v is a natural number, then:


_E_ [( `if0` ( `nat` ? v) v ( `wrong` “Non-number”))] _→_ _E_ [v]


and the latter reduces directly to _E_ [v], so in this case the two are indistinguishable. Similarly, if v is not a number, then


_E_ [( `if0` ( `nat` ? v)
v
( `wrong` “Non-number”))]
_→_ _E_ [ `wrong` “Non-number”]

and _E_ [( _GMS_ **[Nat]** [v][)]] _[ →]_ _[E]_ [ [] `[wrong]` [ “Non-number”][]][. Therefore the proposition holds for the base]
case.
For (2): The same argument applies, but there is no possibility of the computation ending
with an error.
**Case** _τ_ = _τ_ 1 _→_ _τ_ 2:
For (1): Assume _E_ is some evaluation context where _E_ [e] _→_ _[∗]_ _E_ [v]. Then

_E_ [( `G` _[τ]_ _MS_ [1] _[→][τ]_ [2] e)] _→_ _[∗]_ _E_ [( `G` _[τ]_ _MS_ [1] _[→][τ]_ [2] v)]
_E_ [( _GMS_ _[τ]_ [1] _[→][τ]_ [2] e)] _→_ _[∗]_ _E_ [( _GMS_ _[τ]_ [1] _[→][τ]_ [2] v)]


The former then reduces as follows:
_E_ [ `G` _[τ]_ _MS_ [1] _[→][τ]_ [2] v]
_E_ [(( _λ_ x _._
( `if0` ( `proc` ? x)
( _λ_ y _._ ( `G` _[τ]_ _MS_ [2] [(][x][ (] `[G]` _SM_ _[τ]_ [1] [y][))))]
( `wrong` “Non-procedure”)))
v)]
_→_ _E_ [( `if0` ( `proc` ? v)
( _λ_ y _._ ( `G` _[τ]_ _MS_ [2] [(][v][ (] `[G]` _SM_ _[τ]_ [1] [y][))))]
( `wrong` “Non-procedure”))]


If v is not a procedure, then that term aborts the program with error message “Nonprocedure”, as does the term _E_ [( _GMS_ _[τ]_ [1] _[→][τ]_ [2] v)]. If v is a procedure, then that term reduces
to

_E_ [( _λ_ y _._ ( `G` _[τ]_ _MS_ [2] [(][v][(] `[G]` _[τ]_ _SM_ [1] [y][))))]]


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


_TMS_ **[Nat]** def=( _λ_ **x** : **L** _._
( **[Nat]** _MSL_ ((Y ( _λ_ f _. λ_ n _._
( `if0` n
( _SML_ **[Nat]** 0)
( _SML_ **[Nat]** (+ 1 ( **[Nat]** _MSL_ (f ( _−_ n 1))))))))
( _SML_ **[L]** **[x]** [))))]

_TSM_ **[Nat]** def=( _λ_ x _._ (Y ( _λ_ f _. λ_ n _._
( _SML_ **[L]** [(] `[if0]` [ (] **[Nat]** _[M][S][L]_ [n][)]
( **[L]** _MSL_ 0)
( **[L]** _MSL_ (+ 1 (f ( _SML_ **[Nat]** ( _−_ ( **[Nat]** _MSL_ n) 1))))))))
x))


_TMS_ _[τ]_ [1] _[→][τ]_ [2] def= ( _λ_ **x** : **L** _.λ_ **y** : _τ_ 1 _._ ( _TMS_ _[τ]_ [2] [(] **[L]** _[MS][L]_ [((] _[SM]_ _L_ **[L][x]** [)] _[T]_ _SM_ _[ τ]_ [1] [(] _[SM]_ _L_ _[τ]_ [1] **[y]** [)))))]

_TSM_ _[τ]_ [1] _[→][τ]_ [2] def= ( _λ_ x _.λ_ y _._ ( _TSM_ _[τ]_ [2] [(] _[SM]_ _L_ _[τ]_ [2][((] _[τ]_ [1] _[→][τ]_ [2] _[MS][L]_ [x][)(] _[T]_ _MS_ _[ τ]_ [1] [(] **[L]** _[MS][L]_ [y][))))))]


Fig. 6. Translation functions for lump values


(where y is not free in v), and

_E_ [( _GMS_ _[τ]_ [1] _[→][τ]_ [2] v)] _→_ _E_ [( _λ_ y _._ ( _GMS_ _[τ]_ [2] [(][v][(] _[G]_ _SM_ _[ τ]_ [1] [y][))))]]


(where y is not free in v). These two terms in the hole are observationally equivalent by
the induction hypothesis.
For (2): The same argument applies, without possibility of the term reducing to an
error.


Given these implementations, we can observe that `G` _[τ]_ _MS_ [and] `[ G]` _SM_ _[τ]_ [are a pair of projections]
in the sense of Findler and Blume [2006] where the two parties are ML and Scheme and
we have prior knowledge from ML’s type system that it always upholds its end of the
contract, and thus we do not need to enforce the checks associated with that end at runtime. From a practical perspective, this means that rather than implementing separate,
special-purpose error-containment code for our multi-language systems, we can use an
off-the-shelf mechanism with confidence instead. This adds to our confidence in the finegrained interoperability scheme in Gray et al. [2005]. More theoretically, it means we
can use the simple system of Section 3.1 for our models and be more confident that our
soundness results apply to actual multi-language embeddings that we write with contracts.
From the contract perspective, it also shows one way of using mechanized reasoning to
statically eliminate dynamic assertions from annotated programs. In this light it can be
seen as a hybrid type system [Flanagan 2006].


4. WHAT HAVE WE GAINED?


The natural embedding fits our intuitive notions of what a useful interoperability system
ought to look like; the lump embedding by contrast seems much more limited. Thus
we might suspect that the natural embedding allow us to write more programs. In fact
the exact opposite is true: the natural-embedding _[τ]_ _MSN_ and _SMN_ _[τ]_ [boundaries are macro-]


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


expressible in the lump embedding (in the sense of Felleisen [1991]), meaning that any
natural-embedding program can be translated using local transformations into a lumpembedding program. Furthermore, for some pairs of languages the lump embedding actually admits _more_ programs than the natural embedding does. The next two subsections
make this precise.


### 4.1 The lump embedding simulates the natural embedding


As it turns out, two sufficiently determined parties using the lump embedding of Section 2
can simulate the natural embedding of Section 3. To show that, we define two type-indexed
functions, _TSM_ _[τ]_ [and] _[ T]_ _MS_ _[ τ]_ [, that can be written in the lump embedding. These functions trans-]
late values whose ML type is _τ_ from ML to Scheme and from Scheme to ML, respectively;
they are shown in Figure 6. (In that figure and below, for clarity we use the notation _[τ]_ _MSL_
and _SML_ _[τ]_ [rather than] _[ τ][MS]_ [ and] _[ SM][τ]_ [ to refer to the lump embedding’s boundaries.) The]
translation functions for higher-order types use essentially the same method we presented
in Section 3 for converting a procedure value — they translate a procedure by left- and
right-composing appropriate translators for its input and output types. That leaves us with
nothing but the base types, numbers in our case.
The key insight required for those is that the ML number 3 represents not just an opaque
datum but the ability to perform some specified action three times to some specified base
value; so to convert it to the equivalent Scheme number 3 we can choose to perform the
Scheme **add1** function three times to the Scheme 0 base value. Informally, we could define
an ML-to-Scheme number conversion function like so:


( _λ_ **x** : **Nat** _._ ( **iterate x**
( _λ_ **y** : **L** _._ ( **[L]** _MS_ ( **add1** ( _SM_ **[L]** **y** ))))
( **[L]** _MS_ 0)))


where **iterate** is a “fold for numbers” function that loops for the specified number of times,
applying the given function successively to results starting with the given base value. Figure 6 presents the complete translation, further encoding **iterate** as a direct use of the Y
fix-point combinator. (The two translators look different from each other, but that difference is superficial. It comes from the fact that programmers can only directly write Y in
Scheme, so we only give it to ourselves as a Scheme function.)


LEMMA 15. _In the language formed by extending the language of Figures 1 and 2 with_
_both Figure 3 and Figure 4, both of the following propositions hold:_


( _GSM_ _[τ]_ _**e**_ ) _≃_ _TSM_ _[τ]_ [(] `[G]` _SM_ _[τ]_ [(] _[SM]_ _L_ _[τ]_ _**[e]**_ [))]
( _[τ]_ _MSGe_ ) _≃_ _TMS_ _[τ]_ [(] _[τ][MS][L]_ [ (] `[G]` _MS_ _[τ]_ _[e]_ [))]


PROOF. As before, it is sufficient to consider the case where **e** = **v** (for the first proposition) or e = v (for the second) and the overall expression is in an evaluation context.
**Case** _τ_ = **Nat** : Lemma 16 (below) establishes that the translated form of a **Nat** boundary
reduces to the corresponding number in the lump embedding. This coincides with the
natural-embedding reduction.
**Case** _τ_ = _τ_ 1 _→_ _τ_ 2: By induction as in the proof of Theorem 8.


LEMMA 16. _Both of the following propositions hold:_


_—For any Scheme value (SML_ _**[Nat]**_ ~~_n_~~ _) and for any top-level evaluation context E [ ]S:_
_—E_ [ _TSM_ _**[Nat]**_ [(] `[G]` _SM_ _**[Nat]**_ [(] _[SM]_ _L_ _**[Nat]**_ ~~_n_~~ ~~)~~ )] _S →_ _[∗]_ _E_ ~~[~~ ~~_n_~~ ~~]~~ _._


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


_—For any ML value (_ _**[L]**_ _MSL v) and for any top-level evaluation context E [ ]M:_

_—If v_ = ~~_n_~~ _for some n, then E_ [ _TMS_ _**[Nat]**_ [(] _**[L]**_ _[MS][L]_ [ (] `[G]` _MS_ _**[Nat]**_ _[v]_ [))]] _[M][ →][∗]_ _[E]_ ~~[[]~~ ~~_[n]_~~ []] _[.]_
_—If v ̸_ = ~~_n_~~ _for any n, then E_ [ _TMS_ _**[Nat]**_ [(] _**[L]**_ _[MS][L]_ [ (] `[G]` _MS_ _**[Nat]**_ _[v]_ [))]] _[M][ →][∗]_ **[Error]** _[: Non-number.]_


PROOF. The error cases hold by calculation of the reductions; the non-error cases require induction on the number _n_ .


Given Lemma 15, we can run natural-embedding programs using the lump-embedding
evaluator by preprocessing them with these program conversion functions:


_transM_ () : **e** _→_ **e**
_transM_ (( **e** 1 **e** 2)) = ( _transM_ ( **e** 1) _transM_ ( **e** 2))
...
_transM_ (( _[τ]_ _MSG_ e)) = ( _TMS_ _[τ]_ [(] _[τ][MS][L]_ [ (] `[G]` _MS_ _[τ]_ _[trans][S]_ [(][e][))))]


_transS_ () : e _→_ e
_transS_ ((e1 e2)) = ( _transS_ (e1) _transS_ (e2))
...
_transS_ (( _GSM_ _[τ]_ **e** )) = ( _TSM_ _[τ]_ [(] `[G]` _[τ]_ _SM_ [(] _[SM]_ _L_ _[τ]_ _[trans][M]_ [(] **[e]** [))))]


COROLLARY 17. _If_ _**e**_ _is a well-typed closed program in the natural embedding of Sec-_
_tion 3, then evalN_ ( _**e**_ ) = _evalL_ ( _transM_ ( _**e**_ )) _._


PROOF. Combine Theorems 12 and 14 and Lemma 15.


COROLLARY 18. _Both the SMN_ _[τ]_ _[and][ τ][MS][N][ boundaries are macro-expressible in the]_
_lump embedding._


Based on these translation rules, we were able to implement a program using PLT
Scheme and C interacting through PLT Scheme’s foreign interface [Barzilay and Orlovsky
2004] but maintaining a strict lump discipline; we were able to build base-value converters
in that setting.
The given conversion algorithms are quite inefficient, running in time proportional to
the magnitude of the number, but we can do better. Rather than having the sender simply
transmit a unary “keep going” or “stop” signal to the receiver, the receiver could give the
sender representations of 0 and 1 and let the sender repeatedly send the least significant bit
of the number to be converted. This approach would run in time proportional to the base-2
log of the converted number assuming that each language had constant-time bit-shift left
and bit-shift right operations.
More generally, variants of this technique can be used to transmit an arbitrary element
from an enumeration ( _e.g._ symbols, strings) as long as a few basic conditions hold: first, the
transmitting language must be able to identify an arbitrary element’s position in the enumeration and be able to iterate a number of times corresponding to that position. Second,
the receiving language must be able to provide a canonical zero’th element. Third, given
an arbitrary element in the enumeration, the receiving language must be able to compute
the next element. Admittedly this is probably never a good way to go about transmitting
values in a real program, but nonetheless it is possible.


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


**e** = **x** _|_ **v** _|_ ( **e e** ) _|_ ( _op_ **e e** ) _|_ ( `if0` **e e e** ) _|_ ( _[τ]_ _M_ 1 _M_ _[σ]_ 2 [e][)]
**v** = ( _λ_ **x** : _τ._ **e** ) _|_ ~~_n_~~ _|_ ( **[L]** [1] _M_ 1 _M_ _[σ]_ 2 [v][)]
_τ_ = **Nat** _| τ →_ _τ |_ **L** 1
**E** = [ ] _M_ 1 _|_ ( **E e** ) _|_ ( **v E** ) _|_ ( _op_ **E e** ) _|_ ( _op_ **v E** ) _|_
( `if0` **E e e** ) _|_ ( _[τ]_ _M_ 1 _M_ _[σ]_ 2 [E][)]


Γ _⊢M_ 2 e : _σ_ ( _σ_ = **L** 2)
Γ _⊢M_ 1 ( **[L]** [1] _M_ 1 _M_ _[σ]_ 2 [e][) :] **[ L]** [1]


Γ _⊢M_ 2 e : **L** 2
Γ _⊢M_ 1 ( _[τ]_ _M_ 1 _M_ **[L]** 2 [2] [e][) :] _[ τ]_


_E_ [( _[τ]_ _M_ 1 _M_ **[L]** 2 [2] [(] **[L]** [2] _[M]_ [2] _[M][τ]_ 1 **[v]** [))]] _[M]_ 1 _→_ _E_ [ **v** ]
_E_ [( _[τ]_ _M_ 1 _M_ **[L]** 2 [2] [(] **[L]** [2] _[M]_ [2] _[M][τ]_ 1 _[′]_ **[v]** [))]] _[M]_ 1 _→_ **Error** : Bad conversion
(where _τ ̸_ = _τ_ _[′]_ )


e = x _|_ v _|_ (e e) _|_ ( _op_ e e) _|_ ( `if0` e e e) _|_ ( _[σ]_ _M_ 2 _M_ _[τ]_ 1 **[e]** [)]
v = ( _λ_ x : _σ_ _._ e) _|_ ~~_n_~~ _|_ ( **[L]** [2] _M_ 2 _M_ _[τ]_ 1 **[v]** [)]
_σ_ = **Nat** _| σ →_ _σ |_ **L** 2
E = [ ] _M_ 2 _|_ (E e) _|_ (v E) _|_ ( _op_ E e) _|_ ( _op_ v E) _|_
( `if0` E e e) _|_ ( _[σ]_ _M_ 2 _M_ _[τ]_ 1 **[E]** [)]


Γ _⊢M_ 1 **e** : _τ_ ( _τ_ = **L** 1)
Γ _⊢M_ 2 ( **[L]** [2] _M_ 2 _M_ _[τ]_ 1 [e][) :] **[ L]** [2]


Γ _⊢M_ 1 **e** : **L** 1
Γ _⊢M_ 2 ( _[σ]_ _M_ 2 _M_ **[L]** 1 [1] **[e]** [) :] _[ σ]_


_E_ [( _[σ]_ _M_ 2 _M_ **[L]** 1 [1] [(] **[L]** [1] _[M]_ [1] _[M][σ]_ 2 [v][))]] _[M]_ 2 _→_ _E_ [v]
_E_ [( _[σ]_ _M_ 2 _M_ **[L]** 1 [1] [(] **[L]** [1] _[M]_ [1] _[M][σ]_ 2 _[′]_ [v][))]] _[M]_ 2 _→_ **Error** : Bad conversion
(where _σ ̸_ = _σ_ _[′]_ )


Fig. 7. An ML-in-ML lump embedding


### 4.2 The lump embedding admits non-termination


By the argument above, we have shown that going from the lump embedding to the natural embedding has not bought us any expressive power. That’s okay; we have not lost
any power either. But there are language-embedding pairs for which we would have. In
particular, if we embed our ML stand-in into another copy of itself using the lump embedding, we gain the ability to write non-terminating programs in the resulting language even
though both constituent languages are terminating. If we move to the natural embedding,
we lose that ability.
To make that more precise, consider the ML-to-ML lump-embedding language defined
in Figure 7, which shows an embedding analogous to the ML-to-Scheme lump embedding from Section 2 where both sides are copies of our ML stand-in. (Figure 7 elides the
standard rules for abstractions, application, numeric operators and so on, which are as in
Figure 1.) That language admits nonterminating programs: if the two constituent languages
conspire they can allow one language to “pack” a value of type **L** 1 _→_ **L** 1 into a value of
type **L** 1 and later “unpack” that value back into a value of type **L** 1 _→_ **L** 1. This is the fundamental property identified by Scott for giving semantics to the untyped lambda calculus,


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


and more concretely it allows us to build something akin to the type `dynamic` [Abadi et al.
1991], and enough power to build a nonterminating term.


THEOREM 19. _The language of Figure 7 is non-terminating._


PROOF. By construction. Given the following definitions:
P [def] = ( _λ_ **x** : **L** 1 _→_ **L** 1 _._ ( **[L]** [1] _M_ 1 _M_ **[Nat]** 2 _[→]_ **[L]** [2] ( _λ_ **y** : **Nat** _._ ( **[L]** [2] _M_ 2 _M_ **[L]** 1 [1] _[→]_ **[L]** [1] **x** ))))

U [def] = ( _λ_ **x** : **L** 1 _._ ( **[L]** [1] _[→]_ **[L]** [1] _M_ 1 _M_ **[L]** 2 [2] [((] **[Nat]** _[→]_ **[L]** [2] _[M]_ [2] _[M]_ **[L]** 1 [1] **[x]** [)) 0))]
consider the following term:
Ω [def] = (( _λ_ **x** : **L** 1 _._ ((U **x** ) **x** )) (P ( _λ_ **x** : **L** 1 _._ ((U **x** ) **x** ))))
It is a simple calculation to verify that Ω type-checks as a closed _M_ 1 _M_ 2 program, and that
its reduction graph contains a cycle.


The P and U functions make the construction work by creating a way to convert a value
of type **L** 1 to a value of type **L** 1 _→_ **L** 1 and vice versa — the same type conversion ability
that the isorecursive type _µL.L →_ _L_ would give us, except that our conversion uses a dynamic check that could fail (but does not in the Ω term). We could extend this technique
to write a fixed-point combinator and from there we could implement variants of the conversion functions from Figure 6, giving us a full natural embedding. We can also write Y,
for instance here for functions of type **Nat** _→_ **Nat**, by suitably modifying the types of our
packing and unpacking functions:


P [def] = ( _λ_ **x** : **L** 1 _→_ **Nat** _→_ **Nat** _._ ( **[L]** [1] _M_ 1 _M_ **[Nat]** 2 _[→]_ **[L]** [2] ( _λ_ **y** : **Nat** _._ ( **[L]** [2] _M_ 2 _M_ **[L]** 1 [1] _[→]_ **[Nat]** _[→]_ **[Nat]** **x** ))))

U [def] = ( _λ_ **x** : **L** 1 _._ ( **[L]** [1] _[→]_ **[Nat]** _[→]_ **[Nat]** _M_ 1 _M_ **[L]** 2 [2] [((] **[Nat]** _[→]_ **[L]** [2] _[M]_ [2] _[M]_ **[L]** 1 [1] **[x]** [)) 0))]

Y [def] = _λ_ **f** : ( **Nat** _→_ **Nat** ) _→_ **Nat** _→_ **Nat** _._
(( _λ_ **x** : **L** 1 _._ ( _f_ ( _λ_ **m** : **Nat** _._ (((U _x_ ) _x_ ) _m_ ))))
(P ( _λ_ **x** : **L** 1 _._ ( _f_ ( _λ_ **m** : **Nat** _._ (((U _x_ ) _x_ ) _m_ ))))))


If we go to the natural embedding, we lose the crucial ability to hide functions as lumps,
so we regain termination and lose the ability to write Y or Ω.
We define the natural ML-to-ML embedding in Figure 8. It makes changes analogous
the changes made our ML-and-Scheme system between Sections 2 and 3: we remove the
lump type, and instead we define conversions between languages using direct conversion
at base types and wrappers at higher-order types. As in Figure 7, we have omitted several
standard rules for language features that do not directly bear on interoperation.


THEOREM 20. _If_ _**e**_ _is a program in the language of Figure 8 and ⊢M_ _**e**_ : _τ, then_ _**e**_ _→_ _[∗]_ _**v**_ _._


To show that this language terminates, we use a generalized form of Tait’s method for
proving termination by use of logical relations [Tait 1967] (our presentation is based on
Pierce [2002], chapter 12). We define two logical relations, one for _M_ 1 and one for _M_ 2


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


**e** = **x** _|_ **v** _|_ ( **e e** ) _|_ ( _op_ **e e** ) _|_ ( `if0` **e e e** ) _|_ ( _[τ]_ _M_ 1 _M_ _[σ]_ 2 [e][)]
**v** = ( _λ_ **x** : _τ._ **e** ) _|_ ~~_n_~~
_τ_ = **Nat** _| τ →_ _τ_
**E** = [ ] _M_ 1 _|_ ( **E e** ) _|_ ( **v E** ) _|_ ( _op_ **E e** ) _|_ ( _op_ **v E** ) _|_
( `if0` **E e e** ) _|_ ( _[τ]_ _M_ 1 _M_ _[σ]_ 2 [E][)]

Γ _⊢M_ 2 e : _σ_ _τ_ = _σ_
Γ _⊢M_ 1 _[τ]_ _M_ 1 _M_ _[σ]_ 2 [e][ :] _[ τ]_

_E_ [( **[Nat]** _M_ 1 _M_ **[Nat]** 2 ~~_n_~~ )] _M_ 1 _→_ _E_ ~~[~~ ~~_n_~~ ]
_E_ [( _[τ]_ [1] _[→][τ]_ [2] _M_ 1 _M_ _[σ]_ 2 [1] _[→][σ]_ [2] v)] _M_ 1 _→_ _E_ [( _λ_ **x** : _τ_ 1 _._ ( _[τ]_ [2] _M_ 1 _M_ _[σ]_ 2 [2] [(][v][ (] _[σ]_ [1] _[M]_ [2] _[M][τ]_ 1 [1] **[x]** [))))]]
(where _τ_ 1 = _σ_ 1 _,_ _τ_ 2 = _σ_ 2)


e = x _|_ v _|_ (e e) _|_ ( _op_ e e) _|_ ( `if0` e e e) _|_ ( _[σ]_ _M_ 2 _M_ _[τ]_ 1 **[e]** [)]
v = ( _λ_ x : _σ_ _._ e) _|_ ~~_n_~~
_σ_ = **Nat** _| σ →_ _σ_
E = [ ] _M_ 2 _|_ (E e) _|_ (v E) _|_ ( _op_ E e) _|_ ( _op_ v E) _|_
( `if0` E e e) _|_ ( _[σ]_ _M_ 2 _M_ _[τ]_ 1 **[E]** [)]

Γ _⊢M_ 1 **e** : _τ_ _τ_ = _σ_
Γ _⊢M_ 2 ( _[σ]_ _M_ 1 _M_ _[τ]_ 2 **[e]** [)][ :] _[ σ]_

_E_ [( **[Nat]** _M_ 2 _M_ **[Nat]** 1 ~~_n_~~ )] _M_ 2 _→_ _E_ ~~[~~ ~~_n_~~ ]
_E_ [( _[σ]_ [1] _[→][σ]_ [2] _M_ 2 _M_ _[τ]_ 1 [1] _[→][τ]_ [2] **v** )] _M_ 2 _→_ _E_ [( _λ_ x : _σ_ 1 . ( _[σ]_ [2] _M_ 2 _M_ _[τ]_ 1 [2] [(] **[v]** [ (] _[τ]_ [1] _[M]_ [1] _[M][σ]_ 2 [1] [x][))))]]
(where _τ_ 1 = _σ_ 1 _,_ _τ_ 2 = _σ_ 2)


Fig. 8. An ML-in-ML natural embedding


(though since these “relations” are unary, they are perhaps better called logical predicates):


def
_C_ 1 _τ_ = _{_ **e** _| ∀E_ [ ] _M. E_ [ **e** ] _M →_ _[∗]_ _E_ [ **v** ] and **v** _∈_ _V_ 1 _τ_ _}_

 -  - def  -


def
_V_ 1 **Nat** = ~~_{n_~~ _| n ∈_ N _}_

 -  - def


def
_V_ 1 _τ_ 1 _→_ _τ_ 2 = _{_ **v** _| ∀_ **v** _[′]_ _∈_ _V_ 1 _τ_ 1 _._ ( **v v** _[′]_ ) _∈_ _C_ 1 _τ_ 2 _}_

 -  -  -  -  -


def
_C_ 2 _σ_ = _{_ e _| ∀E_ [ ] _S. E_ [e] _S →_ _[∗]_ _E_ [v] and v _∈_ _V_ 2 _σ_ _}_

 -  - def  -


def
_V_ 2 **Nat** - = ~~_{n_~~ _| n ∈_ N _}_

[def]


_V_ 2 _σ_ 1 _→_ _σ_ 2 = _{_ v _| ∀_ v _[′]_ _∈_ _V_ 2 _σ_ 1 _._ (v v _[′]_ ) _∈_ _C_ 2 _σ_ 2 _}_

 -  - [def]  -  -  -


By definition, any term in either of these sets terminates, so proof of termination amounts
to showing that every well-typed term is in the logical relation at its type (often called the
“fundamental theorem” of the logical relation). To show that, we need one essentially
multi-language lemma that allows us to connect membership in one set with membership
in the other:


LEMMA 21. _Both of the following propositions hold:_


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


( _1_ ) _If_ Γ _⊢M_ 1 ( _[τ]_ _M_ 1 _M_ _[σ]_ 2 _[e]_ [)][ :] _[ τ][,][ γ][ is a well-typed closing substitution for]_ [ Γ] _[ such that all terms]_
_in γ are in their respective logical relations, and γ_ ( _e_ ) _∈_ _C_ 2 _σ_ _, then γ_ ( _[τ]_ _M_ 1 _M_ _[σ]_ 2 _[e]_ [)] _[ ∈]_
_C_ 1 _τ_  - _._  -  ( _2_ ) _If_ Γ _⊢M_ 2 ( _[σ]_ _M_ 2 _M_ _[τ]_ 1 _**[e]**_ [)][ :] _[ σ]_ _[,][ γ][ is a well-typed closing substitution for]_ [ Γ] _[ such that all terms]_
_in gamma are in their respective logical relations, and_ _**e**_ _∈_ _C_ 1 _τ_ _, then γ_ ( _[σ]_ _M_ 2 _M_ _[τ]_ 1 _**[e]**_ [)] _[ ∈]_
_C_ 2 _σ_  - _._  -
PROOF. By simultaneous induction on _τ_ and _σ_ . For (1), if _τ_ is **Nat**, then by inversion
rule reduces the entire term to a number, which is in _σ_ =If _τ_ **Nat** = _τ_ . Since1 _→_ _τ_ 2 _γ_, then(e) _∈ σC_ =2 _σ_ **Nat** 1 _→_ , it evaluates to a number. Then the boundary reduction _σ_ 2 and _C_ 1 **Nat** .

_E_ [( _[τ]_ _M_ 1 _M_ _[σ]_ 2 _[γ]_ [(][v][))]] _[M]_
_→_ _E_ [( _λ_ **x** _[′]_ : _τ_ 1 _._ ( _[τ]_ [2] _M_ 1 _M_ _[σ]_ 2 [2] [(] _[γ]_ [(][v][) (] _[σ]_ [1] _[M]_ [2] _[M][τ]_ 1 [1] **[x]** _[′]_ [))))]]

This value is in _C_ 1 _τ_ 1 _→_ _τ_ 2 . To see that, let _v_ _[′]_ be some value in _V_ 1 _τ_ 1 . Then

         -          -          -
_E_ [( _λ_ **x** _[′]_ : _τ_ 1 _._ ( _[τ]_ [2] _M_ 1 _M_ _[σ]_ 2 [2] [(] _[γ]_ [(][v][) (] _[σ]_ [1] _[M]_ [2] _[M][τ]_ 1 [1] **[x]** _[′]_ [))))] **[ v]** _[′]_ []] _[M]_
_→_ _E_ [( _[τ]_ [2] _M_ 1 _M_ _[σ]_ 2 [2] [(] _[γ]_ [(][v][) (] _[σ]_ [1] _[M]_ [2] _[M][τ]_ 1 [1] **[v]** _[′]_ [)))]]

assumptionBy induction hypothesis (2) the rightmost application yields a value in _γ_ (v) _∈_ _C_ 2 _σ_ 1 _→_ _σ_ 2 (and thus, since it is also a value, in _V V_ 2 2 _σ_ - _σ_ 1 _→_ 1; since by _σ_ 2 ), the
resulting application is in _C_ 1 _τ_ 2 as required. - _C_ 2 _σ_ 2. Now by induction on (1), the boundary conversion is in
With this lemma, it is straightforward to prove that all well-typed terms are in their
respective relations.


LEMMA 22. _Both of the following propositions hold:_


( _1_ ) _If_ Γ _⊢M_ 1 _**e**_ : _τ and γ is a well-typed closing substitution for_ Γ _such that all terms in γ_
_are in their respective logical relations, then γ_ ( _**e**_ ) _∈_ _C_ 1 _τ_   - _._
( _2_ ) _If_ Γ _⊢M_ 2 _e_ : _σ and γ is a well-typed closing substitution for_ Γ _such that all terms in γ_
_are in their respective logical relations, then γ_ ( _e_ ) _∈_ _C_ 2 _σ_   - _._

PROOF. By simultaneous induction on the typing derivations for **e** and e. The cases are
standard except for the boundary cases.

_τ_ = _σ_
**Case** [Γ] _[ ⊢][M]_ [2][ e][ :] _[ σ]_
Γ _⊢M_ 1 ( _[τ]_ _M_ 1 _M_ _[σ]_ 2 [e][)][ :] _[ τ]_ [:]

formed by composing the boundary expression with an arbitrary outer evaluation context.By induction hypothesis 2, e reduces to a value v _∈_ _V_ 2 _σ_ - in the evaluation context
This is in the relation by case 1 of Lemma 21 above, whose preconditions are satisfied by
the induction hypothesis.

Γ _⊢M_ 1 **e** : _τ_ _τ_ = _σ_
**Case**
Γ _⊢M_ 2 ( _[σ]_ _M_ 2 _M_ _[τ]_ 1 **[e]** [)][ :] _[ σ]_ [:]

Analogous to the above, using case 2 of Lemma 21 instead of case 1.


The main theorem is immediate from Lemma 22. Thus for the ML-in-ML language, the
natural embedding is strictly less powerful than the lump embedding.
We do not want to imply by this section that real multi-language systems ought to use
a lump embedding strategy rather than a natural embedding strategy, for the same reason
that we would not advocate that real programming languages use Church numerals rather


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


**e** = _··· |_ ( `handle` **e e** ) _|_ ( `raise` _str_ )
e = _··· |_ ( `handle` e e)


**H** = [ ] _M |_ ( **H e** ) _|_ ( **v H** ) _|_ ( _op_ **H e** ) _|_ ( _op_ **v H** ) _|_ ( `if0` **H e e** )
**F** = **H** _|_ **H** [( `handle` **e F** )] _M_
**E** = **F** _|_ **F** [( _[τ]_ _MSG_ E)] _M_
H = [ ] _S |_ (H e) _|_ (v H) _|_ ( _op_ H e) _|_ ( _op_ v H) _|_ ( `if0` H e e) _|_ ( _pr_ H)
F = H _|_ H[( `handle` e F)] _S_
E = F _|_ F[( _GSM_ _[τ]_ **E** )] _S_


_E_ = **E**

Γ _⊢M_ **e** 1 : _τ_ Γ _⊢M_ **e** 2 : _τ_
Γ _⊢M_ ( `raise` _str_ ) : _τ_ Γ _⊢M_ ( `handle` **e** 1 **e** 2) : _τ_
Γ _⊢S_ e1 : **TST** Γ _⊢S_ e2 : **TST**
Γ _⊢S_ ( `handle` e1 e2) : **TST**


_E_ [( `handle` **e v** )] _M_ _→_ _E_ [ **v** ]
_E_ [( `handle` e v)] _S_ _→_ _E_ [v]
_E_ [( `handle` **e H** [( `raise` _str_ )] _M_ )] _M →_ _E_ [ **e** ]
_E_ [( `handle` e H[( `wrong` _str_ )] _S_ )] _S_ _→_ _E_ [e]


**H** [( `raise` _str_ )] _M_ _→_ **Error** : _str_


_E_ [( _GSM_ _[τ]_ **H** [( `raise` _str_ )] _M_ )] _S_ _→_ **Error** : _str_
_E_ [( _[τ]_ _MSG_ H[( `wrong` _str_ )] _S_ )] _M_ _→_ **Error** : _str_


Fig. 9. Exceptions system 1 reduction rules


than direct representations for natural numbers. Our intention was only to point out some
surprising, counterintuitive facts about the relative power of the two embedding strategies
we have presented so far.

Another caveat is also in order. As we said in Section 2, we intend the lump embedding
to resemble totally-opaque “void-pointer” style foreign interfaces in which a program cannot observe anything about a foreign value directly. We think of this kind of embedding as
a legitimate object of study, since many foreign function interfaces between higher-level
languages and C really do present foreign language objects as void pointers. However,
it is also worth saying that we could design a typed lump embedding that did not break
termination guarantees, for instance by making the lump type take an extra foreign-type
parameter that represents the foreign-language type of the lump’s contents. (An implementation could use phantom types to track this information, reminiscent of the way phantom
types are used in Blume’s NLFFI [Blume 2001].)


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


**e** = _··· |_ ( `handle` **e e** ) _|_ ( `raise` _str_ )
e = _··· |_ ( `handle` e e)


**H** = [ ] _M |_ ( **H e** ) _|_ ( **v H** ) _|_ ( _op_ **H e** ) _|_ ( _op_ **v H** ) _|_ ( `if0` **H e e** )
**F** = **H** _|_ **H** [( `handle` **e F** )] _M_
**E** = **F** _|_ **F** [( _[τ]_ _MSG_ E)] _M_
H = [ ] _S |_ (H e) _|_ (v H) _|_ ( _op_ H e) _|_ ( _op_ v H) _|_ ( `if0` H e e) _|_ ( _pr_ H)
F = H _|_ H[( `handle` e F)] _S_
E = F _|_ F[( _GSM_ _[τ]_ **E** )] _S_


_E_ = **E**

Γ _⊢M_ **e** 1 : _τ_ Γ _⊢M_ **e** 2 : _τ_
Γ _⊢M_ ( `raise` _str_ ) : _τ_ Γ _⊢M_ ( `handle` **e** 1 **e** 2) : _τ_
Γ _⊢S_ e1 : **TST** Γ _⊢S_ e2 : **TST**
Γ _⊢S_ ( `handle` e1 e2) : **TST**


_E_ [( `handle` **e v** )] _M_ _→_ _E_ [ **v** ]
_E_ [( `handle` e v)] _S_ _→_ _E_ [v]
_E_ [( `handle` **e H** [( `raise` _str_ )] _M_ )] _M →_ _E_ [ **e** ]
_E_ [( `handle` e H[( `wrong` _str_ )] _S_ )] _S_ _→_ _E_ [e]


**H** [( `raise` _str_ )] _M_ _→_ **Error** : _str_


_E_ [( _GSM_ _[τ]_ **H** [( `raise` _str_ )] _M_ )] _S_ _→_ _E_ [( `wrong` _str_ )]
_E_ [( _[τ]_ _MSG_ H[( `wrong` _str_ )] _S_ )] _M_ _→_ _E_ [( `raise` _str_ )]


Fig. 10. Exceptions system 2 reduction rules


## 5. EXCEPTIONS


The natural embedding can be extended straightforwardly to address effects such as the
exception mechanisms found in many modern programming languages. Here we give two
different ways to do so, one in which exceptions cannot cross boundaries, and one in which
they can.

The two systems have the same syntax and type-checking rules. We add a new exceptionraising form ( `raise` _str_ ) to ML and extend Scheme’s ( `wrong` _str_ ) syntax form, both of
which now raise an exception that can be handled. We also add a ( `handle` e e) form to
Scheme; in situations that do not involve language intermingling it evaluates its second
subterm and returns its value unless that evaluation raises an exception (through ( `wrong`
_str_ )), in which case it abandons that computation and returns the result of evaluating its
exception handler subterm instead. ML has a `handle` expression with an identical syntax
that works the same way. In both systems a completely unhandled exception causes the
program to terminate with an error message.


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


5.1 System 1: Exceptions cannot propagate


One simple strategy for handling exceptions in a multilanguage system is to decide that
if an exception ever reaches a boundary it aborts the entire program. This strategy can be
found for instance in the current implementation of Moby [Fisher et al. 2001].
We present a model for this system in Figure 9 as an extension to the natural embedding
of Figure 4. To make exceptions work, we need to give more structure to our evaluation
contexts. To that end, we add several new kinds of contexts: **H** and H (for “no **h** andlers”)
contexts are roughly the same as the **E** and E evaluation contexts were in the languages
before they were connected; they are full evaluation contexts except that they do not allow
a nested context to appear inside an exception handler or a boundary. The **F** and F (for
“no **f** oreign calls”) contexts relax that restriction by allowing holes inside handlers but not
boundaries, and **E** and E relax it again by allowing holes in handlers or boundaries. (Notice
that no ellipses precede these definitions; they are meant to replace rather than augment the
prior definitions in Figures 1, 2, and 4.) These modifications are a minor variant on Wright
and Felleisen’s exceptions model [Wright and Felleisen 1994]; unlike their system, ours
does not allow exceptions to carry values.
These new contexts allow us to give precise reduction rules for exceptions and handlers.
First, we must implictly _remove_ the rule for `wrong` that has been present in every system up
to this point. That done, the first two reduction rules in Figure 9 cover the least interesting
cases, in which a handler expression’s body evaluates to completion without raising an
exception. The second two rules detect the cases where ML or Scheme, respectively, raises
and catches an exception without crossing a language boundary. The fifth rule detects the
situation where a complete program raises an unhandled exception without that exception
crossing any boundaries.
From the interoperability standpoint, the last two rules are the most interesting. These
two rules reuse the **H** and H contexts we used for exception handlers to make each boundary a kind of exception handler as well; the difference being that when boundaries catch an
exception, they abort the program instead of giving the programmer a chance to take less
drastic corrective action.


THEOREM 23. _Exceptions system 1 is type-sound._


PROOF. The proof of Theorem 1, _mutatis mutandis_ .


5.2 System 2: Exceptions are translated


A more useful way to deal with exceptions encountering language boundaries, and the
method preferred by most existing foreign function interfaces that connect high-level languages ( _e.g._, SML.NET [Benton et al. 2004], Scala [Odersky et al. 2005]), is to catch
exceptions at a language boundary and reraise an equivalent exception on the other side of
the boundary.
This behavior is easy to model; in fact, our model for it only differs from Figure 9 in
the last two rules. Figure 10 presents the rules as an extension to the natural embedding
of Figure 4: everything here is the same as it was in Figure 9 until the rules that govern
how a boundary treats an unhandled exception. In this system, rather than terminating
the program we rewrite the boundary into a new exception-raising form. This allows the
exception to continue propagating upwards, possibly being handled by a different language
from the language than the one that raised it.


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


**e** = _··· |_ (Λ _α._ **e** ) _|_ **e** _⟨τ⟩_
**v** = _··· |_ ( **[L]** _MSG_ v)
_τ_ = _··· | ∀α.τ | α |_ **L**
**E** = _··· |_ **E** _⟨τ⟩_


Γ _⊢M_ **e** : _∀α.τ_ _[′]_ Γ _⊢_ _τ_ : type Γ _,_ _α_ type _⊢M_ **e** : _τ_
Γ _⊢M_ **e** _⟨τ⟩_ : _τ_ _[′]_ [ _τ/α_ ] Γ _⊢M_ (Λ _α._ **e** ) : _∀α.τ_


_E_ [(Λ _α._ **e** ) _⟨τ⟩_ ] _M →_ _E_ [ **e** [ _τ/α_ ]]
_E_ [( _[∀][α][.][τ]_ _MSG_ v)] _M →_ _E_ [(Λ _α._ ( _[τ]_ _MSG_ v))]
_E_ [( _GSM_ _[∀][α][.][τ]_ **v** )] _S →_ _E_ [( _GSM_ _[τ]_ [[] **[L]** _[/][α]_ []] **v** _⟨_ **L** _⟩_ )]
_E_ [( _GSM_ **[L]** ( **[L]** _MSG_ v))] _S →_ _E_ [v]


Fig. 11. Extensions to Figure 4 for non-parametric polymorphism


THEOREM 24. _Exceptions system 2 is type-sound._


PROOF. The proof of Theorem 1, _mutatis mutandis_ .


## 6. POLYMORPHISM


One of the deficiencies of the simply-typed lambda calculus as an ML stand-in is that it
has no notion of type abstraction. To address that, we show here one method of adding the
type abstraction features of Girard’s System F [Girard et al. 1989] to the simple natural embedding from Figure 4. To ML we add type abstractions, written (Λ _α._ **e** ), type application,
written **e** _⟨τ⟩_, and types _∀α.τ_ and _α_ .
Our embedding converts Scheme functions that work polymorphically into polymorphic
ML values, and converts ML type abstractions directly into plain Scheme functions that
behave polymorphically. For example, ML might receive the Scheme function ( _λ_ x _._ x)
from a boundary with type _∀α.α →_ _α_ and use it successfully as an identity function, and
Scheme might receive the ML type abstraction (Λ _α.λ_ **x** : _α._ **x** ) as a regular function that
behaves as the identity function for any value Scheme gives it.
To support this behavior, the model must create a type abstraction from a regular Scheme
value when converting from Scheme to ML, and must drop a type abstraction when converting from ML to Scheme. The former is straightforward: we reduce a redex of the
form ( _[∀][α][.][τ]_ _MSG_ v) by dropping the _∀_ quantifier on the type in the boundary and binding
the now-free type variable in _τ_ by wrapping the entire expression in a Λ form, yielding
(Λ _α._ ( _[τ]_ _MSG_ v)).
To convert a polymorphic ML value to a Scheme value, we need to remove its initial
type-abstraction by applying it to some type; then we need to recursively convert the result.
As for which type to apply it to, we need a type to which we can reliably convert any
Scheme value, though it need not expose any of those values’ properties. In Section 2, we
used the lump type to represent arbitrary, opaque Scheme values in ML; we reuse it here as
the argument to the ML type abstraction. More specifically, we add **L** as a new base type
in ML and we add the cancellation rule for lumps to the set of reductions: these changes,
along with all the other additions required to support polymorphism, are summarized in


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


Figure 11. (We have left the relation Γ _⊢_ _τ_ : type undefined; it simply checks that all
the free type variables in _τ_ are bound in Γ. Technically, all of the existing type rules that
involve type terms must also perform this check.)


THEOREM 25. _The polymorphic natural embedding is type-sound._


PROOF. The proof of Theorem 1, _mutatis mutandis_ .


### 6.1 Restoring parametricity


Although this embedding is type safe, the polymorphism is not parametric in the sense of
Reynolds [1983]. We can see this with an example: it is well-known that in System F, for
which parametricity holds, the only value with type _∀α.α →_ _α_ is the polymorphic identity
function. In the system we have built so far, though, the term

( _[∀][α][.][α][→][α]_ _MSG_ ( _λ_ x _._ ( `if0` ( `nat` ? x) (+ x 1) x)))


has type _∀α.α →_ _α_ but when applied to the type **Nat** evaluates to


( _λ_ **y** _._ ( **[Nat]** _MSG_ (( _λ_ x _._ ( `if0` ( `nat` ? x) (+ x 1) x)( _GSM_ **[Nat]** **y** )))))


Since the argument to this function is always a number, this is equivalent to


( _λ_ **y** _._ ( **[Nat]** _MSG_ (( _λ_ x _._ (+ x 1))( _GSM_ **[Nat]** **y** ))))


which is well-typed but is not the identity function.
The problem with the misbehaving _∀α.α →_ _α_ function above is that while the type
system rules out ML fragments that try to treat values of type _α_ non-generically, it still
allows Scheme programs to observe the concrete choice made for _α_ and act accordingly.
To restore parametricity, we borrow the idea of dynamic sealing from Pierce and Sumii’s
work on encryption as information-hiding [Pierce and Sumii 2000; Sumii and Pierce 2004]:
whenever we would pass Scheme a value whose type was originally a type variable, instead
of converting that value according to the rules of the natural embedding we provide Scheme
with an opaque sealed value about which Scheme cannot make any observations. When
Scheme produces an _α_ result, the conversion rules open the box and hand its results back
to ML.
We turn this intuition into a system in Figure 12. To do so we need to generalize our
framework slightly: up to this point, we have annotated each boundary with the ML type
expected of it, but for this system that strategy does not suffice. If ML expects a result of
type **Nat** from a boundary, it might be because the boundary had type **Nat** in the original
source program, or it might be because it had type _α_ in the source program and during
the program’s run _α_ was instantiated to **Nat** ; the term’s ML type is identical in these two
cases, but what happens at run time needs to vary. So, we need to generalize the annotation
on each boundary so that rather than containing a _type_, it contains a _conversion scheme_
from which we can derive a type when necessary using the _⌊⌋_ metafunction. We use the
metavariable _κ_ to represent conversion schemes, and in this case the conversion schemes
are given by:


_κ_ = **Nat** _| κ_ 1 _→_ _κ_ 2 _| ∀α.κ | α |_ **L** _| ⟨β_ ; _τ⟩_


All these are identical to their type counterparts except the last, _⟨β_ ; _τ⟩_, which represents a
type variable that has been bound to type _τ_ . (Note _β_ is a set of type variables that we can
imagine being drawn from the same set as _α_, though in principle the two sets need not be
related in any particular way.)


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


**e** = _··· |_ (Λ _α._ **e** ) _|_ **e** _⟨τ⟩|_ ( _[κ]_ _MSG_ e)
e = _··· |_ ( _GSM_ _[κ]_ **e** )
**v** = _··· |_ ( **[L]** _MSG_ v)
v = _··· |_ ( _GSM_ _[⟨][β]_ [;] _[τ][⟩]_ **v** )
_τ_ = _··· | ∀α.τ | α |_ **L**
_κ_ = **Nat** _| κ_ 1 _→_ _κ_ 2 _| ∀α.κ | α |_ **L** _| ⟨β_ ; _τ⟩_

Γ _⊢M_ **e** : _∀α.τ_ _[′]_ Γ _⊢_ _τ_ : type Γ _,_ _α_ type _⊢M_ **e** : _τ_
Γ _⊢M_ **e** _⟨τ⟩_ : _τ_ _[′]_ [ _τ/α_ ] Γ _⊢M_ (Λ _α._ **e** ) : _∀α.τ_

Γ _⊢S_ e : **TST** Γ _⊢M_ **e** : _⌊κ⌋_
Γ _⊢M_ ( _[κ]_ _MSG_ e) : _⌊κ⌋_ Γ _⊢S_ ( _GSM_ ~~_[κ]_~~ **e** ) : **TST**


_E_ [( _GSM_ _[∀][α][.][τ]_ **v** )] _S →_ _E_ [( _GSM_ _[τ]_ [[] **[L]** _[/][α]_ []] **v** _⟨_ **L** _⟩_ )]
_E_ [( _GSM_ **[L]** ( **[L]** _MSG_ v))] _S →_ _E_ [v]
_E_ [(Λ _α._ **e** ) _⟨τ⟩_ ] _M →_ _E_ [ **e** [ _⟨β_ ; _τ⟩/α_ ]] (where _β_ is fresh)
_E_ [( _[∀][α][.][κ]_ _MSG_ v)] _M →_ _E_ [(Λ _α._ ( _[κ]_ _MSG_ v))]
_E_ [( _[⟨][β]_ [;] _[τ][⟩]_ _MSG_ ( _GSM_ _[⟨][β]_ [;] _[τ][⟩]_ **v** ))] _M →_ _E_ [ **v** ]
_E_ [( _[⟨][β]_ [;] _[τ][⟩]_ _MSG_ v)] _M →_ **Error** : bad value
(where v _̸_ = _GSM_ _[⟨][β]_ [;] _[τ][⟩]_ **v** for any **v** )


_⌊⌋_ : _κ →_ _τ_
_⌊_ **Nat** _⌋_ = **Nat**
_⌊κ_ 1 _→_ _κ_ 2 _⌋_ = _⌊κ_ 1 _⌋→⌊κ_ 2 _⌋_
_⌊∀α.κ⌋_ = _∀α.⌊κ⌋_
_⌊α⌋_ = _α_
_⌊_ **L** _⌋_ = **L**
_⌊⟨β_ ; _τ⟩⌋_ = _τ_


Fig. 12. Modifications to Figure 4 to support parametric polymorphism


With these conversion schemes defined, we can give a more satisfactory model for polymorphism. Figure 12 has several changes: first, we extend the definition of Scheme values
to include suitably-wrapped ML values that were originally of polymorphic types. Second,
the type-application reduction rule now makes up a fresh _β_ with which to “brand” polymorphic values and substitutes in branded types rather than substituting types directly; to
support substituting conversion schemes rather than types in this context, we must extend
the notion of substitution so that when a conversion scheme _κ_ would be substituted into a
location that must syntactically be a type, we insert the type _⌊κ⌋_ instead.
More formally, we must define three related kinds of type substitution for terms (both
ML and Scheme), conversion schemes, and types. For clarity in these definitions we will
refer to these kinds of substitutions respectively as [ _·/·_ ] **e**, [ _·/·_ ]e, [ _·/·_ ] _κ_, and [ _·/·_ ] _τ_ . The last
of these is only defined when substituting concrete types into other concrete types with


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


free variables, and does not need redefinition. The others are defined as follows:


( _λ_ **x** : _τ._ **e** )[ _κ/α_ ] **e** = ( _λ_ **x** : _τ_ [ _⌊κ⌋/α_ ] _τ_ _._ **e** [ _κ/α_ ] **e** )
( _[κ]_ _[′]_ _MSG_ e)[ _κ/α_ ] **e** = ( _[κ]_ _[′]_ [[] _[κ][/][α]_ []] _MSG_ e[ _κ/α_ ]e)
( **e** 1 _⟨τ⟩_ )[ _κ/α_ ] **e** = ( **e** 1[ _κ/α_ ] **e** ) _⟨τ_ [ _⌊κ⌋/α_ ] _τ⟩_
( **e** 1 **e** 2)[ _κ/α_ ] **e** = ( **e** 1[ _κ/α_ ] **e e** 2[ _κ/α_ ] **e** )
...


( _λ_ x _._ e)[ _κ/α_ ]e = ( _λ_ x _._ e[ _κ/α_ ]e)
( _GSM_ _[κ]_ _[′]_ **e** )[ _κ/α_ ]e = ( _GSM_ _[κ]_ _[′]_ [[] _[κ][/][α]_ []] **e** [ _κ/α_ ] **e** )
(e1 e2)[ _κ/α_ ]e = (e1[ _κ/α_ ]e e2[ _κ/α_ ]e)
...


_α_ [ _κ/α_ ] _κ_ = _κ_
( _κ_ 1 _→_ _κ_ 2)[ _κ/α_ ] _κ_ = _κ_ 1[ _κ/α_ ] _κ →_ _κ_ 2[ _κ/α_ ] _κ_
...


Essentially we perform conversion scheme substitution just as we would perform type
substitution except that we convert conversion schemes to types when we must substitute
a type scheme into literal type annotation on a function argument or type application, retaining the conversion scheme intact for substituting into boundary annotations.
Finally, a new cancellation rule for ML accepts values of polymorphic type from Scheme
only if they have the appropriate stamp. Another key is what we have _not_ written: Scheme
has no elimination rules for sealed values other than the boundary rule, which means
Scheme has no way to get at the contents of abstract values other than through means
provided explicitly by ML. In this way the system can enforce abstraction constraints directly at runtime.


THEOREM 26. _The embedding presented in Figure 12 is type-sound._


PROOF. The proof of Theorem 1, _mutatis mutandis_ .


Under this scheme, the nonparametric term we presented above is not rejected, but becomes parametric. The term

( _[∀][α][.][α][→][α]_ _MSG_ ( _λ_ x _._ ( `if0` ( `nat` ? x) (+ x 1) x)))


applied to **Nat** now reduces to

( _[⟨][β]_ [;] **[Nat]** _[⟩→⟨][β]_ [;] **[Nat]** _[⟩]_ _MSG_ ( _λ_ x _._ ( `if0` ( `nat` ? x) (+ x 1) x)))


and then to

( _λ_ **y** : **Nat** _._ ( _[⟨][β]_ [;] **[Nat]** _[⟩]_ _MSG_ (( _λ_ x _._ ( `if0` ( `nat` ? x) (+ x 1) x)( _GSM_ _[⟨][β]_ [;] **[Nat]** _[⟩]_ **y** )))))


Even though the argument to the ML function as a whole is always a number, Scheme’s
`nat` ? function will not recognize it as a number and thus this function is equivalent to

( _λ_ **y** : **Nat** _._ ( _[⟨][β]_ [;] **[Nat]** _[⟩]_ _MSG_ ( _GSM_ _[⟨][β]_ [;] **[Nat]** _[⟩]_ **y** )))


which is in turn equivalent to


( _λ_ **y** : **Nat** _._ **y** )


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


the identity function for numbers.
Examples like that one suggest to us that this system preserves parametricity, but it
would be much more satisfactory to establish that fact formally. This can be done, but the
proof is quite involved and so is out of the scope of this paper. We refer the interested
reader to Matthews and Ahmed [2008].
Here, we limit ourselves to a few observations. First, we should point out the caveat
that while we have considered nontermination and errors as effects, more general kinds of
effects such as mutable state would seriously enlarge the set of behaviors that functions
of a given type could exhibit (as is generally true of languages that exhibit parametric
polymorphism).
Second, this problem is a more structured variant of the problem Sumii and Pierce have
investigated in the context of enforcing polymorphism through information hiding [Pierce
and Sumii 2000; Sumii and Pierce 2003], and establishing parametricity in this setting
appears to be related to an open problem raised by their work [Pierce and Sumii 2000,
Section 4]. Third, it appears to be very similar to the notion of information-hiding among
principals [Zdancewic et al. 1999; Grossman et al. 2000]. In particular, the syntactic abstraction properties established there also apply to our polymorphic embedding; from that
vantage point the development in this section can be seen as a generalization of principals.
Finally, owing to the connection between multi-language systems and contracts discussed in Section 3, we can use the same technique presented here to implement parametrically polymorphic contracts even in untyped languages such as Scheme. To do so, we
implement a contract of the form _∀α.c_ as a term that generates a new unique name _n_ every time it is evaluated, instances of _α_ in negative positions in _c_ become constructors that
seal their arguments with _n_, and instances of _α_ in positive positions in _c_ become unboxing
operations that check to make sure they receive packages labeled with _n_ .


## 7. FROM TYPE-DIRECTED TO TYPE-MAPPED CONVERSION


In this section we generalize the framework we have built so far to allow boundaries to
perform conversions that are not strictly type-directed. We can use the notion of conversion
schemes for more than just establishing parametric polymorphism; in general, we can use
it to support systems where conversion is not driven entirely by the static types on either
side of a boundary. For instance, Figure 13 shows a variation on the natural embedding in
which Scheme and ML both have string values (and ML gives them type Σ) and Scheme
also has a separate category of file-system path values, convertible to and from strings by
built-in Scheme functions _string→path_ and _path→string_ (which we model in Figure 13
by appealing to unspecified mappings _sp_ for string to path conversion and _ps_ for path to
string conversion; the former is partial to capture the idea that not all strings correspond to
valid paths). A reasonable foreign function interface might want ML programs to be able
to provide strings to Scheme programs that expect paths, but that conversion would not be
type-directed.
We allow for this more permissive kind of multi-language system by generalizing the
annotations on boundaries so that they are conversion strategies as in Section 6 rather
than being restricted to types. In this case, we can define the conversion strategy _κ_ as in
Figure 13 and generalize boundaries to be of the form _GSM_ _[κ]_ and _[κ]_ _MSG_, where **Nat** and Σ
mean to apply the straightforward base-value conversion to values at the boundary, and _π_
means to convert strings to paths (for a _GSM_ _[π]_ boundary) or paths to strings (for an _[π]_ _MSG_


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


**e** = _··· |_ ( _[κ]_ _MSG_ e) _|_ **s**
e = _··· |_ ( _GSM_ _[κ]_ **e** ) _|_ s _|_ p _| path→string | string→path_
**v** = _··· |_ **s**
v = _··· |_ s _|_ p _| path→string | string→path_
**s** _,_ s = character strings
p = file system paths


**E** = _··· |_ ( _[κ]_ _MSG_ E)
E = _··· |_ ( _GSM_ _[κ]_ **E** )


_τ_ = _··· |_ Σ
_κ_ = **Nat** _|_ Σ _| π | κ →_ _κ_


Γ _⊢S_ e : **TST** Γ _⊢M_ **e** : _⌊κ⌋_
Γ _⊢M_ **s** : Σ Γ _⊢M_ ( _[κ]_ _MSG_ e) : _⌊κ⌋_ Γ _⊢S_ ( _GSM_ ~~_[κ]_~~ **e** ) : **TST**


_⌊_ **Nat** _⌋_ = **Nat**
_⌊_ Σ _⌋_ = Σ
_⌊π⌋_ = Σ
_⌊κ_ 1 _→_ _κ_ 2 _⌋_ = _⌊κ_ 1 _⌋→⌊κ_ 2 _⌋_


_sp_ : unspecified partial map from s to p
_ps_ : unspecified total map from p to s


_E_ [( _path→string_ p)] _S →_ _E_ [ _ps_ (p)]
_E_ [( _string→path_ s)] _S →_ _E_ [ _sp_ (s)] (where _sp_ (s) is defined)
_E_ [( _string→path_ s)] _S →_ _E_ [( `wrong` “bad path”)] (where _sp_ (s) is undefined)
_E_ [( _GSM_ [Σ] **s** )] _S →_ _E_ [s] (where s = **s** )
_E_ [( _GSM_ _[π]_ **s** )] _S →_ _E_ [( _string→path_ s)] (where s = **s** )
_E_ [( [Σ] _MSG_ s)] _M →_ _E_ [ **s** ] (where **s** = s)
_E_ [( _[π]_ _MSG_ p)] _M →_ _E_ [( [Σ] _MSG_ ( _path→string_ p))]


Fig. 13. Extensions to Figure 4 for mapped embedding 1


boundary). The reduction rules use these annotations to decide whether to introduce a call
to _string→path_ when passing an ML string into Scheme.


THEOREM 27. _The language of Figure 13 is type-sound._


PROOF. The proof of Theorem 1, _mutatis mutandis_ .


While the language in Figure 13 only affects value conversions, conversion strategies
can impact control flow as well. For instance, since C does not have an exception mechanism, many C functions (e.g., `malloc`, `fopen`, `sqrt` ) return a normal value on success
and a sentinel value to indicate an error. A foreign function interface might automatically
convert error indicators from such functions into exceptions, while converting non-errors


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


**e** = _··· |_ ( _[κ]_ _MSG_ e)
e = _··· |_ ( _GSM_ _[κ]_ **e** ) _|_ ( `handle` e e)


**E** = _··· |_ ( _[κ]_ _MSG_ E)
H _,_ F as in Figures 9 and 10
E = F _|_ F[ _GSM_ _[κ]_ **E** ] _S_


_κ_ = **Nat** _|_ **Nat** ! _| κ →_ _κ_


Γ _⊢S_ e : **TST** Γ _⊢M_ **e** : _⌊κ⌋_
Γ _⊢M_ ( _[κ]_ _MSG_ e) : _⌊κ⌋_ Γ _⊢S_ ( _GSM_ ~~_[κ]_~~ **e** ) : **TST**


_⌊_ **Nat** _⌋_ = **Nat**
_⌊_ **Nat** ! _⌋_ = **Nat**
_⌊κ_ 1 _→_ _κ_ 2 _⌋_ = _⌊κ_ 1 _⌋→⌊κ_ 2 _⌋_


_E_ [( **[Nat]** [!] _MSG_ ~~_n_~~ ~~)~~ ] _M →_ _E_ ~~[~~ ~~_n_~~ ]
_E_ [( **[Nat]** [!] _MSG_ H[( `wrong` str)] _S_ )] _M →_ _E_ [0]
_E_ [( _GSM_ **[Nat]** [!] 0)] _S →_ _E_ [( `wrong` “zero”)]
_E_ [( _GSM_ **[Nat]** [!] ~~_n_~~ ~~)~~ ] _S →_ _E_ ~~[~~ ~~_n_~~ ]where _n ̸_ = 0


Fig. 14. Extensions to Figure 4 for mapped embedding 2


as normal. We can model that choice by combining one of the exception-handling systems
of Section 5 with a conversion strategy that distinguishes “zero for error” functions from
regular functions.
To make this more concrete, we give a system in which ML has no exception mechanism
and some functions that return numbers use the zero-for-error convention, and Scheme has
an exception mechanism. A Scheme exception cannot propagate through a boundary (i.e.,
it aborts the program, as in Section 5.1) unless that boundary is a “zero for error” boundary,
in which case it is represented as a zero in ML.
The core of the system, as before, is a conversion strategy _κ_ and an associated _⌊⌋_ metafunction that maps elements of _κ_ to types; these are presented in Figure 14 along with
the other necessary extensions. The conversion strategy adds a single conversion, **Nat** !,
indicating a number where 0 indicates an error. The evaluation contexts and reduction
rules for ML are just like those of the natural embedding (since this version of ML cannot handle exceptions), and the Scheme evaluation contexts are as in Section 5.1. ML’s
typing judgments are also just as in Section 5.1, adapted to use the _⌊κ⌋_ conversion as necessary. Reducing a boundary is just as it was before, with additions corresponding to the
ML-to-Scheme and Scheme-to-ML conversions for values at **Nat** ! boundaries.


THEOREM 28. _The language of Figure 14 is type-sound._


PROOF. The proof of Theorem 1, _mutatis mutandis_ .


These examples demonstrate a larger point: although we have used a boundary’s type as


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


its conversion strategy for most of the systems in this paper, they are separate ideas. Decoupling them has a number of pleasant effects: first, it allows us to use non-type-directed
conversions, as we have shown. Second, the separation illustrates that type erasure still
holds in all of the systems we have considered so long as we do not also erase conversion
strategies — for all of the systems we have presented in this paper, one can make an easy
argument by induction that as long as boundaries remain annotated, then we can erase other
type annotations without effect on a program’s evaluation. Finally, the separation makes
it easier to understand the connection between these formal systems and tools like SWIG,
in particular SWIG’s type-map feature [Beazley 1997]: from this perspective, SWIG is a
tool that automatically generates boundaries that pull C++ values into Python (or another
high-level language), and type-maps allow the user to write a new conversion strategy and
specify the circumstances under which it should be used.


## 8. RELATED WORK


This paper is an extension of a conference paper of the same title [Matthews and Findler 2007]. We have extended that work in two ways. First, we have shown how to use
our technique to scale up standard proof techniques such as subject-reduction, contextual
reasoning, and logical relations proofs to multi-language systems. Second, we have applied our technique to more language features, including polymorphism and an extended
treatment of exceptions.
The work most directly related to ours is the type-indexed embedding and projection
technique described by both Ramsey [2003] and Benton [2005], which can be thought
of as an implementation of the natural embedding we describe in Section 3. Ramsey and
Benton only consider the asymmetric case where a typed host language embeds an untyped
language, and focus on implementation rather than formal techniques. Still, readers will
find that the flavor of their work is quite similar to this work. Zdancewic, Grossman, and
Morrisett’s work [Zdancewic et al. 1999; Grossman et al. 2000] is also similar to ours in
that it introduces two-agent calculi and boundaries, and as we discuss in Section 6 our
investigation of type abstraction can be thought of as a generalization of theirs.
Other related work at the semantic level tends to focus on the properties of multilanguage runtime systems. This includes a pair of formalisms for COM [Pucella 2002;
Ibrahim and Szyperski 1997] and also Gordon and Syme’s formalization of a type-safe intermediate language designed for multi-language interoperation [2001]. Kennedy [2006]
pointed out that in multi-language systems, observations in one language can break equations in the other and that this is a practical problem. Our system is a way to reason about
these breaks precisely. Trifonov and Shao have developed an abstract intermediate language for multi-language programs that aids reasoning about interactions between effects
in the two source languages [Trifonov and Shao 1999]. While the present work also addresses effects, we do not address their implementation; our work focuses their semantics
as seen by the source languages, a topic Trifonov and Shao do not discuss. Finally, Furr
and Foster have built a system for verifying certain safety properties of the OCaml foreignfunction interface by analyzing C code for problematic uses of OCaml values [Furr and
Foster 2005; 2008].
On the issue of combining typed and untyped code, it is possible to see our lump embedding as a variation on the `dynamic` type and associated mechanisms introduced by Abadi
_et al._ [1991] in which there is an entire second language devoted to computing with values
of type `dynamic` . From this perspective the lump type is not quite the same thing as the


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


dynamic type. It is possible for a program to use the lump type to achieve a dynamic type
(or at least a variation in which `typecase` is limited to a single branch), as we show in
Section 4. But the lump type is inhabited by arbitrary Scheme values wrapped in boundaries, not just those that hide an ML value from ML’s type system; these extra values do
not have a clear analogue in Abadi _et al._ [1991].
Henglein and Rehof [Henglein and Rehof 1995; Henglein 1994] have done work on
translating Scheme into ML, inserting ML equivalents of our guards to simulate Scheme’s
dynamic checks. Some languages have introduced ways of mixing typed and untyped code
using type `dynamic` [Abadi et al. 1991], which are similar to our boundaries and lumps;
for instance Cardelli’s Amber [1986], Chambers _et al_ ’s Cecil [Chambers and The Cecil
Group 2004] or Gray, Findler and Flatt’s ProfessorJ [2005].
There has been far too much implementation work connecting high-level languages to
list it all here. In addition to the projects we have already mentioned, there are dozens of
compilers that target the JVM, the .NET CLR, or COM. There have also been more exotic
embeddings; two somewhat recent examples are an embedding of Alice (an SML extension) into the Oz programming language [Kornstaedt 2001] and the LazyScheme educational embedding of a lazy variant of Scheme into strict-evaluation-order Scheme [Barzilay
and Clements 2005]. There has been even more work on connecting high-level languages
to low-level languages; in addition to the venerable SWIG [Beazley 1996] there are many
more systems that try to sanitize the task of connecting C code to a high-level, functional
programming system [Fisher et al. 2001; Blume 2001; Barzilay and Orlovsky 2004].


## 9. CONCLUSION


We have shown how to give operational semantics to multilanguage systems and still leverage the same formal techniques that apply to single languages. This work has focused on
two points in the design space for interoperating languages: the lump and natural embeddings. We see aspects of these two points in many real foreign function interfaces: for
instance, SML.NET translates flat values and .NET objects, but forces lump-like behavior for higher-order ML functions. The Java Native Interface provides all foreign values
as lumps, but provides a large set of constant functions for manipulating them, similar to
our **fa** (“foreign-apply”) function from Section 2. The lump embedding’s ease of implementing and natural embedding’s ease of use both pull on language design, and most real
multi-language systems lie in between.
Our running examples have focussed on two languages with similar operational semantics and values but different type systems. However, we believe our technique scales to
other languages whose features fit into a Felleisen-and-Hieb-style rewriting framework.
Our evidence for this belief is that in our own investigations, we have not yet found a
situation in which we had a clear intuition about how a multi-language system ought to
work that we could not express easily using our technique. For instance, we had no trouble
combining languages with different base values (as in Section 7) or adding new control
behavior to one language without modifying the other (as in Section 5.1). Though we
have only mentioned it briefly here (in Section 2.3), the framework we have developed
also scales straightforwardly to a call-by-name/call-by-value combination. In all of these
cases we have found that our models sharpened our understanding of underlying problems
we were trying to solve, and the problems we encountered in building good models corresponded to real multi-language design issues rather than artificial problems imposed by
the framework.


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


We have talked mostly about foreign function interfaces in this paper, but there are
many other examples of multi-language systems. Any situation in which two logically
different languages interact is a candidate for this treatment — _e.g._ embedded domainspecific languages, some uses of metaprogramming, and even contract systems, viewing
each party to the contract as a separate language. By treating these uniformly as multilanguage systems, we might be able to connect them in fruitful ways. Even with the limited
scope considered in this paper, we have discovered connections between contracts, foreign
function interfaces, and hybrid type systems (as we discussed in Section 3.3).
We have implemented all the formal systems presented in this paper as PLT Redex programs [Matthews et al. 2004]. They are available online at `http://www.cs.uchicago.`
`edu/~jacobm/papers/multilang/` .


_Acknowledgements._ The authors would like to thank Matthias Felleisen, Cormac Flanagan, Dave MacQueen, Phil Wadler, David Walker, Jack Wileden, the Northeastern University Programming Research Laboratory, and three sets of anonymous reviewers for their
many contributions at various stages of the development of this paper. This work was
funded in part by the National Science Foundation.


REFERENCES


ABADI, M., CARDELLI, L., PIERCE, B., AND PLOTKIN, G. 1991. Dynamic typing in a statically typed language.
_ACM Transactions on Programming Languages and Systems 13,_ 2 (April), 237–268.

BARZILAY, E. AND CLEMENTS, J. 2005. Laziness without all the hard work. In _Workshop on Functional and_
_Declarative Programming in Education (FDPE)_ .

BARZILAY, E. AND ORLOVSKY, D. 2004. Foreign interface for PLT Scheme. In _Workshop on Scheme and_
_Functional Programming_ .

BEAZLEY, D. 1996. SWIG: An easy to use tool for integrating scripting languages with C and C++. In _4th Tcl/Tk_
_Workshop_ . 129–139.

BEAZLEY, D. 1997. Pointers, constraints, and typemaps. In SWIG 1.1 Users Manual.

BENTON, N. 2005. Embedded interpreters. _Journal of Functional Programming 15_, 503–542.

BENTON, N. AND KENNEDY, A. 1999. Interlanguage working without tears: Blending SML with Java. In _ACM_
_SIGPLAN International Conference on Functional Programming (ICFP)_ . 126–137.

BENTON, N., KENNEDY, A., AND RUSSO, C. V. 2004. Adventures in interoperability: the SML.NET experience.
In _Proceedings of the 6th International ACM SIGPLAN Conference on Principles and Practice of Declarative_
_Programming (PPDP)_ . 215–226.

BLUME, M. 2001. No-longer-foreign: Teaching an ML compiler to speak C “natively”. In _Workshop on Multi-_
_Language Infrastructure and Interoperability (BABEL)_ .

CARDELLI, L. 1986. Amber. In _Combinators and functional programming languages_, G. Cousineau, P.-L.
Curien, and B. Robinet, Eds. Vol. 242. Springer-Verlag.

CHAKRAVARTY, M. M. T. 2002. The Haskell 98 foreign function interface 1.0.

CHAMBERS, C. AND THE CECIL GROUP. 2004. The Cecil language: Specification and rationale, version 3.2.
Tech. rep., Department of Computer Science and Engineering, University of Washington. February.

FELLEISEN, M. 1991. On the expressive power of programming languages. _Science of Computer Program-_
_ming 17_, 35–75.

FELLEISEN, M., FRIEDMAN, D., KOHLBECKER, E., AND DUBA, B. 1987. A syntactic theory of sequential
control. _Theoretical Computer Science_, 205–237.

FELLEISEN, M. AND HIEB, R. 1992. The revised report on the syntactic theories of sequential control and state.
_Theoretical Computer Science 102_, 235–271. Original version in: Technical Report 89-100, Rice University,
June 1989.

FINDLER, R. B. AND BLUME, M. 2006. Contracts as pairs of projections. In _International Symposium on_
_Functional and Logic Programming (FLOPS)_ .


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


FINDLER, R. B. AND FELLEISEN, M. 2002. Contracts for higher-order functions. In _ACM SIGPLAN Interna-_
_tional Conference on Functional Programming (ICFP)_ .

FINNE, S., LEIJEN, D., MEIJER, E., AND PEYTON JONES, S. 1999. Calling Hell from Heaven and Heaven from
Hell. In _ACM SIGPLAN International Conference on Functional Programming (ICFP)_ . 114–125.

FISHER, K., PUCELLA, R., AND REPPY, J. 2001. A framework for interoperability. In _Workshop on Multi-_
_Language Infrastructure and Interoperability (BABEL)_ .

FLANAGAN, C. 2006. Hybrid type checking. In _ACM SIGPLAN-SIGACT Symposium on Principles of Program-_
_ming Languages (POPL)_ .

FURR, M. AND FOSTER, J. S. 2005. Checking type safety of foreign function calls. In _ACM SIGPLAN Confer-_
_ence on Programming Language Design and Implementation (PLDI)_ . 62–72.

FURR, M. AND FOSTER, J. S. 2008. Checking type safety of foreign function calls. _ACM Transactions on_
_Programming Languages and Systems_ . To appear.

GIRARD, J.-Y., LAFONT, Y., AND TAYLOR, P. 1989. _Proofs and Types_ . Cambridge Tracts in Theoretical Computer Science, vol. 7. Cambridge University Press.

GORDON, A. D. AND SYME, D. 2001. Typing a multi-language intermediate code. In _ACM SIGPLAN-SIGACT_
_Symposium on Principles of Programming Languages (POPL)_ . 248–260.

GRAY, K. E., FINDLER, R. B., AND FLATT, M. 2005. Fine grained interoperability through mirrors and contracts. In _Conference on Object-Oriented Programming: Systems, Languages, and Applications (OOPSLA)_ .

GROSSMAN, D., MORRISETT, G., AND ZDANCEWIC, S. 2000. Syntactic type abstraction. _ACM Transactions_
_on Programming Languages and Systems 22_, 1037–1080.

HENGLEIN, F. 1994. Dynamic typing: Syntax and proof theory. _Science of Computer Programming 22,_ 3,
197–230.

HENGLEIN, F. AND REHOF, J. 1995. Safe polymorphic type inference for a dynamically typed language: translating Scheme to ML. In _Proceedings of the Conference on Functional Programming Languages and Computer_
_Architecture (FPCA)_ .

IBRAHIM, R. AND SZYPERSKI, C. 1997. The COMEL language. Tech. Rep. FIT-TR-97-06, Faculty of Information Technology, Queensland University of Technology, Brisbane, Australia.

KENNEDY, A. 2006. Securing the .NET programming model. _Theoretical Computer Science 364,_ 3 (Nov.),
311–317.

KORNSTAEDT, L. 2001. Alice in the land of Oz - an interoperability-based implementation of a functional
language on top of a relational language. In _Workshop on Multi-Language Infrastructure and Interoperability_
_(BABEL)_ .

MASON, I. AND TALCOTT, C. 1991. Equivalence in functional languages with effects. _Journal of Functional_
_Programming 1_, 287–327.

MATTHEWS, J. AND AHMED, A. 2008. Parametric polymorphism through run-time sealing, or, theorems for
low, low prices! In _European Symposium on Programming (ESOP)_ .

MATTHEWS, J. AND FINDLER, R. B. 2007. Operational semantics for multi-language programs. In _ACM_
_SIGPLAN-SIGACT Symposium on Principles of Programming Languages (POPL)_ . Extended version under
review at TOPLAS.

MATTHEWS, J., FINDLER, R. B., FLATT, M., AND FELLEISEN, M. 2004. A visual environment for developing context-sensitive term rewriting systems. In _Proceedings of the International Conference on Rewriting_
_Techniques and Applications (RTA)_ .

MEIJER, E., PERRY, N., AND VAN YZENDOORN, A. 2001. Scripting .NET using Mondrian. In _European_
_Conference on Object-Oriented Programming (ECOOP)_ . Springer-Verlag, London, UK, 150–164.

MEUNIER, P. AND SILVA, D. 2003. From Python to PLT Scheme. In _Proceedings of the Fourth Workshop on_
_Scheme and Functional Programming_ . 24–29.

ODERSKY, M., ALTHERR, P., CREMET, V., EMIR, B., MICHELOUD, S., MIHAYLOV, N., SCHINZ, M., STEN
MAN, E., AND ZENGER, M. 2005. An Introduction to Scala. `http://scala.epfl.ch/docu/files/`
`ScalaIntro.pdf` .

OHORI, A. AND KATO, K. 1993. Semantics for communication primitives in an polymorphic language. In _ACM_
_SIGPLAN-SIGACT Symposium on Principles of Programming Languages (POPL)_ . 99–112.

PIERCE, B. AND SUMII, E. 2000. Relating cryptography and polymorphism. Unpublished manuscript.

PIERCE, B. C. 2002. _Types and Programming Languages_ . The MIT Press.


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


PINTO, P. 2003. Dot-Scheme: A PLT Scheme FFI for the .NET framework. In _Workshop on Scheme and_
_Functional Programming_ .

PLOTKIN, G. D. 1977. LCF considered as a programming language. _Theoretical Computer Science_, 223–255.

PUCELLA, R. 2002. Towards a formalization for COM, part I: The primitive calculus. In _Conference on Object-_
_Oriented Programming: Systems, Languages, and Applications (OOPSLA)_ .

RAMSEY, N. 2003. Embedding an interpreted language using higher-order functions and types. In _Interpreters,_
_Virtual Machines and Emulators (IVME ’03)_ . 6–14.

REYNOLDS, J. C. 1983. Types, abstraction and parametric polymorphism. In _IFIP Congress_ . 513–523.

SABRY, A. AND FELLEISEN, M. 1993. Reasoning about programs in continuation-passing style. _Lisp and_
_Symbolic Computation_ .

STECKLER, P. 1999. MysterX: A Scheme toolkit for building interactive applications with COM. In _Technology_
_of Object-Oriented Languages and Systems (TOOL)_ . 364–373.

SUMII, E. AND PIERCE, B. 2003. Logical relations for encryption. _Journal of Computer Security (JSC) 11,_ 4,
521–554.

SUMII, E. AND PIERCE, B. 2004. A bisimulation for dynamic sealing. In _ACM SIGPLAN-SIGACT Symposium_
_on Principles of Programming Languages (POPL)_ .

TAIT, W. 1967. Intensional interpretations of functionals of finite type I. _Journal of Symbolic Logic 32,_ 2 (June),
198–212.

TRIFONOV, V. AND SHAO, Z. 1999. Safe and principled language interoperation. In _European Symposium on_
_Programming (ESOP)_ . 128–146.

WRIGHT, A. AND FELLEISEN, M. 1994. A syntactic approach to type soundness. _Information and Computation_,
38–94. First appeared as Technical Report TR160, Rice University, 1991.

ZDANCEWIC, S., GROSSMAN, D., AND MORRISETT, G. 1999. Principals in programming languages. In _ACM_
_SIGPLAN International Conference on Functional Programming (ICFP)_ .


ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.


