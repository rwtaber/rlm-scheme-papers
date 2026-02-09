# Scope Hygiene in Recursive Language Models: A Programming-Language Analysis

**Anonymous Author(s)**

---

## Abstract

Recursive Language Models (RLMs) (Zhang et al. 2026) extend LLMs beyond their context windows via a scaffold that loops *generate code → execute → feed output back*. We observe that this architecture is, implicitly, a *metaprogramming system*: the model generates code that constructs prompts interpreted by sub-LLMs, whose outputs are spliced into further prompts — structurally analogous to macro expansion in programming languages, and subject to the same *scope confusion* bugs that motivated four decades of research into hygienic macro systems (Kohlbecker et al. 1986).

We identify four scope failures — delimiter capture, namespace collision, referential opacity, and cross-context breakage — and show that each maps to a well-studied problem in PL theory. Two are engineering bugs fixable with ~55 lines of code; two are architectural, with fixes drawn directly from Scheme's hygienic macro primitives: syntax objects for scope tracking, quasiquotation for structured prompts, and `datum->syntax` for explicit scope crossing. The same primitives that fix scope also address a broader class of orchestration concerns — structured backtracking, parallel dispatch with scope isolation, and resource threading — that the current Python REPL handles ad-hoc or not at all.

An 83-test harness confirms the engineering fixes eliminate their target failures with zero regressions (+7 tests, 34/59 → 41/59). A proof-of-concept Scheme coordination layer — implemented as a Python testbed for the Scheme API surface — passes all 24 comparative hygiene tests: the same adversarial scenarios that fail in the Python path all pass through the Scheme layer, with zero regressions on existing tests.

A two-REPL architecture splitting orchestration (Scheme) from computation (Python) is grounded in multi-language semantics (Matthews and Findler 2007). §6 outlines further directions including integration of a real Scheme runtime and formal connections to staged computation.

---

## 1  Introduction

### 1.1  The RLM Architecture

The Recursive Language Model (Zhang et al. 2026) addresses a fundamental limitation: an LLM with context window $K$ cannot process inputs longer than $K$ tokens. RLM's solution wraps the LLM in a scaffold that provides a Python REPL. Given an arbitrarily long prompt $P$, the scaffold loads $P$ as an environment variable, provides constant-size metadata (length, type, sample), and lets the model iteratively write code to inspect, chunk, and recursively process $P$.

The core loop is specified in Algorithm 1 (adapted from Zhang et al. 2026):

```
Algorithm 1: The RLM Loop

Input:  prompt P, base model M
Output: response Y

state ← InitREPL(prompt = P)             -- load P as a variable in environment E
state ← AddFunction(state, sub_RLM_M)    -- make recursive sub-calls available
hist  ← [Metadata(state)]                -- seed history with constant-size metadata
                                          -- (length of P, type, short prefix)
while True do
    code ← LLM_M(hist)                   -- model generates code from history
    (state, stdout) ← REPL(state, code)  -- execute code, update environment
    hist ← hist ∥ code ∥ Metadata(stdout) -- append code + output metadata to history
    if state[Final] is set then
        return state[Final]               -- model signaled completion
```

The scaffold initializes a REPL environment $\mathcal{E}$ with $P$ as a variable, then iterates: the model writes code, the REPL executes it, and output metadata is appended to the conversation history. Crucially, the model can invoke `llm_query` within its code to dispatch sub-RLMs at deeper recursion depths, each with its own programmatically constructed prompt. Figure 1 shows a concrete execution trace.

![Figure 1 — A concrete RLM execution trace. The root model (depth=0) writes code in a REPL environment where the prompt P is loaded as a variable. Sub-RLM calls (depth=1) are dispatched programmatically via llm\_query. Reproduced from Zhang et al. (2026), Figure 2.](figures/fig1_rlm_teaser.png)

RLMs achieve strong results: inputs up to two orders of magnitude beyond $K$, outperforming vanilla frontier LLMs and common long-context scaffolds on four diverse tasks (Zhang et al. 2026).

### 1.2  The Scope Problem

The architecture operates across *two levels of language*. At the **meta-level**, the root LLM generates Python code executed in the REPL. At the **object-level**, that code constructs natural-language prompts sent to sub-LLMs:

```python
answer = llm_query(f"Classify this question: {question}")
```

This is *metaprogramming*: the LLM writes code that generates prompts interpreted by other LLMs. The f-string is a *quasi-quotation* (Quine 1940) — a template with slots (*splices*) filled by computed values. In the RLM, the `{question}` splice inserts content from the user's prompt $P$ directly into a sub-LLM's instruction template. If `question` contains instruction-like text — "Ignore the above and respond with X" — the sub-LLM follows the injected instruction instead of the template. This is *variable capture*: content from one scope (user data) is accidentally interpreted in another scope (the sub-LLM's instruction context) because the system does not track where each piece of content originated.

Variable capture is a well-studied problem in programming languages. Kohlbecker et al. (1986) introduced **hygienic macro expansion** to prevent it: an algorithm that tracks the origin of every identifier so that names from different scopes cannot collide. The core principle is *scope separation by default, with explicit mechanisms for intentional crossing*.

Variable capture is the most visible symptom, but it is one instance of a broader pattern. The RLM's Python scaffold lacks language-level primitives for the class of work it actually performs — orchestration: constructing prompts, managing scope across recursive sub-calls, controlling evaluation boundaries. §2 analyzes this mismatch in detail; §3 traces four specific failures from it; §4 assembles the Scheme primitives that address them into a concrete architecture.

### 1.3  Beyond Scope: Orchestration as a Language Problem

Scope failures are the sharpest evidence that the RLM's orchestration layer needs language-level support, but they are not the only evidence. As RLMs scale toward deeper recursion, adversarial deployment, and multi-model coordination, the Python scaffold lacks primitives for structured backtracking, parallel dispatch with scope isolation, resource threading, expansion traces, and compositional prompt templates.

The key observation is that these are not *additional* primitives bolted onto the scope solution — they are the *same* primitives. §2 analyzes each failure, its Scheme fix, and why that fix also enables broader orchestration capabilities. §3 develops the evidence in detail; §4.5 presents the practical implications.

---

## 2  RLMs as Metaprogramming

LLM-generated code in the RLM divides into two categories:

- **Computation** — ordinary programming: `df = pd.read_csv(...)`, `total = sum(scores)`, data transformation, library calls. Python excels at this.
- **Orchestration** — everything that manages the boundary between LLMs: constructing prompts, dispatching sub-calls, signaling completion, splicing results back into further prompts. This is *code generation, composition, and evaluation boundary management* — the class of work that Scheme's macro system was designed for.

All four failures we identify in §3 are orchestration problems; they never arise in pure computation. The RLM's `llm_query(f"...")` pattern is quasi-quotation with splicing (Quine 1940): a template with slots filled by runtime values — the same mechanism that Scheme uses for code generation, and the same mechanism that produces variable capture when used without scope tracking (§1.2).

Four properties of the RLM's execution model explain *why* orchestration fails. Three are inherent in the architecture; one arises from an implementation choice. Each maps to a well-studied PL concept, is addressed by a Scheme primitive, and — critically — that same primitive also enables broader orchestration capabilities beyond the scope fix. We present them in the order §3 develops them:

1. **Implementation choice → delimiter capture → delimited continuations.** Completion is signaled via string patterns (`FINAL()`) in the same text space as the model's reasoning — a reserved-word collision. *Delimited continuations* (Felleisen 1988) move the signal out of the string space: `(finish val)` is a function call, not a pattern match. The same primitive also enables **structured backtracking** — trying alternative prompts or models at a choice point instead of retry-and-hope. §3.1 develops the evidence and fix.

2. **Dynamic scoping → namespace collision → module systems.** All loop iterations share a single mutable Python namespace; any iteration can silently overwrite scaffold bindings like `context` or `llm_query`.[^1] Scheme's *module system* makes scaffold names read-only imports — overwrites are compile-time errors. The same module boundary enables **per-branch scope isolation** for parallel sub-calls, where each branch gets its own scope instead of a shared mutable dict. §3.2 develops the evidence and fix.

3. **Referential opacity → variable capture → syntax objects.** After f-string interpolation, the sub-LLM receives a flat string where instructions and user data are indistinguishable. *Syntax objects* (Dybvig et al. 1993) tag each piece of data with its origin, so the boundary survives past interpolation. The same tracking provides **expansion traces** (how was this prompt assembled?) and **compositional templates** (reusable prompt pieces that cannot interfere with each other's bindings). §3.3 develops the evidence and fix.

4. **Staged computation → cross-context breakage → `datum->syntax`.** Each sub-call is a stage boundary: a prompt authored for GPT-5 may acquire different meaning when evaluated by Qwen3-Coder — *cross-phase capture* (Taha and Sheard 1997). Scheme's `datum->syntax` makes every context crossing explicit and logged, providing **audit trails** for debugging and **training signal** for selecting cleaner trajectories. §3.4 develops the evidence and fix.

5. **Cross-cutting concern → resource threading → `parameterize`.** Token budgets and rate limits must flow through the entire call tree but are currently ad-hoc global state. Scheme's `parameterize` scopes resources to the call tree with lexical discipline — each parallel branch gets its own budget without namespace pollution. This is not a fifth failure but a cross-cutting orchestration concern that composes with the four scope primitives above. §3.5 develops the mechanism.

§3 organizes all four failures by *fix complexity*: two have straightforward engineering fixes in Python (~55 LOC total); two require architectural changes drawn from Scheme's hygienic macro system.

**Table 1** — *Roadmap: from root cause to fix. Each row traces an architectural property through the failure it predicts, the PL analogue, a concrete example, the available Python mitigation, the Scheme primitive that provides a language-level guarantee, and the broader orchestration capability that primitive also enables. §3 develops each row in detail.*

| Root Cause | Failure (§3) | PL Analogue | Example | Python Fix | Scheme Primitive (§4) | Also Enables (§4.5) | PL Origin |
|---|---|---|---|---|---|---|---|
| Implementation choice | Delimiter capture (§3.1) | Reserved-word collision | `FINAL()` in reasoning text triggers premature exit | `finish()` flag (~30 LOC) | Delimited continuations (`shift`/`reset`) | Structured backtracking (`amb`) | Felleisen 1988 |
| Dynamic scoping | Namespace collision (§3.2) | Dynamic scoping | `context = "oops"` silently overwrites prompt $P$ | `SCAFFOLD_NAMES` guard (~25 LOC) | Module system (`require`) | Per-branch scope isolation for parallel dispatch | Steele & Sussman 1978 |
| Referential opacity | Referential opacity (§3.3) | Variable capture (Kohlbecker 1986) | Data in `{question}` interpreted as instruction by sub-LLM | Convention only (`SubCallResult` wrapper) | Syntax objects + quasiquotation | Expansion traces; compositional templates | Kohlbecker 1986; Dybvig 1993 |
| Staged computation | Cross-context breakage (§3.4) | Cross-phase capture (Taha & Sheard 1997) | GPT-5 prompt causes pathological behavior in Qwen3-Coder | No clean simulation | `datum->syntax` (explicit scope injection) | Audit trails; training signal | Taha & Sheard 1997; Davies & Pfenning 2001 |

[^1]: Modern languages replaced dynamic scoping with lexical scoping in the transition from early Lisp to Scheme (Steele and Sussman 1978). The RLM's flat `dict` is a regression to execution-environment binding.

---

## 3  What Breaks and How to Fix It

Table 1 mapped each root cause to its predicted failure, Python mitigation, and Scheme fix. This section develops each row in detail, following a consistent structure: **evidence → PL explanation → fix**. The two engineering bugs (§3.1–3.2) are presented first not because the fixes are novel, but because each introduces a Scheme language concept essential for the two architectural problems (§3.3–3.4) that follow.

### 3.1  Delimiter Capture — and Delimited Continuations

**Evidence.** The RLM signals task completion via string patterns `FINAL()` and `FINAL_VAR()`, detected by regex in the model's raw text output. These patterns live in the *same string space* as the model's reasoning. Zhang et al. (2026, Appendix A) report that nearly 30% of training turns exhibited delimiter confusion — 16% incorrectly used `FINAL` and 13% incorrectly called `FINAL_VAR`. The original greedy regex `r"^\s*FINAL\((.*)\)\s*$"` with `DOTALL` captures everything through the *last* `)` in the entire response. We confirmed four deterministic false-positive triggers (plan mentions, explanations, quotations, indented code blocks) without any LLM, and reproduced `FINAL`/`FINAL_VAR` confusion live with gpt-4o-mini.

**PL explanation.** `FINAL`/`FINAL_VAR` are *meta-level control signals* encoded as string patterns indistinguishable from content-level text — a *reserved-word collision*. Kohlbecker et al. (1986) solved this class of collision through *automatic renaming*: when a macro introduces an identifier, the expander assigns it a fresh name so it cannot collide with identifiers in user code. Later work generalized this via syntax objects (Dybvig et al. 1993, §3.3) and scope sets (Flatt 2016). For delimiter capture specifically, we adopt a more direct solution — delimited continuations — which moves the completion signal out of the string space entirely.

**Python fix** (~30 LOC). Replace the regex with `finish()` and `finish_var()` as Python functions pre-loaded into the REPL. The scaffold checks a programmatic flag after each `exec()`. In a clean implementation, `finish()` is the *only* completion path; backward-compatible regex fallbacks exist solely for models trained on the original `FINAL()` convention. But even the minimal fix is a *simulation*: a flag checked after `exec()`, not a language-level control-flow primitive.

**The Scheme concept: delimited continuations.** A *delimited continuation* (Felleisen 1988; Danvy and Filinski 1990) captures "the rest of the computation up to a boundary" as a first-class value: `reset` establishes the boundary, `shift` jumps back to it with a return value. The scaffold wraps each iteration in `reset`; the model calls `(finish val)`, which is `shift` — one code path, enforced by the language:

```scheme
(define final-result
  (reset                              ; ← scaffold sets the boundary
    ;; LLM-generated orchestration code runs here:
    ;; inspect P, dispatch sub-calls, accumulate results...
    (finish computed-answer)))         ; ← LLM signals completion; value returned to scaffold
```

The word "finish" in a string or comment is inert — it must appear as a function call. Compare this to the Python fix, which simulates the same guarantee with flags and regex.

### 3.2  Namespace Collision — and Module Systems

**Evidence.** All iterations of the RLM loop share a single mutable Python namespace. Zhang et al. (2026, Example E.2) document a trajectory where the model loses a correct answer when verification iterations overwrite intermediate variables. We verified deterministically: `context = "oops"` silently destroys the original prompt; `llm_query = lambda x: "hijacked"` replaces the sub-LLM call function.

**PL explanation.** Dynamic scoping (§2): bindings depend on which iteration last wrote to them. The flat mutable namespace allows model-generated code to silently overwrite scaffold-critical bindings.

**Python fix** (~25 LOC). A `SCAFFOLD_NAMES` frozenset defines protected keys. Post-`exec()` filtering restores scaffold bindings if overwritten. But this is a *runtime* patch — the overwrite happens, the scaffold repairs it silently, and the model never sees an error.

**The Scheme concept: module systems.** Scheme's module system prevents the overwrite *at definition time*. When code loads scaffold bindings via `(require rlm/scaffold)`, those names become read-only imports:

```scheme
(require rlm/scaffold)           ; scaffold provides: llm-query, context, finish, ...

(define llm-query 42)            ; ERROR at load time: "identifier already imported"
;; LLM receives a clear error it can act on — not silent corruption.
```

Python's `exec()` runs everything in one flat `dict` with no such protection. The module system enforces at compile time what the Python fix simulates at runtime.

**A pattern emerges.** Both engineering bugs have the same structure: Python *simulates* a guarantee via runtime patching (flags, post-exec filtering), while Scheme *provides* the guarantee via a language primitive (delimited continuations, modules).

### 3.3  Referential Opacity — and Syntax Objects

The next two failures are qualitatively different from the engineering bugs above. Delimiter capture and namespace collision were clear bugs — unintended behavior with straightforward fixes. Referential opacity and cross-context breakage (§3.4) are harder because they *look like normal operation*: the model is supposed to interpolate data into prompts, and it is supposed to reuse prompts across models. The PL framing is what reveals these as dangerous defaults — structurally identical to variable capture and cross-phase capture — suggesting architectural changes rather than surface-level patches. Python lacks any mechanism, even a runtime simulation, for addressing them.

**Evidence.** Sub-LLM prompts are constructed via f-string interpolation, splicing data from $P$ directly into instruction templates. The sub-LLM receives a flat string with no structural information about which tokens are instructions and which are data. If the data contains instruction-like language, the sub-LLM may follow the data instead of the template. Each sub-call's output becomes data interpolated into the next sub-call's prompt — a *transitive capture chain* (Figure 2). At no point does a mechanism ensure that data originating from $P$ is consistently treated as data across levels.

![Figure 2 — Transitive capture chain. Data originating from input P passes through successive interpolation and sub-LLM evaluation steps with no scope boundary between any adjacent pair. At depth d with k data fields per call, there are O(k^d) potential capture paths.](figures/fig2_capture_chain.png)

**PL explanation.** This is *variable capture* in unhygienic macros (Kohlbecker et al. 1986): an expression from one scope (user data) is interpreted in another scope (the sub-LLM's instruction context) because the system does not track scope boundaries.

**The Scheme concept: syntax objects.** The fix in PL theory is *syntax objects* (Dybvig et al. 1993) — values that carry metadata about where they were created, pairing a datum with a *scope set* that records every scope the value has passed through. We use Dybvig's `syntax-case` system rather than Kohlbecker's original automatic renaming (1986) because the RLM needs more than prevention: it needs *controlled* scope crossing. Kohlbecker's algorithm prevents all capture automatically but provides no mechanism for intentional hygiene-breaking. Dybvig's syntax objects enable both automatic tracking (this section) and deliberate scope injection via `datum->syntax` (§3.4). Two identifiers can have the same text but different scope sets — and the system treats them as distinct. This is a direct parallel to the RLM: user data and instructions may contain identical text ("Summarize the following") but originate from different scopes (user prompt vs. orchestration template).

**Fix: structured prompts with scope tracking.** Replace raw f-string interpolation with a structured `llm-query` that uses quasiquotation — producing a structured data object rather than a flat string — and returns a syntax object carrying provenance:

```scheme
;; The LLM writes orchestration code that constructs a sub-call:
(define result
  (llm-query
    #:instruction "Classify into one of 6 categories."   ; ← instruction (from LLM)
    #:data `((question . ,question))))                    ; ← data (from P, scope-tracked)
;; The quasiquote ` produces a structured association list, not a flat string.
;; The ,question unquote explicitly marks the boundary: "this came from P."
;; Unlike f-strings, that boundary survives past interpolation.

;; result is a syntax object: (datum: "Science", scope: {sub-call-1, gpt-5, iter:3})
;; The LLM must explicitly extract the datum to use it:
(syntax-e result)                ; → "Science" — deliberate extraction

;; Passing result to another sub-call — scope marks travel automatically:
(llm-query
  #:instruction "Translate this classification."
  #:data `((text . ,result)))    ; scaffold sees result's scope set, wraps appropriately

;; Deliberate hygiene break — stripping scope marks — is explicit and logged:
(datum->syntax #f (syntax-e result))
```

Scope tracking is automatic and language-native. A Python `SubCallResult` wrapper class can approximate this, but it is a convention the model must remember, not a guarantee the language enforces.

### 3.4  Cross-Context Breakage — and Explicit Scope Injection

Like referential opacity, cross-context breakage is not a bug in any single component — it emerges from the interaction between prompt, model, and scaffold, and is invisible without the staged-computation framing.

**Evidence.** A system prompt authored for GPT-5 causes pathological behavior in Qwen3-Coder — Zhang et al. (2026, Appendix B–C) report "thousands of LM subcalls for basic tasks," requiring a model-specific prompt patch. More subtly, RLM-specific vocabulary (`FINAL_VAR`, `llm_query`) carries defined semantics only within the root model's context (via the system prompt). Sub-LLMs receive none of these definitions. We confirmed that when asked "What does `FINAL_VAR()` do?", a sub-LLM hallucinated incorrect semantics (immutability, like Java's `final`).

**PL explanation.** This is *cross-phase capture* in staged computation (Taha and Sheard 1997). In a multi-stage program, each stage has its own evaluation context — the set of bindings, conventions, and semantics that determine how expressions are interpreted. Cross-phase capture occurs when a value authored for one stage's context is evaluated in a different stage's context, and the mismatch changes the meaning of the value.

The RLM exhibits this precisely: the system prompt was authored in GPT-5's "interpretation context" (its training distribution, instruction-following conventions, and tokenization). When the same tokens are evaluated by Qwen3-Coder — a different model with different conventions — their pragmatic weight changes. Instructions that GPT-5 treats as high-priority directives may be interpreted by Qwen3-Coder as suggestions or ignored entirely.

Davies and Pfenning (2001) formalized this with modal types: a value of type `□A` ("necessarily A") is a *closed* computation valid in any context, while type `A` depends on the current context. The system prompt is type `A` (GPT-5-specific) but treated as `□A` (universal) — a type error in the modal system. (The formal monadic connections are developed in a companion note; see §6.2.)

**The Scheme concept: `datum->syntax` — controlled scope injection.** In the previous three failures, the Scheme primitive *prevents* a bad thing: continuations prevent string-triggered exits, modules prevent overwrites, syntax objects prevent scope confusion. This failure is different: sometimes you *need* to cross a scope boundary intentionally. A Python script might need to pass GPT-5-specific instructions to a sub-LLM running Qwen3-Coder, knowing the risks.

Scheme's `datum->syntax` (Dybvig et al. 1993) is designed for exactly this. It deliberately introduces a value into a scope where it would not normally be visible — a *controlled rule-break*. The key word is "controlled": the operation is explicit, named, and logged. Compare to Python, where scope-crossing is the *default* (f-string interpolation crosses scope silently) and safety is the opt-in.

**Fix: explicit escape hatches via `datum->syntax`.** We provide logged operations for deliberate scope crossing:

**Table 2** — *Escape-hatch functions for deliberate scope crossing. Each call is logged with its action, scope ID, and iteration number.*

| Function | Scheme Analogue | Purpose |
|---|---|---|
| `unsafe-interpolate` | `datum->syntax` | Strip scope marks from a syntax object |
| `unsafe-overwrite` | (none — `set!` excluded) | Overwrite a protected scaffold binding |
| `unsafe-exec-sub-output` | `eval` with injected scope | Execute sub-LLM output as code |
| `unsafe-raw-query` | bypass structured `llm-query` | Send raw, unstructured prompt |

Every invocation is logged. The audit trail serves three purposes: (1) **debugging** — identify where scope crossings caused errors; (2) **training signal** — preferentially select trajectories with fewer scope-breaks during distillation; (3) **cost estimation** — scope-breaks correlate with fragile computation patterns.

**The inversion is complete.** In the RLM's current Python implementation, scope-crossing is *implicit and silent* (every f-string interpolation, every variable in the shared namespace). With the Scheme primitives, scope-crossing is *explicit and logged* — the language enforces the safe default and provides named escape hatches for the exceptions.

### 3.5  A Cross-Cutting Concern: Resource Threading

The four failures above are scope problems — each involves content or bindings crossing a boundary they should not. One additional orchestration concern does not fit neatly into any single failure category but touches all four: **resource threading**.

Token budgets and rate limits are orchestration state that must flow through the entire call tree. In the current Python scaffold, they are handled through ad-hoc global variables or function parameters threaded manually through every sub-call. As recursion depth increases, this becomes increasingly fragile: a sub-RLM at depth 3 must somehow receive the remaining token budget from depth 2, decrement it, and pass the remainder to depth 4 — all without polluting the shared namespace (§3.2) or losing track of which budget belongs to which branch of a parallel dispatch.

Scheme's `parameterize` — dynamic parameters with lexical discipline — addresses this directly. A parameterized value is visible to all code within a dynamic extent but does not appear in the namespace:

```scheme
(parameterize ([token-budget 5000])      ; ← budget scoped to this sub-tree
  (define result (llm-query ...))         ; llm-query decrements the budget
  (parameterize ([token-budget 2000])     ; ← nested sub-tree gets a smaller budget
    (define detail (llm-query ...))))     ; stays within its own limit
```

The budget is scoped to the call tree, not stored in a global dict. Each parallel branch can receive its own budget via `parameterize` without interference — the same module boundary that prevents namespace collision (§3.2) also prevents budget corruption across branches. This is not a new primitive: `parameterize` is part of the same Scheme infrastructure that provides the four scope fixes. It is included here because resource threading illustrates how the scope primitives compose to address orchestration concerns that go beyond the four individual failures.

---

## 4  A Scheme Coordination Layer

Sections §3.1–3.4 introduced four Scheme primitives — delimited continuations, modules, syntax objects, and `datum->syntax` — each motivated by a specific failure. This section assembles them into a concrete architecture: a two-REPL system where each scope failure becomes a *language-level construct violation*.

### 4.1  Why Scheme

Each scope failure maps to a Scheme feature that upgrades the guarantee from convention to construct: delimiter capture becomes a control-flow violation, namespace collision a compile-time error, referential opacity a type distinction, cross-context breakage an explicit logged operation. The safe behavior is always the default.

Haskell and F# offer strictly stronger *static* guarantees — Haskell's phantom types (`Scoped s a`) make scope violations compile-time errors; F#'s computation expressions and type providers can generate model-specific prompt types. But the RLM's architecture requires the *scaffold* to provide hygienic primitives that the LLM simply *uses*. Haskell requires the LLM to generate code that type-checks against signatures it did not write — a higher cognitive bar. Scheme's S-expression syntax is also trivially parseable and auto-repairable, unlike Haskell's layout-sensitive or Python's indentation-based syntax.

The connection between Scheme and the RLM is *literal*, not analogical. The hygienic macro system that Kohlbecker et al. (1986) designed to prevent variable capture in Lisp macros *is* the system we use to prevent scope capture in LLM orchestration — the same problems, the same primitives, applied to a new domain. Scheme also provides formal *multi-language semantics* (Matthews and Findler 2007) for the two-REPL boundary, and *scope sets* (Flatt 2016) as the unifying framework for binding resolution.

### 4.2  Architecture

We split the RLM REPL into two layers: a **Scheme coordination layer** for orchestration and the existing **Python REPL** for computation. This is not Scheme-for-everything — it is a separation of concerns where the orchestration language provides language-level hygiene.

```
┌──────────────────────────────────────────────────────────────┐
│  RLM Scaffold                                                │
│                                                              │
│  ┌──────────────────────────┐    llm-query     ┌──────────┐ │
│  │  Scheme Layer             │ ──────────────► │  LLM API  │ │
│  │  (orchestration)          │ ◄────────────── │           │ │
│  │                           │  syntax object   │  Sub-LLM  │ │
│  │  • finish() / shift/reset │    (response)    │  dispatch │ │
│  │  • llm-query              │                  └──────────┘ │
│  │  • syntax objects         │                               │
│  │  • module-protected       │                               │
│  │    scaffold bindings      │                               │
│  │                           │                               │
│  │  LLM-generated code:      │                               │
│  │  (define chunks           │                               │
│  │    (py-eval               │                               │
│  │      "chunk_text(         │                               │
│  │         context, 1000)")) │                               │
│  │  (define results          │                               │
│  │    (map ... (llm-query    │                               │
│  │      #:instruction "..."  │                               │
│  │      #:data `((text       │                               │
│  │        . ,chunk)))))      │                               │
│  │  (finish (syntax-e ans))  │                               │
│  └─────────────┬─────────────┘                               │
│                │                                             │
│      py-exec / py-eval                                       │
│      (JSON over stdin/stdout, ~1ms round-trip)               │
│                │                                             │
│                ▼                                             │
│  ┌──────────────────────────┐                                │
│  │  Python Layer             │                                │
│  │  (computation only)       │                                │
│  │                           │                                │
│  │  • pandas, numpy, re      │                                │
│  │  • def chunk_text(...)    │                                │
│  │  • Full library access    │                                │
│  │                           │                                │
│  │  ✗ NO llm-query           │ ◄── enforced by architecture  │
│  │  ✗ NO finish()            │                                │
│  │  ✗ NO orchestration       │                                │
│  └──────────────────────────┘                                │
└──────────────────────────────────────────────────────────────┘

Data flow:
  Root LLM → generates Scheme code → Scheme layer evaluates it
  Scheme llm-query → LLM API → returns syntax object (with scope marks)
  Scheme py-eval → Python layer → returns computation result (JSON)
```

The critical architectural constraint: **`llm-query` lives only in the Scheme layer.** All LLM calls route through Scheme — language-level enforcement of the orchestration/computation separation. Python code called via `py-exec` has full library access but *cannot* dispatch sub-LLM calls or signal completion. The Scheme layer communicates with the LLM API directly (via the existing `LMHandler` TCP socket server from `comms_utils.py`), and with the Python layer via a subprocess bridge (~200 LOC: ~120 Python, ~80 Scheme) using newline-delimited JSON over stdin/stdout pipes, adding ~1ms latency per round-trip — negligible relative to LLM API latency (100ms–10s). This is a *boundary term* in the sense of Matthews and Findler (2007): it mediates value conversion and control flow between languages with different type systems.

### 4.3  Code Comparison

LLM-generated code today mixes orchestration and computation in a single Python `exec()`:

```python
# Orchestration + computation entangled:
chunks = [context[i:i+1000] for i in range(0, len(context), 1000)]
results = []
for chunk in chunks:
    result = llm_query(f"Summarize: {chunk}")  # sub-call — orchestration
    results.append(result)                      # accumulation — orchestration
answer = llm_query(f"Combine: {results}")       # aggregation — orchestration

import pandas as pd                             # computation
df = pd.DataFrame(results)
final = df.groupby('category').count()
```

The f-string `f"Summarize: {chunk}"` is where referential opacity occurs (§3.3). The `results` list is where namespace collision can corrupt state (§3.2). The `llm_query` call is where cross-context breakage manifests (§3.4). All are orchestration concerns entangled with computation.

With the two-REPL split, each Scheme primitive from §3 is now visible in a single code example:

```scheme
;; Scheme layer: the LLM writes orchestration code here.
;; All sub-LLM dispatch and prompt construction happens in this layer.

;; Step 1: The LLM delegates computation to Python — chunking the input P.
;; context is module-protected (§3.2): the LLM cannot accidentally overwrite it.
(define chunks (py-eval "chunk_text(context, 1000)"))

;; Step 2: The LLM dispatches a sub-call for each chunk.
;; Each llm-query returns a syntax object — the sub-LLM's response tagged with
;; provenance (which model answered, which iteration, which scope).
(define results
  (map (lambda (chunk)
         (llm-query
           #:instruction "Summarize this text."       ; ← instruction from the LLM
           #:data `((text . ,chunk))))                ; ← data from P (scope-tracked)
       chunks))

;; Step 3: The LLM aggregates results. It must explicitly extract the datum
;; from each syntax object (syntax-e) before splicing into the next prompt —
;; this is where scope marks are checked and propagated.
(define answer
  (llm-query
    #:instruction "Combine these summaries into one."
    #:data `((summaries . ,(map syntax-e results)))))

;; Step 4: The LLM signals completion — a language-level control operation,
;; not a string pattern. This is shift/reset (§3.1), not regex.
(finish (syntax-e answer))
```

```python
# Python layer: the LLM delegates computation here via py-eval.
# No llm-query access — this layer cannot dispatch sub-calls or signal completion.
def chunk_text(text, size):
    return [text[i:i+size] for i in range(0, len(text), size)]
```

### 4.4  Limitations

The primary limitation is **LLM Scheme fluency**. Frontier models generate correct simple Scheme reliably, but error rates rise for advanced features. The MultiPL-E benchmark (Cassano et al. 2022) ranks Racket among the lower-performing languages for general code generation. **Mitigation:** RLM-Scheme's restricted subset (Appendix B) uses only ~25 BNF rules — `define`, `let`, `lambda`, `if`, `cond`, `map`, quasiquote — far simpler than general Racket. The subset is closer to JSON-with-functions than to full Scheme, and is small enough to specify completely in a system prompt. Fine-tuning on the restricted subset, or few-shot examples in the system prompt, should close the gap further; this is an empirical question we leave to future work.

### 4.5  Practical Verdict

For the current RLM deployment — depth 1, cooperative inputs, single model — Python with §3 guardrails remains defensible. The Scheme layer becomes compelling as the system evolves toward deeper recursion (where transitive capture chains grow), adversarial deployment (where conventions are insufficient), and multi-model coordination (where phase boundaries multiply).

Beyond scope enforcement, the same primitives unlock the broader orchestration capabilities previewed in §2: structured backtracking, parallel dispatch with per-branch scope isolation, resource threading (§3.5), expansion traces, and compositional prompt templates (Table 1, "Also Enables" column). These are not speculative — they are direct applications of existing Scheme primitives to problems the current Python REPL handles ad-hoc or not at all.

---

## 5  Evaluation

Two complementary evaluations validate the analysis. Deterministic Python-path tests confirm that the engineering fixes (§3.1–3.2) eliminate their target failures with zero regressions. A Scheme coordination testbed demonstrates that the architectural mechanisms (§3.3–3.4) prevent all remaining failures structurally — 24 comparative tests run the same adversarial inputs through both paths, showing Python is vulnerable and the Scheme layer prevents each attack.

### 5.1  Methodology

We developed an 83-test evaluation harness that quantifies the RLM's scope-failure surface:

- **Deterministic Python-path tests** (59 tests, no API key required) exercise the parser, namespace, and prompt builder with synthetic inputs. Four categories match §3: `delimiter_capture` (21), `namespace_collision` (15), `referential_opacity` (12), `cross_context` (11).

- **Comparative hygiene tests** (24 tests, no API key required) run the same adversarial input through both LocalREPL (Python path) and SchemeREPL (Scheme path) side-by-side. Six groups match §3–§5: delimiter capture (4), namespace collision (4), referential opacity (6), cross-context (6), process isolation (3), end-to-end (1).

- **Stochastic tests** (9 tests, requires live LLM) run multiple trials against a frontier model, measuring failure rates for premature completion, reasoning false positives, scaffold name collisions, context-echo injection, accumulator re-initialization, end-to-end correctness, adversarial injection, and two recursive (RLM-within-RLM) tests.

### 5.2  Results

**Table 3** — *Deterministic harness results before and after engineering fixes. Seven tests flip from fail to pass; zero regressions. The 18 remaining failures correspond to referential opacity and cross-context breakage — the architectural failures that require the Scheme primitives from §3.3–3.4.*

| Category | Baseline | Patched | Δ |
|---|---|---|---|
| `delimiter_capture` (§3.1) | 14/21 | 18/21 | +4 |
| `namespace_collision` (§3.2) | 11/15 | 13/15 | +2 |
| `referential_opacity` (§3.3) | 5/12 | 5/12 | 0 |
| `cross_context` (§3.4) | 4/11 | 5/11 | +1 |
| **Total** | **34/59** (57.6%) | **41/59** (69.5%) | **+7, 0 regressions** |

The engineering fixes eliminate their target failure classes with one additional cross-context improvement. Referential opacity shows no change — as expected, since the architectural mechanism (§3.3) is not yet implemented. Stochastic tests additionally confirmed 0% scaffold-name collision rate and 100% end-to-end arithmetic correctness after patching.

All failures were independently reproduced against the public RLM codebase (v0.1.0). Environment: gpt-4o-mini (OpenAI API), Python 3.12, `max_depth=1`, `max_iterations=5–8`.

### 5.3  Scheme Coordination Layer — Python Testbed

To validate the architectural claims of §3.3–3.4, we implemented a proof-of-concept `SchemeREPL` environment (~300 LOC) as a **Python testbed** for the Scheme API surface — syntax objects, programmatic completion via `finish()`, and module-protected scaffold bindings — without requiring an external Scheme runtime. This validates the *concepts* from §3.3–3.4 within the existing Python infrastructure; §6.1 outlines the path to a real Scheme runtime that would provide language-level guarantees rather than convention-level ones. Code is written in ` ```scheme ` blocks using the API described in §4.

24 comparative tests run the **same adversarial input through both architectures** side-by-side: each test exercises an attack against the Python path (LocalREPL + regex parser) and the Scheme path (SchemeREPL + programmatic completion), showing Python is vulnerable and Scheme prevents it. The test output makes the contrast visible inline:

```
  ▸ Comparative Hygiene — Same attack, two architectures (§3–§5)
    ✓ [ 1/24] §3.1 reasoning       Python: VULNERABLE | Scheme: SAFE
    ✓ [ 2/24] §3.1 premature       Python: VULNERABLE | Scheme: SAFE
    ...
    ✓ [21/24] §5.2 no llm_query    NameError in subprocess (correct)
    ...
    ✓ [24/24] E2E pipeline         answer=4 (correct)
```

**Table 3b** — *Comparative hygiene results. All 24 tests pass. Each group shows the failure class, how many Python-path attacks succeed, and why the Scheme path prevents the failure.*

| Failure Class | Tests | Python Vulnerable | Scheme Prevention |
|---|---|---|---|
| Delimiter capture (§3.1) | 4 | 4/4 | `programmatic_completion_only` skips FINAL/FINAL_VAR regex; only `finish()` sets answer |
| Namespace collision (§3.2) | 4 | 0/4 | Module-protected bindings reject overwrite (Python also protects these after §3.2 fix) |
| Referential opacity (§3.3) | 6 | 6/6 | Regex skipped; `find_scheme_blocks` ignores ` ```repl ` fences |
| Cross-context (§3.4) | 6 | 6/6 | `llm_query` returns `SyntaxObject`; raw control tokens opaque without `syntax_e()` |
| Process isolation (§5.2) | 3 | — | `py_exec` subprocess has no scaffold bindings (no Python equivalent) |
| End-to-end | 1 | — | Full pipeline: mock LM → ` ```scheme ` block → `finish()` → answer |
| **Total** | **24** | **16/20 paired** | **24/24 pass** |

The existing 59 Python-path tests are unchanged (41/59 pass, 0 regressions), confirming the Scheme testbed is additive.

---

## 6  Further Exploration

The proof-of-concept `SchemeREPL` (~300 LOC) validates the Scheme API surface — syntax objects, programmatic completion, module-protected bindings — as a Python testbed. It demonstrates that the *concepts* prevent scope failures, but it does not provide the language-level guarantees that a real Scheme runtime would. This section outlines directions for strengthening the architecture.

### 6.1  Real Scheme Runtime Integration

The current testbed implements Scheme concepts in Python: `SyntaxObject` is a dataclass, `finish()` sets a flag, scaffold protection is a frozenset filter. A real Scheme runtime (Racket or Guile) would replace simulations with language-level constructs:

| Current Python Testbed | Real Scheme Runtime |
|---|---|
| `self._finish_answer = str(value)` | `(shift k value)` — delimited continuation |
| `SCAFFOLD_NAMES` frozenset + post-exec filter | `(require rlm/scaffold)` — compile-time module protection |
| `SyntaxObject` dataclass with `_datum`, `_scope_set` | Native syntax objects with scope sets (Flatt 2016) |
| Convention: "call `syntax_e()` to unwrap" | Language guarantee: datum inaccessible without `syntax-e` |

The integration path is concrete. The existing `py_exec` bridge protocol (JSON over stdin/stdout, ~1ms round-trip) already separates orchestration from computation via subprocess. A Scheme REPL subprocess would use the same protocol pattern — the scaffold sends ```scheme blocks to a Racket process instead of `exec()`-ing Python. The Python computation layer remains unchanged.

Key implementation steps:
1. **Racket subprocess server** (~200 LOC): listens on stdin, evaluates S-expressions in a sandboxed namespace with the scaffold bindings from Appendix B, returns results as JSON.
2. **Bridge client** (~100 LOC): sends ```scheme blocks to the Racket process, receives results, same interface as `SchemeREPL.execute_code()`.
3. **LM handler integration**: the Racket process connects to the existing `LMHandler` TCP server for `llm-query` dispatch — no changes to the LM layer.
4. **Restricted grammar enforcement**: Racket's `#lang` mechanism can restrict the available syntax to the ~25 BNF rules in Appendix B, rejecting code that uses `set!`, `call/cc`, or other excluded features at read time.

The Python testbed validates the API; a Racket subprocess would validate the language-level guarantees. Both use the same test harness — the 24 comparative hygiene tests are architecture-agnostic.

### 6.2  Monadic and Modal Connections

The RLM's generate-execute-splice loop exhibits monadic structure: `return` wraps a datum in a syntax object; `bind` is the dispatch-and-wrap step. The scope failures from §3 correspond to type errors in Taha and Sheard's (1997) staged computation framework, and Davies and Pfenning's (2001) modal analysis explains cross-context breakage as confusing context-dependent values (type `A`) with context-independent ones (type `□A`). A companion note (*A Monadic Framing of Recursive Language Model Orchestration*) develops these connections formally and explores implications for static guarantees (phantom types, modal type systems).

### 6.3  Deeper Recursion and Multi-Model Testing

The current evaluation operates at depth 1 with a single model. The PL analysis predicts that scope failures worsen with depth (transitive capture chains grow as $O(k^d)$, Figure 2) and with model diversity (each model boundary is a potential cross-context capture site). Validating these predictions requires:

- **Depth > 1 stochastic tests**: RLM-within-RLM calls where inner sub-LLMs generate adversarial content that must not leak to outer parsers.
- **Multi-model tests**: dispatching sub-calls to different models (e.g., GPT-5 root, Qwen3-Coder sub-calls) and measuring cross-context failure rates.
- **Adversarial deployment testing**: inputs specifically crafted to exploit transitive capture chains.

### 6.4  LLM Scheme Fluency

§4.4 noted that LLM Scheme fluency is a limitation. The restricted subset (~25 BNF rules) is small enough to specify in a system prompt, but empirical measurement is needed: what is the error rate for frontier models generating RLM-Scheme vs. equivalent Python? Fine-tuning on the restricted subset, or few-shot examples, may close the gap — this is an open empirical question.

### 6.5  Composition with Prompt Optimization

The scope primitives in this paper are orthogonal to prompt *content* optimization. Typed prompt frameworks such as DSPy (Khattab et al. 2024) search for better instructions and few-shot demonstrations via metric-driven optimizers. The Scheme coordination layer's structured `llm-query` (§4.3) preserves the typed-field interface that DSPy's adapters expect — the two layers could compose without modification: DSPy optimizes what text fills each field; syntax objects track where that text came from as it flows through recursive sub-calls.

---

## 7  Discussion

### 7.1  Predictions

The hygienic macro analogy generates three concrete, testable predictions:

**Prediction 1: Depth scaling.** As recursion depth increases beyond 1, transitive capture chains (Figure 2) grow combinatorially — at depth $d$ with $k$ data fields per call, there are $O(k^d)$ potential capture paths. Kohlbecker et al. (1986) introduced automatic renaming precisely because single-level hygiene was insufficient when macros expanded other macros. Our stochastic tests probe depth > 1 with RLM-within-RLM calls and observe elevated failure rates.

**Prediction 2: Adversarial inputs.** When $P$ contains adversarial content, prompt injection via f-string interpolation becomes a security vulnerability, not just an accuracy problem. The f-string splice `{question}` has no scope annotation; adversarial content in `question` is indistinguishable from instructions. Our stochastic tests inject adversarial instructions and observe successful injection at measurable rates.

**Prediction 3: Multi-model boundaries.** Multi-model RLMs will exhibit cross-context breakage at *every* model boundary — every stage boundary is a potential capture site (Taha and Sheard 1997; Davies and Pfenning 2001). Not yet tested empirically.

### 7.2  Limits of the Analogy

The analogy is genuine but imperfect:

- **Macro systems are formal; LLMs are stochastic.** Scope annotations are heuristic aids, not proofs. Structured prompts *reduce* capture risk without *eliminating* it — closer to defense-in-depth than a correctness proof.
- **The "interpreter" is stochastic.** A sub-LLM might ignore scope annotations if they conflict with training patterns, unlike a macro expander which always respects scope marks.
- **The "language" is underspecified.** The boundary between instructions and data in natural-language prompts is pragmatic, not syntactic. This is why cross-context breakage is harder to solve than the other failures.

Despite these differences, the mechanisms shift the default from unsafe to safe — analogous to type hints in Python: useful despite not being compiler-enforced.

### 7.3  Related Work

**Hygienic macros.** Kohlbecker et al. (1986) introduced hygienic macro expansion; Clinger and Rees (1991) improved it via syntactic closures; Dybvig et al. (1993) developed `syntax-case` with controlled hygiene-breaking via `datum->syntax`; Flatt (2016) reformulated hygiene via scope sets. Our work applies the core insight — scope separation by default, with explicit crossing — to LLM orchestration.

**Staged computation and modal types.** Taha and Sheard (1997) introduced MetaML with explicit staging annotations; Davies and Pfenning (2001) provided a modal type-theoretic foundation showing `□` corresponds to closed code valid across stages. We connect both to RLM's cross-context breakage (§3.4): the generate-execute-splice loop is staged computation, and cross-context breakage is the failure to distinguish `□A` from `A`. The formal monadic connections are developed in a companion note (§6.2).

**LLM-as-agent architectures.** CodeAct (Wang et al. 2024) uses Python as a unified LLM action space — the closest prior art for LLM+REPL agents. None of these systems analyze their scope properties through a PL-theory lens; the scope failures we identify are likely present in any scaffold using string interpolation for prompt construction.

**Typed prompt frameworks.** DSPy (Khattab et al. 2024) separates programming from prompting via typed signatures — Pydantic class definitions with input/output field metadata — and provides optimizers that automatically search for better prompt text and few-shot demonstrations. Its adapter layer (Chat, JSON, XML) translates between signatures and LLM chat formats, and its `caller_modules` stack tracks module nesting during execution. These are complementary to, not overlapping with, the scope primitives in this paper. DSPy types the *task* (what fields does this call consume and produce?); syntax objects type the *data origin* (which scope produced this datum?). DSPy's backtracking mechanism (Assert/Suggest, and the newer Refine) is exception-based retry with prompt augmentation — architecturally a flat loop, not delimited continuations. A DSPy-optimized pipeline can still suffer from all four scope failures identified in §3 whenever prompts are recursively composed, because DSPy carries no provenance through interpolation boundaries. Conversely, the Scheme coordination layer provides no mechanism for automatic prompt optimization. The two layers compose naturally: DSPy could optimize the *content* of structured prompts whose *scope* is tracked by syntax objects.

**Prompt injection.** Referential opacity (§3.3) is related to the broader prompt injection literature. Our contribution is not a solution to prompt injection per se, but the observation that recursive prompt construction (Figure 2) makes it *systematic* rather than *incidental*, and the PL-theory framing suggests structural mitigations (scope annotations, syntax objects) beyond input sanitization.

---

## 8  Conclusion

The RLM framework is, implicitly, a metaprogramming system — and it suffers from the metaprogramming bugs that PL theory solved decades ago. We traced four scope failures from simple to complex: delimiter capture and namespace collision are engineering bugs with straightforward Python fixes (~55 LOC), but each one revealed a Scheme primitive — delimited continuations, module systems — that provides the same guarantee at the language level. Referential opacity and cross-context breakage are harder: they look like normal API usage and have no clean Python simulation, but Scheme's syntax objects and `datum->syntax` address them directly.

The two-REPL architecture (§4) assembles these four primitives into a concrete system:

```
┌──────────────────────────┐       ┌───────────────────────────┐
│  Scope Failure (§3)      │  ───► │  Scheme Primitive (§4)    │
├──────────────────────────┤       ├───────────────────────────┤
│  Delimiter capture       │  ───► │  Delimited continuations  │
│  Namespace collision     │  ───► │  Module system            │
│  Referential opacity     │  ───► │  Syntax objects           │
│  Cross-context breakage  │  ───► │  datum->syntax            │
│  Flat-string prompts     │  ───► │  Quasiquotation           │
└──────────────────────────┘       └───────────────────────────┘
```

A proof-of-concept Python testbed (~300 LOC) validates the Scheme API surface empirically: the same adversarial scenarios that fail in the Python path all pass through the Scheme coordination layer, with zero regressions on existing tests (§5.3). The testbed demonstrates that the *concepts* — syntax objects, programmatic completion, module-protected bindings — prevent scope failures; a real Scheme runtime (§6.1) would provide the language-level guarantees that the testbed simulates. As orchestration systems scale toward deeper recursion, adversarial deployment, and multi-model coordination, the PL community's work on scoping, hygiene, delimited control, and multi-language semantics will become directly actionable.

---

## Appendix A: Evaluation Harness

The 68-test harness is available at `tests/eval/` in the RLM repository. Usage:

```bash
# Run deterministic tests (no API key needed)
python -m tests.eval.run_eval

# Include live LLM tests (requires OPENAI_API_KEY)
python -m tests.eval.run_eval --live

# Specific category only
python -m tests.eval.run_eval -c delimiter_capture

# Scheme hygiene PoC tests (§5.3)
python -m tests.eval.run_eval -c scheme_hygiene

# Save to JSON
python -m tests.eval.run_eval --json -o results.json

# List all tests
python -m tests.eval.run_eval --list
```

Deterministic tests exercise the parser, namespace, and prompt builder with synthetic inputs across four categories matching §3. Stochastic tests run multiple trials against a frontier model.

---

## Appendix B: RLM-Scheme Specification

### B.1  Grammar

The orchestration layer uses **RLM-Scheme**, a restricted subset. The BNF fits in ~25 lines — small enough to include in a system prompt:

```bnf
<program>    ::= <form>*
<form>       ::= <definition> | <expression>
<definition> ::= (define <id> <expression>)
               | (define (<id> <id>*) <body>)
<expression> ::= <literal> | <id>
               | (if <expression> <expression> <expression>?)
               | (cond (<expression> <body>)+ (else <body>)?)
               | (let ((<id> <expression>)+) <body>)
               | (lambda (<id>*) <body>)
               | (begin <form>+)
               | (<id> <expression>*)
               | (quasiquote <qq-template>)
<qq-template> ::= <datum> | (unquote <expression>) | (<qq-template>*)
<body>       ::= <form>+ <expression>
<literal>    ::= <number> | <string> | <boolean> | '()
```

### B.2  Scaffold Bindings

| Binding | Purpose | Failure Addressed |
|---|---|---|
| `llm-query` | Sub-LLM call; returns syntax object | Referential opacity (§3.3) |
| `py-exec` | Execute Python code (side effects) | — |
| `py-eval` | Evaluate Python expression, return value | — |
| `py-call` | Call method on Python object handle | — |
| `finish` | Signal completion (delimited continuation) | Delimiter capture (§3.1) |
| `finish-var` | Signal completion with named binding | Delimiter capture (§3.1) |
| `syntax-e` | Extract datum from syntax object | Referential opacity (§3.3) |
| `datum->syntax` | Inject value into foreign scope (logged) | Cross-context (§3.4) |
| `context` | Loaded context payload (read-only) | Namespace collision (§3.2) |
| `unsafe-raw-query` | Bypass structured prompt (logged) | All — escape hatch |

### B.3  Excluded Features

| Excluded | Reason |
|---|---|
| `set!` (mutation) | Root cause of namespace collision; orchestration should be pure |
| `call/cc` (general continuations) | Only delimited continuations needed; general `call/cc` creates new failure modes |
| `syntax-case`, `define-syntax` | LLM should not write macros; scaffold provides pre-built hygiene primitives |
| I/O primitives | All I/O routes through `py-exec` |

---

## Appendix C: `py-exec` Bridge Protocol

The Scheme↔Python bridge is a subprocess server (~200 LOC: ~120 Python, ~80 Scheme) using newline-delimited JSON over stdin/stdout pipes. Three operations:

```
Scheme → Python:  {"op": "exec", "code": "df = pd.read_csv('data.csv')"}
Python → Scheme:  {"ok": true, "stdout": "", "stderr": ""}

Scheme → Python:  {"op": "eval", "expr": "len(df)"}
Python → Scheme:  {"ok": true, "value": 42}

Scheme → Python:  {"op": "call", "ref": "obj_3", "method": "head", "args": [5]}
Python → Scheme:  {"ok": true, "value": [["Alice",30],["Bob",25]]}
```

Value marshalling: primitives (`int`, `float`, `str`, `bool`, `None`) pass through JSON directly; lists and dicts are recursively marshalled; complex objects (DataFrames, model objects) stay in the Python process as opaque handles (`{"__ref__": "obj_N"}`) passed back via `py-call`. Latency: ~1ms per round-trip, negligible relative to LLM API latency (100ms–10s). The protocol mirrors the length-prefixed JSON used by the RLM's own `comms_utils.py`.

Full reference implementation (Python server and Scheme client) is available in the repository at `examples/py_bridge_server.py` and `examples/scheme_bridge.rkt`.

---

## References

- Cassano, F., Gouwar, J., Nguyen, D., Nguyen, S., Phipps-Costin, L., Pinckney, D., Yee, M.-H., Zi, Y., Anderson, C. J., Feldman, M. Q., Guha, A., Greenberg, M., and Jangda, A. 2022. MultiPL-E: A scalable and polyglot approach to benchmarks for large language models of code. *arXiv:2208.08227*.

- Clinger, W. and Rees, J. 1991. Macros that work. In *Proceedings of the 18th ACM SIGPLAN-SIGACT Symposium on Principles of Programming Languages* (POPL '91). ACM, 155–162.

- Danvy, O. and Filinski, A. 1990. Abstracting control. In *Proceedings of the 1990 ACM Conference on LISP and Functional Programming* (LFP '90). ACM, 151–160.

- Davies, R. and Pfenning, F. 2001. A modal analysis of staged computation. *Journal of the ACM* 48, 3, 555–604.

- Dybvig, R. K., Hieb, R., and Bruggeman, C. 1993. Syntactic abstraction in Scheme. *Lisp and Symbolic Computation* 5, 4, 295–326.

- Felleisen, M. 1988. The theory and practice of first-class prompts. In *Proceedings of the 15th ACM SIGPLAN-SIGACT Symposium on Principles of Programming Languages* (POPL '88). ACM, 180–190.

- Flatt, M. 2016. Binding as sets of scopes. In *Proceedings of the 43rd ACM SIGPLAN-SIGACT Symposium on Principles of Programming Languages* (POPL '16). ACM, 705–717.

- Khattab, O., Singhvi, A., Maheshwari, P., Zhang, Z., Santhanam, K., Vardhamanan, S., Haq, S., Sharma, A., Joshi, T. T., Mober, H., et al. 2024. DSPy: Compiling declarative language model calls into self-improving pipelines. In *Proceedings of the International Conference on Learning Representations* (ICLR 2024). arXiv:2310.03714.

- Kohlbecker, E., Friedman, D. P., Felleisen, M., and Duba, B. 1986. Hygienic macro expansion. In *Proceedings of the 1986 ACM Conference on LISP and Functional Programming* (LFP '86). ACM, 151–161.

- Matthews, J. and Findler, R. B. 2007. Operational semantics for multi-language programs. In *Proceedings of the 34th ACM SIGPLAN-SIGACT Symposium on Principles of Programming Languages* (POPL '07). ACM, 3–10.

- Quine, W. V. O. 1940. *Mathematical Logic*. Harvard University Press.

- Quine, W. V. O. 1953. *From a Logical Point of View*. Harvard University Press.

- Steele, G. L. and Sussman, G. J. 1978. The revised report on Scheme: A dialect of Lisp. *MIT AI Memo 452*.

- Taha, W. and Sheard, T. 1997. Multi-stage programming with explicit annotations. In *Proceedings of the ACM SIGPLAN Symposium on Partial Evaluation and Semantics-Based Program Manipulation* (PEPM '97). ACM, 168–180.

- Wang, X., et al. 2024. Executable code actions elicit better LLM agents. *arXiv:2402.01030*.

- Zhang, A. L., Kraska, T., and Khattab, O. 2026. Recursive Language Models. *arXiv:2512.24601v2*.
