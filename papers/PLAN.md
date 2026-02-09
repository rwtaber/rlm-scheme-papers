# Paper Organization Plan

## Directory Structure

```
papers/
  PLAN.md          <- this file
  README.md        <- updated index
  pl/              <- Programming Language theory papers
    pdf/           <- original PDFs
    md/            <- OCR'd markdown (cleaned)
  ml/              <- ML/LLM papers (RLM, CodeAct, MultiPL-E)
    pdf/           <- original PDFs
    md/            <- markdown conversions
  dspy/            <- DSPy-related papers
    pdf/           <- original PDFs
    md/            <- markdown conversions
```

## Paper Classification

### PL Papers (`papers/pl/`)

Core programming-language theory papers cited in the main paper.

| File | Citation | Role in Paper |
|------|----------|---------------|
| `kohlbecker_1986_hygienic` | Kohlbecker et al. 1986 | Core analogy: hygienic macro expansion |
| `felleisen_1988_prompts` | Felleisen 1988 | Delimited continuations (`shift`/`reset`) |
| `danvy_filinski_1990_control` | Danvy & Filinski 1990 | Abstracting control operators |
| `dybvig_1993_syntactic_abstraction` | Dybvig et al. 1993 | Syntax objects, scope sets |
| `steele_sussman_1978_scheme` | Steele & Sussman 1978 | Scheme language foundation |
| `flatt_2016_scope_sets` | Flatt 2016 | Modern scope-set model |
| `taha_sheard_1997_metaml` | Taha & Sheard 1997 | Multi-stage programming, MetaML |
| `davies_pfenning_2001_modal` | Davies & Pfenning 2001 | Modal types for staged computation |
| `matthews_findler_2007_multilang` | Matthews & Findler 2007 | Multi-language semantics |
| `filinski_1994_monads` | Filinski 1994 | Representing monads (companion note) |
| `moggi_1991_monads` | Moggi 1991 | Notions of computation (companion note) |
| `wadler_1995_monads` | Wadler 1995 | Monads tutorial (companion note) |

### ML Papers (`papers/ml/`)

Machine learning and LLM papers.

| File | Citation | Role |
|------|----------|------|
| `zhang_2026_rlm` | Zhang, Kraska, Khattab 2026 | Primary subject: Recursive Language Models |
| `wang_2024_codeact` | Wang et al. 2024 | Related work: executable code actions |
| `cassano_2022_multiple` | Cassano et al. 2022 | Related work: MultiPL-E benchmarks |

### DSPy Papers (`papers/dspy/`)

To be acquired. Khattab co-authored both DSPy and RLM. DSPy and this paper operate at
different layers of the same stack — DSPy optimizes prompt *content*, this paper tracks
prompt *scope*. They are complementary, not overlapping. See detailed comparison below.

| File | Citation | Status |
|------|----------|--------|
| `khattab_2024_dspy` | Khattab et al. 2024 (arXiv:2310.03714) | To download |

### DSPy vs. This Paper — Detailed Technical Comparison

Based on source-level analysis of github.com/stanfordnlp/dspy (Feb 2026).

**What DSPy actually is:** A typed prompt construction framework with a PyTorch-inspired
module system for parameter discovery and optimization. Signatures are Pydantic `BaseModel`
subclasses (not string templates) with typed fields, immutable-by-replacement. Adapters
(Chat/JSON/XML/TwoStep) translate between signatures and LLM chat formats. Optimizers
(BootstrapFewShot, MIPRO, COPRO, GRPO) search for better few-shot demos, instructions,
or even weight updates.

**Layer diagram:**

```
DSPy's layer:    "What prompt TEXT works best?"
                  Signature → Optimizer → better demos/instructions
                              │
                              │ produces a prompt
                              ▼
This paper's     "When this prompt is RECURSIVELY COMPOSED into
layer:            sub-LLM calls, does scope survive?"
                  Syntax objects → scope tracking → hygiene
```

**Concept-by-concept comparison:**

| Aspect | DSPy | This Paper | Same? |
|--------|------|------------|-------|
| **Core abstraction** | Typed signatures (Pydantic classes with input/output field metadata) | Syntax objects (data tagged with scope provenance) | No — signatures type the *task*; syntax objects type the *data origin* |
| **Backtracking** | Exception-based retry with prompt augmentation (`dspy.Assert` raises, `Retry` catches, augments signature with `past_answer` + `feedback` fields, retries). Newer `dspy.Refine` uses meta-LLM feedback. Both are flat retry loops. | Delimited continuations (`shift`/`reset`) — capture "the rest of the computation" as a first-class value | No — DSPy retries the *same call with better prompt*; continuations are *structured control flow* |
| **Composition** | Plain Python method calls; `caller_modules` stack (ContextVar) tracks nesting for observability/usage-attribution only | Quasiquotation + scope tracking; every splice carries provenance through the pipeline | No — DSPy tracks *which module is running*; this paper tracks *where each datum came from* |
| **Multi-model** | `dspy.context(lm=...)` thread-safe switching; `TwoStepAdapter` uses two LMs; no cross-model adaptation | `datum->syntax` explicit scope injection; modal type distinction (`A` vs `□A`) | No — DSPy can *switch* models but doesn't handle *cross-model context mismatch* |
| **Data/instruction separation** | Adapter format markers (`[[ ## field ## ]]`, XML tags, JSON structure) provide surface-level separation in prompt text | Syntax objects with scope sets — boundary survives past interpolation and through transitive sub-call chains | No — DSPy separates at the *prompt format* level; this paper separates at the *data structure* level |
| **Optimization** | BootstrapFewShot/MIPRO/COPRO/GRPO search for better prompts and demos | Nothing — out of scope | DSPy's core contribution has no analogue here |
| **Namespace protection** | None — modules share `dspy.settings` context; no isolation between modules | Module-protected scaffold bindings; overwrite is a compile-time error in Scheme | Only this paper addresses this |
| **Provenance** | `caller_modules` stack records which module is active; `Prediction._completions` stores raw LM output; no origin tracking on field values | Syntax objects carry full scope set: which model, which iteration, which scope produced each datum | Only this paper addresses this |
| **Recursion** | Supported (ReAct, CodeAct, ProgramOfThought loop internally); `caller_modules` grows with depth; no scope isolation between levels | Core concern — transitive capture chains grow O(k^d); syntax objects prevent scope leaking across recursive boundaries | Both handle recursion, but DSPy doesn't isolate scope across recursive levels |

**What DSPy has that looks like hygiene but isn't:**
- `caller_modules` stack — tracks nesting for observability, not for scope enforcement
- `ContextVar`-based `dspy.context()` — thread-safe dynamic scoping for settings, not for data provenance
- Input/output field tags on signatures — marks field direction, not field origin
- Immutable-by-replacement signatures — prevents cross-module mutation, but not capture
- Demo leakage prevention in BootstrapFewShot — removes current example from teacher demos during bootstrapping

**Key insight:** DSPy's `caller_modules` stack is the closest thing to scope tracking in
any mainstream LLM framework. But it tracks *which module is active* (for usage attribution
and callbacks), not *where each piece of data came from* (which is what prevents capture
in the PL sense). The distinction is: DSPy knows "ChainOfThought is calling Retrieve",
but it doesn't know "this string in Retrieve's prompt originated from the user's input
and should not be interpreted as an instruction."

**Verdict:** The original assessment was fair but understated DSPy's sophistication.
DSPy is not "just prompt templates + auto-retry" — its signatures are real typed Pydantic
classes, its adapters handle format portability, and its ContextVar-based settings provide
genuine dynamic scoping. But it has no formal notion of hygiene: no provenance tracking,
no capture avoidance, no data/instruction boundary that survives interpolation. The two
systems are complementary — DSPy could benefit from this paper's scope tracking, and this
paper's architecture could benefit from DSPy's optimization layer.

## OCR Quality Assessment

Each PL paper markdown was sampled for OCR quality:

| File | Quality | Issues |
|------|---------|--------|
| `taha_sheard_1997_metaml.md` | **Fixed + Formatted** | 740+ word-break fixes; 35 code blocks (27 SML + 5 generic + 3 formal-rule Unicode sections); complete fencing |
| `felleisen_1988_prompts.md` | **Fixed + Formatted** | 80+ OCR edits + 59 fenced code blocks; CEK machine rules, reduction rules, Scheme code |
| `kohlbecker_1986_hygienic.md` | **Fixed + Formatted** | 50+ OCR edits + 26 fenced code blocks; BNF grammar, Figures, appendix (garbled) |
| `danvy_filinski_1990_control.md` | **Formatted** | 78 fenced code blocks; denotational semantics, CPS translations, type rules |
| `dybvig_1993_syntactic_abstraction.md` | **Fixed + Formatted** | 68 fenced code blocks; italic word-break artifacts fixed; all syntax-case/define-syntax examples |
| `steele_sussman_1978_scheme.md` | **Fixed + Formatted** | 45 fenced code blocks (BNF grammar, Scheme code, macro definitions); auto-fenced via PDF-to-image vision comparison |
| `flatt_2016_scope_sets.md` | **Fixed + Formatted** | 289 bracket-notation fixes; §6 corruption note added; 38 code blocks |
| `davies_pfenning_2001_modal.md` | **Fixed + Formatted** | 252 bracket-artifact fixes; duplicated paragraphs removed; 77 code blocks |
| `matthews_findler_2007_multilang.md` | **Good** | Clean OCR; 2 code blocks; operational semantics rules not yet fenced |
| `filinski_1994_monads.md` | **Fixed + Formatted** | Full reconstruction; 14 SML code blocks (already present) |
| `moggi_1991_monads.md` | **Good** | Clean OCR; no code fences yet |
| `wadler_1995_monads.md` | **Fixed + Formatted** | 110 fenced Haskell code blocks; italic code formatting converted to fenced blocks via PDF-to-image vision comparison |

## OCR Fix Strategy

1. **Read each markdown** and assess quality
2. **Cross-reference with PDF** where needed (use PDF reader for specific pages)
3. **Fix priorities:**
   - P0: Papers directly cited in main paper sections (kohlbecker, felleisen, dybvig, flatt, danvy_filinski, matthews_findler, davies_pfenning, taha_sheard, steele_sussman)
   - P1: Companion note papers (filinski, moggi, wadler)
4. **Fix types:**
   - Deduplicate repeated content (taha_sheard)
   - Fix character substitutions (e→~, t→&, etc.)
   - Fix broken spacing ("Mat t hias" -> "Matthias")
   - Fix author names (these matter most for citations)
   - Preserve mathematical notation where possible
   - Do NOT rewrite content — only fix OCR errors

## Execution Order

1. Move files to categorized directories ✅ (done — pl/ and ml/ populated)
2. Fix OCR in PL paper markdowns (worst first)
3. Update README.md with new structure
4. Fetch DSPy paper (separate task)

---

## Top PL Paper Summary Improvement Plan

### Goal
Fix OCR quality so each markdown is usable as a reference when writing/revising the main paper. Priority order matches citation importance to the paper's argument.

### Priority Tiers

**Tier 1 — Core argument papers (fix first)**
These are cited in the paper's central Table 1 mapping and §3 fixes.

| Paper | Current Quality | Key Fix Work |
|-------|----------------|--------------|
| `taha_sheard_1997_metaml` | **Terrible** — abstract duplicated 3×, garbled throughout | Full re-OCR from PDF; deduplicate; reconstruct abstract, intro, §2–§4 |
| `kohlbecker_1986_hygienic` | **Decent** — minor artifacts | Fix author name ("Kohibecker"→"Kohlbecker"), "prostammer"→"programmer", "e~tension"→"extension" |
| `felleisen_1988_prompts` | **Moderate** — spacing + char substitution | Fix "Mat t hias"→"Matthias", "promp&"→"prompt", "baaed"→"based", "no2"→"not", "X,-C-calculus"→"λ-C-calculus" |
| `dybvig_1993_syntactic_abstraction` | **Good** — clean OCR | Spot-check; likely minimal fixes |

**Tier 2 — Architecture papers (fix second)**
Cited for the two-REPL design and module/scope justification.

| Paper | Current Quality | Key Fix Work |
|-------|----------------|--------------|
| `flatt_2016_scope_sets` | **Good** | Spot-check only |
| `matthews_findler_2007_multilang` | **Unknown** | Assess; fix as needed |
| `steele_sussman_1978_scheme` | **Unknown** | Assess; this is an old MIT AI Memo — may have unique OCR issues |
| `danvy_filinski_1990_control` | **Unknown** | Assess; fix as needed |

**Tier 3 — Companion note papers (fix last)**
Only cited in the monadic framing companion note.

| Paper | Current Quality | Key Fix Work |
|-------|----------------|--------------|
| `filinski_1994_monads` | **Unknown** | Assess |
| `moggi_1991_monads` | **Unknown** | Assess |
| `wadler_1995_monads` | **Unknown** | Assess |
| `davies_pfenning_2001_modal` | **Unknown** | Assess; also cited in §3.4 of main paper |

### Process Per Paper

1. Read the markdown, note quality issues
2. Cross-reference against the PDF for garbled sections (use PDF reader on specific pages)
3. Fix OCR errors — do NOT rewrite content, only correct artifacts
4. Update the OCR Quality Assessment table above with final quality rating
5. For `taha_sheard`: this needs a full reconstruction — the markdown is unusable as-is

### Success Criteria

- Every Tier 1 paper readable without guessing at garbled text
- Author names correct in all papers (matters for citations)
- Mathematical notation preserved where feasible
- No content rewriting — only OCR error correction

---

## Markdown Formatting Status

| Title | Authors | Year | File | Conversion Accuracy | Importance to Paper | Key Issues |
|-------|---------|------|------|:-------------------:|:-------------------:|------------|
| Multi-Stage Programming with Explicit Annotations | Taha & Sheard | 1997 | `taha_sheard_1997_metaml.md` | 7.5 | Critical | 740+ word-break fixes; 35 fenced blocks (SML code, formal rules, Figure 2 table, appendix); remaining OCR noise in references section |
| Binding as Sets of Scopes | Flatt | 2016 | `flatt_2016_scope_sets.md` | 7.5 | Critical | 289 bracket-notation fixes ({} and scope names); §6 formal model has corrupted custom-font symbols (note added); 38 code blocks present |
| A Modal Analysis of Staged Computation | Davies & Pfenning | 2001 | `davies_pfenning_2001_modal.md` | 7.5 | High | 252 bracket-artifact fixes (λ□→e calculus names, primes); duplicated paragraphs removed; 77 code blocks; some operational-semantics rules still garbled |
| Abstracting Control | Danvy & Filinski | 1990 | `danvy_filinski_1990_control.md` | 8.5 | High | 78 fenced code blocks; denotational semantics and CPS translations; clean |
| Syntactic Abstraction in Scheme | Dybvig, Hieb & Bruggeman | 1993 | `dybvig_1993_syntactic_abstraction.md` | 8.8 | High | 68 fenced code blocks; italic word-break artifacts fixed; verified against PDF |
| The Theory and Practice of First-Class Prompts | Felleisen | 1988 | `felleisen_1988_prompts.md` | 7.5 | High | 80+ OCR fixes; 59 fenced code blocks; residual two-column merge artifacts in body text |
| Hygienic Macro Expansion | Kohlbecker et al. | 1986 | `kohlbecker_1986_hygienic.md` | 7.0 | Critical | 50+ OCR fixes; 26 fenced code blocks; Appendix A (Lisp source) severely garbled |
| Revised Report on Scheme | Steele & Sussman | 1978 | `steele_sussman_1978_scheme.md` | 8.5 | Medium | 45 fenced code blocks (BNF, Scheme code, macros); auto-fenced via vision |
| Operational Semantics for Multi-Language Programs | Matthews & Findler | 2007 | `matthews_findler_2007_multilang.md` | 8.0 | Medium | Clean OCR; 2 code blocks; operational semantics not yet fenced |
| Representing Monads | Filinski | 1994 | `filinski_1994_monads.md` | 9.0 | Low | Full reconstruction; 14 SML code blocks; clean |
| Notions of Computation and Monads | Moggi | 1991 | `moggi_1991_monads.md` | 8.0 | Low | Clean OCR; no code fences yet |
| Monads for Functional Programming | Wadler | 1995 | `wadler_1995_monads.md` | 8.5 | Low | 110 Haskell code blocks; italic→fenced conversion via vision |

### Known Remaining Issues

**`taha_sheard_1997_metaml`** — Complete formatting
- 35 fenced code blocks: 27 SML code blocks (iprod family, match functions, CPS match, generated code outputs, back/forth, beta reduction, appendix), 5 generic blocks (reduction sequence, Escape Opt rules, Figure 2 table, rewriting rules, derivation), 3 formal-rule sections (Domains, Static Semantics, Dynamic Semantics with reconstructed Unicode).
- 740+ word-break replacements applied via Python scripts. References section still has spacing artifacts in author names and titles.

**`flatt_2016_scope_sets`** — Section 6 formal model corruption
- §6 grammar definitions, inference rules, and reduction rules contain U+FFFD replacement characters from undecodable custom PDF fonts. A corruption note directs readers to the original PDF. Prose text in §6 is readable.

**`kohlbecker_1986_hygienic`** — Appendix corruption
- Appendix A (Lisp source code for the hygienic expansion algorithm) is severely garbled from OCR. Wrapped in a code block with a note, but the content itself is mostly unreadable.

**`davies_pfenning_2001_modal`** — Operational semantics artifacts
- Some operational semantics rules (§3) still have bracket artifacts in substitution notation. The calculus name λ□→e and prose text are now clean.

**`felleisen_1988_prompts`** — Two-column merge artifacts
- Residual artifacts from OCR merging the two-column PDF layout. Text is readable but occasionally has sentence fragments from the adjacent column.

### Formatting Conventions

- **Scheme/Racket code**: ` ```scheme ` or ` ```racket `
- **SML/MetaML code**: ` ```sml `
- **Haskell code**: ` ```haskell `
- **Formal rules / inference rules / BNF**: ` ``` ` (generic, no language tag)
- **Inline code**: single backticks for identifiers, operators, short expressions
- **Bold keywords in lists**: `- **Name** (\`operator\`)` pattern for operator descriptions
