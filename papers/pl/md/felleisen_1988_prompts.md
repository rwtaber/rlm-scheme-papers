## 3 The Extended λ-C-calculus

The extension of the λ-C-calculus with prompt-applications introduces a new syntactic category and a new reduction rule. The term set Λℱ is extended with prompt-applications:

```
L ::= a | x | λx.M | MN | FM | ⟦M⟧
```

where ⟦M⟧ denotes a prompt-application. The semantics of prompt-applications is defined by a new reduction rule, the prompt-reduction:

```
prompt: ⟦M⟧ → M
```

This rule states that a prompt-application ⟦M⟧ reduces to M, effectively delimiting the control effects of M. The prompt-reduction is crucial for ensuring that the extended calculus maintains operational equivalence with the abstract machine model.

### 3.1 Consistency and Standard Reduction

The extended λ-C-calculus is consistent, meaning that it does not derive contradictions. The standard reduction function for the extended calculus is defined as a sequence of reductions, including β-reductions and prompt-reductions, that transform a term into its normal form. This function is deterministic and confluent, ensuring that the order of reductions does not affect the final result.

### 3.2 Operational Semantics

The operational semantics of the extended λ-C-calculus is defined by the standard reduction function. A term is operationally equivalent to another if they reduce to the same normal form. The introduction of prompt-applications ensures that theorems in the calculus directly imply operational equivalence, resolving the deficiency of the original λ-C-calculus.

## 4 Abstract Stack-Machine

The abstract stack-machine for the extended λ-C-calculus is designed to efficiently implement prompt-applications. The machine maintains a stack of control states, with each state representing a continuation. When a prompt-application is encountered, the machine captures the current control state as a continuation and applies the prompt-argument to it. This mechanism allows for efficient control flow management and supports advanced programming paradigms.

## 5 Programming Examples

Prompt-applications enhance the expressiveness and efficiency of the language, as demonstrated by examples from systems programming and tree processing. In systems programming, prompt-applications can be used to implement advanced control structures, such as coroutines and backtracking. In tree processing, they enable efficient traversal and manipulation of complex data structures.

## 6 Related Work

The concept of prompt-applications is related to other control mechanisms in programming languages, such as continuations and exceptions. However, prompt-applications provide a more fine-grained control over the extent of control operations, making them a powerful tool for language designers and programmers.

## Conclusion

The introduction of prompt-applications transforms the λ-C-calculus into a traditional calculus with operational equivalence. This enhancement not only resolves the theoretical deficiency of the original calculus but also provides practical benefits for a wide range of programming paradigms. The study of language calculi, such as the extended λ-C-calculus, contributes to the systematic analysis and design of programming languages, offering insights into the interplay between theory and practice.

# The λ-C-Calculus

That is, an application whose first part is an abstraction and whose second part is a value is reduced to a term that is like the function body with all occurrences of the abstracted variable replaced by the value. The meaning of ℱ-applications is determined by two reductions and a special computation relation. The reductions are:

```
FL: (FM)N → F(λk.N(λm.k(mn)))
```

'ℱ is a generalized version of Iswim's J [8], Reynolds's escape [13], and Scheme's [12] call/cc. 2WARNING: This usage is inconsistent with Scheme terminology.

```
Fr: V(FM) → F(λk.M(λm.k(Vm)))
```

provided V is a value.

The purpose of these reductions is to push an ℱ-application to the root of a term and to encode the context of the ℱ-application as an abstraction. Once the ℱ-application has reached the root, the computation relation

```
FM ▷ M(λx.x)
```

eliminates the ℱ-application by applying the ℱ-argument to the identity function, a representation of the empty context. The computation rule is denoted with D instead of the customary - because it can only be applied to the root: an unrestricted use would make the calculus inconsistent. The nature of ℱ-applications and continuations is best illustrated with examples. Consider the program (1+(ℱ(λd.0))). It evaluates to 0 after the ℱ-application erases the call to 1+:

```
(1+(F(λd.0))) → F(λk.(λd.0)(λv.k(1+v)))

              ▷ ((λd.0)(λv.(λx.x)(1+v)))

              → (λv.(λx.x)(1+v))0    [sic — OCR-damaged]

              → 0.
```

Put more abstractly, ℱ(λd.V) where d does not occur in the value V behaves like an abort operation that returns V. The conventional goto is a straightforward generalization of abort. If we replace the value V with an arbitrary expression M, the term ℱ(λd.M) first eliminates the current state and then installs M as the new one. When a continuation is applied, it acts like an ordinary function. It performs the encoded rest of the computation and, unless an ℱ-application intervenes, returns to the point of invocation:

```
(1+(F(λk.(k(k0)))))

  → (F(λk.(k(k0)))(λx.k(1+x)))        [sic — OCR-damaged throughout]

  ▷ (λk.((λk.(k(k0)))(λx.k(1+x))))(λx.x)

  → ((λk.(k(k0)))(λx.(λx.x)(1+x)))

  → ((λx.(λx.x)(1+x))((λx.(λx.x)(1+x))0))

  → ((λx.(λx.x)(1+x))((λx.x)(1+0)))

  → ((λx.(λx.x)(1+x))1)

  → (λx.x)(1+1)

  → (λx.x)2

  → 2.
```

The problem of this calculus is the separation of computation and reduction relations. Since computation relations can only be applied at the root of a term, an equation that is based on the computation relation does not imply operational equivalence. More precisely, even if two terms are computationally equivalent, there are generally program contexts that can distinguish the two expressions. A typical example is the pair of terms ℱ(λd.0) and 0. Although equivalent according to the computation relation, they behave differently in practically all contexts. Whereas the former aborts a computation when evaluated, the second one simply evaluates to 0. A possible and obvious fix is the introduction of a unique top-level marker # for identifying the root of a program. Then the computation relation can be replaced by a reduction relation:

```
#F: (#(FM)) → (#(M(λx.x))).
```

However, this solution pushes the semantic division into the language syntax and does not eliminate the complications of its predecessor: equations for #contained terms cannot predict the behavior of these terms in arbitrary contexts. A true solution must go further: #-applications must become a new kind of first-class construct that can occur anywhere in the program text. The term language Λℱ# for the modified calculus is a minor extension of Λℱ:

```
L ::= a | x | λx.M | MN | FM | #M.
```

Programs are now identified as the set of closed #-applications.

Remark. A program M in Λℱ corresponds to a program #M in Λℱ#. End

Since programs should reduce to proper values, we need an additional reduction relation for returning an evaluated #-argument:

```
#v: (#V) → V provided V is a value.
```

If we assume that an interactive system for this language automatically supplies the outermost #-part for a program, a dialogue looks like

```
# M1
V1
# M2
V2
. . .
```

In other words, # corresponds to a prompt, and we therefore call (#M) a prompt-application.

With this modification, the λ-C-calculus becomes a calculus in the traditional sense:

Definition. (The new λ-C-calculus) The basic notion of reduction c collects all of the above relations:

The one-step c-reduction, -c, is the compatible closure of c:

```
(M,N) ∈ c ⇒ M →c N

M →c N ⇒ λx.M →c λx.N

M →c N ⇒ FM →c FN

M →c N ⇒ #M →c #N

M →c N ⇒ LM →c LN,  ML →c NL;
```

-+e stands for the transitive-reflexive closure of the one-step c-reduction. The c-congruence is defined as:

```
M =c M

M →c N ⇒ M =c N

M =c N ⇒ N =c M

L =c M, M =c N ⇒ L =c N.
```

Formally, the λ-C-calculus is defined as the congruence relation =c; informally, we refer to the entire set of relations as λ-C-calculus.

Remark. There are normal forms that are not values and values that are not normal forms, e.g., ℱ(λz.z) and λy.(λz.λx)(λz.zz). End

Unlike its predecessor, this calculus has the ordinary Church-Rosser Property:

Theorem (Church-Rosser for λ-C). The (modified) λ-C-calculus is Church-Rosser, i.e., →c satisfies the diamond property.

Proof. From our previous work [2] we know that

is Church-Rosser. Furthermore, it is obvious that

```
c' = #F ∪ #v
```

is Church-Rosser, and also that the reductions based on c' and c" commute. Given this, it follows from the Hindley-Rosen Lemma [1:64] that the reduction →c satisfies the diamond property. Furthermore, the modified calculus has the usual standardization procedure for equations. For every

# Contexts and Evaluation Contexts

(one-way) derivation, there exists a standard derivation based on the leftmost-outermost reduction strategy. A convenient way of defining leftmost-outermost reductions is based on the concept of an evaluation context:

## Definition. (Contexts and evaluation contexts)

Contexts are terms with a hole. Let C[ ] range over the set of contexts and let [ ] denote the hole. Then we can define the set of contexts inductively by:

```
C[ ] ::= [ ] | λx.C[ ] | MC[ ] | C[ ]M | FC[ ] | #C[ ].
```

If C[ ] is a context, then C[M] is the term where the hole is filled with the term M. The filling of a context may capture free variables in the fill-in term. Evaluation contexts are special contexts whose hole is not inside a λ-abstraction or an ℱ-application. More precisely, the path from the root to the hole leads through applications and #-applications only and the terms to the left of the path are values:

```
C[ ] ::= [ ] | VC[ ] | C[ ]M | #C[ ],
```

where M is an arbitrary term and V is a value.

The concept of an evaluation context precisely captures the notion of leftmost-outermost: if P is a c-redex and C[ ] is an evaluation context, then P is the unique leftmost-outermost redex in C[P]. Given this, it is straightforward to define a standard reduction function and a set of standard reduction sequences. The former reduces the leftmost-outermost redex of a given term, the latter combines a series of terms that are related by standard reduction steps, possibly by omitting the reduction of some leftmost-outermost redexes:

## Definition. (Standard reduction function and standard reduction sequences)

The standard reduction function maps M to N, Mw,, N, if there are P, Q, and an evaluation context C[ ] such that

```
(P, Q) ∈ c,
```

and

```
M = C[P], N = C[Q].
```

Standard reduction sequences, abbreviated SRS-S, are defined by:

1. all constants and variables are SRS-s;

2. if Ml,..., Mm is an SRS and Nl,...,N, is an SRS, then the following are SRS-s:

```
λx.M1, . . ., λx.Mm,

FM1, . . ., FMm,

#M1, . . ., #Mm, and

M1N1, . . ., MmN1, . . ., MmNn;
```

3. if MI--+,, Ml and MI,. . ., Mm is an SRS, then M,Ml,..., M,,, is an SRS.

The Standardization Theorem can now be formulated as:

## Theorem (Standardization for λ-C).

M-,N if and only if there is a standard reduction sequence L1, . . ., LI such that M E LI and LI - N.

Proof. A full-fledged proof requires an adaptation of the standardization proof for the original reduction-based λ-C-subcalculus. All arguments must be extended to cover the two new reductions, #F and #V. Informally, we can argue along the following lines. Suppose the standard reduction sequence from #P to Q is needed. This sequence can be obtained with the old standardization procedure by replacing all computation steps with #p-reductions. If Q is of the form #&I, then we have obtained the required standard reduction sequence. Otherwise Q is a value. In this case, the tail of the reduction sequence is a transformation of a value inside of a #-application. By using a #“-step as early as possible, we standardize the reduction sequence. All other standardization steps stay the same.

The Standardization Theorem implies that a program has a value if and only if we can reduce it to a value by always reducing the leftmost-outermost redex:

## Corollary (Standard evaluation).

If M has a value, i.e., there is a value U such that λ-C ⊢ M = U, then the transitive-reflexive closure of the standard reduction function relates M to a value V:

MI-+;, V.

In other words, the standard reduction function associates a unique value with a program and can thus be construed as an abstract machine semantics. Based on this, we define the following evaluation function:

## Definition. (The eval,-function)

The (partial) evaluation function eval, maps the program M to a value v: eval, (M) = V if M-i, V.

This evaluation function is equivalent to a programmer’s perception of an interpreter. It characterizes the observable behavior of programs and thus determines an operational equivalence relation on programs and terms. The formalization of this equivalence relation follows Plotkin's [11] corresponding work on the λ-calculus. Operational equivalence equates two terms if one can replace the other in any arbitrary program context without affecting the final value of the program. In order to make this definition effective, we restrict our attention to basic constants as answers. This is also justified by the fact that a function is generally considered as an intermediate result for subsequent computations. Putting this together, we get:

## Definition. (Operational equivalence)

M, N ∈ Λℱ# are operationally equivalent, M zc N, if for any context C[ ] such that C[M] and C[N] are programs, eval, is undefined on both, or it is defined on both and if one of the programs yields a basic constant, then the value of the other is the same basic constant.

Operational equivalence is indeed omni-present in the work of a programmer. For any kind of program transformation, e.g., for making a program shorter, faster, better looking, etc., the operational semantics of the program must be preserved: the two versions must be operationally equivalent. Because of this, it is necessary to have an equational theory for reasoning systematically about operational equivalences. The modified λ-C-calculus is such a theory. Theorems in the calculus imply operational equivalence for the terms according to the evaluation function:

## Theorem (Correspondence).

If λ-C ⊢ M = N then M zc N. The converse does not hold.

# Proof

The proof is exactly the same as the one for the λ-calculus [11:144]. If λ-C ⊢ M = N, then λ-C ⊢ C[M] = C[N]. Hence, if eval,(C[M]) is defined, so is eval,(C[N]) (though they may not be the same). Finally, if one of the values is a basic constant, the other must be the same basic constant by the Church-Rosser Theorem.

The Correspondence Theorem manifests the major theoretical improvement to the control calculus. Only a restricted version holds for the original λv-C-calculus, namely, a version for the reduction-based subcalculus. For proving operational equivalences in the old calculus, we needed the additional notion of safe (computational) theorems. Safe theorems are characterized by derivations that are independent of their concrete evaluation context, and this independence guarantees the operational equivalence on the machine.

In the new λ-C-calculus the set of safe equations plays a more traditional role. It is a consistent extension of the calculus and thus relates to the λ-C-Calculus like a λ-theory to the λ-calculus. The definition of a safe equation directly carries over from the old calculus:

Definition. (Safe equations) An equation M = N is safe if the calculus proves all theorems of the form

```
λ-C ⊢ (#C[M]) = (#C[N])
```

where C[ ] is an arbitrary evaluation context.

The adequacy of safe equations is encapsulated in the last theorem of this section:

Theorem (Safe-ness). If M = N is safe, M NC N.

Proof. The proof is an adaptation of the corresponding proof for the old calculus [2].

It follows from this theorem that the λv-C-calculus can be consistently extended with safe equations. That is, safe equations can be added to the set of axioms of the λ-C-calculus. When we rely on such additional axioms, we write

```
λ-C^safe ⊢ M = N,
```

indicating that the enriched calculus proves the theorem on the right-hand side.

Thus far, we have seen that prompt-applications simplify the control calculus and establish the desired relationship to the operational semantics. We henceforth refer to the modified calculus as the λv-C-calculus. The next challenge is to demonstrate that prompt-applications can easily be implemented and that they constitute a useful programming concept.

## 3. An Abstract Machine Semantics

The operational semantics of Λℱ is based on the CEK-machine. The CEK-machine is a state transition system. It resembles Landin’s SECD-machine [9], but is also close in spirit to denotational semantics. An extension to Λℱ# is straightforward. The CEK-states are triples of control strings, environments, and control structures. A control string is either a Λℱ#-term or the unique symbol $. The environment component is a finite map that assigns values to the free variables of the control string. Finally, the control structure is a stack-based encoding of the rest of the computation.

The initial configuration for the evaluation of a program M is (M,Q, (stop)). A machine yields the value U if it stops in the terminal state ($, 0, ((stop) ret (V, p))) and U results from (V, p) by recursively replacing all free variables in V by their environment value in p.

The transition function for the λ-calculus-subset is straightforward. The first three transition rules return syntactic values as semantic values to the continuation:

```
(b, ρ, κ)       ⇒CEK ($, (κ ret b))                    (1)

(x, ρ, κ)       ⇒CEK ($, (κ ret ρ(x)))                 (2)

(λx.M, ρ, κ)    ⇒CEK ($, (κ ret ⟨λx.M, ρ⟩))           (3)
```

A constant is returned without any further ado, a variable's value is looked up in the current environment, and a λ-abstraction defines a closure, i.e., a pairing of the abstraction with the current environment.

When the CEK-transition function encounters a combination, it evaluates the two components from left to right. To this end, the continuation is extended with the argument part and the current environment:

```
(MN, ρ, κ)      ⇒CEK (M, ρ, (κ arg N ρ)).              (4)
```

The evaluation then continues with the function part. Once the function part is reduced to a semantic value, the machine resumes the evaluation of the argument by exchanging the control-string and environment registers with the top of the control stack:

```
($, ((κ arg N ρ) ret F))  ⇒CEK (N, ρ, (κ fun F)).      (5)
```

The last two rules for the λ-calculus-subset explain the effect of an application. If both parts are constants, the machine continues according to the δ-function:

```
($, ((κ fun f) ret a))    ⇒CEK ($, (κ ret δ(f, a))).    (6)
```

Otherwise, if the function value is a closure, the evaluation continues with an evaluation of the abstraction body in an extended closure environment that maps the parameter to the argument value:

```
($, ((κ fun ⟨λx.M, ρ⟩) ret V))  ⇒CEK (M, ρ[x := V], κ).  (7)
```

Upon encountering a #-application, the CEK-machine must evaluate the #-argument and, furthermore, it must guarantee that the current control stack is intact upon completion of the sub-evaluation. This is achieved by marking the control stack:

```
(#M, ρ, κ)    ⇒CEK (M, ρ, (κ mark)).                    (8)
```

All functions that manipulate the stack must respect this mark. The mark is removed after the subevaluation terminates:

```
($, ((κ mark) ret V))    ⇒CEK ($, (κ ret V)).            (9)
```

As described in Section 2, an ℱ-application transforms the control state into a value that corresponds to a functional abstraction. This transformation must account for stack markers since they determine the accessible part of the control stack. Our way to accomplish this is to modify the stack-copy (@) and the stack-erase (e) function such that they stop at a marker:

```
@(stop) is undefined
@(κ arg N ρ) = (@κ arg N ρ)
@(κ fun F) = (@κ fun F)
@(κ mark) = (stop)
```

and

```
ε(stop) is undefined
ε(κ arg N ρ) = εκ
ε(κ fun F) = εκ
ε(κ mark) = (κ mark).
```

# Transition Rules and CEK-Machine

Given this, we can define the transition rule for ℱ-applications by

```
(FM, ρ, κ)    ⇒CEK (My, ρ[y := ⟨ρ, @κ⟩], εκ),         (10)
```

where y is a fresh variable. In other words, the ℱ-argument is applied to a new kind of value -- a ρ-closure -- that represents the currently accessible control state. In order to make this definition work, we need a transition for specifying the result of applying a ρ-closure to a value. A function-like behavior for such applications is achieved by appending the ρ-closure to the current continuation:

```
($, ((κ fun ⟨ρ, κ'⟩) ret V))  ⇒CEK ($, (κ @ κ' ret V)),  (11)
```

where the stack-append operation (Q) is defined by

```
κ @ (stop) = κ
κ @ (κ' arg N ρ) = (κ @ κ' arg N ρ)
κ @ (κ' fun V) = (κ @ κ' fun V).
```

For a comparison of this machine semantics with the standard reduction semantics, we abstract from the transition function with a CEK-evaluation function:

Definition: (The evalCEK-function) The (partial) evaluation function evalCEK maps programs to values according to the transition function:

```
evalCEK(M) = Unload(V)
```

if `(M, ∅, (stop)) ⇒*CEK ($, ∅, ((stop) ret V))`.

Unload is specified by:

```
Unload((V, ρ)) ≡ V[x1 := Unload(ρ(x1))] . . .
```

for the free variables x1, . . . in V.

The correctness of the machine is captured in:

Theorem (Correspondence II). For all programs M ∈ Λℱ# and basic values a ∈ Consts

Proof. The proof follows the original one: each machine component is incorporated into the control string component by a natural transformation. The environment is eliminated in favor of substitutions, evaluation contexts replace the control structures. The correctness of each transformation can be shown by a comparison of the evaluation processes. 0 The CEK-machine can easily be translated into an efficient implementation for ordinary machines. The prompt-application poses no problem at all. It simply marks the control stack. When a value is returned and the top of the control stack is marked, this mark is eliminated. The modifications to the stack-erasing and stack-moving operations are more difficult to translate. Both must now recognize and account for the mark as an artificial end of the stack. For a fast realization a search for this mark should be avoided. A possible solution is to keep the addresses of the marks in a separate stack register. Then stack-erasing is equivalent to moving a pointer from the top of this mark-stack to a register, and the stack-move operation can be realized as a single move instruction on many machines.

## 4. Programming with Prompt-Applications

As we have seen in the preceding two sections, prompt-applications totally constrain the extent of control actions. Hence, they are applicable when a program must restrict the behavior of subcomputations. Such situations frequently occur in large systems and interactive language implementations. Beyond this, the new construct is helpful in situations where a part of the continuation must be eliminated or saved for later use. In the following three subsections we illustrate these theoretical arguments with examples. For the sub-sections, we assume that our toy language is embedded in a language like Scheme [12] (or any other Algolesque language that supports the required constructs). This means in particular that the set of primitives includes such arithmetic and list-processing functions as cons, car, +, *, . . ., and that we use such syntactic forms as if, begin, and iterate with their usual semantics.

### 4.1 Constraining Control

In large systems it is often crucial that a service routine has a single exit point. If the underlying implementation language provides for unrestricted transfer of control, this is difficult to guarantee. Consider the specific case of a parameterized file-access handler that is responsible for closing files after a program-specified read- or write-action has taken place. Assuming the existence of files and related operations like open, close, etc., the code for such a procedure is approximately

```scheme
λf.(begin (p f) (close f)),
```

where p is the program-specified procedure for reading and/or writing from file f. Unfortunately, this code is insecure in a language with aborts, jumps, and other control operations. If p transfers control to the outside, the file f is left open and another call to the file-access handler will cause an error. Without a #-facility, the correct behavior is difficult to enforce. It requires a rather complicated unwind-protect structure for keeping track of domains that a program cannot leave without further action [5,6]. In the extended language, the procedure call (pf) is simply embedded in a #-application:

```scheme
λf.(begin (#(p f)) (close f)).
```

This guarantees that any imperative transfer of control by p can only erase the part of the continuation within the #-application: control is bound to return to the prompt. Thus, the file is properly closed upon termination of the program-specified code p and the file-access routine cannot be corrupted. Another example that belongs in the same category is the implementation of an interactive interpreter or compiler. In such language environments, the object language relies on operations in the implementation language. With prompt-applications, this can also work for control operations. Take, for example, the operation error. If error were imported into an object language naively, an invocation of error in an object-program would terminate an evaluation loop like

```scheme
LOOP ≡ (iterate L (exp (prompt-read '→))
          (if (eq? exp 'exit) 'good-bye
              (begin
                (evaluate exp base-environment)
                (L (prompt-read '→))))).
```

# Recursive Programming with Prompt-Applications

Besides providing a means for constraining control, prompt-applications also enhance the expressive power of recursive programming languages. A typical example of a recursive task is a tree walk. Consider a multi-ary B*-tree, which is either a (n information) leaf or a list of multi-ary B*-trees. A pre-order traversal of such a tree can be specified by: if the tree is a leaf, enumerate it; otherwise, apply the algorithm to all elements in the list of subtrees from left to right. Abstracting from the particular enumeration procedure at a leaf, the algorithm can be formalized as:

```scheme
Enumerate ≡ λe.λt.(iterate L (t t)
                     (if (leaf? t) (e t)
                         (for-each L t))).
```

The iterate-loop almost literally implements the informal description. If the tree is a leaf, it applies the enumeration procedure e to the leaf; otherwise, the recursive procedure is applied to every list element from left to right. This is accomplished with the list-processing function for-each, which applies a function f (for effect only) to all elements of a list l. With a generic schema like the above, it is straightforward to realize a variety of different tree walks. For example, a pre-order print function is realized by

```scheme
PrintPreOrder ≡ (Enumerate writeln).
```

Similarly, the routine can be used for generating an updating function that alters information in (selected) leafs:

```scheme
Update ≡ (Enumerate update).
```

A more interesting and challenging example is a tree walk that returns a leaf at a time and a function for enumerating the rest of the tree when appropriate.

This new enumeration procedure is yet another instantiation of the above schema in a language with prompt- and F-applications. If the procedure call is embedded in a prompt-application, the second component of the stream can be constructed with an F-application. The first step is thus to embed the application of Enumerate in a prompt-application:

```scheme
Enumerate2 ≡ λt.(# (Enumerate e t)).
```

The second step is to design an enumeration procedure e that pairs the current leaf with the current continuation of the tree walk. This procedure must approximately look like

```scheme
e = λl.F(λr.(cons l . . . r . . .)).
```

The remaining question is what to return as the second component of the pair. The continuation r is a function that will resume the tree walk when invoked on an arbitrary argument. In order to preserve the invariant that this tree walk is always run in a prompt-application, we must encapsulate r in an abstraction:

Finally, since the argument to r is actually irrelevant, we can put the prompt-application in a null-ary function and use NIL as the dummy value:

```scheme
e ≡ λl.F(λr.(cons l λ().(#(r NIL)))).
```

In the absence of prompt-applications, the formalization of this tree walk becomes more complicated. It requires an implementation schema where Enumerate acts like a coroutine with respect to the rest of the program, i.e., it stores away the continuation of the main program upon every resumption for use in e. The important difference is that the prompt-free solution contains recurring programming patterns. Such patterns clearly call for an appropriate abstraction that hides the details of grabbing partial continuations. The prompt-application is the correct fundamental abstraction for reasoning and programming with parts of the current continuation.

Remark. Enumerate2 is a typical example of a function that makes practical use of first-class continuations in the absence of assignments. Indeed, it is also an example of the usefulness of continuations for stream-programming [9]. Given a lazy cons, i.e., an abbreviation a la

```scheme
(cons$ a d) ≡ (cons a (λ().d)),
```

the function Enumerate2 can be recast as

```scheme
Enumerate2 ≡ λt.(iterate L (t t)
                   (if (leaf? t)
                       (F(λr.(cons$ t (#(r NIL)))))
                       (for-each L t))).
```

In other words, the function Enumerate2 transforms a multi-ary B*-tree into a list whose rest is computed when necessary. With a lazy programming language, the same algorithm could be expressed as:

# Enumerate2 ≡ λt.(iterate L (t t) (if (leaf? t) t (apply append$ (map L t)))).

However, this function is not an instantiation of the tree-walk programming schema. Although the algorithm is intuitively a variant of the single-step enumeration, lazy programming forces a rewriting of the Enumerate-function to fit this particular need. Also, depending on the management of continuations by the implementation, the F-#-based version avoids the overhead of the lazy version: because for-each is used for effect only, it does not require the expensive allocation of extraneous cons-cells. End

## 4.3 Making Function-Exits More Efficient

Programming languages with operators like call/cc and F can easily simulate the effect of function exits. A multiplication function II that computes the product of a list of numbers can thus escape upon encountering 0:

```scheme
Π1 ≡ (λl.(F λc.(iterate p (l l)
                   (if (null? l) 1
                       (if (zero? (car l)) (F(λd.(c 0)))
                           (* (car l) (p (cdr l))))))))
```

or, with call/cc and proper Scheme-continuations,

```scheme
Π1 ≡ (λl.(call/cc λk.(iterate p (l l)
                         (if (null? l) 1
                             (if (zero? (car l)) (k 0)
                                 (* (car l) (p (cdr l))))))))
```

Unfortunately, this simulation of function-exits manipulates the control structure extensively. It first accesses the continuation of II, a second time when it eliminates the recursive unfoldings of II to return 0, and, because there is no indication as to the extent of the manipulation, the escape-jump requires the removal and re-installation of most of the current control stack. Depending on the implementation of continuations and continuation access, operations, this can become expensive. With a #-application, we can instead mark the entrance point with a prompt, and when an escape-exit becomes necessary, the partial continuation is erased:

```scheme
Π2 ≡ (λl.(# (iterate p (l l)
               (if (null? l) 1
                   (if (zero? (car l)) (F(λd.0))
                       (* (car l) (p (cdr l))))))))
```

This new schema for the implementation of function-exits is more efficient. As discussed in the preceding section, the #-application only marks the control stack and does not require any further action. When the function must escape, the stack is only erased to the next marker. Hence, this second version of function-exits manipulates the control structure only when necessary and only to the extent necessary. It is practically equivalent to catch and throw in Common Lisp [14] or exit-statements in other Algolesque languages.

Remark. The correctness of this transformation can be verified with a simple derivation in the calculus. The functions Π1 and Π2 are extensionally equivalent in the extended λ-C-calculus:

Proposition. Let L be a list of numbers. If Π1 is correct, then λ-C^safe ⊢ (Π1 L) = (Π2 L).

Proof. The correctness of Π1 implies that (Π1 L) = n is a safe equation for any list L and some number n. It follows that

```
λ-C^safe ⊢ n = (iterate p (l L)
                  (if (null? l) 1
                      (if (zero? (car l)) (F(λd.0))
                          (* (car l) (p (cdr l))))))
```

The rest of the proof is a simple manipulation of (Π2 L):

```
λ-C^safe ⊢ (Π1 L)

  =c (# (iterate p (l L)                          [sic — OCR-damaged throughout]
           (if (null? l) 1
               (if (zero? (car l)) (F(λd.0))
                   (* (car l) (p (cdr l)))))))

  = (# ((λx.x)(iterate p (l L)                    by safe-ness
           (if (null? l) 1
               (if (zero? (car l)) (F(λd.((λx.x)0)))
                   (* (car l) (p (cdr l))))))))

  =c (# (λε.F(iterate p (l L)
           (if (null? l) 1
               (if (zero? (car l)) (F(λd.(ε 0)))
                   (* (car l) (p (cdr l)))))))(λx.x))

  =c (# F(λc.(iterate p (l L)
           (if (null? l) 1
               (if (zero? (car l)) (F(λd.(c 0)))
                   (* (car l) (p (cdr l)))))))

  =c (# Π1 L)

  =c (# n)   for some number n, by assumption

  =c n = (Π1 L)   by assumption, safe-ness. □
```

End

## 5 Related Practical Work

# Prompt-Applications in Programming Languages

Prompt-applications are new for the theoretical investigations of programming language control facilities, but, to some extent, they are known in the realm of practical programming. In principle, the prompt-application is a generalization of the Lisp facility errorset [10]. The function errorset evaluates an application until it successfully terminates or an error occurs. In the first case, errorset resumes its continuation with a list of the result, in the second case, it returns NIL. In the same manner, the prompt-application generalizes the catch-construct in Common Lisp [14]. Whereas a catch only intercepts one kind of abortive action, a prompt-application catches all. Clearly, a prompt-application can simulate a catch as a syntactic abbreviation with a simple message-passing protocol. The inverse is impossible.

The novelty of our approach with respect to practical work is to explore the presence of prompt-applications in languages with full power over evaluation control. In general, such languages do not provide the means for totally constraining control. Considering the examples in the preceding section, we believe that this is a design omission.

An exception to the above rule is the programming language GL [7]. It contains both powerful imperative control operations and a construct with the capabilities of a prompt-application. It has an operation CurCont for accessing the current continuation and two operations for invoking continuations: continue and fork. The operation continue replaces the current control stack with the one that is encoded by the invoked continuation, i.e., it realizes the invoking of continuations as in Iswim or Scheme. The operation fork evaluates a continuation like a sub-expression, except that this sub-expression can not manipulate the control stack below the point of invocation. In other words, a fork-statement uses an implicit prompt-application for invoking a continuation.

Due to the implicit occurrence, it is difficult in GL to isolate the prompt-facility as a separate programming abstraction. In λ-C, on the other hand, the programmer can exploit and reason about the concept of restricted control independently. As demonstrated above with the tree-processing example, this may lead to novel applications of prompt- and control-facilities.

## 6. Conclusion

In the preceding sections, we discussed a facility for constraining the extent of control operations. Its introduction was motivated by theoretical difficulties in the theory of control. The new facility solved the theoretical problem, and, even more important, it turned out to be a practical programming tool. The development of the prompt-application again illustrated the practical relevance of the analysis of programming language calculi. Besides the present example with the non-theorem as its starting point, this analysis already led to the concept of ℱ-applications through a simplification of the reductions and computations for call/cc [3]. A further analysis of calculi for imperative operations will certainly yield more systematic insight into the structure and design of programming languages.

Acknowledgement. Dan Friedman and Carolyn Talcott read early drafts of the paper and suggested several improvements. Perry Wagel's quest for a non-lazy enumeration of trees inspired Enumerate2. Mitch Wand pointed out the kinship of errorset and #.

## 7

1.

2.

3.

4.

5.

6.

7.

## References

BARENDREGT, H.P. The Lambda Calculus: Its Syntax and Semantics. rev. ed. Studies in Logic and the Foundations of Mathematics 103. North-Holland, Amsterdam, 1984.

FELLEISEN, M. The Calculi of Lambda-v-CS-Conversion: A Syntactic Theory of Control and State in Imperative Higher-Order Programming Languages. Ph.D. dissertation, Indiana University, 1987.

FELLEISEN, M., D.P. FRIEDMAN, B. DUBA, AND J. MERRILL. Beyond continuations. Technical Report No 216, Indiana University Computer Science Department, 1987.

FELLEISEN, M., D.P. FRIEDMAN, E. KOHLBECKER, AND B. DUBA. A syntactic theory of sequential control, Theor. Comput. Sci., 1987, to appear.

HAYNES, C. AND D.P. FRIEDMAN. Embedding continuations in procedural objects. ACM Trans. Program. Lang. Syst. 9(4), 1987.

HANSON, C., J. LAMPING. Dynamic binding in Scheme, unpublished manuscript, 1984, MIT.

JOHNSON, G.F. GL-A language and environment for interactively experimenting with denotational definitions. In Proc. SIGPLAN '87 Symposium on Interpreters and Interpretive Techniques SIGPLAN Notices 22(7), 1987, 165-176.

LANDIN, P. J. The next 700 programming languages. Commun. ACM 9(3), 1966, 157-166.

LANDIN, P.J. The mechanical evaluation of expressions. Comput. J. 6(4), 1964, 308-320.

MCCARTHY, J. et al. Lisp 1.5 Programmer's Manual. sec. ed. MIT Press, Cambridge, 1965.

PLOTKIN, G.D. Call-by-name, call-by-value, and the λ-calculus. Theor. Comput. Sci. 1, 1975, 125-159.

REES J. AND W. CLINGER (Eds.). The revised3 report on the algorithmic language Scheme. SIGPLAN Notices 21(12), 1986, 37-79.

REYNOLDS, J.C. Definitional interpreters for higher-order programming languages. In Proc. ACM Annual Conference, 1972, 717-740.

STEELE, G. Common Lisp-The Language. Digital Press, 1984.

## 8. Appendix

The syntactic facilities of Section 4 are abbreviations of A-expressions:

```
(if (tst) (thn) (els)) ≡ (tst)(λd.(thn))(λd.(els))∅
```

where `True ≡ λxy.x` and `False ≡ λxy.y`; (the δ-function must respect this representation, e.g., δ(zero?, 0) = True)

```
(begin (exp1) . . . (expn)) ≡ (λx1. . . . (λxn.xn)(expn) . . .)(exp1);
```

```
(iterate p (x X) B) ≡ Yv(λpx.B)X where

Yv ≡ λfx.(λg.f(λx.ggx))(λg.f(λx.ggx))x.
```

The Yv-combinator is a call-by-value recursion operator and satisfies the following equation:

```
λ-C ⊢ YvFx = F(YvF)x.
```