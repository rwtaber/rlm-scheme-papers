# rlm-scheme Usage Report: Full-Page PDF-to-Markdown Quality Grading

Report on using the rlm-scheme MCP tool to comprehensively grade and improve
all 13 academic paper PDF-to-markdown conversions by analyzing every page.

---

## Task

Grade the quality of PDF-to-markdown conversions for 13 academic papers by
comparing every PDF page against the corresponding markdown text. Fix all
papers scoring below 8.0/10 average. Report on what worked and what failed.

## Scale

| Metric | Value |
|--------|------:|
| Papers graded | 13 |
| Total PDF pages | 333 |
| Grading chunks (5 pages each) | 74 |
| Sub-model calls (total) | 135 |
| Tokens consumed | 511,886 |
| Prompt tokens | 493,934 |
| Completion tokens | 17,952 |
| Rate-limited chunks | 25 (34%) |
| Retry batches needed | 10 |

## Operations Used

| Operation | Count | Purpose |
|-----------|------:|---------|
| `py-exec` / `py-set!` | 50+ | PDF extraction, file I/O, regex fixes, data marshaling |
| `py-eval` | 100+ | Accessing chunk data (image paths, markdown slices) |
| `llm-query-async` | 132 | Parallel vision grading (all pages, all papers) |
| `llm-query-async` (retries) | ~30 | Retrying rate-limited chunks |
| `llm-query` | 3 | Vision-based fix identification for worst papers |
| `llm-query` | 1 | Report synthesis |

---

## What Went Right

### 1. Full-coverage vision grading worked

Every page of every paper was compared against its markdown conversion.
The chunked approach (5 PDF pages + corresponding markdown per call)
produced consistent, detailed grades with specific issue identification.
This was a significant improvement over the previous session which only
checked the first 3 pages.

### 2. Parallel fan-out is genuinely powerful

Launching 12 grading calls in a single `execute_scheme` call:

```scheme
(define h0 (llm-query-async #:instruction grade-instruction
  #:data md-chunk #:images img-paths
  #:model "gpt-4o" #:json #t #:temperature 0.0))
;; ... 11 more parallel calls ...
(define results (map (lambda (h) (syntax-e (await h))) handles))
```

When it worked, grading 12 paper-chunks in the time of 1 call was
transformative for throughput.

### 3. JSON mode produced parseable, consistent grades

`#:json #t` with `#:temperature 0.0` gave deterministic, machine-readable
grades every time. Python could parse, sort, and filter results automatically.

### 4. py-set! + py-exec handled all file operations

pymupdf PDF extraction, regex-based fixes, file I/O, JSON marshaling -- all
went through the Python bridge without issues. `py-set!` eliminated escaping
problems when transferring regex patterns and large text blocks.

### 5. Vision model correctly identified real issues

The grading model correctly found:
- 8,000+ garbled characters in flatt's section 6 (custom font corruption)
- Missing heading markers across multiple papers
- Page number and header/footer artifacts
- Broken hyphenation from line-wrap artifacts
- U+FFFD replacement characters from encoding failures

### 6. State persistence enabled incremental pipeline

Variables persisted across `execute_scheme` calls: extraction results,
grade data, fix functions. This allowed a natural multi-phase workflow
without re-loading data at each step.

---

## What Went Wrong

### 1. Rate limiting destroyed batch efficiency

Launching 10-14 parallel GPT-4o vision calls with 5 images each hit
OpenAI's rate limits immediately. 25 of 74 chunks (34%) failed on first
attempt. Recovery required 10 retry batches of 3 calls each, plus
individual retries for the most stubborn chunks.

**Impact**: What should have been ~7 parallel batches became 20+ sequential
retry rounds. The rate limiting added significant wall-clock time and token
waste (failed calls still consume prompt tokens).

**Root cause**: rlm-scheme has no rate-limit awareness, no exponential
backoff, and no built-in retry mechanism for `llm-query-async`.

### 2. No iteration primitives made the code extremely repetitive

Scheme `map` works for simple cases, but the grading pipeline needed
to define ~100 individual variables manually:

```scheme
;; This pattern repeated for every single chunk:
(define dy-c0-imgs (py-eval "get_chunk_data(4, 0)['img_paths']"))
(define dy-c0-md (py-eval "get_chunk_data(4, 0)['md_slice']"))
(define dy-h0 (llm-query-async ...))
(define dy-r0 (syntax-e (await dy-h0)))
;; ... times 74 chunks
```

A single `for` loop or `(for-each)` that supported async would have
reduced 500+ lines of boilerplate to ~10 lines.

### 3. Failed async calls return error strings, not structured errors

Rate-limited calls returned `[async error] Error code: 429 - {...}` as
a plain string inside a syntax object. There's no way to distinguish
a rate-limit error from a content error without string parsing. A structured
error type (or automatic retry) would be much better.

### 4. No `await-all` for batch result collection

Collecting N async results required N individual `(define rN (syntax-e (await hN)))`
statements. A built-in `(await-all handles)` returning a list would eliminate
this boilerplate.

### 5. Grade quality varied due to chunk boundaries

Splitting markdown by estimated characters-per-page was imprecise. Some chunks
got too much or too little markdown context relative to their PDF pages.
A content-aware chunking strategy (split on section boundaries) would produce
more consistent grades.

### 6. No native file I/O

Every file read/write went through `py-exec`/`py-set!` with `exec()` wrappers.
This works but is verbose and indirect. Native `(file-read)` / `(file-write)`
would streamline the common case.

---

## Patterns That Worked

### Pattern: "Extract all, grade in parallel batches, retry failures"

1. Extract ALL pages upfront (pymupdf, one pass)
2. Grade in parallel batches of 3-4 calls
3. Collect results, identify failed chunks
4. Retry failed chunks in small batches
5. Aggregate per-paper grades from chunk grades

### Pattern: "Universal fixes first, targeted fixes second"

1. Apply universal regex fixes to all papers (page numbers, whitespace, U+FFFD)
2. Use vision model to identify paper-specific issues
3. Write targeted fix scripts for specific papers
4. Re-grade to verify

### Pattern: "Python for data, Scheme for orchestration"

Python handled all heavy computation: PDF extraction, regex processing,
file I/O, JSON marshaling. Scheme handled the fan-out/fan-in orchestration
of sub-model calls. Neither encroached on the other's domain.

---

## Recommendations for rlm-scheme

1. **Add rate-limit retry with backoff** to `llm-query-async`. Even a simple
   3-attempt retry with 2s/5s/10s delays would have prevented most failures.

2. **Add `(await-all handles)`** that returns a list of unwrapped results.
   This eliminates the most common source of boilerplate.

3. **Add `(map-async fn list)`** that launches parallel calls and collects
   results. Combined with await-all, this would reduce the entire grading
   pipeline from hundreds of lines to ~20.

4. **Add `(file-read path)` / `(file-write path content)`** native bindings.
   Most real tasks need file I/O.

5. **Return structured errors from failed async calls** instead of error
   strings. At minimum, include an `error-code` field.

6. **Add concurrency control** to `llm-query-async` (e.g., max-concurrent
   parameter). This would prevent rate limiting without requiring manual batching.

---

## Results Summary

| Paper | Formatting | Content | Fixes Applied |
|-------|:---------:|:-------:|---|
| cassano_2022_multiple | 6.8 | 7.8 | Fixed |
| danvy_filinski_1990_control | 8.0 | 9.0 | None needed |
| davies_pfenning_2001_modal | 7.4 | 8.5 | Fixed |
| dybvig_1993_syntactic_abstraction | 8.0 | 9.0 | None needed |
| felleisen_1988_prompts | 8.3 | 9.0 | None needed |
| filinski_1994_monads | 8.3 | 9.0 | None needed |
| flatt_2016_scope_sets | 6.3 | 7.3 | Fixed |
| kohlbecker_1986_hygienic | 8.0 | 8.3 | None needed |
| matthews_findler_2007_multilang | 6.3 | 7.3 | Fixed |
| moggi_1991_monads | 6.8 | 7.8 | Fixed |
| steele_sussman_1978_scheme | 7.6 | 8.6 | None needed |
| taha_sheard_1997_metaml | 7.2 | 7.8 | Fixed |
| wadler_1995_monads | 7.9 | 8.7 | None needed |

**Total fixes applied**: 8,290 across 8 papers
**Biggest fix**: flatt_2016 section 6 had 8,015 garbled characters removed

---

*Generated using the rlm-scheme MCP tool, February 2026*