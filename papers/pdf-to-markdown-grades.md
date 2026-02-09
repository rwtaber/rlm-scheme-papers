# PDF-to-Markdown Conversion Quality Grades

Comprehensive quality assessment of all 13 papers with matching PDFs.
Every page of every paper was graded using GPT-4o vision via rlm-scheme.

## Methodology

- Extracted all pages of each PDF at 150 DPI using pymupdf
- Graded in 5-page chunks: each chunk compared PDF images against corresponding markdown
- Two dimensions graded (1-10): **Formatting** and **Content Accuracy**
- 132 total sub-model calls, 497,686 tokens consumed
- Rate-limited chunks retried up to 3 times

## Results

| Paper | Pages | Formatting | Content | Avg | Status |
|-------|------:|-----------:|--------:|----:|--------|
| flatt_2016_scope_sets | 13 | 6.3 | 7.3 | 6.8 | Needs fixes |
| matthews_findler_2007_multilang | 41 | 6.3 | 7.3 | 6.8 | Needs fixes |
| moggi_1991_monads | 29 | 6.8 | 7.8 | 7.3 | Needs fixes |
| cassano_2022_multiple | 37 | 6.8 | 7.8 | 7.3 | Needs fixes |
| taha_sheard_1997_metaml | 16 | 7.2 | 7.8 | 7.5 | Needs fixes |
| davies_pfenning_2001_modal | 52 | 7.4 | 8.5 | 8.0 | Needs fixes |
| steele_sussman_1978_scheme | 35 | 7.6 | 8.6 | 8.1 | Good |
| kohlbecker_1986_hygienic | 11 | 8.0 | 8.3 | 8.2 | Good |
| wadler_1995_monads | 31 | 7.9 | 8.7 | 8.3 | Good |
| danvy_filinski_1990_control | 13 | 8.0 | 9.0 | 8.5 | Good |
| dybvig_1993_syntactic_abstraction | 32 | 8.0 | 9.0 | 8.5 | Good |
| felleisen_1988_prompts | 11 | 8.3 | 9.0 | 8.7 | Good |
| filinski_1994_monads | 12 | 8.3 | 9.0 | 8.7 | Good |

**Overall averages**: Formatting 7.5/10, Content 8.3/10

## Detailed Issues by Paper

### flatt_2016_scope_sets

**13 pages** | Formatting: 6.3/10 | Content: 7.3/10 | Avg: 6.8/10

Chunk grades (fmt, content): [(8, 9), (8, 9), (3, 4)]

Issues:
- pp.1-5: Page number artifact 'To appear at POPL’16' present
- pp.1-5: Broken line in the introduction section
- pp.1-5: Hyphenation issue in 're-named' and 'lan-guages'
- pp.1-5: Inconsistent use of italics and underscores in 'Categories and Subject Descriptors'
- pp.6-10: Missing section heading for 4.4
- pp.6-10: Inconsistent list formatting in code blocks
- pp.6-10: Code block indentation issues
- pp.6-10: Missing emphasis on some terms
- pp.11-13: Improper use of special characters like ����
- pp.11-13: Incorrect or missing mathematical symbols
- pp.11-13: Improper formatting of code blocks
- pp.11-13: Headings not properly formatted with # syntax
- pp.11-13: Broken lines and missing text
- pp.11-13: Inconsistent use of emphasis
- pp.11-13: Page number artifacts present

### matthews_findler_2007_multilang

**41 pages** | Formatting: 6.3/10 | Content: 7.3/10 | Avg: 6.8/10

Chunk grades (fmt, content): [(8, 9), (7, 8), (7, 8), (4, 5), (6, 7), (4, 5), (7, 8), (7, 8), (7, 8)]

Issues:
- pp.1-5: Page number artifacts present in the text
- pp.1-5: Header/footer remnants present in the text
- pp.1-5: Inconsistent use of emphasis (e.g., _boundaries_ should be *boundaries*)
- pp.1-5: Missing some mathematical notation formatting (e.g., using plain text instead of code blocks for equations)
- pp.6-10: Missing emphasis on 'L' in 'if τ = L'
- pp.6-10: Incorrect rendering of 'τ ̸= L'
- pp.6-10: Footnote not properly formatted as a footnote
- pp.6-10: Inconsistent use of code block formatting
- pp.6-10: Missing emphasis on 'Error: str'
- pp.6-10: Incorrect rendering of '→' as '�→'
- pp.6-10: Incorrect rendering of 'λ' as 'λx'
- pp.6-10: Incorrect rendering of '∃' as '3'
- pp.6-10: Incorrect rendering of '∃' as '3' in mathematical expressions
- pp.11-15: Improper use of markdown for mathematical expressions, should use $...$ for inline math.
- pp.11-15: Inconsistent use of emphasis for terms like _MSN_ and _SMN_.
- pp.11-15: Code blocks for reduction rules are not properly fenced.
- pp.11-15: Figures and tables are not properly referenced or formatted.
- pp.11-15: Page number and footer artifacts present.
- pp.11-15: Some mathematical symbols are not properly rendered, e.g., arrows and lambda symbols.
- pp.16-20: Improper use of underscores for emphasis instead of * or **
- pp.16-20: Mathematical symbols not properly formatted
- pp.16-20: Inconsistent use of code block formatting
- pp.16-20: Page number artifact present
- pp.16-20: Broken lines and misplaced line breaks
- pp.16-20: Inconsistent heading formatting
- pp.21-25: Improper use of underscores for emphasis instead of * or **
- pp.21-25: Incorrect rendering of mathematical notation
- pp.21-25: Inconsistent use of brackets and parentheses
- pp.21-25: Page number artifacts present
- pp.21-25: Header/footer remnants present
- pp.21-25: Code blocks not properly fenced with ```
- pp.21-25: Figures not referenced correctly
- pp.26-30: Improper use of markdown for headings and lists
- pp.26-30: Mathematical notation not properly formatted
- pp.26-30: Inconsistent use of emphasis
- pp.26-30: Missing or incorrect markdown for code blocks
- pp.26-30: Page number artifacts present
- pp.26-30: Incorrect rendering of logical symbols and expressions
- pp.26-30: Figure references not properly formatted
- pp.31-35: Improper use of underscores for emphasis instead of * or **
- pp.31-35: Mathematical symbols not consistently formatted
- pp.31-35: Inconsistent use of code block formatting
- pp.31-35: Page number and header/footer remnants present
- pp.31-35: Some equations and symbols are not clearly formatted
- pp.36-40: Figure 14 is not properly formatted as an image or table in markdown.
- pp.36-40: Theorem 28 is not clearly distinguished as a heading.
- pp.36-40: References section is not clearly formatted as a list.
- pp.36-40: Some text is not clearly separated into paragraphs, affecting readability.
- pp.36-40: Page number artifacts like 'ACM Transactions on Programming Languages and Systems, Vol. TBD, No. TDB, Month Year.' are present.
- pp.41-41: Improper use of italics for journal and conference names
- pp.41-41: Page number artifact present
- pp.41-41: Header/footer remnants present
- pp.41-41: Inconsistent formatting of references

### moggi_1991_monads

**29 pages** | Formatting: 6.8/10 | Content: 7.8/10 | Avg: 7.3/10

Chunk grades (fmt, content): [(8, 9), (6, 7), (7, 8), (7, 8), (7, 8), (6, 7)]

Issues:
- pp.1-5: Missing italics for 'λ-calculus' in some instances
- pp.1-5: Inconsistent use of bullet points and dashes for lists
- pp.1-5: Missing italics for 'βη-conversion'
- pp.1-5: Inconsistent heading levels (e.g., 'Related work' should be a subheading)
- pp.1-5: Some mathematical symbols not properly formatted (e.g., 'ηA' should be in math mode)
- pp.1-5: Footnote not properly formatted as a footnote
- pp.11-15: Table 5 and Table 6 are not formatted as markdown tables.
- pp.11-15: Some mathematical symbols are not properly formatted (e.g., ⇀ should be \rightarrow).
- pp.11-15: Page numbers and table captions are included in the text.
- pp.11-15: Some text formatting like subscripts and superscripts are not properly converted.
- pp.26-29: Improper use of markdown for mathematical notation, e.g., 't [ˆ] F,G' should be formatted properly.
- pp.26-29: Inconsistent use of markdown for emphasis and headings.
- pp.26-29: Missing proper markdown for lists in the 'Acknowledgements' section.
- pp.26-29: References section is not formatted as a list.
- pp.26-29: Mathematical expressions are not consistently formatted with markdown.
- pp.26-29: Some mathematical symbols are not rendered correctly, e.g., '∨ ∨'.
- pp.26-29: Page number artifacts are present, e.g., '26', '27'.
- pp.26-29: Broken lines in mathematical expressions and text.
- pp.6-10: Improper rendering of mathematical symbols and diagrams
- pp.6-10: Misalignment in tables
- pp.6-10: Garbled characters in text
- pp.6-10: Inconsistent use of markdown for emphasis and headings
- pp.6-10: Missing or incorrect mathematical notation
- pp.6-10: Page number artifacts present
- pp.16-20: Page number artifacts present
- pp.16-20: Header/footer remnants present
- pp.16-20: Inconsistent heading levels
- pp.16-20: Table formatting issues
- pp.16-20: Mathematical notation not consistently preserved
- pp.21-25: Improper use of list syntax; should use consistent bullet points or dashes.
- pp.21-25: Missing emphasis on some terms that are italicized in the PDF.
- pp.21-25: Tables are not formatted correctly in markdown.
- pp.21-25: Mathematical notation is not consistently preserved.
- pp.21-25: Page number artifacts present in the markdown text.
- pp.21-25: Some headings are not properly formatted with # syntax.

### cassano_2022_multiple

**37 pages** | Formatting: 6.8/10 | Content: 7.8/10 | Avg: 7.3/10

Chunk grades (fmt, content): [(8, 9), (7, 8), (7, 8), (7, 8), (7, 8), (6, 7), (6, 7), (6, 7)]

Issues:
- pp.1-5: Page number artifact on page 1
- pp.1-5: Header/footer remnants on page 1
- pp.1-5: Inconsistent heading levels (e.g., 'INTRODUCTION' vs '1 INTRODUCTION')
- pp.1-5: Missing figure references (e.g., Figure 1, Figure 2)
- pp.1-5: Typo in 'eva' at the end of page 1
- pp.6-10: Table formatting is incorrect; it should be rendered as a markdown table.
- pp.6-10: Headings are not consistently formatted with # syntax.
- pp.6-10: Figure references are not clearly formatted or separated from the text.
- pp.6-10: Some text is not clearly separated into paragraphs, affecting readability.
- pp.11-15: Figure 9 and Figure 11 are not properly referenced in the markdown.
- pp.11-15: Figure captions are not clearly separated from the text.
- pp.11-15: Some mathematical notations are not properly formatted (e.g., _p_ = 0 _._ 007).
- pp.11-15: References are not consistently formatted.
- pp.11-15: Some headings are not properly formatted with # syntax.
- pp.11-15: Lists are not consistently formatted with - or *.
- pp.11-15: Page numbers and footnotes are not properly removed.
- pp.16-20: Incorrect use of emphasis for bullet points
- pp.16-20: Missing page numbers in markdown
- pp.16-20: Inconsistent heading levels
- pp.16-20: Some text not properly formatted as lists
- pp.16-20: Minor discrepancies in text content
- pp.21-25: Tables are not formatted correctly in markdown.
- pp.21-25: Some headings are not using proper # syntax.
- pp.21-25: Page numbers and headers/footers are present in the markdown.
- pp.21-25: Minor content discrepancies in statistical values.
- pp.26-30: Improper table formatting, not using markdown table syntax
- pp.26-30: Incorrect use of ~~�~~ in place of proper symbols
- pp.26-30: Inconsistent emphasis on p-values
- pp.26-30: Missing content from the end of page 30
- pp.26-30: Figures and tables not referenced correctly in text
- pp.26-30: Page number artifacts present
- pp.31-35: Tables are not formatted correctly, should use markdown table syntax
- pp.31-35: Inconsistent use of emphasis for statistical values
- pp.31-35: Improper line breaks in lists and tables
- pp.31-35: Missing table headers in markdown
- pp.31-35: Figures are not referenced correctly in markdown
- pp.31-35: Mathematical notation not preserved correctly
- pp.36-37: Improper code block fencing with ''' instead of ```
- pp.36-37: Inconsistent use of language tags in code blocks
- pp.36-37: Page number artifact '36' present
- pp.36-37: Improper heading formatting for 'D.4 Additional Error Examples from our Codex Error Evaluation'
- pp.36-37: Improper heading formatting for 'D.5 Additional Error Examples'
- pp.36-37: Misalignment in code comments and code structure

### taha_sheard_1997_metaml

**16 pages** | Formatting: 7.2/10 | Content: 7.8/10 | Avg: 7.5/10

Chunk grades (fmt, content): [(8, 9), (7, 8), (6, 7), (8, 7)]

Issues:
- pp.16-16: Code block missing closing ```
- pp.16-16: Inconsistent spacing in code blocks
- pp.16-16: Garbled characters: 'tou c h', 'ob viously', 'lea v es'
- pp.16-16: Incorrect character: 'w as' instead of 'was'
- pp.16-16: Incorrect character: 'ver-' instead of 'ver'
- pp.16-16: Incorrect character: 'wrapp er' instead of 'wrapper'
- pp.16-16: Incorrect character: 'ter m' instead of 'term'
- pp.16-16: Incorrect character: 'sig ma' instead of 'sigma'
- pp.16-16: Incorrect character: 't1 2' instead of 't12'
- pp.16-16: Incorrect character: 't2 2' instead of 't22'
- pp.16-16: Incorrect character: 'Nothin g' instead of 'Nothing'
- pp.16-16: Incorrect character: 'In t' instead of 'Int'
- pp.16-16: Incorrect character: 'termeq' instead of 'term eq'
- pp.16-16: Incorrect character: 'b y' instead of 'by'
- pp.16-16: Incorrect character: 'annotated' instead of 'an annotated'
- pp.16-16: Incorrect character: 'r' instead of 'R' in 'rule r'
- pp.11-15: Improper use of list markers; inconsistent use of '-' and '*'
- pp.11-15: Page number artifacts present
- pp.11-15: Improper heading formatting; missing '#' for headings
- pp.11-15: Inconsistent spacing and line breaks
- pp.11-15: Code blocks not properly fenced with ```
- pp.11-15: References not clearly separated or formatted
- pp.1-5: Hyphenation issues in words like 'bind-ing', 'lan-guages', 'pro-grammers'.
- pp.1-5: Inconsistent use of hyphens and spaces in references like '[25, 12, 7, 6]'.
- pp.1-5: Missing italics for 'MetaML' in some instances.
- pp.1-5: Inconsistent formatting of section headings (e.g., '1 Introduction' vs. '## 1 Introduction').
- pp.1-5: Misplaced footnote indicator in 'The research reported in this paper was supported...'.
- pp.1-5: Inconsistent use of quotes around code expressions.
- pp.1-5: Some mathematical expressions are not clearly formatted as code.
- pp.6-10: Code blocks not consistently fenced with ```
- pp.6-10: Inconsistent use of < and > symbols in code
- pp.6-10: Table formatting not preserved
- pp.6-10: Figure captions not clearly separated from text
- pp.6-10: Some mathematical notations not preserved

### davies_pfenning_2001_modal

**52 pages** | Formatting: 7.4/10 | Content: 8.5/10 | Avg: 8.0/10

Chunk grades (fmt, content): [(8, 9), (8, 9), (8, 9), (8, 9), (8, 9), (8, 9), (8, 9), (8, 9), (8, 9), (4, 5), (5, 8)]

Issues:
- pp.16-20: Inconsistent use of code block syntax for some expressions.
- pp.16-20: Some mathematical expressions are not clearly formatted as code.
- pp.16-20: Minor misalignment in the presentation of typing rules and operational semantics.
- pp.16-20: The transition from page 19 to 20 is not clearly marked.
- pp.51-52: Page number artifact '51' and '52' present
- pp.51-52: Header artifact 'R. Davies and F. Pfenning' present
- pp.51-52: Improper use of bullet points for references
- pp.51-52: Inconsistent formatting of author names (e.g., small caps in PDF)
- pp.51-52: Missing italics for book and journal titles
- pp.11-15: Page number artifact on page 11
- pp.11-15: Misplaced line breaks in code blocks
- pp.11-15: Inconsistent use of markdown for emphasis
- pp.11-15: Missing emphasis on 'Theorem 4' and 'Proof' headings
- pp.11-15: Incorrect rendering of some mathematical symbols
- pp.21-25: Missing page numbers in markdown
- pp.21-25: Inconsistent use of semicolons in judgments
- pp.21-25: Minor formatting inconsistencies in code blocks
- pp.21-25: Potentially missing or misaligned mathematical symbols
- pp.26-30: Missing emphasis on 'Lemma 12 (Environment Extension)'
- pp.26-30: Inconsistent use of bullet points for lists
- pp.26-30: Inconsistent spacing in code blocks
- pp.26-30: Missing emphasis on 'Theorem 13 (Translation from Explicit System)'
- pp.26-30: Inconsistent formatting of case labels (e.g., 'Case:')
- pp.36-40: Missing section title for 6.1 Syntax
- pp.36-40: Inconsistent use of code block syntax
- pp.36-40: Missing emphasis for some terms
- pp.36-40: Minor misalignment in translation rules
- pp.41-45: Missing page number removal
- pp.41-45: Inconsistent use of backticks for code blocks
- pp.41-45: Inconsistent heading levels
- pp.41-45: Minor formatting issues in code blocks
- pp.46-50: Headings not properly formatted with # syntax
- pp.46-50: Code blocks not fenced with ```
- pp.46-50: Repeated text in content
- pp.46-50: Missing emphasis for terms like 'Mini-ML□'
- pp.46-50: Page number artifacts present
- pp.46-50: References not properly formatted as a list
- pp.1-5: Page number artifacts present
- pp.1-5: Some broken lines in paragraphs
- pp.1-5: Inconsistent use of emphasis for terms
- pp.31-35: Repeated text in the introduction section
- pp.31-35: Inconsistent use of italics for terms like 'Mini-ML'
- pp.31-35: Missing or inconsistent use of section numbers
- pp.31-35: Inconsistent formatting of code blocks
- pp.31-35: Some mathematical symbols not rendered correctly
- pp.6-10: Repeated word 'that' in 'presuppose that that all variables'
- pp.6-10: Inconsistent use of '∆' and '∆;' in some rules
- pp.6-10: Missing explanation for some symbols like '⊢'
- pp.6-10: Inconsistent spacing around '→' in some rules
- pp.6-10: Inconsistent use of 'E1' and 'E2' in some rules
- pp.6-10: Typo 'corrspondence' instead of 'correspondence'
- pp.6-10: Inconsistent use of '∆' and 'Γ' in contexts
- pp.6-10: Inconsistent use of 'E' and 'e' in proof terms

### steele_sussman_1978_scheme

**35 pages** | Formatting: 7.6/10 | Content: 8.6/10 | Avg: 8.1/10

Chunk grades (fmt, content): [(8, 9), (8, 9), (8, 9), (8, 9), (8, 9), (7, 8), (6, 7)]

Issues:
- pp.1-5: Page number artifacts present in the markdown
- pp.1-5: Header/footer remnants present in the markdown
- pp.1-5: Inconsistent use of emphasis for keywords
- pp.1-5: Missing some punctuation in markdown compared to PDF
- pp.11-15: Missing page number artifacts removal
- pp.11-15: Inconsistent heading formatting
- pp.11-15: Minor discrepancies in code block formatting
- pp.16-20: Missing page number removal
- pp.16-20: Inconsistent heading levels
- pp.16-20: Minor formatting inconsistencies in code blocks
- pp.21-25: Missing page number artifacts removal
- pp.21-25: Inconsistent heading levels
- pp.21-25: Inconsistent emphasis usage
- pp.21-25: Minor formatting issues in code blocks
- pp.26-30: Incorrect heading formatting: '{`FUNCALL` is a Pain} 1, 2, 3, 4' should be '# FUNCALL is a Pain'
- pp.26-30: Incorrect heading formatting: '{Global Fluid Environment} ^' should be '# Global Fluid Environment'
- pp.26-30: Incorrect heading formatting: '{`IF` Is Data-Dependent} ^' should be '# IF Is Data-Dependent'
- pp.26-30: Incorrect heading formatting: '{LISP BNF}' should be '# LISP BNF'
- pp.26-30: Incorrect heading formatting: '{LISP Is a Ball of Mud}' should be '# LISP Is a Ball of Mud'
- pp.26-30: Incorrect heading formatting: '{Multiple Throw}' should be '# Multiple Throw'
- pp.26-30: Incorrect heading formatting: '{Normal Order Loses}' should be '# Normal Order Loses'
- pp.26-30: Missing content from page 25
- pp.26-30: Some text formatting issues with code blocks
- pp.31-35: Headings are not consistently formatted with # syntax.
- pp.31-35: Code blocks are not consistently fenced with ```.
- pp.31-35: Page number artifacts are present.
- pp.31-35: Some text is missing or incomplete, e.g., 'MAGICWORD CO'.
- pp.31-35: References section is not formatted as a list.
- pp.6-10: Missing page number removal
- pp.6-10: Inconsistent heading levels
- pp.6-10: Minor formatting issues with code blocks

### kohlbecker_1986_hygienic

**11 pages** | Formatting: 8.0/10 | Content: 8.3/10 | Avg: 8.2/10

Chunk grades (fmt, content): [(8, 9), (8, 9), (8, 7)]

Issues:
- pages 1-5: Missing emphasis on 'Hygienic Macro Expansion' title
- pages 1-5: Incorrect heading level for 'Variable and Constant Expressions'
- pages 1-5: Missing emphasis on 'Abstract'
- pages 1-5: Incorrect heading level for 'Language Considerations'
- pages 1-5: Incorrect heading level for 'Problems with Macro Expansions'
- pages 1-5: Missing emphasis on 'Figure 1: Naive macro expansion'
- pages 1-5: Missing emphasis on 'Figure 2: Hygienic macro expansion (I)'
- pages 6-10: Missing emphasis on some terms like 'Aterm' and 'mactok'
- pages 6-10: Inconsistent use of code block formatting
- pages 6-10: Some mathematical notations not clearly distinguished
- pages 6-10: Figure references not consistently formatted
- pages 11-11: OCR errors in Scheme code
- pages 11-11: Inconsistent use of emphasis
- pages 11-11: Missing emphasis for theorem and proof
- pages 11-11: Inconsistent heading levels
- pages 11-11: Code block not properly formatted in some parts

### wadler_1995_monads

**31 pages** | Formatting: 7.9/10 | Content: 8.7/10 | Avg: 8.3/10

Chunk grades (fmt, content): [(8, 9), (8, 9), (8, 9), (9, 9), (8, 9), (6, 7), (8, 9)]

Issues:
- pp.1-5: Footnote symbols are not correctly formatted as superscripts.
- pp.1-5: The reference numbers in square brackets are not consistently formatted.
- pp.1-5: The bullet points under 'Say I write an evaluator in a pure functional language.' are not consistently formatted.
- pp.1-5: The code blocks are not consistently fenced with ```.
- pp.1-5: The mathematical division symbol '÷' is not preserved in some places.
- pp.6-10: Incorrect use of unicode for '÷' instead of '/' in code blocks
- pp.6-10: Missing emphasis for terms like 'unit', 'eval', 'line'
- pp.6-10: Inconsistent use of code formatting for Haskell functions
- pp.6-10: Incorrect rendering of '⇐' as '←�'
- pp.6-10: Missing section headings for subsections 2.6, 2.7, 2.8, 2.9
- pp.11-15: Incorrect use of unicode for division symbol in code block: 'unit ( a ÷ b )' should be 'unit ( a + b )'
- pp.11-15: Inconsistent use of bullet points for list items
- pp.11-15: Missing emphasis for some terms like 'Left unit', 'Right unit', 'Associative'
- pp.11-15: Incorrect rendering of some mathematical expressions
- pp.11-15: Inconsistent spacing around operators in code blocks
- pp.21-25: Missing emphasis on some terms like 'unit' and '⋆'
- pp.21-25: Inconsistent use of code block formatting
- pp.21-25: Some mathematical symbols not properly formatted (e.g., '⋆' should be in code)
- pp.21-25: List comprehension examples not clearly separated from text
- pp.26-30: Incorrect code block formatting in some Haskell code sections
- pp.26-30: Misalignment in list and table formatting
- pp.26-30: Inconsistent use of emphasis for terms
- pp.26-30: Missing or incorrect mathematical symbols
- pp.26-30: Some text not accurately transcribed from PDF
- pp.26-30: Page number artifacts present
- pp.31-31: Hyphenation issues in 'Pro- gramming'
- pp.31-31: Hyphenation issues in 'Sympo- sium'
- pp.31-31: Incorrect character in 'languges' instead of 'languages'
- pp.16-20: Missing emphasis on some terms like 'unit', 'fetch', 'assign'
- pp.16-20: Minor formatting inconsistency in code blocks
- pp.16-20: Slightly inconsistent spacing in code examples

### danvy_filinski_1990_control

**13 pages** | Formatting: 8.0/10 | Content: 9.0/10 | Avg: 8.5/10

Chunk grades (fmt, content): [(8, 9), (8, 9), (8, 9)]

Issues:
- pp.1-5: Page number artifacts present
- pp.1-5: Header/footer remnants present
- pp.1-5: Inconsistent use of code block syntax
- pp.1-5: Some mathematical expressions not properly formatted
- pp.6-10: Missing page numbers in markdown
- pp.6-10: Some code blocks are not properly fenced
- pp.6-10: Minor formatting inconsistencies in code blocks
- pp.11-13: Page number artifacts present
- pp.11-13: Header/footer remnants present
- pp.11-13: Minor formatting inconsistencies in references

### dybvig_1993_syntactic_abstraction

**32 pages** | Formatting: 8.0/10 | Content: 9.0/10 | Avg: 8.5/10

Chunk grades (fmt, content): [(8, 9), (8, 9), (8, 9), (8, 9), (8, 9), (8, 9), (8, 9)]

Issues:
- pp.1-5: Page number artifacts present in the text.
- pp.1-5: Footnote markers are not properly formatted.
- pp.1-5: Some text is not properly italicized or bolded as in the original PDF.
- pp.1-5: The list under 'Other systems have been proposed...' is not consistently formatted with bullets.
- pp.6-10: Missing footnote markers in markdown
- pp.6-10: Inconsistent use of italics for emphasis
- pp.6-10: Minor formatting issues with lists and code blocks
- pp.11-15: Missing footnote reference for '8' in the text
- pp.11-15: Footnote '7' is not properly formatted or referenced
- pp.11-15: Footnote '8' is not properly formatted or referenced
- pp.11-15: Some code blocks are not properly fenced with ```
- pp.11-15: Minor formatting issues with list items and indentation
- pp.16-20: Missing page numbers in markdown
- pp.16-20: Minor formatting inconsistencies in code blocks
- pp.16-20: Table formatting not preserved
- pp.21-25: Missing emphasis on '_symbolic-data_' in the first paragraph.
- pp.21-25: Inconsistent use of emphasis for '_ExpandedExp_' and '_λ_-calculus'.
- pp.21-25: Inconsistent use of emphasis for 'let-syntax', 'letrec-syntax', 'syntax', and 'plambda'.
- pp.21-25: Missing emphasis on '_identifier_' in the substitution-based macro system section.
- pp.21-25: Inconsistent formatting of mathematical expressions (e.g., 'parse : Exp × Env → ParsedExp').
- pp.21-25: Inconsistent use of emphasis for 'Env = Sym → Transformer + {Variable} + {PVariable} + {Special}'.
- pp.21-25: Inconsistent use of emphasis for 'mark : Exp × Mark → Exp' and 'subst : Exp × Ident × Sym → Exp'.
- pp.21-25: Inconsistent use of emphasis for 'resolve : Ident → Sym'.
- pp.21-25: Inconsistent use of emphasis for 'marksof : Ident → MarkSet'.
- pp.21-25: Inconsistent use of emphasis for 'strip : Exp → Exp'.
- pp.21-25: Inconsistent use of emphasis for 'define-syntax or2'.
- pp.21-25: Inconsistent use of emphasis for 'lambda (x)'.
- pp.21-25: Inconsistent use of emphasis for 'syntax-case x ()'.
- pp.21-25: Inconsistent use of emphasis for 'syntax (let ((t e1)) (if t t e2))'.
- pp.21-25: Inconsistent use of emphasis for 'let' and 'lambda'.
- pp.31-32: Page number artifact '325' present
- pp.31-32: Page number artifact '326' present
- pp.31-32: Missing italics for book titles in references
- pp.31-32: Incorrect line break in reference 5
- pp.26-30: Missing emphasis on section titles like '4.3. Capturing'
- pp.26-30: Inconsistent use of code block formatting for some expressions
- pp.26-30: Some mathematical expressions not clearly formatted as code

### felleisen_1988_prompts

**11 pages** | Formatting: 8.3/10 | Content: 9.0/10 | Avg: 8.7/10

Chunk grades (fmt, content): [(8, 9), (9, 9), (8, 9)]

Issues:
- pp.1-5: Missing emphasis on 'prompt-reduction' rule in markdown
- pp.1-5: Inconsistent use of code block for reductions
- pp.1-5: Missing emphasis on 'operational equivalence'
- pp.1-5: Inconsistent use of code block for examples
- pp.1-5: Minor OCR error: '1+(F(λd.0))' should be '1+(ℱ(λd.0))'
- pp.6-10: Missing emphasis on some terms like 'Theorem' and 'Proof'.
- pp.6-10: Inconsistent use of code block formatting for some equations.
- pp.6-10: Minor misalignment in list items and equations.
- pp.11-11: Missing page number removal
- pp.11-11: Incorrect list formatting in section 7
- pp.11-11: Incorrect heading level for 'References'
- pp.11-11: Incorrect heading level for 'Appendix'
- pp.11-11: Minor formatting issues in mathematical expressions

### filinski_1994_monads

**12 pages** | Formatting: 8.3/10 | Content: 9.0/10 | Avg: 8.7/10

Chunk grades (fmt, content): [(8, 9), (8, 9), (9, 9)]

Issues:
- pp.1-5: Page number artifact '446' present in the text
- pp.1-5: Broken line at the end of the abstract
- pp.1-5: Broken line at the end of section 1.1
- pp.1-5: Missing continuation of text at the end of page 2
- pp.6-10: Missing emphasis on section titles
- pp.6-10: Code blocks not consistently fenced with ```
- pp.6-10: Some inline code not properly formatted with backticks
- pp.6-10: Figure 1 not clearly referenced in markdown
- pp.6-10: Page number artifact '451' present in text
- pp.11-12: Page number artifact '456' present
- pp.11-12: Page number artifact '457' present
- pp.11-12: Reference formatting slightly inconsistent with original

---

*Generated using rlm-scheme MCP tool, February 2026*