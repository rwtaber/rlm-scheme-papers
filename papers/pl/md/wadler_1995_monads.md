# **Monads for functional programming**

Philip Wadler, University of Glasgow _⋆_


Department of Computing Science, University of Glasgow, G12 8QQ, Scotland
( `wadler@dcs.glasgow.ac.uk` )


**Abstract.** The use of monads to structure functional programs is described. Monads provide a convenient framework for simulating effects
found in other languages, such as global state, exception handling, output, or non-determinism. Three case studies are looked at in detail: how
monads ease the modification of a simple evaluator; how monads act as
the basis of a datatype of arrays subject to in-place update; and how
monads can be used to build parsers.


## 1 Introduction


Shall I be pure or impure?
The functional programming community divides into two camps. _Pure_ languages, such as Miranda _[0]_ and Haskell, are lambda calculus pure and simple.
_Impure_ languages, such as Scheme and Standard ML, augment lambda calculus
with a number of possible _effects_, such as assignment, exceptions, or continuations. Pure languages are easier to reason about and may benefit from lazy
evaluation, while impure languages offer efficiency benefits and sometimes make
possible a more compact mode of expression.
Recent advances in theoretical computing science, notably in the areas of type
theory and category theory, have suggested new approaches that may integrate
the benefits of the pure and impure schools. These notes describe one, the use
of _monads_ to integrate impure effects into pure functional languages.
The concept of a monad, which arises from category theory, has been applied
by Moggi to structure the denotational semantics of programming languages [13,
14]. The same technique can be applied to structure functional programs [21,
23].
The applications of monads will be illustrated with three case studies. Section 2 introduces monads by showing how they can be used to structure a simple
evaluator so that it is easy to modify. Section 3 describes the laws satisfied by


_⋆_ Appears in: J. Jeuring and E. Meijer, editors, _Advanced Functional Programming_,
Proceedings of the B˚astad Spring School, May 1995, Springer Verlag Lecture Notes
in Computer Science 925. A previous version of this note appeared in: M. Broy,
editor, _Program Design Calculi_, Proceedings of the Marktoberdorf Summer School,
30 July–8 August 1992. Some errata fixed August 2001; thanks to Dan Friedman for
pointing these out.
_0_ Miranda is a trademark of Research Software Limited.


monads. Section 4 shows how monads provide a new solution to the old problem of providing updatable state in pure functional languages. Section 5 applies
monads to the problem of building recursive descent parsers; this is of interest in
its own right, and because it provides a paradigm for sequencing and alternation,
two of the central concepts of computing.
It is doubtful that the structuring methods presented here would have been
discovered without the insight afforded by category theory. But once discovered they are easily expressed without any reference to things categorical. No
knowledge of category theory is required to read these notes.
The examples will be given in Haskell, but no knowledge of that is required
either. What is required is a passing familiarity with the basics of pure and impure functional programming; for general background see [3, 12]. The languages
refered to are Haskell [4], Miranda [20], Standard ML [11], and Scheme [17].


## 2 Evaluating monads


Pure functional languages have this advantage: all flow of data is made explicit.
And this disadvantage: sometimes it is painfully explicit.
A program in a pure functional language is written as a set of equations.
Explicit data flow ensures that the value of an expression depends only on its
free variables. Hence substitution of equals for equals is always valid, making
such programs especially easy to reason about. Explicit data flow also ensures
that the order of computation is irrelevant, making such programs susceptible
to lazy evaluation.
It is with regard to modularity that explicit data flow becomes both a blessing
and a curse. On the one hand, it is the ultimate in modularity. All data in
and all data out are rendered manifest and accessible, providing a maximum of
flexibility. On the other hand, it is the nadir of modularity. The essence of an
algorithm can become buried under the plumbing required to carry data from
its point of creation to its point of use.
Say I write an evaluator in a pure functional language.


**–** To add error handling to it, I need to modify each recursive call to check
for and handle errors appropriately. Had I used an impure language with
exceptions, no such restructuring would be needed.

**–** To add a count of operations performed to it, I need to modify each recursive
call to pass around such counts appropriately. Had I used an impure language
with a global variable that could be incremented, no such restructuring would
be needed.

**–** To add an execution trace to it, I need to modify each recursive call to
pass around such traces appropriately. Had I used an impure language that
performed output as a side effect, no such restructuring would be needed.


Or I could use a _monad_ .
These notes show how to use monads to structure an evaluator so that the
changes mentioned above are simple to make. In each case, all that is required
is to redefine the monad and to make a few local changes.


This programming style regains some of the flexibility provided by various
features of impure languages. It also may apply when there is no corresponding
impure feature. It does not eliminate the tension between the flexibility afforded
by explicit data and the brevity afforded by implicit plumbing; but it does ameliorate it to some extent.
The technique applies not just to evaluators, but to a wide range of functional
programs. For a number of years, Glasgow has been involved in constructing a
compiler for the functional language Haskell. The compiler is itself written in
Haskell, and uses the structuring technique described here. Though this paper
describes the use of monads in a program tens of lines long, we have experience
of using them in a program three orders of magnitude larger.
We begin with the basic evaluator for simple terms, then consider variations
that mimic exceptions, state, and output. We analyse these for commonalities,
and abstract from these the concept of a monad. We then show how each of the
variations fits into the monadic framework.


### 2.1 Variation zero: The basic evaluator


The evaluator acts on terms, which for purposes of illustration have been taken
to be excessively simple.


```haskell
data Term = Con Int | Div Term Term
```

A term is either a constant `Con a`, where `a` is an integer, or a quotient, `Div t u`,
where `t` and `u` are terms.
The basic evaluator is simplicity itself.

```haskell
eval :: Term → Int
eval (Con a) = a
eval (Div t u) = eval t ÷ eval u
```

The function `eval` takes a term to an integer. If the term is a constant, the
constant is returned. If the term is a quotient, its subterms are evaluated and
the quotient computed. We use '÷' to denote integer division.
The following will provide running examples.

```haskell
answer, error :: Term
answer = (Div (Div (Con 1972) (Con 2)) (Con 23))
error = (Div (Con 1) (Con 0))
```


Computing _eval answer_ yields the value of (( _1972 ÷ 2_ ) _÷ 23_ ), which is _42_ . The
basic evaluator does not incorporate error handling, so the result of _eval error_
is undefined.


### 2.2 Variation one: Exceptions


Say it is desired to add error checking, so that the second example above returns
a sensible error message. In an impure language, this is easily achieved with the
use of exceptions.


In a pure language, exception handling may be mimicked by introducing a
type to represent computations that may raise an exception.


```haskell
data M a = Raise Exception | Return a
type Exception = String
```

A value of type `M a` either has the form `Raise e`, where `e` is an exception, or
`Return a`, where `a` is a value of type `a`. By convention, `a` will be used both as a
type variable, as in `M a`, and as a variable ranging over values of that type, as
in `Return a`.
(A word on the difference between 'data' and 'type' declarations. A 'data'
declaration introduces a new data type, in this case `M`, and new constructors for
values of that type, in this case `Raise` and `Return`. A 'type' declaration introduces
a new name for an existing type, in this case `Exception` becomes another name
for `String`.)
It is straightforward, but tedious, to adapt the evaluator to this representation.

```haskell
eval :: Term → M Int
eval (Con a) = Return a
eval (Div t u) = case eval t of
    Raise e → Raise e
    Return a →
      case eval u of
        Raise e → Raise e
        Return b →
          if b == 0
          then Raise "divide by zero"
          else Return (a ÷ b)
```


At each call of the evaluator, the form of the result must be checked: if an
exception was raised it is re-raised, and if a value was returned it is processed.
Applying the new evaluator to _answer_ yields ( _Return 42_ ), while applying it to
```
error yields ( Raise “divide by zero” ).
```
### 2.3 Variation two: State


Forgetting errors for the moment, say it is desired to count the number of divisions performed during evaluation. In an impure language, this is easily achieved
by the use of state. Set a given variable to zero initially, and increment it by one
each time a division occurs.
In a pure language, state may be mimicked by introducing a type to represent
computations that act on state.


```haskell
type M a = State → (a, State)
type State = Int
```

Now a value of type `M a` is a function that accepts the initial state, and returns
the computed value paired with the final state.

Again, it is straightforward but tedious to adapt the evaluator to this representation.

```haskell
eval :: Term → M Int
eval (Con a) x = (a, x)
eval (Div t u) x = let (a, y) = eval t x in
                   let (b, z) = eval u y in
                   (a ÷ b, z + 1)
```


At each call of the evaluator, the old state must be passed in, and the new state
extracted from the result and passed on appropriately. Computing _eval answer 0_
yields ( _42_ _, 2_ ), so with initial state _0_ the answer is _42_ and the final state is _2_,
indicating that two divisions were performed.


### 2.4 Variation three: Output


Finally, say it is desired to display a trace of execution. In an impure language,
this is easily done by inserting output commands at appropriate points.
In a pure language, output may be mimicked by introducing a type to represent computations that generate output.


```haskell
type M a = (Output, a)
type Output = String
```

Now a value of type `M a` consists of the output generated paired with the value
computed.
Yet again, it is straightforward but tedious to adapt the evaluator to this
representation.

```haskell
eval :: Term → M Int
eval (Con a) = (line (Con a) a, a)
eval (Div t u) = let (x, a) = eval t in
                 let (y, b) = eval u in
                 (x ++ y ++ line (Div t u) (a ÷ b), a ÷ b)

line :: Term → Int → Output
line t a = "eval(" ++ showterm t ++ ") ⇐ " ++ showint a ++ "\n"
```


At each call of the evaluator, the outputs must be collected and assembled to
form the output of the enclosing call. The function _line_ generates one line of the
output. Here _showterm_ and _showint_ convert terms and integers to strings, ++
concatenates strings, and “ _←_ ” represents the string consisting of a newline.
Computing _eval answer_ returns the pair ( _x_ _, 42_ ), where _x_ is the string


```
eval ( Con 1972 ) ⇐ 1972
eval ( Con 2 ) ⇐ 2
eval ( Div ( Con 1972 ) ( Con 2 )) ⇐ 986
eval ( Con 23 ) ⇐ 23
eval ( Div ( Div ( Con 1972 ) ( Con 2 )) ( Con 23 ))) ⇐ 42
```
which represents a trace of the computation.
From the discussion so far, it may appear that programs in impure languages
are easier to modify than those in pure languages. But sometimes the reverse
is true. Say that it was desired to modify the previous program to display the
execution trace in the reverse order:


```
eval ( Div ( Div ( Con 1972 ) ( Con 2 )) ( Con 23 ))) ⇐ 42
eval ( Con 23 ) ⇐ 23
eval ( Div ( Con 1972 ) ( Con 2 )) ⇐ 986
eval ( Con 2 ) ⇐ 2
eval ( Con 1972 ) ⇐ 1972
```
This is simplicity itself to achieve with the pure program: just replace the term


```
x ++ y ++ line ( Div t u ) ( a ÷ b )
```
with the term
```
line ( Div t u ) ( a ÷ b ) ++ y ++ x .
```
It is not so easy to modify the impure program to achieve this effect. The problem
is that output occurs as a side-effect of computation, but one now desires to
display the result of computing a term _before_ displaying the output generated
by that computation. This can be achieved in a variety of ways, but all require
substantial modification to the impure program.


### 2.5 A monadic evaluator


Each of the variations on the interpreter has a similar structure, which may be
abstracted to yield the notion of a _monad_ .
In each variation, we introduced a type of computations. Respectively, _M_
represented computations that could raise exceptions, act on state, and generate
output. By now the reader will have guessed that _M_ stands for _monad_ .
The original evaluator has the type _Term →_ _Int_, while in each variation its
type took the form _Term →_ _M Int_ . In general, a function of type _a →_ _b_ is
replaced by a function of type _a →_ _M b_ . This can be read as a function that
accepts an argument of type _a_ and returns a result of type _b_, with a possible
additional effect captured by _M_ . This effect may be to act on state, generate
output, raise an exception, or what have you.
What sort of operations are required on the type _M_ ? Examination of the
examples reveals two. First, we need a way to turn a value into the computation
that returns that value and does nothing else.


```haskell
unit :: a → M a
```

Second, we need a way to apply a function of type `a → M b` to a computation of
type `M a`. It is convenient to write these in an order where the argument comes
before the function.

```haskell
(⋆) :: M a → (a → M b) → M b
```


A _monad_ is a triple ( _M, unit, ⋆_ ) consisting of a type constructor _M_ and two
operations of the given polymorphic types. These operations must satisfy three
laws given in Section 3.

We will often write expressions in the form


_m ⋆λa. n_


where _m_ and _n_ are expressions, and _a_ is a variable. The form _λa. n_ is a lambda
expression, with the scope of the bound variable _a_ being the expression _n_ . The
above can be read as follows: perform computation _m_, bind _a_ to the resulting
value, and then perform computation _n_ . Types provide a useful guide. From the
type of ( _⋆_ ), we can see that expression _m_ has type _M a_, variable _a_ has type _a_,
expression _n_ has type _M b_, lambda expression _λa. n_ has type _a →_ _M b_, and the
whole expression has type _M b_ .

The above is analogous to the expression


```
let a = m in n.
```
In an impure language, this has the same reading: perform computation _m_, bind
_a_ to the resulting value, then perform computation _n_ and return its value. Here
the types say nothing to distinguish values from computations: expression _m_ has
type _a_, variable _a_ has type _a_, expression _n_ has type _b_, and the whole expression
has type _b_ . The analogy with ‘let’ explains the choice of the order of arguments
to _⋆_ . It is convenient for argument _m_ to appear before the function _λa. n_, since
computation _m_ is performed before computation _n_ .

The evaluator is easily rewritten in terms of these abstractions.


```haskell
eval :: Term → M Int
eval (Con a) = unit a
eval (Div t u) = eval t ⋆ λa. eval u ⋆ λb. unit (a ÷ b)
```

A word on precedence: lambda abstraction binds least tightly and application
binds most tightly, so the last equation is equivalent to the following.

```haskell
eval (Div t u) = ((eval t) ⋆ (λa. ((eval u) ⋆ (λb. (unit (a ÷ b))))))
```


The type _Term →_ _M Int_ indicates that the evaluator takes a term and performs a
computation yielding an integer. To compute ( _Con a_ ), just return _a_ . To compute
```
( Div t u ), first compute t, bind a to the result, then compute u, bind b to the
```
result, and then return _a ÷ b_ .

The new evaluator is a little more complex than the original basic evaluator,
but it is much more flexible. Each of the variations given above may be achieved
by simply changing the definitions of _M_, _unit_, and _⋆_, and by making one or two
local modifications. It is no longer necessary to re-write the entire evaluator to
achieve these simple changes.


### 2.6 Variation zero, revisited: The basic evaluator


In the simplest monad, a computation is no different from a value.

```haskell
type M a = a

unit :: a → I a
unit a = a

(⋆) :: M a → (a → M b) → M b
a ⋆ k = k a
```


This is called the _identity_ monad: _M_ is the identity function on types, _unit_ is
the identity function, and _⋆_ is just application.
Taking _M_, _unit_, and _⋆_ as above in the monadic evaluator of Section 2.5 and
simplifying yields the basic evaluator of Section 2.1


### 2.7 Variation one, revisited: Exceptions


In the exception monad, a computation may either raise an exception or return
a value.

```haskell
data M a = Raise Exception | Return a
type Exception = String

unit :: a → M a
unit a = Return a

(⋆) :: M a → (a → M b) → M b
m ⋆ k = case m of
    Raise e → Raise e
    Return a → k a

raise :: Exception → M a
raise e = Raise e
```


The call _unit a_ simply returns the value _a_ . The call _m ⋆_ _k_ examines the result
of the computation _m_ : if it is an exception it is re-raised, otherwise the function
_k_ is applied to the value returned. Just as _⋆_ in the identity monad is function
application, _⋆_ in the exception monad may be considered as a form of _strict_
function application. Finally, the call _raise e_ raises the exception _e_ .
To add error handling to the monadic evaluator, take the monad as above.
Then just replace _unit_ ( _a ÷ b_ ) by


```haskell
if b == 0
then raise "divide by zero"
else unit (a ÷ b)
```


This is commensurate with change required in an impure language.
As one might expect, this evaluator is equivalent to the evaluator with exceptions of Section 2.2. In particular, unfolding the definitions of _unit_ and _⋆_ in
this section and simplifying yields the evaluator of that section.


### 2.8 Variation two, revisited: State


In the state monad, a computation accepts an initial state and returns a value
paired with the final state.


```haskell
type M a = State → (a, State)
type State = Int

unit :: a → M a
unit a = λx. (a, x)

(⋆) :: M a → (a → M b) → M b
m ⋆ k = λx. let (a, y) = m x in
             let (b, z) = k a y in
             (b, z)

tick :: M ()
tick = λx. ((), x + 1)
```


The call _unit a_ returns the computation that accept initial state _x_ and returns
value _a_ and final state _x_ ; that is, it returns _a_ and leaves the state unchanged.
The call _m ⋆_ _k_ performs computation _m_ in the initial state _x_, yielding value _a_
and intermediate state _y_ ; then performs computation _k a_ in state _y_, yielding
value _b_ and final state _z_ . The call _tick_ increments the state, and returns the
empty value (), whose type is also written ().


In an impure language, an operation like _tick_ would be represented by a
function of type () _→_ (). The spurious argument () is required to delay the effect
until the function is applied, and since the output type is () one may guess that
the function’s purpose lies in a side effect. In contrast, here _tick_ has type _M_ ():
no spurious argument is needed, and the appearance of _M_ explicitly indicates
what sort of effect may occur.


To add execution counts to the monadic evaluator, take the monad as above.
Then just replace _unit_ ( _a ÷ b_ ) by


```haskell
tick ⋆ λ(). unit (a ÷ b)
```


(Here _λ_ ~~_._~~ _e_ is equivalent to _λx_ _. e_ where _x_ :: () is some fresh variable that does not
appear in _e_ ; it indicates that the value bound by the lambda expression must be
().) Again, this is commensurate with change required in an impure language.
Simplifying yields the evaluator with state of Section 2.3.


### 2.9 Variation three, revisited: Output


In the output monad, a computation consists of the output generated paired
with the value returned.


```haskell
type M a = (Output, a)
type Output = String

unit :: a → M a
unit a = ("", a)

(⋆) :: M a → (a → M b) → M b
m ⋆ k = let (x, a) = m in
         let (y, b) = k a in
         (x ++ y, b)

out :: Output → M ()
out x = (x, ())
```


The call _unit a_ returns no output paired with _a_ . The call _m ⋆_ _k_ extracts output
_x_ and value _a_ from computation _m_, then extracts output _y_ and value _b_ from
computation _k a_, and returns the output formed by concatenating _x_ and _y_ paired
with the value _b_ . The call _out x_ returns the computation with output _x_ and
empty value ().
To add execution traces to the monadic evaluator, take the monad as above.
Then in the clause for _Con a_ replace _unit a_ by


```haskell
out (line (Con a) a) ⋆ λ(). unit a
```


and in the clause for _Div t u_ replace _unit_ ( _a ÷ b_ ) by


```haskell
out (line (Div t u) (a ÷ b)) ⋆ λ(). unit (a ÷ b)
```


Yet again, this is commensurate with change required in an impure language.
Simplifying yields the evaluator with output of Section 2.4.
To get the output in the reverse order, all that is required is to change the
definition of _⋆_, replacing _x_ ++ _y_ by _y_ ++ _x_ . This is commensurate with the change
required in the pure program, and rather simpler than the change required in
an impure program.
You might think that one difference between the pure and impure versions is
that the impure version displays output as it computes, while the pure version
will display nothing until the entire computation completes. In fact, if the pure
language is lazy then output will be displayed in an incremental fashion as the
computation occurs. Furthermore, this will also happen if the order of output is
reversed, which is much more difficult to arrange in an impure language. Indeed,
the easiest way to arrange it may be to simulate lazy evaluation.


## 3 Monad laws


The operations of a monad satisfy three laws.


**–** _Left unit_ . Compute the value _a_, bind _b_ to the result, and compute _n_ . The
result is the same as _n_ with value _a_ substituted for variable _b_ .


```haskell
unit a ⋆ λb. n = n[a/b].
```


**–** _Right unit_ . Compute _m_, bind the result to _a_, and return _a_ . The result is the
same as _m_ .
```haskell
m ⋆ λa. unit a = m.
```


**–** _Associative_ . Compute _m_, bind the result to _a_, compute _n_, bind the result to
_b_, compute _o_ . The order of parentheses in such a computation is irrelevant.


```
m ⋆ ( λa. n ⋆λb. o ) = ( m ⋆λa. n ) ⋆λb. o.
```
The scope of the variable _a_ includes _o_ on the left but excludes _o_ on the right,
so this law is valid only when _a_ does not appear free in _o_ .


A binary operation with left and right unit that is associative is called a _monoid_ .
A monad differs from a monoid in that the right operand involves a binding
operation.
To demonstrate the utility of these laws, we prove that addition is associative.
Consider a variant of the evaluator based on addition rather than division.


```haskell
data Term = Con Int | Add Term Term

eval :: Term → M Int
eval ( Con a ) = unit a
eval ( Add t u ) = eval t ⋆λa. eval u ⋆λb. unit ( a ÷ b )
```
We show that evaluation of


```
Add t ( Add u v ) and Add ( Add t u ) v ,
```
both compute the same result. Simplify the left term:


```
eval ( Add t ( Add u v ))
```
= _{_ def’n _eval }_
```
eval t ⋆λa. eval ( Add u v ) ⋆λx . unit ( a + x )
```
= _{_ def’n _eval }_
```
eval t ⋆λa. ( eval u ⋆λb. eval v ⋆λc. unit ( b + c )) ⋆λx . unit ( a + x )
```
= _{_ associative _}_
```
eval t ⋆λa. eval u ⋆λb. eval v ⋆λc. unit ( b + c ) ⋆λx . unit ( a + x )
```
= _{_ left unit _}_
```
eval t ⋆λa. eval u ⋆λb. eval v ⋆λc. unit ( a + ( b + c ))
```
Simplify the right term similarly:


```
eval ( Add ( Add t u ) v )
```
= _{_ as before _}_
```
eval t ⋆λa. eval u ⋆λb. eval v ⋆λc. unit (( a + b ) + c )
```
The result follows by the associativity of addition. This proof is trivial; without
the monad laws, it would be impossible.
The proof works in any monad: exception, state, output. This assumes that
the code is as above: if it is modified then the proof also must be modified. Section 2.3 modified the program by adding calls to _tick_ . In this case, associativity
still holds, as can be demonstrated using the law


```
tick ⋆λ () . m = m ⋆λ () . tick
```
which holds so long at _tick_ is the only action on state within _m_ . Section 2.4
modified the program by adding calls to _line_ . In this case, the addition is no
longer associative, in the sense that changing parentheses will change the trace,
though the computations will still yield the same value.
As another example, note that for each monad we can define the following
operations.
```haskell
map :: ( a → b ) → ( M a → M b )
map f m = m ⋆λa. unit ( f a )

join :: M ( M a ) → M a
join z = z ⋆λm. m
```
The _map_ operation simply applies a function to the result yielded by a computation. To compute _map f m_, first compute _m_, bind _a_ to the result, and then
return _f a_ . The _join_ operation is trickier. Let _z_ be a computation that _itself_
yields a computation. To compute _join z_, first compute _z_, binds _m_ to the result,
and then behaves as computation _m_ . Thus, _join_ flattens a mind-boggling double
layer of computation into a run-of-the-mill single layer of computation. As we
will see in Section 5.1, lists form a monad, and for this monad _map_ applies a
function to each element of a list, and _join_ concatenates a list of lists.
Using _id_ for the identity function ( _id x_ = _x_ ), and ( _·_ ) for function composition
(( _f · g_ ) _x_ = _f_ ( _g x_ )), one can then formulate a number of laws.


```
map id = id
map ( f · g ) = map f · map g

map f · unit = unit · f
map f · join = join · map ( map f )

join · unit = id
join · map unit = id
join · map join = join · join

m ⋆ k = join ( map k m )
```
The proof of each is a simple consequence of the definitions of _map_ and _join_ and
the three monad laws.
Often, monads are defined not in terms of _unit_ and _⋆_, but rather in terms
of _unit_, _join_, and _map_ [10, 13]. The three monad laws are replaced by the first
seven of the eight laws above. If one defines _⋆_ by the eighth law, then the three
monad laws follow. Hence the two definitions are equivalent.


## 4 State


Arrays play a central role in computing because they closely match current
architectures. Programs are littered with array lookups such as _x_ [ _i_ ] and array
updates such as _x_ [ _i_ ] := _v_ . These operations are popular because array lookup is
implemented by a single indexed fetch instruction, and array update by a single
indexed store.
It is easy to add arrays to a functional language, and easy to provide efficient
array lookup. How to provide efficient array update, on the other hand, is a
question with a long history. Monads provide a new answer to this old question.
Another question with a long history is whether it is _desirable_ to base programs on array update. Since so much effort has gone into developing algorithms
and architectures based on arrays, we will sidestep this debate and simply assume
the answer is yes.
There is an important difference between the way monads are used in the
previous section and the way monads are used here. The previous section showed
monads help to use existing language features more effectively; this section shows
how monads can help define new language features. No change to the programming language is required, but the implementation must provide a new abstract
data type, perhaps as part of the standard prelude.
Here monads are used to manipulate state internal to the program, but
the same techniques can be use to manipulate extenal state: to perform input/output, or to communicate with other programming languages. The Glasgow implementation of Haskell uses a design based on monads to provide input/output and interlanguage working with the imperative programming language C [15]. This design has been adopted for version 1.3 of the Haskell standard.


### 4.1 Arrays


Let _Arr_ be the type of arrays taking indexes of type _Ix_ and yielding values of
type _Val_ . The key operations on this type are


```haskell
newarray :: Val → Arr ,
index :: Ix → Arr → Val ,
update :: Ix → Val → Arr → Arr .
```
The call _newarray v_ returns an array with all entries set to _v_ ; the call _index i x_
returns the value at index _i_ in array _x_ ; and the call _update i v x_ returns an array
where index _i_ has value _v_ and the remainder is identical to _x_ . The behaviour of
these operations is specified by the laws


```
index i ( newarray v ) = v ,
index i ( update i v x ) = v ,
index i ( update j v x ) = index i x , if i ̸ = j .
```
In practice, these operations would be more complex; one needs a way to specify
the index bounds, for instance. But the above suffices to explicate the main
points.
The efficient way to implement the update operation is to overwrite the
specified entry of the array, but in a pure functional language this is only safe
if there are no other pointers to the array extant when the update operation is
performed. An array satisfying this property is called _single threaded_, following
Schmidt [18].
Consider building an interpreter for a simple imperative language. The abstract syntax for this language is represented by the following data types.


```haskell
data Term = Var Id | Con Int | Add Term Term
data Comm = Asgn Id Term | Seq Comm Comm | If Term Comm Comm
data Prog = Prog Comm Term
```
Here _Id_ : _baastad_ _.tex_ _, v1_ _.1_ _.1_ _.11996_ _/02_ _/2915_ : _17_ : _01wadlerExp_ is an unspecified type of identifiers. A term is a variable, a constant, or the sum of two terms;
a command is an assignment, a sequence of two commands, or a conditional;
and a program consists of a command followed by a term.
The current state of execution will be modelled by an array where the indexes
are identifiers and the corresponding values are integers.


```haskell
type State = Arr
type Ix = Id
type Val = Int
```
Here is the interpreter.


```haskell
eval :: Term → State → Int
eval ( Var i ) x = index i x
eval ( Con a ) x = a
eval ( Add t u ) x = eval t x + eval u x

exec :: Comm → State → State
exec ( Asgn i t ) x = update i ( eval t x ) x
exec ( Seq c d ) x = exec d ( exec c x )
exec ( If t c d ) x = if eval t x == 0 then exec c x else exec d x

elab :: Prog → Int
elab ( Prog c t ) = eval t ( exec c ( newarray 0 ))
```
This closely resembles a denotational semantics. The evaluator for terms takes a
term and a state and returns an integer. Evaluation of a variable is implemented
by indexing the state. The executor for commands takes a command and the
initial state and returns the final state. Assignment is implemented by updating
the state. The elaborator for programs takes a program and returns an integer.
It executes the command in an initial state where all identifiers map to _0_, then
evaluates the given expression in the resulting state and returns its value.


The state in this interpreter is single threaded: at any moment of execution
there is only one pointer to the state, so it is safe to update the state in place.
In order for this to work, the update operation must evaluate the new value
before placing it in the array. Otherwise, the array may contain a closure that
itself contains a pointer to the array, violating the single threading property. In
semantic terms, one says that _update_ is strict in all three of its arguments.
A number of researchers have proposed analyses that determine whether a
given functional program uses an array in a single threaded manner, with the
intent of incorporating such an analysis into an optimising compiler. Most of
these analyses are based on abstract interpretation [1]. Although there has been
some success in this area, the analyses tend to be so expensive as to be intractable

[2, 7].
Even if such analyses were practicable, their use may be unwise. Optimising
update can affect a program’s time and space usage by an order of magnitude or
more. The programmer must be assured that such an optimisation will occur in
order to know that the program will run adequately fast and within the available
space. It may be better for the programmer to indicate explicitly that an array
should be single threaded, rather than leave it to the vagaries of an optimising
compiler.
Again, a number of researchers have proposed techniques for indicating that
an array is single threaded. Most of these techniques are based on type systems

[6, 19, 22]. This area seems promising, although the complexities of these type
systems remain formidable.
The following section presents another way of indicating explicitly the intention that an array be single threaded. Naturally, it is based on monads. The
advantage of this method is that it works with existing type systems, using only
the idea of an abstract data type.


### 4.2 Array transformers


The monad of array transformers is simply the monad of state transformers,
with the state taken to be an array. The definitions of _M_, _unit_, _⋆_ are as before.


```haskell
type M a = State → ( a, State )
type State = Arr

unit :: a → M a
unit a = λx . ( a, x )

( ⋆ ) :: M a → ( a → M b ) → M b
m ⋆ k = λx . let ( a, y ) = m x in
let ( b, z ) = k a y in
( b, z )
```
Previously, our state was an integer and we had an additional operation _tick_ acting upon the state. Now our state is an array, and we have additional operations


corresponding to array creation, indexing, and update.


```haskell
block :: Val → M a → a
block v m = let ( a, x ) = m ( newarray v ) in a

fetch :: Ix → M Val
fetch i = λx . ( index i x , x )

assign :: Ix → Val → M ()
assign i v = λx . (() , update i v x )
```
The call _block v m_ creates a new array with all locations initialised to _v_, applies
monad _m_ to this initial state to yield value _a_ and final state _x_, deallocates the
array, and returns _a_ . The call _fetch i_ returns the value at index _i_ in the current
state, and leaves the state unchanged. The call _assign i v_ returns the empty value
(), and updates the state so that index _i_ contains value _v_ .


A little thought shows that these operations are indeed single threaded. The
only operation that could duplicate the array is _fetch_, but this may be implemented as follows: first fetch the entry at the given index in the array, and then
return the pair consisting of this value and the pointer to the array. In semantic
terms, _fetch_ is strict in the array and the index, but not in the value located
at the index, and _assign_ is strict in the array and the index, but not the value
assigned.


(This differs from the previous section, where in order for the interpreter to
be single threaded it was necessary for _update_ to be strict in the given value. In
this section, as we shall see, this strictness is removed but a spurious sequencing is introduced for evaluation of terms. In the following section, the spurious
sequencing is removed, but the strictness will be reintroduced.)


We may now make _M_ into an _abstract data type_ supporting the five operations
_unit_, _⋆_, _block_, _fetch_, and _assign_ . The operation _block_ plays a central role, as it is
the only one that does not have _M_ in its result type. Without _block_ there would
be no way to write a program using _M_ that did not have _M_ in its output type.


Making _M_ into an abstract data type guarantees that single threading is
preserved, and hence it is safe to implement assignment with an in-place update.
The use of data abstraction is essential for this purpose. Otherwise, one could
write programs such as


```
λx . ( assign i v x , assign i w x )
```
that violate the single threading property.


The interpreter may now be rewritten as follows.


```haskell
eval :: Term → M Int
eval ( Var i ) = fetch i
eval ( Con a ) = unit a
eval ( Add t u ) = eval t ⋆λa. eval u ⋆λb. unit ( a + b )

exec :: Comm → M ()
exec ( Asgn i t ) = eval t ⋆λa. assign i a
exec ( Seq c d ) = exec c ⋆λ () . exec d ⋆λ () . unit ()
exec ( If t c d ) = eval t ⋆λa.
if a == 0 then exec c else exec d

elab :: Prog → Int
elab ( Prog c t ) = block 0 ( exec c ⋆λ () . eval t ⋆λa. unit a )
```
The types show that evaluation of a term returns an integer and may access or
modify the state, and that execution of a term returns nothing and may access
or modify the state. In fact, evaluation only accesses the state and never alters
it — we will consider shortly a more refined system that allows us to indicate
this.
The abstract data type for _M_ guarantees that it is safe to perform updates
in place – no special analysis technique is required. It is easy to see how the
monad interpreter can be derived from the original, and (using the definitions
given earlier) the proof of their equivalence is straightforward.
The rewritten interpreter is slightly longer than the previous version, but
perhaps slightly easier to read. For instance, execution of ( _Seq c d_ ) can be read:
compute the execution of _c_, then compute the execution of _d_, then return nothing. Compare this with the previous version, which has the unnerving property
that _exec d_ appears to the left of _exec c_ .
One drawback of this program is that it introduces too much sequencing.
Evaluation of ( _Add t u_ ) can be read: compute the evaluation of _t_, bind _a_ to the
result, then compute the evaluation of _u_, bind _b_ to the result, then return _a_ + _b_ .
This is unfortunate, in that it imposes a spurious ordering on the evaluation of _t_
and _u_ that was not present in the original program. The order does not matter
because although _eval_ depends on the state, it does not change it. To remedy
this we will augment the monad of state transformers _M_ with a second monad
_M_ _[′]_ of state readers.


### 4.3 Array readers


Recall that the monad of array transformers takes an initial array and returns
a value and a final array.


```haskell
type M a = State → ( a, State )
type State = Arr
```
The corresponding monad of array readers takes an array and returns a value.
No array is returned because it is assumed identical to the original array.


```haskell
type M [′] a = State → a

unit [′] :: a → M [′] a
unit [′] a = λx . a
```
( _⋆_ _[′]_ ) :: _M_ _[′]_ _a →_ ( _a →_ _M_ _[′]_ _b_ ) _→_ _M_ _[′]_ _b_
```haskell
m ⋆ [′] k = λx . let a = m x in k a x

fetch [′] :: Ix → M [′] Val
fetch [′] i = λx . index i x
```
The call _unit_ _[′]_ _a_ ignores the given state _x_ and returns _a_ . The call _m ⋆_ _[′]_ _k_ performs
computation _m_ in the given state _x_, yielding value _a_, then performs computation
_k a_ in the same state _x_ . Thus, _unit_ _[′]_ discards the state and _⋆_ _[′]_ duplicates it. The
call _fetch_ _[′]_ _i_ returns the value in the given state _x_ at index _i_ .
Clearly, computations that only read the state are a subset of the computations that may read and write the state. Hence there should be a way to coerce
a computation in monad _M_ _[′]_ into one in monad _M_ .


```haskell
coerce :: M [′] a → M a
coerce m = λx . let a = m x in ( a, x )
```
The call _coerce m_ performs computation _m_ in the initial state _x_, yielding _a_,
and returns _a_ paired with state _x_ . The function _coerce_ enjoys a number of
mathematical properties to be discussed shortly.
Again, these operations maintain single threading if suitably implemented.
The definitions of _⋆_ _[′]_ and _coerce_ must both be strict in the intermediate value
_a_ . This guarantees that when _coerce m_ is performed in state _x_, the computation
of _m x_ will reduce to a form _a_ that contains no extant pointers to the state _x_
before the pair ( _a, x_ ) is returned. Hence there will be only one pointer extant to
the state whenever it is updated.
A monad is _commutative_ if it satisfies the law


```
m ⋆λa. n ⋆λb. o = n ⋆λb. m ⋆λa. o.
```
The scope of _a_ includes _n_ on the right and not on the left, so this law is valid
only when _a_ does not appear free in _n_ . Similarly, _b_ must not appear free in _m_ .
In a commutative monad the order of computation does not matter.
The state reader monad is commutative, while the state transfomer monad
is not. So no spurious order is imposed on computations in the state reader
monad. In particular, the call _m ⋆_ _[′]_ _k_ may safely be implemented so that _m_ and
_k a_ are computed in parallel. However, the final result must still be strict in
_a_ . For instance, with the annotations used in the GRIP processor, _⋆_ _[′]_ could be
defined as follows.


```
m ⋆ [′] k = λx . let a = m x in
let b = k a x in
par a ( par b ( seq a b ))
```
The two calls to _par_ spark parallel computations of _a_ and _b_, and the call to _seq_
waits for _a_ to reduce to a non-bottom value before returning _b_ .
These operations may be packaged into two abstract data types, _M_ and _M_ _[′]_,
supporting the eight operations _unit_, _⋆_, _unit_ _[′]_, _⋆_ _[′]_, _block_, _assign_, _fetch_ _[′]_, and _coerce_ .
The abstraction guarantees single threading, so _assign_ may be implemented by
an in-place update.
The interpreter may be rewritten again.


```haskell
eval :: Term → M [′] Int
eval ( Var i ) = fetch [′] i
eval ( Con a ) = unit [′] a
eval ( Add t u ) = eval t ⋆ [′] λa. eval u ⋆ [′] λb. unit [′] ( a + b )

exec :: Comm → M ()
exec ( Asgn i t ) = coerce ( eval t ) ⋆λa. assign i a
exec ( Seq c d ) = exec c ⋆λ () . exec d ⋆λ () . unit ()
exec ( If t c d ) = coerce ( eval t ) ⋆λa.
if a == 0 then exec c else exec d

elab :: Prog → Int
elab ( Prog c t ) = block 0 ( exec c ⋆λ () . coerce ( eval t ) ⋆λa. unit a )
```
This differs from the previous version in that _eval_ is written in terms of _M_ _[′]_

rather than _M_, and calls to _coerce_ surround the calls of _eval_ in the other two
functions. The new types make it clear that _eval_ depends upon the state but
does not alter it, while _exec_ may both depend upon and alter the state.
The excessive sequencing of the previous version has been eliminated. In the
evaluation of ( _Add t u_ ) the two subexpressions may be evaluated in either order
or concurrently.
A _monad morphism_ from a monad _M_ _[′]_ to a monad _M_ is a function _h_ ::
_M_ _[′]_ _a →_ _M a_ that preserves the monad structure:


```
h ( unit [′] a ) = unit a,
h ( m ⋆ [′] λa. n ) = ( h m ) ⋆λa. ( h n ) .
```
It often happens that one wishes to use a combination of monads to achieve a
purpose, and monad morphisms play the key role of converting from one monad
to another [9].
In particular, _coerce_ is a monad morphism, and it follows immediately from
this that the two versions of the interpreter are equivalent.


### 4.4 Conclusion


How a functional language may provide in-place array update is an old problem.
This section has presented a new solution, consisting of two abstract data types
with eight operations between them. No change to the programming language
is required, other than to provide an implementation of these types, perhaps as
part of the standard prelude. The discovery of such a simple solution comes as


a surpise, considering the plethora of more elaborate solutions that have been
proposed.
A different way of expressing the same solution, based on continuation passing
style, has subsequently been proposed by Hudak [8]. But Hudak’s solution was
inspired by the monad solution, and the monad solution still appears to have
some small advantages [15].
Why was this solution not discovered twenty years ago? One possible reason is
that the data types involve higher-order functions in an essential way. The usual
axiomatisation of arrays involves only first-order functions, and so perhaps it did
not occur to anyone to search for an abstract data type based on higher-order
functions. That monads led to the discovery of the solution must count as a
point in their favour.


## 5 Parsers


Parsers are the great success story of theoretical computing. The BNF formalism
provides a concise and precise way to describe the syntax of a programming
language. Mathematical tests can determine if a BNF grammar is ambiguous or
vacuous. Transformations can produce an equivalent grammar that is easier to
parse. Compiler-compilers can turn a high-level specification of a grammar into
an efficient program.
This section shows how monads provide a simple framework for constructing
recursive descent parsers. This is of interest in its own right, and also because
the basic structures of parsing – sequencing and alternation – are fundamental
to all of computing. It also provides a demonstration of how monads can model
backtracking (or angelic non-determinism).


### 5.1 Lists


Our representation of parsers depends upon lists. Lists are ubiquitous in functional programming, and it is surprising that we have managed to get by so
far while barely mentioning them. Actually, they have appeared in disguise, as
strings are simply lists of characters.
We review some notation. We write [ _a_ ] for the type of a list with elements
all of type _a_, and : for ‘cons’. Thus [ _1_ _, 2_ _, 3_ ] = _1_ : _2_ : _3_ : [ ], and both have type

[ _Int_ ]. Strings are lists of characters, so _String_ and [ _Char_ ] are equivalent, and
_“monad”_ is just an abbreviation for [ _‘m’, ‘o’, ‘n’, ‘a’, ‘d’_ ].
It is perhaps not suprising that lists form a monad.


```haskell
unit :: a → [ a ]
unit a = [ a ]

( ⋆ ) :: [ a ] → ( a → [ b ]) → [ b ]
```
[ ] _⋆_ _k_ = [ ]
( _a_ : _x_ ) _⋆_ _k_ = _k a_ ++ ( _x ⋆_ _k_ )


The call _unit a_ simply forms the unit list containing _a_ . The call _m ⋆_ _k_ applies _k_
to each element of the list _m_, and appends together the resulting lists.
If monads encapsulate effects and lists form a monad, do lists correspond to
some effect? Indeed they do, and the effect they correspond to is choice. One
can think of a computation of type [ _a_ ] as offering a choice of values, one for each
element of the list. The monadic equivalent of a function of type _a →_ _b_ is a
function of type _a →_ [ _b_ ]. This offers a choice of results for each argument, and
hence corresponds to a relation. The operation _unit_ corresponds to the identity
relation, which associates each argument only with itself. If _k_ :: _a →_ [ _b_ ] and
_h_ :: _b →_ [ _c_ ], then
```haskell
λa. k a ⋆λb. h b :: a → [ c ]
```
corresponds to the relational composition of _k_ and _h_ .
The _list comprehension_ notation provides a convenient way of manipulating
lists. The behaviour is analogous to set comprehensions, except the order is
significant. For example,


[ _sqr a | a ←_ [ _1_ _, 2_ _, 3_ ] ] = [ _1_ _, 4_ _, 9_ ]

[ ( _a, b_ ) _| a ←_ [ _1_ _, 2_ ] _, b ←_ _“list”_ ] = [( _1_ _, ‘l’_ ) _,_ ( _1_ _, ‘i’_ ) _,_ ( _1_ _, ‘s’_ ) _,_ ( _1_ _, ‘t’_ ) _,_
( _2_ _, ‘l’_ ) _,_ ( _2_ _, ‘i’_ ) _,_ ( _2_ _, ‘s’_ ) _,_ ( _2_ _, ‘t’_ )]


The list comprehension notation translates neatly into monad operations.


[ _t | x ←_ _u_ ] = _u ⋆λx_ _. unit t_

[ _t | x ←_ _u, y ←_ _v_ ] = _u ⋆λx_ _. v ⋆λy. unit t_


Here _t_ is an expression, _x_ and _y_ are variables (or more generally patterns), and _u_
and _v_ are expressions that evaluate to lists. Connections between comprehensions
and monads have been described at length elsewhere [21].


### 5.2 Representing parsers


Parsers are represented in a way similar to state transformers.


```haskell
type M a = State → [( a, State )]
type State = String
```
That is, the parser for type _a_ takes a state representing a string to be parsed,
and returns a _list_ of containing the value of type _a_ parsed from the string, and
a state representing the remaining string yet to be parsed. The list represents
all the alternative possible parses of the input state: it will be empty if there is
no parse, have one element if there is one parse, have two elements if there are
two different possible parses, and so on.
Consider a simple parser for arithmetic expressions, which returns a tree of
the type considered previously.


```haskell
data Term = Con Int | Div Term Term
```
Say we have a parser for such terms.


```haskell
term :: M Term
```
Here are some examples of its use.


```
term “23” = [( Con 23 , “ ” )]
term “23 and more” = [( Con 23 , “ and more” )]
```
_term “not a term”_ = [ ]
```
term “ (( 1972 ÷ 2 ) ÷ 23 ) ” = [( Div ( Div ( Con 1972 ) ( Con 2 )) ( Con 23 )) , “ ” )]
```
A parser _m_ is _unambiguous_ if for every input _x_ the list of possible parses _m x_
is either empty or has exactly one item. For instance, _term_ is unambiguous. An
ambiguous parser may return a list with two or more alternative parsings.


### 5.3 Parsing an item


The basic parser returns the first item of the input, and fails if the input is
exhausted.
```haskell
item :: M Char
```
_item_ [ ] = [ ]
_item_ ( _a_ : _x_ ) = [( _a, x_ )]


Here are two examples.


_item “ ”_ = [ ]
```
item “monad” = [( ‘m’, “onad” )]
```
Clearly, _item_ is unambiguous.


### 5.4 Sequencing


To form parsers into a monad, we require operations _unit_ and _⋆_ .


```haskell
unit :: a → M a
unit a x = [( a, x )]

( ⋆ ) :: M a → ( a → M b ) → M b
```
( _m ⋆_ _k_ ) _x_ = [( _b, z_ ) _|_ ( _a, y_ ) _←_ _m x_ _,_ ( _b, z_ ) _←_ _k a y_ ]


The parser _unit a_ accepts input _x_ and yields one parse with value _a_ paired with
remaining input _x_ . The parser _m ⋆_ _k_ takes input _x_ ; parser _m_ is applied to input
_x_ yielding for each parse a value _a_ paired with remaining input _y_ ; then parser
_k a_ is applied to input _y_, yielding for each parse a value _b_ paired with final
remaining output _z_ .
Thus, _unit_ corresponds to the empty parser, which consumes no input, and
_⋆_ corresponds to sequencing of parsers.
Two items may be parsed as follows.


```haskell
twoItems :: M ( Char , Char )
twoItems = item ⋆λa. item ⋆λb. unit ( a, b )
```
Here are two examples.


_twoItems “m”_ = [ ]
```
twoItems “monad” = [(( ‘m’, ‘o’ ) , “nad” )]
```
The parse succeeds only if there are at least two items in the list.
The three monad laws express that the empty parser is an identity for sequencing, and that sequencing is associative.


```
unit a ⋆λb. n = n [ a/b ]
m ⋆λa. unit a = m
m ⋆ ( λa. n ⋆λb. o ) = ( m ⋆λa. n ) ⋆λb. o
```
If _m_ is unambiguous and _k a_ is unambiguous for every _a_, then _m ⋆_ _k_ is also
unambiguous.


### 5.5 Alternation


Parsers may also be combined by alternation.


```haskell
zero :: M a
```
_zero x_ = [ ]


```haskell
( ⊕ ) :: M a → M a → M a
```
( _m ⊕_ _n_ ) _x_ = _m x_ ++ _n x_


The parser _zero_ takes input _x_ and always fails. The parser _m ⊕_ _n_ takes input _x_
and yields all parses of _m_ applied to input _x_ and all parses of _n_ applied to the
same input _x_ .
Here is a parser that parses one or two items from the input.


```haskell
oneOrTwoItems :: M String
oneOrTwoItems = ( item ⋆λa. unit [ a ])
```
_⊕_ ( _item ⋆λa. item ⋆λb. unit_ [ _a, b_ ])


Here are three examples.


_oneOrTwoItems “ ”_ = [ ]
```
oneOrTwoItems “m” = [( “m”, “ ” )]
oneOrTwoItems “monad” = [( “m”, “onad” ) , ( “mo”, “nad” )]
```
The last yields two alternative parses, showing that alternation can yield ambiguous parsers.
The parser that always fails is the identity for alternation, and alternation is
associative.
```
zero ⊕ n = n
m ⊕ zero = m
m ⊕ ( n ⊕ o ) = ( m ⊕ n ) ⊕ o
```
Furthermore, _zero_ is indeed a zero of _⋆_, and _⋆_ distributes through _⊕_ .


```
zero ⋆ k = zero
m ⋆λa. zero = zero
```
( _m ⊕_ _n_ ) _⋆_ _k_ = ( _m ⋆_ _k_ ) _⊕_ ( _n ⋆_ _k_ )


It is _not_ the case that _⋆_ distributes rightward through _⊕_ only because we are
representing alternative parses by an ordered list; if we used an unordered bag,
then _m ⋆λa._ ( _k a ⊕_ _h a_ ) = ( _m ⋆_ _k_ ) _⊕_ ( _m ⋆_ _h_ ) would also hold. An unambiguous
parser yields a list of length at most one, so the order is irrelevant, and hence
this law also holds whenever either side is unambiguous (which implies that both
sides are).


### 5.6 Filtering


A parser may be filtered by combining it with a predicate.


```haskell
(  ) :: M a → ( a → Bool ) → M a
m  p = m ⋆λa. if p a then unit a else zero
```
Given a parser _m_ and a predicate on values _p_, the parser _m _ _p_ applies parser _m_
to yield a value _a_ ; if _p a_ holds it succeeds with value _a_, otherwise it fails. Note
that filtering is written in terms of previously defined operators, and need not
refer directly to the state.
Let _isLetter_ and _isDigit_ be the obvious predicates. Here are two parsers.


```haskell
letter :: M Char
letter = item  isLetter

digit :: M Int
digit = ( item  isDigit ) ⋆λa. unit ( ord a − ord ‘0’ )
```
The first succeeds only if the next input item is a letter, and the second succeeds
only if it is a digit. The second also converts the digit to its corresponding value,
using _ord_ :: _Char →_ _Int_ to convert a character to its ASCII code. Assuming that

__ has higher precedence than _⋆_ would allow some parentheses to be dropped
from the second definition.
A parser for a literal recognises a single specified character.


```haskell
lit :: Char → M Char
lit c = item  ( λa. a == c )
```
The parser _lit c_ succeeds if the input begins with character _c_, and fails otherwise.


```
lit ‘m’ “monad” = [( ‘m’, “onad” )]
```
_lit ‘m’ “parse”_ = [ ]


From the previous laws, it follows that filtering preserves zero and distributes
through alternation.


```
zero  p = zero
```
( _m ⊕_ _n_ ) __ _p_ = ( _m _ _p_ ) _⊕_ ( _n _ _p_ )


If _m_ is an unambiguous parser, so is _m _ _p_ .


### 5.7 Iteration


A single parser may be iterated, yielding a list of parsed values.


```haskell
iterate :: M a → M [ a ]
iterate m = ( m ⋆λa. iterate m ⋆λx . unit ( a : x ))
```
_⊕_ _unit_ [ ]


Given a parser _m_, the parser _iterate m_ applies parser _m_ in sequence zero or more
times, returning a list of all the values parsed. In the list of alternative parses,
the longest parse is returned first.
Here is an example.


```
iterate digit “23 and more” = [([ 2 , 3 ] , “ and more” ) ,
```
([ _2_ ] _, “3 and more”_ ) _,_
([ ] _, “23 and more”_ )]


Here is one way to parse a number.


```haskell
number :: M Int
number = digit ⋆λa. iterate digit ⋆λx . unit ( asNumber ( a : x ))
```
Here _asNumber_ takes a list of one or more digits and returns the corresponding
number. Here is an example.


```
number “23 and more” = [( 23 , “ and more” ) ,
```
( _2_ _, “3 and more”_ )]


This supplies two possible parses, one which parses both digits, and one which
parses only a single digit. A number is defined to contain at least one digit, so
there is no parse with zero digits.
As this last example shows, often it is more natural to design an iterator to
yield only the longest possible parse. The next section describes a way to achieve
this.


### 5.8 Biased choice


Alternation, written _m ⊕_ _n_, yields all parses yielded by _m_ followed by all parses
yielded by _n_ . For some purposes, it is more sensible to choose one or the other:
all parses by _m_ if there are any, and all parses by _n_ otherwise. This is called
biased choice.


```haskell
( ⊘ ) :: M a → M a → M a
```
( _m ⊘_ _n_ ) _x_ = **if** _m x ̸_ == [ ] **then** _m x_ **else** _n x_


Biased choice, written _m ⊘_ _n_, yields the same parses as _m_, unless _m_ fails to yield
any parse, in which case it yields the same parses as _n_ .


Here is iteration, rewritten with biased choice.


```haskell
reiterate :: M a → M [ a ]
reiterate m = ( m ⋆λa. reiterate m ⋆λx . unit ( a : x ))
```
_⊘_ _unit_ [ ]


The only difference is to replace _⊕_ with _⊘_ . Instead of yielding a list of all possible
parses with the longest first, this yields only the longest possible parse.
Here is the previous example revisited.


```
reiterate digit “23 and more” = [([ 2 , 3 ] , “ and more” )]
```
In what follows, _number_ is taken to be rewritten with _reiterate_ .


```haskell
number :: M Int
number = digit ⋆λa. reiterate digit ⋆λx . unit ( asNumber ( a : x ))
```
Here is an example that reveals a little of how ambiguous parsers may be
used to search a space of possibilities. We use _reiterate_ to find all ways of taking
one or two items from a string, zero or more times.


```
reiterate oneOrTwoItems “many” = [([ “m”, “a”, “n”, “y” ] , “ ” ) ,
```
([ _“m”, “a”, “ny”_ ] _, “ ”_ ) _,_
([ _“m”, “an”, “y”_ ] _, “ ”_ ) _,_
([ _“ma”, “n”, “y”_ ] _, “ ”_ ) _,_
([ _“ma”, “ny”_ ] _, “ ”_ )]


This combines alternation (in _oneOrTwoItems_ ) with biased choice (in _reiterate_ ).
There are several possible parses, but for each parse _oneOrTwoItems_ has been
applied until the entire input has been consumed. Although this example is
somewhat fanciful, a similar technique could be used to find all ways of breaking
a dollar into nickels, dimes, and quarters.
If _m_ and _n_ are unambiguous, then _m ⊘_ _n_ and _reiterate m_ are also unambiguous. For unambiguous parsers, sequencing distributes right through biased
choice:
( _m ⋆_ _k_ ) _⊘_ ( _m ⋆_ _h_ ) = _m ⋆λa. k a ⊘_ _h a_


whenever _m_ is unambiguous. Unlike with alternation, sequencing does not distribute left through biased choice, even for unambiguous parsers.


### 5.9 A parser for terms


It is now possible to write the parser for terms alluded to at the beginning. Here
is a grammar for fully parenthesised terms, expressed in BNF.


```haskell
term ::= number | ‘ ( ’ term ‘÷’ term ‘ ) ’
```
This translates directly into our notation as follows. Note that our notation,
unlike BNF, specifies exactly how to construct the returned value.


```haskell
term :: M Term
term = ( number ⋆λa.
unit ( Con a ))
```
_⊕_ ( _lit ‘_ ( _’_ _⋆λ_ ~~_._~~
```
term ⋆λt.
lit ‘÷’ ⋆λ ~~.~~
term ⋆λu.
lit ‘ ) ’ ⋆λ ~~.~~
unit ( Div t u ))
```
(Here _λ_ ~~_._~~ _e_ is equivalent to _λx_ _. e_ where _x_ is some fresh variable that does not
appear in _e_ ; it indicates that the value bound by the lambda expression is not
of interest.) Examples of the use of this parser appeared earlier.
The above parser is written with alternation, but as it is unambiguous, it
could just as well have been written with biased choice. The same is true for all
the parsers in the next section.


### 5.10 Left recursion


The above parser works only for fully parenthesised terms. If we allow unparenthesised terms, then the operator _÷_ should associate to the left. The usual way
to express such a grammar in BNF is as follows.


```haskell
term ::= term ‘÷’ factor | factor
factor ::= number | ‘ ( ’ term ‘ ) ’
```
This translates into our notation as follows.


```haskell
term :: M Term
term = ( term ⋆λt.
lit ‘÷’ ⋆λ ~~.~~
factor ⋆λu.
unit ( Div t u ))
```
_⊕_ _factor_


```haskell
factor :: M Term
factor = ( number ⋆λa.
unit ( Con a ))
```
_⊕_ ( _lit ‘_ ( _’_ _⋆λ_ ~~_._~~
```
term ⋆λt.
lit ‘ ) ’ ⋆λ ~~.~~
```
_unit t_ )


There is no problem with _factor_, but any attempt to apply _term_ results in an
infinite loop. The problem is that the first step of _term_ is to apply _term_, leading


to an infinite regress. This is called the _left recursion problem_ . It is a difficulty
for all recursive descent parsers, functional or otherwise.
The solution is to rewrite the grammar for _term_ in the following equivalent
form.
```haskell
term ::= factor term [′]

term [′] ::= ‘÷’ factor term [′] | unit
```
where as usual _unit_ denotes the empty parser. This then translates directly into
our notation.
```haskell
term :: M Term
term = factor ⋆λt. term [′] t

term [′] :: Term → M Term
term [′] t = ( lit ‘÷’ ⋆λ ~~.~~
factor ⋆λu.
term [′] ( Div t u ))
```
_⊕_ _unit t_


Here _term_ _[′]_ parses the remainder of a term; it takes an argument corresponding
to the term parsed so far.
This has the desired effect.


```
term “1972 ÷ 2 ÷ 23” = [(( Div ( Div ( Con 1972 ) ( Con 2 )) ( Con 23 )) , “ ” )]
term “1972 ÷ ( 2 ÷ 23 ) ” = [(( Div ( Con 1972 ) ( Div ( Con 2 ) ( Con 23 ))) , “ ” )]
```
In general, the left-recursive definition


```
m = ( m ⋆ k ) ⊕ n
```
can be rewritten as
```
m = n ⋆ ( closure k )
```
where
```haskell
closure :: ( a → M a ) → ( a → M a )
closure k a = ( k a ⋆ closure k ) ⊕ unit a
```
Here _m_ :: _M a_, _n_ :: _M a_, and _k_ :: _a →_ _M a_ .


### 5.11 Improving laziness


Typically, a program might be represented as a function from a list of characters

- the input – to another list of characters – the output. Under lazy evaluation,
usually only some of the input need be read before the first part of the output
list is produced. This ‘on line’ behavior is essential for some purposes.
In general, it is unreasonable to expect such behaviour from a parser, since
in general it cannot be known that the input will be successfully parsed until all
of it is read. However, in certain special cases one may hope to do better.
Consider applying _reiterate m_ to a string beginning with an instance of _m_ .
In this case, the parse cannot fail: regardless of the remainder of the string, one
would expect the parse yielded to be a list beginning with the parsed value. Under


lazy evaluation, one might expect to be able to generate output corresponding
to the first digit before the remaining input has been read.
But this is not what happens: the parser reads the entire input before any
output is generated. What is necessary is some way to encode that the parser
_reiterate m_ always succeeds. (Even if the beginning of the input does not match
_m_, it will yield as a value the empty list.) This is provided by the function
_guarantee_ .


```haskell
guarantee :: M a → M a
guarantee m x = let u = m x in ( fst ( head u ) , snd ( head u )) : tail u
```
Here _fst_ ( _a, b_ ) = _a, snd_ ( _a, b_ ) = _b, head_ ( _a_ : _x_ ) = _a_, and _tail_ ( _a_ : _x_ ) = _x_ .
Here is _reiterate_ with the guarantee added.


```haskell
reiterate :: M a → M [ a ]
reiterate m = guarantee ( ( m ⋆λa. reiterate m ⋆λx . unit ( a : x ))
```
_⊘_ _unit_ [ ])


This ensures that _reiterate m_ and all of its recursive calls return a list with
at least one answer. As a result, the behaviour under lazy evaluation is much
improved.
The preceding explanation is highly operational, and it is worth noting that
denotational semantics provides a useful alternative approach. Let _⊥_ denote a
program that does not terminate. One can verify that with the old definition


```
reiterate digit ( ‘1’ : ⊥ ) = ⊥
```
while with the new definition


```
reiterate digit ( ‘1’ : ⊥ ) = (( ‘1’ : ⊥ ) , ⊥ ) : ⊥
```
Thus, given that the input begins with the character _‘1’_ but that the remainder
of the input is unknown, with the old definition nothing is known about the
output, while with the new definition it is known that the output yields at least
one parse, the value of which is a list which begins with the character _‘1’_ .
Other parsers can also benefit from a judicious use of _guarantee_, and in
particular _iterate_ can be modified like _reiterate_ .


### 5.12 Conclusion


We have seen that monads provide a useful framework for structuring recursive
descent parsers. The empty parser and sequencing correspond directly to _unit_
and _⋆_, and the monads laws reflect that sequencing is associative and has the
empty parser as a unit. The failing parser and alternation correspond to _zero_
and _⊕_, which satisfy laws reflecting that alternation is associative and has the
failing parser as a unit, and that sequencing distributes through alternation.
Sequencing and alternation are fundamental not just to parsers but to much
of computing. If monads capture sequencing, then it is reasonable to ask: what


captures both sequencing and alternation? It may be that _unit_, _⋆_, _zero_, and _⊕_,
together with the laws above, provide such a structure. Further experiments are
needed. One hopeful indication is that a slight variation of the parser monad
yields a plausible model of Dijkstra’s guarded command language.


**References**


1. S. Abramsky and C. Hankin, _Abstract Interpretation of Declarative Languages_,
Ellis Horwood, 1987.
2. A. Bloss, Update analysis and the efficient implementation of functional aggregates. In _4’th Symposium on Functional Programming Languages and Computer_
_Architecture_, ACM, London, September 1989.
3. R. Bird and P. Wadler, _Introduction to Functional Programming_ . Prentice Hall,
1987.
4. P. Hudak, S. Peyton Jones and P. Wadler, editors, _Report on the Programming_
_Language Haskell: Version 1.1_ . Technical report, Yale University and Glasgow
University, August 1991.
5. J.-Y. Girard, Linear logic. _Theoretical Computer Science_, 50:1–102, 1987.
6. J. Guzm´an and P. Hudak, Single-threaded polymorphic lambda calculus. In _IEEE_
_Symposium on Logic in Computer Science_, Philadelphia, June 1990.
7. P. Hudak, A semantic model of reference counting and its abstraction (detailed
summary). In _ACM Conference on Lisp and Functional Programming_, pp. 351–
363, Cambridge, Massachusetts, August 1986.
8. P. Hudak, Continuation-based mutable abstract data types, or how to have your
state and munge it too. Technical report YALEU/DCS/RR-914, Department of
Computer Science, Yale University, July 1992.
9. D. King and P. Wadler, Combining monads. In _Glasgow Workshop on Functional_
_Programming_, Ayr, July 1992. Workshops in Computing Series, Springer Verlag,
to appear.
10. S. Mac Lane, _Categories for the Working Mathematician_, Springer-Verlag, 1971.
11. R. Milner, M. Tofte, and R. Harper, _The definition of Standard ML_ . MIT Press,
1990.
12. L. C. Paulson, _ML for the Working Programmer_ . Cambridge University Press,
1991.
13. E. Moggi, Computational lambda-calculus and monads. In _Symposium on Logic_
_in Computer Science_, Asilomar, California; IEEE, June 1989. (A longer version is
available as a technical report from the University of Edinburgh.)
14. E. Moggi, An abstract view of programming languges. Course notes, University of
Edinburgh.
15. S. L. Peyton Jones and P. Wadler, Imperative functional programming. In _20’th_
_Symposium on Principles of Programming Languages_, Charleston, South Carolina;
ACM, January 1993.
16. G. Plotkin, Call-by-name, call-by-value, and the _λ_ -calculus. _Theoretical Computer_
_Science_, 1:125–159, 1975.
17. J. Rees and W. Clinger (eds.), The revised _[3]_ report on the algorithmic language
Scheme. _ACM SIGPLAN Notices_, 21(12):37–79, 1986.
18. D. Schmidt, Detecting global variables in denotational specifications. _ACM Trans._
_on Programming Languages and Systems_, 7:299–310, 1985.


19. V. Swarup, U. S. Reddy, and E. Ireland, Assignments for applicative languages.
In _Conference on Functional Programming Languages and Computer Architecture_,
Cambridge, Massachusetts; LNCS 523, Springer Verlag, August 1991.
20. D. A. Turner, An overview of Miranda. In D. A. Turner, editor, _Research Topics_
_in Functional Programming_ . Addison Wesley, 1990.
21. P. Wadler, Comprehending monads. In _Conference on Lisp and Functional Pro-_
_gramming_, Nice, France; ACM, June 1990.
22. Is there a use for linear logic? _Conference on Partial Evaluation and Semantics-_
_Based Program Manipulation (PEPM)_, New Haven, Connecticut; ACM, June 1991.
23. P. Wadler, The essence of functional programming (invited talk). In _19’th Sympo-_
_sium on Principles of Programming Languages_, Albuquerque, New Mexico; ACM,
January 1992.


