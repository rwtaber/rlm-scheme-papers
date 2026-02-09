# Multi-Stage Programming with Explicit Annotations

**Walid Taha and Tim Sheard**

Oregon Graduate Institute of Science & Technology

{walidt,sheard}@cse.ogi.edu

---

Abstract
We introduce MetaML, a statically-typed multi-stage
programming language extending Nielson and Nielson's
two stage notation to an arbitrary number of stages.
MetaML extends previous work by introducing four distinct staging annotations which generalize those pub-
lished previously [25, 12, 7, 6]
We give a static semantics in which type checking
is done once and for all before the first stage, and a
dynamic semantics which introduces a new concept of
cross-stage persistence, which requires that variables
available in any stage are also available in all future
stages.
We illustrate that staging is a manual form of bind-
ing time analysis. We explain why, even in the presence
of automatic binding time analysis, explicit annotations
are useful, especially for programs with more than two
stages.
A thesis of this paper is that multi-stage languages
are useful as programming languages in their own right,
and should support features that make it possible for
programmers to write staged computations without significantly changing their normal programming style. To
illustrate this we provide a simple three stage example,
and an extended two-stage example elaborating a number of practical issues.
## 1 Introduction
Multi-stage languages have recently been proposed as
intermediate representations for partial evaluation [12 ]
and run time code generation [7 ]. These languages generalize the well-known two-level notation of Nielson &
Nielson [25 ] to an arbitrary number of levels.
A major thesis of this paper is that multi-stage lan-
guages are useful not only as intermediate representa-
tions, but also as programming languages in their own
right. Multi-stage programming is important because

The research reported in this paper was supported by the USAF
Air Materiel Command, contract # F/19628-93-C-00 69, and NSF
Grant IRI-9625462
performance is important. But there is very little lan-
guage support for writing multi-stage programs. This
paper extends previous work on multi-stage programming
with features that are of practical use to real program-
mers.
We introduce MetaML, a statically-typed multi-stage
programming language extending Nielson and Nielson's
two-level notation to an arbitrary number of stages (similar to their B-level language). MetaML is an extension
of a Hindley-Milner polymorphically-typed [22 ] call-by-
value λ-calculus [13 ] with support for sums, products,
recursion, polymorphism, primitive datatypes and static
type-inference. It provides the following extensions not
found in previous work on multi-stage systems:
- Four distinct staging annotations, which we be-
liev e are necessary and sufficient for all multi-stage
programming. (Section 5) These annotations generalize and safely combine those published previ-
ously [25, 12, 7, 6].
- A type system ensuring the well-formedness of ac-
ceptable multi-stage programs. Type checking is
done once and for all before the first stage (Section
10.1).
- Variables of any stage are available in all future
stages. This feature, in a language which also con-
tains run
makes MetaML's annotations strictly
more expressive than the languages of Nielsen &
Nielsen [25, 24], Davies & Pfenning [7 ], and Davies
[6]. We also deal with the interesting technical
problem of ensuring the hygienic binding of free
variables (Section 10.2) in code expressions.
- A non-Hindley-Milner, second order type judge-
ment for the run annotation to ensure that no code
is ever run in a context in which it is undefined.
As a consequence of the above properties, MetaML
provides a programming language suitable for express-
ing staged computations explicitly. We believe that
MetaML can have positive implications for understand-
ing and communicating ideas about multi-stage programs, partial evaluation and the complex process of
binding-time analysis in much the same way that the
boxed // unboxed(#) distinction provides a language for
understanding boxing optimizations as source-to-source
transformations [16 ].
An eval -like operator

## 2 Why Multi-stage Programs
The concept of a stage arises in a wide variety of sit-
uations. For a compiled language, there are two distinct stages: compile-time, and run-time. But three
distinct stages appear in the context of program gener-
ation: generation, compilation, and execution. For ex-
ample, the Y acc parser generator first reads a grammar
and generates C code; second, this program is compiled;
third, the user runs the object code.
Yet despite the numerous examples of multi-stage
software systems, almost all these systems have realized
staging in ad-hoc ways. Our goal is to provide a lan-
guage with well-designed support for multi-staged programming by using explicit staging annotations. In par-
ticular, a multi-stage programming language supplies a
basis for generation technology. Generators can provide
dramatic improvements in the following areas:
Efficiency. Specializing a function on a fixed argu-
ment can lead to dramatic efficiency gains. Program
generators can provide the same efficiency gains that
partial evaluation does.
Productivity and reuse. When a programming
task or activity become routine, programmers can use
program generators to encapsulate their knowledge of
the routine task. This capture of a problem family
rather than a single problem increases programmer pro-
ductivity. Program generators let experts capture their
knowledge in a clear (and hence reusable) notation that
can then be used for synthesising the desired software
component [21, 17, 18 ].
Reliability and quality. The greatest source of er-
rors in code maintenance is human intervention. When
less human intervention is needed to modify a software
product, there are proportionately fewer opportunities
for error insertion and less rework of code is neces-
sary. Automatically generated components require lit-
tle manual rework after a re-generation.
Our language, MetaML, was designed as basis for an
integrated generator system. It provides an approach
radically different from, and superior to, the classic
"programs-as-strings" view that seems to predominate
in many ad-hoc multi-stage software systems. MetaML
is tightly integrated in this sense.
## 3 Relationship to Partial Evaluation
Today, the most sophisticated automatic staging tech-
niques are found in partial evaluation systems [15 ]. Par-
tial evaluation optimizes a program using a priori infor-
mation about some of that program's inputs. The goal
is to identify and perform as many computations as possible in a program before run-time.
Offline partial evaluation has two distinct steps, binding-
time analysis (BTA) and specialization. BTA deter-
mines which computations can be performed in an ear-
lier stage given the names of inputs available before run-
time (static inputs).
In essence, BTA performs automatic staging of the
input program. After BTA, the actual values of the in-
puts are made available to the specializer. Following
the annotations, the specializer either performs a computation, or produces text for inclusion in the output
( r esidual ) program.
The relationship between partial-evaluation and multi-
stage programming is that the intermediate data struc-
ture between the two steps is a two-stage annotated pr o-
gr am [2], and that the specialization phase is (the first
stage in) the execution of the two-stage annotated program produced by BTA. Recently, Glück and Jørgensen
proposed multi-level BTA and showed that it is an effi-
cient alternative to multiple specialization [9, 10]. Their
underlying annotated language is closely related to MetaML.
## 4 Why Explicit Annotations
If BTA performs staging automatically, why should programmers stage programs manually? They shouldn't
have to, but there are several important reasons why
they may want to:
Pragmatic. While there are advantages to dis-
cussing the semantics of annotated programs and the
techniques of BTA at the same time, we feel that the
complexity of the semantics of annotated programs w ar-
ran ts studying them in (relative) isolation of other par-
tial evaluation issues.
P edagogical tool. It has been observed that it
is sometimes hard for users to understand the work-
ings of partial evaluation systems [14 ]. New users of-
ten lack a good mental model of how partial evaluation
systems work. Although BTA is an involved process,
requiring special expertise, the annotations it produces
are relatively simple and easy to understand. However,
new users are often uncertain: What is the output of
a binding-time analysis? What are the annotations?
How are they expressed? What do they really mean?
The answers to these questions are crucial to the effec-
tive use of partial evaluation. Our observation is that
programmers can understand the annotated output of
BTA, without actually knowing how BTA works. Having a programming language with explicit staging annotations would help users of partial evaluation under-
stand more of the issues involved in staged computation,
and, hopefully, reduce the steep learning curve currently
associated with learning to use a partial evaluator ef-
fectiv ely [15 ]. Nielson & Nielson's two-stage notation is
the only widely accepted notation for expressing staged
computation. But Nielson & Nielson's notation is not
widely viewed as a programming language, perhaps be-
cause over-bars and under-bars do not appear on the
standard keyboard and no implementation of it is in
widespread use.
Controlling Evaluation Order. When perfor-
mance is an issue, control of evaluation order is essen-
tial. BTA optimizes the evaluation order, but some-
times it is just easier to say what you want than to force
a BTA to discover it. Automatic analyses like BTA are
necessarily incomplete, and can only approximate the
knowledge of the programmer. By using explicit anno-
tations the programmer can exploit his full knowledge
of the program domain.
In addition, BTA for programs with more than two
stages is still imprecise. Hand annotation may be the

only feasible mechanism for staging multi-stage programs, and may be the only mechanism expressive enough
for the degree of control needed in many circumstances.
High-Level Program Generation. As we will
also illustrate in this paper, staging annotations also
provide a powerful tool for high-level program genera-
tion. No explicit construction of parse trees is needed.
As a consequence, generators can be simpler and more
reliable than their hand constructed counterparts. It is
also easier to verify the correctness of both the gener-
ators and the programs they generate, as the issues of
representation are hidden away from the programmer.
## 5 MetaML's Multi-Stage Programming Annotations
The two-level notation of Nielson & Nielson [25 ] features
two annotations: over-bars to mark computations of the
first stage, and under-bars to mark those of the second
stage. Although quite powerful, this is only a subset
of the annotations needed for generic multi-stage programming. MetaML has four programming constructs:
- **Meta-Brackets** (`< >`) are the primary means for de-
laying a computation. For example, whereas the
expression 40+2 specifies a current (or first) stage
computation, <40+2> specifies one for the next (or
second) stage. A binary type constructor <,
> is used to distinguish the type of the latter expression from the first one. For example, 7 has
type int, but <7> has type <int,'a>, where as is
in ML 'a is a free type variable. The expression
<<(1,<2+1>)>> has type:
<<(int * <int,'c>),'b>,'a > and the addition
will be performed in the fourth stage. The second
type in the code type constructor represents the
name of the context in which this code can execute.
In the examples above the context is completely
unconstrained hence the type variables. More about
this in section 10.
- **Escape** (`~`) can occur only inside enclosing meta-
brackets. It is the mechanism used to insert smaller
delayed computations into larger ones. Escape allows its argument to escape the "freeze" imposed
by a surrounding meta-bracket and to "splice" its
result into the delayed computation being built.
For example:

```sml
let val a=<1+4> in <72+ ~a> end
```

returns the expression <72+(1+4)>. The escaped
computation must yield a piece of code with a type
that can be inserted in the context where the es-
cape appears. The type system ensures that this
is the case. For example, if x has type <int,'a>,
then <(x,1) > has type <<int,'a>,'b> and <( ~ x,1) >
has type <(<int,'a> * int),'b>. Objects of type
code are first class citizens, and can even be λ-abstracted. For example:

```sml
val add_72_later = fn a => <72+ ~a>
```

declares a first class function with type <int,'a>
-> <int,'a>, and the expression add 72 later <8>
returns <72+8>. From the language designer's point
of view, escape poses a very interesting technical
problem, as not all uses of escape are reasonable.
We discuss this issue in Section 10.1.
- **Run** (`run`) takes a code-valued argument and
runs it. It is the only way a computation "frozen"
using meta-brackets can be computed (or "forced")
in the current stage. The argument to run must be
of code type. Having run in the language implies
introducing a kind of reflection [30 ], and allows
a future-stage computation to be performed now.
To illustrate, consider the expression:

```sml
let val a = <50-10> in 2+(run a) end
```

This expression has type int and returns the value
42 when computed. Although run is not an anno-
tation used in the result of BTA, it is an essential
feature for a programmer who wants to use multi-
stage programming to control evaluation order.
- **Lift** (`lift`) allows the user to convert any ground
value (not containing a function) into code. Con-
trast this with meta-brackets which converts any
syntactic expression into a piece of code. Lift is
most often used in conjunction with escape, be-
cause only pieces of code can be "spliced-in". For
example, in the expression <1+ ~ (lift 2+3)>, the
escape forces lift (2+3) to be computed in the
first stage. The addition evaluates to the value
5, and lift converts this result into the piece of
code <5>, which is spliced (because of the escape)
back into the original expression to return <1+5>.
Lift can be used on structured values such as tu-
ples and lists as long as they do not contain func-
tions. For example lift [(2,3),(2*1,4)] evaluates to [(2,3),(2,4)]. Function values can-
not be lifted using lift, as we cannot derive an in-
tensional representation for them in general (This
does not mean that function values cannot be de-
lay ed using meta-brackets. See Section 7.)
Precedence Issues. The escape operator ( ~ ) has
the highest precedence; even higher than function appli-
cation. This allows us to write: <f ~ x y> rather than
<f ( ~ x ) y>. The lift ( lift ) and run ( run ) oper-
ators have the lowest precedence. The scope of these
operators extends to the right as far as possible. This
makes it possible to write <f ~ (lift g y) z> rather
than <f ~ (lift (g y)) z>.
## 6 Hand-Staging: A Short Example
Using MetaML, the programmer can stage programs b y
inserting the proper annotations at the right places in
the program. The programmer uses these annotations
to modify the default (strict) evaluation order of the
program.
In our experience, starting with the type of the func-
tion to be hand-staged makes the number of different
ways in which it can be annotated quite tractable. This

leads us to believe that the location of the annotations
in a staged version of a program is significantly con-
strained by its type. For example, consider the function
member defined as:
```sml
(* member : int -> int list -> bool *)
fun member v l =
  if (null l)
  then false
  else if v=(hd l)
       then true
       else member v (tl l);
```
The function member has type int -> List int ->
bool
. A good strategy for hand annotating a program
is to first determine the target type of the desired an-
notated program. In the member example, the list pa-
rameter l is available in the first stage, and the element
searched for will be available later. So, one target type
for the hand-staged function is <int,'a>-> List int
-> <bool,'a>.
Now we can begin annotating, starting with the whole
expression, and work inwards until all sub-expressions
are covered. A t each step, we consider what annota-
tions will "/x" the type of the expression so that the
whole function has a type closer to the target type.
The following function realizes this type:
```sml
(* member : <int,'a> -> int list -> <bool,'a> *)
fun member v l =
  if (null l)
  then <false>
  else <if ~v=~(lift hd l)
        then true
        else ~(member v (tl l))>;
```
In this example, and others, when giving the types of
functions in comments, we write <int> for <int,'a>
and <<int>> for <<int,'a>,'b> (and so on) when the
context of the code types is completely unconstrained.
The annotation ~ (lift hd l) is used rather than hd l
in order to ensure that hd is performed during the first
stage. Otherwise, all selections of the head element of
the list would have been delayed until the code con-
structed was run in a later stage.
The meta-brackets around the branches of the out-
ermost if -expression ensure that the return value of
member will be a <?,?>. The first branch ( false ) needs
no further annotations, and makes the return value pre-
cisely a <bool,'a>. Mo ving inwards in the else branch,
the condition of the inner if -expression (in particular
~ v ) forces the type of the v parameter to have type
<int,'a> as planned.
Just like the first branch of the outer if -statement,
the whole of the inner if -statement must return bool.
So, the first branch ( true ) is fine. But because the
recursive call to member has type <bool,'a>, it must
be escaped. Inserting this escape also implies that the
recursion will be performed in the first stage, which
is exactly the desired behavior. Thus, the result of
the staged member function is a recursively-constructed
piece of code with type bool.
Evaluating <fn x => ~ (member <x > [1,2,3]) > yields:
Function " = " has type (int * int) -> bool which forces v and l
to have types int and List int, respectively.
```sml
<fn d1 =>
if d1 %= 1
then true
else if d1 %= 2
then true
else if d1 %= 3
then true
else false>
```
The percentage sign ( % ) at the beginning of an iden-
tifier indicates that it was bound to a value in the environment in which the code was constructed. Its precise
meaning will be explained in Sections 7 and 10.2.
## 7 The Design of MetaML
MetaML was designed as a statically-typed program-
ming language, and not as an internal representation
for a multi-stage system. Our primary goals were: first,
it should be easy to write multi-staged programs, second
it should be as flexible as possible, and third it should
ensure that only "reasonable things" can be done using
the annotations. Therefore, our design choices where
different from those of other multi-stage systems such
as Nielson & Nielson, Hatcliff & Glück, and Davies &
Pfenning. In particular, we consider the following qual-
ity crucial to MetaML:
Cross-stage Persistence: A variable i bound in
stage n, will be available in stages n, n + 1 and all fu-
ture stages.
To the user, this means the ability to stage non-
closed expressions. Non-closed expressions, like / -abstractions
with free variables, must resolve their free variable occurrences in the static environment where the meta-
bracketed expression occurs. One can think of a code
value as containing an environment which binds its free
variables. For example the expression,
let val a=1+4 in <72+a> end
returns a value <72+%a>. The % sign indicates that the
free variable a is bound in the value's local environment.
The % sign is printed by the display mechanism. The
variable a has been bound during the first stage to the
constant 5. In fact, in MetaML %a is not a variable, but
rather, a new constant, and the name " a " is only hin t to
the user about where this constant originated. When %a
is evaluated in a later stage, it will return 5 independent
of the binding for the variable a in the new context since
it is bound in the value's local environment. Arbitrary
values (including functions) can be delayed using this
hygienic binding mechanism.
Sp ecifying this behavior turns out to be non-trivial.
In an interpreter for a multi-stage language, this re-
quirement manifests itself as complex variable-binding
rules, the use of closures, or capture-free substitutions.
Our semantics addresses this in a rather unique way
(See Section 10.2).
Cross-Stage Persistence poses a problem when stag-
ing is used for program generation. If the first stage
is performed on one computer, and the second on an-
other, we must "port" the local environments from the

first machine to the second. Since arbitrary objects,
such as functions, closures, can be bound in these local
environments this can become a problem. Currently,
MetaML assumes that the computing environment does
not change between stages. This is part of what w e
mean by having an integrated system.
Cross-Stage Persistence can be relaxed by allowing
variables to be available at exactly one stage. This
seems to have been the case in all multi-stage languages
known to us to date [25, 12, 7, 6]. The primary diffi-
cult y in implementing persistence is the proper hygienic
treatment of free variables. We will show how this prob-
lem can be solved, thus allowing the user to stage signif-
icantly more expressions than was previously possible.
But even in MetaML, it will not be possible to stage
every expression in the language. In particular, we must
ensure that the user can only specify computations that
respect the following condition:
Cross-Stage Safet y: A n input first available at stage
m c annot be use d at a stage n if m > n.
The problem arises with the use of the escape anno-
tation. In particular, consider the expression
fn a => <fn b => ~ (a+b) >
which is an (incorrectly) staged version of the function
λa.λb.a + b. Op erationally, the annotations require com-
puting a+b in the first stage, while the value of b will be
available only in the second stage! Therefore, MetaML's
type system was designed to ensure that "well-typed
programs w on't go wrong", where going wrong now in-
cludes the violation of the cross-stage safety condition,
as well as the standard notions of "going wrong" [22 ] in
statically-typed languages.
In our experience with the language, having a type
system to screen-out programs containing this kind of
error is a significant aid in hand-staging programs.
## 8 Isomorphism for Code Types
Recall the types of the staged member function: <int,'a>
-> List int -> <bool,'a>, and the type of the term
<fn x => (member <x> [1,2,3])> which is: <int,'a>
-> bool. This suggests that a function from code to
code can be turned into the code of a function. This is
important to users because <alpha,'a> -> <beta,'a>
is a function and cannot be printed or observed, while
<alpha -> beta,'a> is a representation of a function,
and can be printed and observed. We can define two
functions to convert between these two types:
```sml
(* back: <'A,'c> -> '<B,'c> -> <('A -> 'B),'c> *)
fun back f = <fn x => ~(f <x>)>;
(* forth: <('A -> 'B),'c> -> (<'A,'c> -> <'B,'c>) *)
fun forth f x = <~f ~x>;
```
Here we use capitalized type variables to distinguish
the type in the code from the context the code must
evaluate in.
The conversion is not between syntactic forms, but
semantic values. For example, the code produced by an
application of back is in a language extended with a new
construct that allows us to embed any value into syntax,
without needing to know about its intentional represen-
tation. Thus, we are really not converting functions into
source code, but rather, returning syntax that denotes
this function under our semantics. Under this proviso
(and disregarding termination issues) the composition
of these two functions is identity under MetaML's se-
man tics (see Section 10). They define an isomorphism
between values of type <A,'c> -> <B,'c> and <A ->
B,'c>. [3 ].
We note that back and forth correspond to 2-level
eta-expansion which Danvy finds to be an important
element in partial evaluation[5 ].
This isomorphism can also be viewed as a formaliza-
tion of the intuitive equivalence of a symbolic evalua-
tor [23 ] <A,'c> -> <B,'c> and the syntactic represen-
tation of a function <A -> B,'c>. It seems that this
isomorphism, which MetaML has allow ed us to make
concrete, is at the heart of concise reduction systems,
such as Danvy's type-directed partial evaluator [4 ] and
its extensions [27 ]. Under MetaML's semantics, we can
switch between the two types without needing to w orry
about substitution or variable capture.
This has profound implications for the writing of
staged functions. In our experience annotating a func-
tion to have type <A,'c> -> <B,'c> requires less annotations than annotating it to have type <A -> B,'c>
and is often easier to think about. Because we are more
used to reasoning about functions, this leads us to avoid
creating functions of the latter kind except when w e
need to insp ect the code.
The type of back is one of the axioms of the logic sys-
tem motivating the type system of Davies [6 ]. MetaML's
type system was motivated purely by operational rea-
sons. A t the same time, it is important for the programmer to have both coercions, thereby being able to
switch back and forth between the two isomorphic types
as the need arises.
This become even more important when writing
programs with more than two stages. Consider the
function:
```sml
fun back2 f = <fn x => <fn y => ~~(f <x> <<y>>)>>;
back2 : (<a> -> <<b>> -> <<c>>) -> <a -> <b -> c>>
```
This allows us to write a program which takes a <a>
and a <<b>> as arguments and which produces a <<c>>
and stage it into a three-stage function. Our experience
is that such functions have considerably fewer annota-
tions, and are easier to think about. We illustrate this
in the next section.
## 9 A Multi-Stage Example
When information arrives in multiple phases it is possible to take adv an tage of this fact to get better p er-
formance. Consider a generic function for computing
the inner product of two vectors. In the first stage the
arrival of the size of the vectors offers an opportunit y
to specialize the inner product function on that size,
removing the overhead of looping over the b o dy of the
computation n times. The arrival of the first vector
affords a second opportunit y for specialization. If the
inner product of that vector is to be taken many times

with other vectors it can be specialized by removing the
overhead of looking up the elements of the first vector
each time. This is exactly the case when computing the
multiplication of 2 matrixes. For each ro w in the first
matrix, the dot product of that ro w will be taken for
each column of the second. This example has appeared
in several other works [9, 20] and we give our version
below:
Belo w we give three versions of the inner product
function. One ( iprod ) with no staging annotations,
the second ( iprod2 ) with two levels of annotations, and
the third ( iprod3 ) with two levels of annotations but
constructed with the back2 function. In MetaML w e
quote relational operators involving < and > because of
the possible confusion with meta-brackets.
```sml
(* iprod : int -> Vector -> Vector -> int *)
fun iprod n v w =
if n '>' 0
then ((nth v n) * (nth w n)) + (iprod (n-1) v w)
else 0;
(* iprod2 : int -> <Vector -> <Vector -> int>> *)
fun iprod2 n = <fn v => <fn w =>
~~(if n '>' 0
then << (~(lift nth v n) * (nth w n)) +
(~(~(iprod2 (n-1)) v) w)
>>
else <<0>>) >>;
(* p3 : int -> <Vector> -> <<Vector>> -> <<int>> *)
fun p3 n v w =
if n '>' 0
then << (~(lift nth ~v n) * (nth ~~w n)) +
~~(p3 (n-1) v w) >>
else <<0>>;
fun iprod3 n = back2 (p3 n);
```
Notice that the staged versions are remarkably similar
to the unstaged version, and that the version written
with back2 has fewer annotations. The type inference
mechanism was a great help in placing the annotations
correctly.
An important feature of MetaML is the visualization
help that the system affords. By "testing" iprod2 on
some inputs we can "see" what the results are immedi-
ately.
```sml
val f1 = iprod3 3;
f1 : <Vector -> <Vector -> int>> =
<fn d1 =>
<fn d5 =>
(~(lift %nth d1 3) * (%nth d5 3)) +
(~(lift %nth d1 2) * (%nth d5 2)) +
(~(lift %nth d1 1) * (%nth d5 1)) +
0 >>
```
When this piece of code is run it will return a function,
which when applied to a vector builds another piece of
code. This building process includes looking up each
element in the first vector and splicing in the actual
value using the lift operator. Using lift is especially
v aluable if we wish to insp ect the result of the next
phase. To do that we evaluate the code by running it,
and apply the result to a vector.
```sml
val f2 = (run f1) [1,0,4];
f2: <Vector -> int> =
<fn d1 => (4 * (%nth d1 3)) +
(0 * (%nth d1 2)) +
(1 * (%nth d1 1)) + 0 >
```
Note how the actual values of the first array appear in
the code, and how the access function nth appears as a
constant expression applied to the second vector d1.
While this code is good, it does not take full adv an-
tage of all the information known in the second stage.
In particular, note that we generate code for the third
stage which may contain multiplication by 0 or 1. These
multiplications can be optimized. To do this we write
a second stage function add which given an index into
a vector i, an actual value from the first vector x, and
a piece of code with the name of the second vector y,
constructs a piece of code which adds the result of the x
and y multiplication to the code valued fourth argument
e. When x is 0 or 1 special cases are possible.
```sml
(* add : int -> int -> <Vector> -> <int> *)
fun add i x y e =
if x=0
then e
else if x=1
then <(nth ~y ~(lift i)) + ~e>
else <(~(lift x) * (nth ~y ~(lift i))) + ~e>;
This specialized function is now used to build the second
stage computation:
(* p3 : int -> <Vector> -> <<Vector>> -> <<int>> *)
fun p3 n v w =
if n = 1
then << ~(add n (nth ~v n) ~w <0>) >>
else << ~(add n (nth ~v n) ~w
< ~~(p3 (n-1) v w) >) >>;
fun iprod3 n = back2 (p3 n);
```
Now let us observe the result of the first stage compu-
tation.
```sml
val f3 = iprod3 3;
f3: <Vector -> <Vector -> int>> =
<fn d1 =>
<fn d5 =>
~(%add 3 (%nth d1 3) <d5>
< ~(%add 2 (%nth d1 2) <d5>
< ~(%add 1 (%nth d1 1) <d5>
<0>)>)>) >>
```
This code is linear in the size of the vector; if we had
actually inlined the calls to add it would be exp onen tial.
This is why being able to have free variables (such as
add ) in code is indispensable. Now let us observe the
result of the second stage computation:
```sml
val f4 = (eval f3) [1,0,4];
f4: <Vector -> int> =
<fn d1 => (4 * (%nth d1 3)) + (%nth d1 1) + 0>
```
Note that now only the multiplications that contribute
to the answer are evident in the third stage program. If
the vector is sparse then this sort of optimization can
have dramatic effects.

## 10 Semantics of
M
Figure 1 presents the static and dynamic semantics of
the meta-lambda calculus, /
M
. This calculus is a mini-
MetaML, which illustrates the relev an t features of the
staging annotations on the semantics of MetaML.

M
is a call by value lambda calculus which supports
integers, functions, and code ( int j t ! t j t i ). The
syntax of terms includes integer constants, variables,
applications, abstractions ( i j x j e e j / x
t
: e ) and
the four staging annotations: meta brackets, escape, lift
and run ( < e > j ~ e j lift
t
e j run e ). In addition,
the constant operator ( " v ) allows us to injects a value
into a term, and is crucial to the conciseness of our
implementation of Cross-Stage Persistence. It is these
constants that we print out as a % followed by a name.
Note that users do not write programs with the con-
stant operator; it is only introduced during reduction.
Every shift in stage from a lower stage to a higher stage
enriches the syntax passed to the higher stage with a
new set of constants; the values of the previous stage
that could still be referenced in the future.
### 10.1 Static Semantics
The static semantics is expressed as a set of inference
rules that determine if a term is well-formed, and deter-
mine its type. The judgement / /
n
/` x : /
; /
is read
under the context stack /, the typ e envir onment /, the
term x has typ e /
at level n and may exe cute in the
context with name /
.
The intuition b ehind contexts, is that any expres-
sion can only execute in a context which contains bind-
ings for its free variables. The type inference algorithm
assigns the same context name to expressions that must
execute in the same context.
The type assignment / maps variable to types and
levels and context names. Every variable is bound at
some particular level, namely, the level of the abstrac-
tion in which it is bound ( Abs rule). The role of n in the
judgement /
n
/` x : / is to k eep trac k of the level of the
expression being typed. The level of a sub expression is
the number of uncancelled surrounding brackets. One
surrounding escape cancels one surrounding bracket.
Hence, n is incremen ted for an expression inside meta-
brackets ( Brac k et ), and decremen ted for one inside an
escape ( Escape ). Note that the rule Escape does not al-
lo w escape to appear at level 0. In other w ords, escape
must appear inside uncancelled meta-brackets.
There are three main kinds of errors related to stag-
ing annotations that can occur at run time:
- A variable is used in a stage before it is available,
or
- Run or escape are passed values having a non- code
type, or
- Run is passed a code-type value with free variables.
This manifests itself in the type, where the name
of the context is constrained.
The first kind of error is check ed by the Var<n and
Var=n rules. Because there is no rule for m > n en-
forces Cross-Stage Persistence: Variables available in
the current stage ( m ) can be used in all future stages
( n ). The second kind of error is check ed by the Run
n and Esc n+1 rules. Detecting the third kind of error
is an important contribution of this paper, and is ac-
complished by the free variable check in the rule Run n.
Only code whose context is completely unconstrained
m y be run.
For the standard part of the language, code (now
denoted by i for conciseness) is a normal type con-
structor that needs no special treatment and the level
n is never changed. Similar type systems have been
identified and used by Gomard and Jones [11 ], Davies
& Pfenning [6 ] and Davies [7 ].
An important difference between these type systems
and the one in Figure 1 is that in all previous statically-
typed multi-stage languages [25, 7, 6], only the following
monolithic type rule is used for variables:
Var (Monolithic) :
(/ x ) = /
m

n
/` x : /
when m = n
Whereas we allow the more general condition m / n.
This means any generated expressions may as well be
evaluated in the empt y environment since all well-typed
terms are closed terms and cannot reference any free
variables. For example the expression:
val lift like = fn x => <x>
is accepted, because inside the meta-brackets, n = 1,
and (/ x ) = /
. This expression is not accepted b y
the monolithic variable rule. Note that while the whole
function has type / ! / i it does not provide us with
the functionality of lift, because the result of applying
lift like to any value always returns <%x >, and not a
literal expression denoting the value. But this example
demonstrates that meta-brackets can be used to "lift"
any value, including functions. This is explained in the
dynamic semantics.
The type system rejects the expression
fn a => <fn b => ~ (a+b) >
because, inside the escape, n = 0, and (? b ) = /
, but
1 > 0.
### 10.2 Dynamic Semantics
The dynamic semantics provides meaning to well-typed
terms. Values are a subset of terms, and we denote them
with a small diamond superscript ( i

j f / x
t
: e g

j
h e i

). The semantics given in Figure 1, when applied to
well typed terms, main tains the invariant that no free
variables ever occur in code values which will later be
run.
The most important thing to notice about the dy-
namic semantics is that it is brok en into two sets of
rules, reduction and rebuilding. Reduction (? /` e, !
v ) maps terms to values and rebuilding (? /` e
n +1
, ! e )
maps terms to terms and is indexed by a level n + 1.
Rebuilding "reconstructs" terms under the environment
?.
The environment ? binds a variable to a value. Bind-
ings in environments come in two /
avors: real (Real ( v ))

```
Domains and Relations
levels n → 0 | 1 | n + 1 | n + 2 | ...
integers i → ... | −2 | −1 | 0 | 1 | 2 | ...
types τ → int | τ → τ | τ⟩
terms e → i | x | e e | λx^τ : e | ⟨e⟩ | ~e | run e | "v
values v → i◇ | {λx^τ : e}◇ | ⟨e⟩◇
bindings b → Real(v) | Sym(x)^τ
environments γ → ∅ | γ; x ↦ b  where (γ; x ↦ b) y ≡ if x = y then b else γ y
type environments Γ → ∅ | Γ; x ↦ (τ; α)^n  where (Γ; x ↦ (τ; α)^n) y ≡ if x = y then (τ; α)^n else Γ y
context stacks Δ → [] | Δ; α
reduction  γ ⊢ e ⇓ v
rebuilding  γ ⊢ e ⇓^n e
typing      Δ Γ ⊢^n e : τ; α
```
```
Static Semantics

Int n:      Δ Γ ⊢^n i : int; α
Var=0:      Γ(x) = (τ; α₁)^0  ⟹  Δ Γ ⊢^n x : τ; α₂
Var≤n:      Γ(x) = (τ; α)^i, i ≠ 0, i ≤ n  ⟹  Δ Γ ⊢^n x : τ; α
Br n:       (Δ₂; α) Γ ⊢^(n+1) e : τ; α₁  ⟹  Δ Γ ⊢^n ⟨e⟩ : τ⟩^α₁; α₂
Abs n:      Δ (Γ; x ↦ (τ₁; α)^n) ⊢^n e : τ₂; α  ⟹  Δ Γ ⊢^n λx^τ₁ : e : τ₁ → τ₂; α
Esc n+1:    Δ Γ ⊢^n e : τ⟩^α₁; α₂, (Δ₂; α) Γ ⊢^(n+1) ~e : τ; α₁
Run n:      α₂ ∉ FV(τ; α)  Δ Γ ⊢^n e : τ⟩^α₂; α₁  ⟹  Δ Γ ⊢^n run e : τ; α₁
App n:      Δ Γ ⊢^n e₁ : τ₁ → τ; α,  Δ Γ ⊢^n e₂ : τ₁; α  ⟹  Δ Γ ⊢^n e₁ e₂ : τ; α
Con n:      (″v never appears in source terms)  Δ Γ ⊢^n ″v : ?
```
```
The Dynamic Semantics

Int 0:        γ ⊢ i ⇓ i◇
Int n+1:      γ ⊢ i ⇓^(n+1) i

Abs 0:        γ; x ↦ Sym(x′) ⊢ e₁ ⇓¹ e₁′  ⟹  γ ⊢ λx^τ : e ⇓ {λx′^τ : e₁′}◇
Abs n+1:      γ; x ↦ Sym(x′) ⊢ e₁ ⇓^(n+1) e₂  ⟹  γ ⊢ λx^τ : e₁ ⇓^(n+1) λx′^τ : e₂

App 0:        γ ⊢ e₁ ⇓ {λx^τ : e}◇,  γ ⊢ e₂ ⇓ v₂,  γ; x ↦ Real(v₂) ⊢ e ⇓ v  ⟹  γ ⊢ e₁ e₂ ⇓ v
App n+1:      γ ⊢ e₁ ⇓^(n+1) e₃,  γ ⊢ e₂ ⇓^(n+1) e₄  ⟹  γ ⊢ e₁ e₂ ⇓^(n+1) e₃ e₄

Var 0:        γ(x) = Real(v)  ⟹  γ ⊢ x ⇓ v
SVar n+1:     γ(x) = Sym(x′)  ⟹  γ ⊢ x ⇓^(n+1) x′
RVar n+1:     γ(x) = Real(v)  ⟹  γ ⊢ x ⇓^(n+1) ″v
EVar n+1:     x ∉ dom(γ)  ⟹  γ ⊢ x ⇓^(n+1) x

Bracket 0:    γ ⊢ e₁ ⇓¹ e₂  ⟹  γ ⊢ ⟨e₁⟩ ⇓ ⟨e₂⟩◇
Bracket n+1:  γ ⊢ e₁ ⇓^(n+1) e₂  ⟹  γ ⊢ ⟨e₁⟩ ⇓^n ⟨e₂⟩

Escape 1:     γ ⊢ e₁ ⇓ ⟨e₂⟩◇  ⟹  γ ⊢ ~e₁ ⇓¹ e₂
Escape n+2:   γ ⊢ e₁ ⇓^(n+1) e₂  ⟹  γ ⊢ ~e₁ ⇓^(n+2) ~e₂

Run 0:        γ ⊢ e ⇓ ⟨e₁⟩◇,  ∅ ⊢ e₁ ⇓ v₁  ⟹  γ ⊢ run e ⇓ v₁
Run n+1:      γ ⊢ e₁ ⇓^(n+1) e₂  ⟹  γ ⊢ run e₁ ⇓^(n+1) run e₂

Constant 0:   γ ⊢ ″v ⇓ v
Constant n+1: γ ⊢ ″v ⇓^(n+1) ″v
```
Figure 1: The Semantics of λ_M

and symbolic (Sym(x)^τ). The extension of the environ-
ment with real values occurs only in the rule App 0.
Suc values are returned under reduction ( Var 0 ), or
injected into constant terms ( R Var n+1 ) under rebuild-
ing.
Several things about rebuilding should be noted.
1. Rebuilding replaces all free variables with a con-
stant expression ( " v ) where the v comes from
Real( v ) bindings in ? ( R Var n+1 ).
2. Rebuilding renames all bound variables. Sym b olic
Sym ( x
)
t
bindings occur in rules Abs 0 and Abs
n+1 where a term is rebuilt, and new names must
be introduced to avoid potential variable capture.
These new names are pro jected from the en viron-
ment in rule SV ar n+1.
3. Rebuilding executes escaped expressions to obtain
code to "splice" into the context where the escaped
term occurs ( Escape 1 ).
Without the staging annotations, rebuilding is sim-
ply capture-free substitution of the symbolic variables
bound in ?. Rebuilding is initiated in two places, in
rule Abs 0 where it is used for capture-free substitution,
and in rule Brac k et 0 where it is applied to terms in-
side dynamic brackets and it describ es how the delayed
computations inside a dynamic value are constructed.
The type system ensures that in rule Abs 0, there
are no embedded escapes at level 1 that will be encoun-
tered by the rebuilding process, so rebuilding actually
implements capture-free substitution as adv ertised.
The rules Escape 1, Run 0, and Brac k et 0 are at the
heart of the dynamic semantics.
In the rebuilding rule Escape 1, an escaped expres-
sion at level 1 indicates a computation must pro duce a
code valued result ( e
i

), and rebuilding returns the
term e
.
The reduction rule Brac k et 0 describ es how a code
value is constructed from a meta-bracketed term < e
>.
The embedded expression is rebuilt at level 1, and the
returned term is injected into the domain of values.
The reduction rule Run 0 describ es how a code val-
ued term is executed. The term is reduced to a code
valued term, and the embedded term is then reduced
in the empt y environment to pro duce the answer. The
empt y environment is sufficient because all free vari-
ables in the original code valued term have been re-
placed by constant expressions ( " v ).
## 11 Optimizations
### 11.1 Safe Beta Reduction
To write multi-stage programs effectively, one needs to
observe the programs produced, and these programs
should be as simple as possible. For this reason, our
implementation performs automatic safe-beta r e duction
on constants and variables. A beta reduction is safe if
it does not change evaluation order, or effect termina-
tion properties. There is one safe case which is par-
ticularly easy to recognize, namely, Plotkin's /
v
rule
[26 ]. Whenever an application is constructed where the
function part is an explicit lambda abstraction, and the
argument part is a value, then that application can be
symbolically beta reduced. In order to avoid duplicat-
ing code we restrict our optimizations to constants or
variables (while Plotkin's /
v
rule also allows the values
to be lambda expressions). For example in:
```sml
val g = <fn x => x * 5>;
val = <fn x => (~g x) - 2>;
```
The variable evaluates to: <fn d1 => (d1 * 5) -
2> rather than <fn d1 => ((fn d2 => d2 * 5) d1)
- 2>.
We realize of course that this might make it hard
to understand why a particular program was generated.
In our experience, the resulting smaller, simpler programs, are easier to understand and make this tradeoff
worth while.
### 11.2 Nested Escapes
When we first wrote programs with more than two levels
we observed that our programs to ok a long time to run.
We traced this to rule Escape n+2 of our semantics.
Consider the case where a deeply bracketed term e at
level n is escaped all the way to level 0. In order to
execute this term (which escapes to level 0) it must be
rebuilt n times. Consider the reduction sequence below
for the term run (run << ~ ~ e >>), where e is bound
in ? to <5>, of which we show only the innermost run.
```
e, ! < 5 > i

~ e
, ! < 5 >
~ ~ e
, ! ~ < 5 >
<~ ~ e >
, ! <~ < 5 >>
<<~ ~ e >>, ! <~ < 5 >> i

, ! 5
< 5 >, ! 5 i

~ < 5 >
, ! 5
<~ < 5 >>, ! 5 i

run <<~ ~ e >>, ! 5 i
```

For two levels the term is rebuilt 2 times. For three
levels the term is rebuilt 3 times. A simple refinement
can prevent this from happening. We change the re-
building of escaped expressions at levels greater than 1
by adding the rule Escape Opt n+2 in addition to the
rule Escape n+2.
```
Escape Opt n+2 :
? /` e
n +1
, ! < e
>
? /` ~ e
n +2
, ! e
Escape n+2 :
? /` e
n +1
, ! e
? /` ~ e
n +2
, ! ~ e
```
Thus a long sequence of escapes surrounded by an equal
number of brackets gets rebuilt exactly one. This opti-
mization is safe since there are no variables in a rebuilt
term. So rebuilding it more than once performs no use-
ful work. This correctness of this optimization follows
from the fact that under our semantics ~ < e > is always
equal to e.

```
F acilit y Example NN [25 ] GA [11 ] GB [9 ] Th [31 ] HG [12 ] /
[7] /

[6] /
M
Staging < / x.x> 2 2 + 2 + + + +
Strong T yping Y 1 N N N Y Y Y
Monolithic Variables < / x. ~ (f <x> )> Y Y Y Y Y N Y Y
Reflection run or eval N N N Y N Y N Y
Lifting lift Y Y Y Y Y Y
a
Y
b
Y
X-Stage P ersistance / f.< / x.f x > N N N N N N N Y
X-Platform P ortabilit y Y Y Y Y Y Y Y N
a
Can be expressed at each ground datatype manually.
b
Can be expressed at each ground datatype manually.
```
Figure 2: Comparative feature set
## 12 Discussion and Related Works
A summary of the distinguishing characteristics of other
work on multi-stage languages is shown in figure 2. In
the figure we list whether or not that work contains the
properties we believe to be important. Those properties
are:
- Staging: Staging can be expressed in all these lan-
guages, in the sense that code representing expres-
sions can be expressed, and that applications can
be delayed to future stages. In this ro w, "2" means
two stages are supported, and "+" means arbi-
trary number of stages is supported.
- Strong T yping: In a single stage language, strong
t yping ensures that a well-typed program "cannot
go wrong" by applying functions to arguments of
the wrong type. In addition, multi-stage programs
can go wrong if a computation attempts to use a
variable before it is available. A strongly typed
multi-stage language protects against both kinds
of errors.
- Monolithic Variables: Whether a variable from one
stage can be used in all reasonable ways at that
same stage. In the example, f is applied to < x>,
and hence f is acting as a "code transformer".
/ run or eval function: The languages also come
with different set of multi-stage programming con-
structs. In particular, not all the language allow
reflection in the form of a run or eval function.
Most notably, even in the most recentwork of
Davies, it was not known how eval could be in-
cluded in the language [6 ].
- Lifting: The ability to convert a value of ground
type into its representation as a literal.
- Cross-Stage Persistence: This is the most distin-
guishing feature of MetaML, and has been dis-
cussed in detail in this paper. To our knowledge,
this feature has not been proposed or incorporated into any multi-stage programming language.
In essence, cross-stage persistence means that the
programmer can use a variable bound in any stage
in an expression executed in any future stage. Al-
ternativ ely, it allows us to stage expressions con-
taining free variables, as long as the type system
is satisfied that these variables are available before
this expression is evaluated.
- Cross-Platform P ortabilit y: The ability to print
generated code as text. This allows code gener-
ated on one machine to be compiled and run on
other mac hines. If code em b eds its own "local en-
vironment" this become considerably more diffi-
cult. The loss of this ability is the price paid for
cross stage persistence.
In what follows is an historical perspective of the
work highlighted in the table:
- NN: Nielson and Nielson pioneered the investiga-
tion of staged languages with their two-level func-
tional language [25, 24]. They presented rules for
the well-formedness of the binding-times of expres-
sions in the language, from which MetaML's type
rules are derived. They also sketched guidelines for
a multi-stage (" B -level") language. The two-level
language is widely used to describe binding-time
annotations in the partial evaluation literature.
- GA: Gomard and Jones use a statically-typed two-
stage language for partial evaluation of the un-
typed λ-calculus [11 ]. The language allows the
treatment of expressions containing monolithic free
variables. They use a "const" construct only for
constants of ground type. Our treatment of vari-
ables in the formal semantics is inspired by their
work.
- GB: Glück and Jørgensen [9 ] present the novel idea
of multi-level BTA, as a very efficient and effective
alternate to multiple self-application. An untyped
multi-level language based on Scheme is used for
the presentation. Our study of MetaML is at a
more basic level: MetaML is an abstract calculus.
It is also notable that all intermediate results in GJ
are printable, i.e., have an intensional representa-
tion. In MetaML, cross-stage persistence allows us
to have intermediate results (between stages) that
contain constants for which no intentional repre-
sentation is available. While this is very conve-
nient for run-time code generation, it makes the
proper specification of MetaML more difficult. For
example, we can't use [9]'s "Generic Code Genera-
tion functions" to define the language. A latter pa-
p er [10 ] demonstrates the impressive efficiency of

MBTA, and the use of constrain ts-solving metho ds
to perform the analysis. The MBTA is type-based,
but underlying language is dynamically typed.
- Th: Thiemann [31 ] studies a two-level language
with eval, apply, and call/cc, in the context of
studying the partial evaluation of a greater subset
of scheme than was done previously. A BTA based
on constrain t-solving is presented. Although the
problems with eval and call/cc are highlighted,
and unlike with MetaML, there is no explicit no-
tion of partially static types, an so, the complex-
ity of introducing eval into a multi-stage language
does not manifest itself. Thiemann also deals with
the issue of variable-arit y functions, which is a
practical problem when dealing with eval in Scheme.
- HG: Hatcliff & Glück studied a multi-stage flow-
chart language called S-Graph-n, and thoroughly
investigated the issues involved in the implemen-
tation of such a language [12 ]. The syntax of
S-Graph-n explicitly captures all the information
necessary for specifying the staging of a compu-
tation: each construct is annotated with a number indicating the stage during which it is to be
executed, and all variables are annotated with a
number indicating the stage of their availability.
S-Graph-n is not statically typed, and the syntax
and formal semantics of the language are quite
sizable. Programmi ng in S-Graph-n requires the
user to annotate every construct and variable with
stage annotations, and ensuring the consistency
of the annotations is the user's responsibility. In
their work, Hatcliff & Glück identified language-
indep endence of the internal representation of "code"
as an important characteristic of any multi-stage
language.
/ /
: Davies & Pfenning presented the first statically-
typed multi-stage language Mini-ML
[6]. The
type system is motivated by constructive mo dal
logic, and a formal pro of is presented for the equiv-
alence of binding-time correctness and mo dal cor-
rectness. In contrast, the MetaML type-system
was motivated primarily by operational considera-
tions. Despite the different origins, the languages
have a lot in common: meta-brackets, escape, and
run roughly corresp ond to box, un box, and eval re-
spectively. Mini-ML
's 2 type constructor is also
similar to code. Interestingly, in Mini-ML
, eval
is defined in terms of un box, whereas in MetaML,
neither run or escape can be defined in terms of
each other. Also, while Mini-ML
can sim ulate
persistance for code values, a stage-zero function,
for example, cannot be made persistan t. Finally,
Mini-ML
allows delaying only closed terms, and
hence, functions like back are not expressible in
the language.
/ /

: The multi-stage language Mini-ML

[6 ] is
motivated by a linear-time constructive mo dal logic.
While the logic is more restricted than that b ehind
Mini-ML
, the language is more expressive, allow-
ing staged expressions to contain monolithic free
variables. The two constructs of Mini-ML

; next
and prev, corresp ond quite closely to MetaML's
meta-brackets and escape. The type constructor

 also corresp onds (roughly) to code. Unfortu-
nately, eval is no longer expressible in the lan-
guage. While Davies shows how lift can be de-
fined in terms of next and prev for a Succ // Zero
representation for naturals, it must be explicitly
programmed.
Sheard has also investigated richer type systems for
multi-staged programming. Sheard and Nelson investi-
gated a two-stage language for the purp ose of program
generation [28 ]. The base language was statically typed,
and dep enden t types were used to generate a wider class
of programs than is possible by MetaML restricted to
two stages. Sheard and Shields [29 ] investigate a dy-
namic type systems for multi-staged programs where
some type obligations of staged computations can be
put o/ till run-time.
The type rule for run presented in this paper is mo-
tiv ated by the type system for runST [19 ].
The back and forth functions are similar to multi-
level / -expansion [5 ]. In MetaML, how ever, back and
forth are not only meta-level concepts or optimiza-
tions, but rather, first class functions in the language,
and the user can apply them directly to values of the
appropriate type.
## 13 Conclusion
We have describ ed an n -stage multi-stage programming
language which we call MetaML. MetaML was designed
as a programming language. Our primary purp ose w as
to support the writing of multi-stage programs. Be-
cause of this our design choices where different from
those of other multi-stage systems. We find the fol-
lo wing features essential when writing multi-stage programs.
- Cross stage persistence. The ability to use
variables from any past stage is crucial to writ-
ing staged programs in the manner to which programmers are accustomed. Cross stage persistence
provides a solution to hygienic macros in a typed
language, i.e. macros which bind iden tifiers in the
environment of definition, which are "captured" in
the environment of use.
- Multi-stage a w are type system. The type
check er reports phase errors as well as type errors
is crucial when debugging multi-stage programs,
thus ensuring Cross-Stage Safet y.
- Display of code. When debugging, it is imp or-
tan t for users to observe the code produced b y
their programs. This implies a display mechanism
(prett y-printer) for values of type code.
- Display of Constan ts. Constan ts originating
from persisten t variables are hard to identify. The
% tags provide an appro ximation of where these
constants came from. While potentially mislead-
ing they are often quite useful.
- The Isomorphism between <A,'c> -> <B,'c>
and <A -> B,'c>. The isomorphism (which can

only be expressed because of cross-stage p ersis-
tence), reduces, sometimes drastically, the number of annotations needed to stage multi-stage programs.
- Lift. The lift annotation makes it possible to force
computation in a early stage and lift this value
into a program to be incorporated at a later stage.
While never necessary (because of cross-stage p er-
sistence) it helps pro duce code which is easier to
understand, because constants become explicit.
- Safe beta reduction. Safe beta reduction of the
application of explicit abstractions to explicit vari-
ables reduces the clutter in generated code.
To further illustrate this we provide an extended ex-
ample in App endix A which stages a term rewriting
system in which the the rewriting rules become known
in the first stage and the terms to be rewritten become
known only in later stages.
## 14 Future Work
We have built an implementation which was used to
program the examples in this paper. Currently, the
implementation supports polymorphic type-inference so
that type information on bound variables is not neces-
sary. We are currently extending this implementation
to include all the features in core-ML.
We are also activ ely pursuing a subject reduction
theorem for /
M
. The multi-level syntax makes the
syntactic approaches to type soundness [32 ] difficult to
apply, because reduction contexts may appear inside
lambda expressions at levels greater than zero. We have
also found that the non-Hindley-Milner type judgement
for the run annotation complicates matters consider-
ably.
References
[1] C. Consel and O. Danvy. For a better sup-
port of static data /
o w. In J. Hughes, editor,
Functional Programming Languages and Computer
Architecture, Cambridge, Massachusetts, August
1991 (Lecture Notes in Computer Science, vol.
523), pages 496{519. New York: A CM, Berlin:
Springer-Verlag, 1991.
[2] Charles Consel and Olivier Danvy. T utorial notes
on partial evaluation. In A CM Symp osium on Prin-
ciples of Programming Languages, pages 493{501,
January 1993.
[3] Roberto Di Cosmo. Isomorphisms of Types: fr om
λ-calculus to information r etrieval and language
design. Progress in Theoretical Computer Science.
Birkhäuser, 1995.
[4] Olivier Danvy. Type-directed partial evaluation.
In A CM Symp osium on Principles of Programming
Languages, pages 242{257, Florida, January 1996.
New York: A CM.
[5] Olivier Danvy, Karoline Malmkjaer, and Jens Palsberg. The essence of eta-expansion in partial eval-
uation. LISP and Symb olic Computation, 1(19),
1995.
[6] Ro w an Davies. A temp oral-logic approach to
binding-time analysis. In Proceedings, 11
th
Annual
IEEE Symp osium on L o gic in Computer Science,
pages 184{195, New Brunswic k, New Jersey, 27{30
July 1996. IEEE Computer Society Press.
[7] Ro w an Davies and Frank Pfenning. A mo dal anal-
ysis of staged computation. In 23r d Annual A CM
Symp osium on Principles of Programming L an-
guages (POPL'96), St.Petersburg Beach, Florida,
January 1996.
[8] Nac um Dershowitz. Computing with rewrite sys-
tems. Information and Contr ol, 65:122{157, 1985.
[9] Robert Glück and Jesper Jørgensen. Efficient
multi-level generating extensions for program sp e-
cialization. In Programming Languages, Imple-
mentations, L o gics and Pr o gr ams (PLILP'95), v ol-
ume 982 of Lecture Notes in Computer Science.
Springer-Verlag, 1995.
[10] Robert Glück and Jesper Jørgensen. Fasting
binding-time analysis for multi-level specialization.
In PSI-96: Andrei Ershov Second International
Memorial Conference, Persp e ctives of System In-
formatics, v olume 1181 of Lecture Notes in Com-
puter Science. Springer-Verlag, 1996.
[11] Carsten K. Gomard and Neil D. Jones. A partial
evaluator for untyped lambda calculus. Journal of
Functional Programming, 1(1):21{69, 1991.
[12] John Hatcliff and Robert Glück. Reasoning about
hierarc hies of online specialization systems. In
Olivier Danvy, Robert Glück, and Peter Thiemann,
editors, Partial Evaluation, v olume 1110 of L e c-
ture Notes in Computer Science, pages 161{182.
Springer-Verlag, 1996.
[13] J. Roger Hindley and Jonathan P. Seldin. Intr o-
duction to Combinators and / -Calculus. Num ber 1
in London Mathematical Society Student Texts.
Cambridge University Press, 1986.
[14] Neil D. Jones. Mix ten y ears later. In Partial Evalu-
ation and Semantics-Base d Pr o gr am Manipulation,
New Haven, Conne cticut (Sigplan Notices, vol. 26,
no. 9, September 1991), pages 24{38. New York:
A CM, New York: A CM, June 1995.
[15] Neil D. Jones, Carsten K Gomard, and Peter Ses-
toft. Partial Evaluation and A utomatic Pr o gr am
Generation. Pren tice-Hall, 1993.
[16] Simon L. P eyton Jones and John Launchbury. Un-
boxed values as first class citizens in a non-strict
functional language. In Functional Programming
and Computer Architecture, September 91.
[17] Richard B. Kieburtz, Francoise Bellegarde, Jef
Bell, James Ho ok, Jeffrey Lewis, Dino Oliva, Tim
Sheard, Lisa Walton, and T ong Zhou. Calculating

software generators from solution specifications. In
T APSOFT'95, v olume 915 of LNCS, pages 546{
560. Springer-Verlag, 1995.
[18] Richard B. Kieburtz, Laura McKinney, Jeffrey
Bell, James Ho ok, Alex Koto v, Jeffrey Lewis, Dino
Oliva, Tim Sheard, Ira Smith, and Lisa Walton. A
software engineering experiment in software com-
p onen t generation. In 18th International Confer-
ence in Software Engine ering, March1996.
[19] John Launchbury and Amr Sabry. Monadic state:
Axiomatization and type safety. In Pr o c e e d-
ings of the Symp osium on Partial Evaluation and
Semantics-Base d Pr o gr am Manipulation, Amsterdam, June 1997.
[20] Mark Leone and Peter Lee. Deferred compila-
tion: The automation of run-time code generation.
Technical Rep ort CMU-CS-93-225, Carnegie Mel-
lon University, Dec. 1993.
[21] Michael Lo wry, Andrew Philp ot, Thomas Press-
burger, and Ian Underw o o d. Amphion: Automatic
programming for scientific subroutine libraries.
NASA Science Information Systems Newsletter,
31:22{25, 1994.
[22] Robin Milner. A theory of type polymorphism in
programming. Journal of Computer and System
Sciences, 17:348{375, 1978.
[23] Torben Æ. Mogensen. Efficient self-interpretation
in lambda calculus. Functional Programming,
2(3):345{364, July 1992.
[24] F. Nielson. Correctness of code generation from a
two-level meta-language. In B. Robinet and R. Wil-
helm, editors, Proceedings of the Eur op e an Sym-
p osium on Programming (ESOP 86), v olume 213
of LNCS, pages 30{40, Saarbrücken, FR G, March
1986. Springer.
[25] F. Nielson and H. R. Nielson. Two-L evel Functional Languages. Num ber 34 in Cambridge T racts
in Theoretical Computer Science. Cambridge Uni-
v ersit y Press, 1992.
[26] G. D. Plotkin. Call-by-name, call-by-value- and
the lambda-calculus. Theoretical Computer Sci-
ence, 1:125{159, 1975.
[27] Tim Sheard. A type-directed, on-line partial eval-
uator for a polymorphic language. In Pr o c e e d-
ings of the Symp osium on Partial Evaluation and
Semantics-Base d Pr o gr am Manipulation, Amsterdam, June 1997.
[28] Tim Sheard and Neal Nelson. Type safe abstrac-
tions using program generators. Technical Rep ort
OGI-TR-95-013, Oregon Graduate Institute of Sci-
ence and Technology, 1995.
[29] Tim Sheard and Mark Shields. Dynamic t yping
through staged type inference. In Proceedings of the
Second A CM International Conference on Functional Programming, jun 1997. (submitted).
[30] Brian C. Smith. Reflection and Semantics in a
Procedural Language. PhD thesis, Massachusetts
Institute of Technology, January 1982.
[31] Peter Thiemann. To w ards partial evaluation of full
Scheme. In Gregor Kiczales, editor, Reflection 96,
pages 95{106, San Francisco, CA, USA, April 1996.
[32] W right and Felleisen. A syntactic approach to type
soundness. Information and Computation (for-
merly Information and Contr ol), 115, 1994.
A Term Rewriting: An Extended Example
In this section we provide an extended example which
illustrates multi-stage programming.
Dershowitz [8 ] defines a term-r ewriting system as a
set of directed rules. Eac rule is made of a left-hand
side and a right-hand side. A rule may be applied to a
term t if a subterm s of t matches the left-hand under
some substitution /. A rule is applied by replacing s
with t
, where t
is the result of applying the substitu-
tion / to the right-hand side. We say " t r ewrites (in one
step) to t
", and write t ) t
. The choice of which rule
to apply is made non-deterministically. As an example,
here are the rules for a Monoid [8 ]:
```
r
: x + 0 ! x
r
: 0 + x ! x
r
: x + ( y + z ) ! ( x + y ) + z
```
Variables x, y, and z in the rules can each match any
term. If a variable occurs more than once on the left-
hand side of a rule, all occurrences must match identical
terms. We call this the c omp atibility condition. These
rules allow us to have deriv ations such as:
```
( a + b ) + (0 + ( d + e ))
) by r
; / = [( d + e ) =x ]
( a + b ) + ( d + e )
) by r
; / = [( a + b ) =x; d=y ; e=z ]
(( a + b ) + d ) + e
```
where the subterm being rewritten ( s ) has been under-
lined.
Generally, the rules do not change over the life of
the system. A t the same time, the basic form of the
matching function is a sim ultaneous traversal of a sub-
ject term and the left-hand side of the rule it is being
matched against. This offers an opportunit y for stag-
ing: We can "specialize" matching over the rules in a
first stage, and eliminate the overhead of traversing the
left-hand side of the rules. Not only that, but as w e
will see, we can also remove a significant amoun t of ad-
ministrative computations involved in constructing and
applying the substitution /. One would expect that this
would significantly speed up the rewriting system.
Terms can be implemented using the following MetaML
type:
```sml
datatype 'a T = Const of int
| Var of string
| Op of ('a * string * 'a);
```

The declaration introduces a type constructor T pa-
rameterized by another type, 'a. The constructors of
this type are Const, Var and Op representing one level of
an integer, variable, or infix binary term, respectively.
The following definitions will also be used:
```sml
datatype Term = In of (term T);
datatype 'a Maybe = Nothing of unit | Just of 'a;
type Sub = ((string * term) List) Maybe;
type Rule = (Term * Term);
fun const x = In (Const x);
fun var x = In (Var x);
fun op x = In (Op x);
fun out (In x) = x;
```
where Term ties the recursive knot in T to repre-
sen t terms, and Sub is the type of substitutions, resp ec-
tiv ely. The Maybe type provides a mechanism to write
functions that can fail to return a meaningful value b y
returning Nothing () instead. Since pattern matching
may fail the substitution type is a Maybe type. We represen t rules as an ordered pair of terms. Thus, r
would
be (op(var "x","+",int "0"),var "x"). The func-
tion out : Term -> Term T removes a term from the
recursive type to the 1 level type.
To simplify, we fo cus on match, a function that matches
a rule with the whole subject term, that is, the special
case when s = t. We assume that a separate help er
function applies match to all subterms of the subject
term.
Now, let us consider what the result of specializing
match over a rule should look like. If we take r
: x +
0 ! x as an example, then an good result should have
a form close to:
```sml
fun rewriteR1 term =
case (out term) of
Op (t1,s,t2) =>
if streq(s,"+")
then (case (out t2) of
Const n => if n=0 then t1 else term
| /_ => term)
else term
| /_ => term;
```
Here there is no interpretive overhead of traversing the
rule, and the substitution operation has also been com-
puted in the first stage. In the rest of this section,
we will see how far towards this goal we can go using
MetaML.
A.1 An Implementation of match
Figure 3 presents the complete code for match, together
with a staged version. Note that if we erase the annota-
tions from the staged version, we get the source version
back. The source match function takes a pattern term
pat, a substitution msigma, a term term, and returns a
substitution. Recall that a substitution is a ma ybe type
and may be Nothing().
Hence, the type of the match function is / ! / !
/ ! /, where / / Term, and / / Sub.
If match is passed an in v alid substitution Nothing ()
the outer case -statement propagates the failure. Other-
wise, if the pattern term is a variable, the substitution is
extended appropriately after checking the compatibility
condition. Similarly, if the pattern term is an operator,
it must be check ed that the subject term is also an op-
erator with the same operation, and then the right- and
left-hand-sides of the pattern and the subject term are
recursively matched, extending the substitution. If the
pattern term is an integer, then the subject term must
also be an integer with the same value. In this case
the original substitution is returned. In all other cases,
match returns Nothing (), indicating that match has
failed.
The staged match function has type / ! < / ; 'a > ! <
/ ; 'a > ! < / ; 'a >. The type indicates that the pat-
tern term is insp ected only in the first stage, and the
result is a specialized function that can be run in a fu-
ture stage. We can also define and annotate rewrite
using the help er function wrapper as follows:
```sml
(* wrapper : Rule -> <Term> -> <Term> *)
fun wrapper (lhs,rhs) term =
let val ms = match lhs <Just []> term
in
< case (~ms) of
Nothing () => ~term
| Just (sigma) =>
subst sigma rhs > end ;
(* rewrite : Rule -> <Term -> Term> *)
fun rewrite rule = <fn x => ~(wrapper rule <x>)>;
```
In Figure 4 the code generated for r
: x + 0 ! x
appears. The traversal of the pattern term has been
performed. Yet, compared with the code we derived
by hand, there are to o many nested case -statements,
and the calls to subst and compatible have not been
performed.
Careful insp ection shows that it should, in fact, be
possible to reduce the nested case -statements by meaning-
preserving transformations. If the outer case -statements
could be "pushed" through the inner ones, then w e
would be able to simplify all the values at the lea v es
of the inner if -statements. In particular, in every case
where we return Nothing (), the unchanged term t1
would be returned, and where Just ( / ) is returned
then the substitution subst / could be performed on
rhs.
Giv en that we were able to write the function rewriteR1
by hand, it should be clear that values of Maybe -type
need not appear in the generated code. Unfortunately,
this cannot be ac hiev ed by using only the staging annotations on the current program.
In particular, the test of the compatibility condition
in match cannot be performed at generation time since
the subject term is unknown. A t the same time, this call
determines whether Nothing or Just is returned. This
implies match must return a value of type < Maybe
al pha; 'a >. This means the generated code will con-
tain values of Maybe type.
Similarly, threading msigma through the recursive
calls to match stops us from being able to reduce the
calls to compatible and subst at generation time: The
result of both of these functions dep ends on the sub-
stitution list, but because we are forced to annotate
msigma to have type: < ((string * Term)List)Maybe ; 'a >
and not
((string * < Term ; 'a > )List)Maybe, these two func-
tions cannot "access" the list at generation time.

```sml
(* Source match: Term -> Sub -> Term -> Sub *)
fun match pat msigma term =
case (msigma) of
Nothing () => Nothing ()
| Just (sigma) =>
(case (out pat) of
Var u =>
if compatible u sigma term
then Just (cons((u,t er m), sig ma) )
else Nothing ()
| Op (t11,s1,t1 2) =>
(case (out term) of
Op (t21,s2,t2 2) =>
(if streq(s2,( s1))
then (match t11
(match t12 msigma t22)
t21)
else Nothing ())
| /_ => Nothing ())
| Const n =>
(case (out term) of
Const u => if u=n
then msigma
else Nothing ()
| /_ => Nothing ()));
(* Annotated match: Term -> <Sub> -> <Term> -> <Sub> *)
fun match pat msigma term =
<case ~msigma of
Nothing () => Nothing ()
| Just (sigma) =>
~(case (out pat) of
Var u =>
<if compatible u sigma ~term
then Just (cons((u, ~te rm),s igm a))
else Nothing ()>
| Op (t11,s1,t12 ) =>
<case (out ~term) of
Op (t21,s2,t2 2) =>
(if streq(s2, ~(lift s1))
then ~(match t11
(match t12 msigma <t22>)
<t21>)
else Nothing ())
| /_ => Nothing ()>
| Const n =>
<case (out ~term) of
Const u => if u= ~(lift n)
then ~msigma
else Nothing ()
| /_ => Nothing ()>)>;
```
Figure 3: Normal and Annotated versions of the function match.
```sml
<(fn t1 =>
(case (case %out t1 of
Op(tl,op1,tr ) =>
if %streq (op1,"+")
then (case (case %out tr of
Const n =>
if %= (n,0) then Just(nil) else Nothing ()
| Var s => Nothing ()
| Op s => Nothing ()) of
Nothing () => Nothing ()
| Just s => if %compatib le "x" s tl then Just (%cons (("x",tl), s)) else Nothing ())
else Nothing ()
| Const n => Nothing ()
| Var s => Nothing ()) of
Nothing () => t1
| Just s => %subst s In Var "x"))>
```
Figure 4: Code generated from rule r
= x + 0 ! x by function match.
That our first attempt at staging our example w as
only partly successful, should not be to o surprising.
Users of partial evaluation systems restructure their
programs to help BTA succeed all the time. Just be-
cause binding-time annotations are placed manually shouldn't
exempt us from this requirement. Because we can touc h,
see, and experiment with both the explicit annotations
and the code returned, it helps us understand and rea-
son about what is going on. Using the type system
to filter out ob viously incorrectly phased programs w as
also extremely useful. The strength of MetaML is the
mental model it provides to reason about what is going
on.
A.2 Continuation-Passing Style
Our solution needs to propagate the context (perform-
ing a substitution over the right-hand side of the rule)
into the lea v es of the nested case expressions. This
suggests rewriting the source program in continuation-
passing style (CPS). This has been found to be quite
useful in partial evaluation systems [1 ].
Figure 5 shows both a source version of match using
an explicit continuation and an annotated two stage v er-
sion of the same function. The function takes a pattern
pat, a continuation k, a substitution msigma, and a term
term. This function actually has a rather polymorphic
type since nothing constrains the value returned by the
continuation k. In the figure we have constrained the
continuation to have type substitution to term. The
continuation should apply the substitution to the right-
hand side of the rule, or return the term unchanged if
the substitution is a failure. Thus the wrapp er function
could be written:
```sml
fun wrapper (lhs,rhs) term =
match lhs
(fn Nothing () => term | Just s => subst rhs s)
```

```sml
(* Source *)
type Cont = Sub -> Term
(* match : Term -> Cont -> Sub -> Term -> Term *)
fun match pat k msigma term =
case (msigma) of
Nothing () => k (Nothing() )
| Just (sigma) =>
(case (out pat) of
Var u =>
if compatible u sigma term
then k (Just (cons((u, ter m), sig ma) ))
else k (Nothing ())
| Op (t11,s1,t1 2) =>
(case (out term) of
Op (t21,s2,t2 2) =>
(if streq(s2,s1 )
then (match t11
(fn s => match t12 k s t22)
msigma
t21)
else k (Nothing ()))
| /_ => k(Nothing ()))
| Const n =>
(case (out term) of
Const u => if u=n
then k msigma
else k (Nothing ())
| /_ => k(Nothing ())));
(* Annotated *)
type Sub' = ((string * <Term>) List) Maybe;
type Cont' = Sub' -> <Term>
(* match : Term -> Cont' -> Sub' -> <Term> -> <Term> *)
fun match pat k msigma term =
case (msigma) of
Nothing () => k (Nothing( ))
| Just (sigma) =>
(case (out pat) of
Var u =>
<if ~(compatible' u sigma term)
then ~(k (Just (cons((u,t erm ), sig ma) )))
else ~(k (Nothing ()))>
| Op (t11,s1,t1 2) =>
<case (out ~term) of
Op (t21,s2,t2 2) =>
(if streq(~(lif t s1),s2)
then ~(match t11
(fn s => match t12 k s <t22>)
msigma
<t21>)
else ~(k (Nothing ())))
| /_ => ~(k(Nothin g ()))>
| Const n =>
<case (out ~term) of
Const u => if u= ~(lift n)
then ~(k msigma)
else ~(k (Nothing ()))
| /_ => ~(k(Nothing ()))>);
```
Figure 5: Normal and Annotated versions of the CPS style match.
```sml
(Just [])
term;
```
The annotated version is again remarkably similar
to the original except for the annotations. The only
difference is that we needed to write a staged version of
the compatible function, since in the staged version a
substitution ( Sub' ) maps a string to a piece of code with
type term, rather than a term. We call this function
compatible'. It returns a piece of code with type bool.
```sml
fun compatible ' u sigma term =
case find u sigma of
Nothing() => <true>
| Just w => <termeq ~w ~term>;
```
Finally, the code generator can be constructed b y
supplying a suitable substitution continuation. This
function needs a annotated substitution function which
returns a piece of code with type term rather than a
term, and is given below:
```sml
fun subst' (In t) sig =
case (t) of
Var v =>
(case find v sig of
Nothing /_ => <In (Var ~(lift v))>
| Just w => w)
| Op (t1,s,t2) =>
<In (Op (~(subst' t1 sig),
~(lift s),
~(subst' t2 sig))) >
| Const i => <In (Const ~(lift i))>;
fun wrapper (lhs,rhs) term =
match lhs
(fn Nothing () => term | Just s => subst' rhs s)
(Just [])
term;
```
When this function is used to generate code for the
rule r
= x + 0 ! x the following is generated:
```sml
<fn t =>
(case %out t of
Op(tl,s,t r) =>
if %streq ("+",s)
then (case %out tr of
Const n => if %= (n,0) then tl else t
| Var s => t
| Op z => t)
else t
| Const n => t
| Var z => t)>
```
In addition to being compact and free of reducible
nested case -statements or calls to subst or compatible,
this output is virtually identical to the idealized code
we presented for rewriteR1. We have observed that
the code generated for a variety of other rules is equally
as compact.

