# LadderText — Conversation Archival Extraction

**Document type:** Archival extraction, not an authoritative specification.  
**Scope:** The accessible conversation in which the user requested a LadderText Markdown specification, specified `OUT()` and Python-inspired syntax, received an assistant-authored draft, and subsequently requested this extraction.  
**Source limitation:** The beginning of this conversation is available partly through a conversation summary rather than complete verbatim messages. The complete text of the assistant's draft is available in the conversation, including a subsequently user-edited writing-block state. The edited state contains one anomalous text fragment. No other conversations were consulted to fill gaps. Statements recovered only through the summary are marked accordingly.

## 1. Conversation Overview

The discussion concerned converting earlier LadderText design discussions into a Markdown specification. The assistant initially cautioned that its available recollection of the precise grammar was incomplete, particularly the coil spelling. The user explicitly resolved this as `OUT()` and directed that the language use letters rather than symbolic constructs, with Python-inspired indentation. The assistant then produced a long draft specification. That draft introduced `OR` and `END` as **provisional** replacements for older punctuation-based branch notation and acknowledged that the branch keywords were not finalized. The draft also included a broad set of proposed language semantics, parser rules, and implementation architecture, none of which should automatically be treated as user-approved merely because the user did not object.

The conversation also contains a summary of earlier recovered design information, including `XNO`, `XNC`, `#` locals, `*` dereference, and the older `|`/`+` branch proposal. Those details are **not directly verifiable against complete earlier messages in this conversation**; they were presented by the assistant as recollections from prior work. Their provenance is identified rather than silently elevating them to confirmed decisions.

### Source and evidence convention

- **Direct user statement:** Visible user instruction in this conversation.
- **Assistant statement:** Visible assistant-authored draft or commentary; not proof of user acceptance.
- **Conversation summary:** Available condensed record of a preceding assistant reply; not verbatim access to the original underlying discussion.
- **Edited writing block:** The user-edited state of the draft available in context; edits are not assumed to endorse every unchanged sentence.

## 2. Confirmed Decisions

### LT-C001 — Output coil spelling

- **Subject:** Normal output coil notation.
- **Status:** **Confirmed** (direct user statement).
- **Evidence:** “Use `OUT()` for coil output.”
- **Technical content:** The selected textual spelling is `OUT(operand)`, with examples in the assistant draft including `OUT(Q0.0)` and `OUT(Motor)`.
- **Rationale:** The user also requested word/function-like forms rather than symbols.
- **Relationship:** Resolves the assistant's previously identified ambiguity between `=(...)` and `OUT(...)`. The draft labels `=(Q0.0)` non-LadderText syntax, but the general prohibition on all symbolic spellings is an assistant interpretation rather than a separately verified user statement.

### LT-C002 — Alphabetic/function-like constructs preferred to symbols

- **Subject:** Syntax style.
- **Status:** **Confirmed** (direct user statement).
- **Evidence:** “We want to use letters instead of symbols, just like Python function names.”
- **Technical content:** Prefer mnemonic/word-like names for constructs, especially the coil `OUT()`; the assistant inferred that this also called for replacing punctuation branch markers.
- **Boundary:** The user did **not** explicitly select the exact branch tokens `OR` or `END`, nor ban all punctuation (operands and addresses still contain punctuation in the draft).

### LT-C003 — Python-inspired indentation

- **Subject:** Structural indentation.
- **Status:** **Confirmed** (direct user statement).
- **Evidence:** “The indentation syntax is Python-inspired.”
- **Technical content:** Indentation is part of the intended language style and structure.
- **Boundary:** Exact indentation width, tab handling, and specific branch-convergence indentation rules are not explicitly decided by this statement; the draft supplies proposals.

### LT-C004 — Request for a Markdown spec at this stage

- **Subject:** Work product.
- **Status:** **Confirmed** (visible conversation context and assistant response).
- **Technical content:** The user requested a summary of LadderText and a Markdown specification, then clarified syntax choices. The assistant delivered a **draft**, not an approved authoritative grammar.
- **Boundary:** This is a decision about documentation activity, not acceptance of the draft's contents.

## 3. Proposals and Alternatives

### LT-P001 — `OR` and `END` branch tokens

- **Subject:** Alphabetic parallel-branch notation.
- **Status:** **Proposed**, explicitly provisional.
- **Proposer:** Assistant, in the draft and accompanying commentary.
- **Technical details:** `OR` begins each alternative path; `END` joins them and precedes a downstream instruction. Examples:

```text
OR XNO(A)
OR XNO(B)
END
    OUT(C)
```

- **Reasoning:** Replaces the earlier punctuation-oriented `|` / `+` representation to align with the user's word-like syntax preference.
- **Alternatives named:** `BR` / `JOIN`, `OR` / `JOIN`, or another pair.
- **Concern:** `END` could be overloaded by loops or other block constructs.
- **Dependency:** Final keyword selection and nested branch grammar remain unresolved.

### LT-P002 — Branch convergence on same line or standalone

- **Subject:** Syntax for the element following convergence.
- **Status:** **Proposed** (assistant draft).
- **Examples:**

```text
OR A
OR B
END C
```

```text
OR A
OR B
END
    C
```

- **Semantics claimed in draft:** Equivalent topology, with the downstream element receiving the OR of branch power-flow results.
- **Constraint proposed:** After standalone `END`, the next non-comment, non-blank instruction is exactly one indentation level deeper.
- **Caveat:** `A`, `B`, and `C` here are placeholders, not complete typed instruction calls.

### LT-P003 — Four-column canonical indentation and tabs

- **Subject:** Whitespace conventions.
- **Status:** **Proposed** (assistant draft).
- **Technical details:** One canonical level equals four columns; tabs may be accepted if at least four columns and unambiguous; consistent indentation recommended; mixed ambiguous indentation invalid.
- **Dependency:** No user acceptance of these exact rules is visible.

### LT-P004 — Contacts and boxes as function-like calls

- **Subject:** Element syntax.
- **Status:** **Proposed in this conversation**; some tokens were also reported as recovered earlier decisions in the summary, not independently verified here.
- **Examples:**

```text
XNO(M0.0)
XNC(M0.1)
MOV_W(VW100, VW200)
ADD_I(VW100, 1, VW100)
```

- **Details:** `XNO` normally open; `XNC` normally closed; instruction mnemonics may carry type suffixes, e.g. `MOV_B`, `MOV_W`, `MOV_DW`, `ADD_I`, `ADD_DI`; exact catalogue and signatures delegated to target-specific definitions.
- **Caveat:** The examples were not verified against a specific Siemens instruction catalogue during this conversation.

### LT-P005 — Addressing and literal conventions

- **Subject:** Operands.
- **Status:** **Proposed in assistant draft / earlier-recollection only for some elements**.
- **Examples:** `I0.0`, `Q0.0`, `VW100`, `Motor_Run`, `#Temp`, `*DataPtr`, decimal `-123` and `32767`.
- **Details:** `#` denotes local/temporary symbol; `*` denotes dereference; direct address validity is PLC-target dependent; hex literals supported in principle but exact spelling TBD.
- **Caveat:** No full identifier, numeric, or pointer grammar was fixed in this conversation.

### LT-P006 — Execution and branch semantics

- **Subject:** LAD evaluation model.
- **Status:** **Proposed / technical claim** in draft, not independently demonstrated here.
- **Details:** Left-to-right path evaluation, top-to-bottom representation, sequential branch evaluation in text order, shared side effects, logical OR at convergence, downstream power flow follows the merge; branches do not imply concurrent execution.
- **Reasoning:** Text should preserve ladder topology rather than be interpreted as independently evaluated Boolean expressions.
- **Verification caveat:** Actual instruction ordering and side effects must be checked for each target, especially where boxes, enable-flow, and compiler transformations matter. The draft's simplified OR equations may not fully capture all side-effecting instructions.

### LT-P007 — Parser separation and intermediate representation

- **Subject:** Compiler architecture.
- **Status:** **Proposed**.
- **Pipeline in draft:**

```text
LadderText source
        ↓
lexical parsing
        ↓
topology parsing
        ↓
Ladder intermediate representation
        ↓
instruction / operand validation
        ↓
target representation
```

- **Proposed validation categories:** Lexical, syntactic, topology, instruction, and operand/type validity.
- **Reasoning:** Keep topology parser independent of the PLC-specific instruction catalogue and permit structurally valid source with unresolved operands.
- **Output targets mentioned:** LAD, STL, PLC project representation.

### LT-P008 — Canonical formatting and textual workflow

- **Subject:** Deterministic serialization.
- **Status:** **Proposed**.
- **Details:** Consistent indentation, capitalization, argument spacing, literal and branch formatting, irrelevant-whitespace normalization; intended for Git, diffing, automated generation, transformations, and static analysis.
- **Caveat:** “Semantically identical source should ... normalize to identical canonical LadderText” is aspirational; semantic equivalence can be harder than formatting equivalence.

### LT-P009 — Networks and control flow

- **Subject:** Program organization.
- **Status:** **Proposed / unresolved**.
- **Details:** Networks evaluated in program order; exact declaration, title and comment syntax TBD. Native LAD control-flow constructs such as `FOR`/`NEXT` may be represented only where supported by the target; do not expose STL-only stack management solely because the compiler uses it.
- **Caveat:** No concrete network grammar or loop syntax was accepted here.

### LT-P010 — LAD-centric language scope

- **Subject:** Representational goals.
- **Status:** **Assistant proposal**, supported by reported earlier design recollection.
- **Details:** Represent contacts, coils, boxes, series and parallel paths, nesting and convergence, and instruction ordering. Do not serialize graphical pixel coordinates or editor-canvas geometry where not semantically required. LAD-to-LT is intended to be structurally direct; STL-to-LT requires topology reconstruction.
- **Caveat:** The draft did not establish how invalid/uncompiled graphical LAD should be represented.

## 4. Rejected and Superseded Designs

### LT-S001 — Coil spelling `=(...)`

- **Subject:** Output coil alternatives.
- **Status:** **Superseded** by direct user selection of `OUT()`.
- **History:** The assistant said it could not confidently recover whether the earlier final coil spelling was `=(...)` or `OUT(...)`. The user then chose `OUT()`.
- **Example in draft:**

```text
=(Q0.0)
```

- **Important distinction:** The user did not explicitly deliver a separate, general rejection of every symbolic construct; the specific coil spelling was resolved.

### LT-S002 — Punctuation-based branch syntax `|` / `+`

- **Subject:** Earlier branch proposal recalled in conversation summary.
- **Status:** **Earlier design, apparently displaced as a preferred direction but not explicitly rejected token-by-token**.
- **Provenance:** Recovered through the summary of an earlier assistant response, not the complete underlying messages.
- **Earlier semantics:** `|` begins each branch; `+` marks convergence, not an additional branch. At least two branches, convergence required, and a standalone `+` must be followed by the downstream instruction at one additional indentation level.
- **Earlier examples (as preserved in summary):**

```text
| A
| B
+   C
```

```text
| A
| B
+
    C
```

- **Exact whitespace in earlier recollection:** One ASCII space after `|`; exactly three spaces or one tab after `+` in the same-line form; blank/comment lines ignored when finding the downstream instruction; indentation tabs at least four columns.
- **Change:** The user later requested letters rather than symbols; the assistant proposed `OR`/`END` as a translation of the earlier concept.
- **Caution:** `OR`/`END` was never confirmed, so it is inaccurate to declare the entire earlier branch model definitively rejected or fully superseded.

### LT-S003 — Literal STL stack operators as LadderText constructs

- **Subject:** STL operations `LPS`, `LRD`, `LPP`, `AENO`.
- **Status:** **Rejected in the assistant's stated design model / recovered earlier preference; direct user rejection not visible in this conversation**.
- **Details:** The draft describes these as compiler implementation details, not LadderText language elements. A textual ladder representation should express topology rather than preserve stack-management opcodes.
- **Boundary:** STL may still be a compilation target or reverse-engineering source.

## 5. Technical Findings and Implementation Details

### LT-F001 — Siemens-specific compiled program observations (summary-only)

- **Subject:** S7-200 SMART project internals.
- **Status:** **Observed, but unverified in this conversation**; statements appear only in the accessible conversation summary.
- **Reported details:** Siemens compiles program blocks into STL; invalid/uncompiled LAD/STL/FBD may remain as original editor representations while compiled block data is absent; compiled STL reportedly uses offsets/literal values rather than symbol names. SMART V3 projects were described as encrypted ZIP with XML/binary components; names reported include `MAIN.poubin`, `FB_0.poubin`, `INT_0.poubin`, `SBR_0.poubin`; symbols, UDTs, allocator, and metadata reportedly stored separately.
- **Reported experiment:** Adding instructions grew a compiled STL stream by approximately 100 bytes while executable bytes grew approximately 11; the assistant's prior account interpreted this as operand metadata and denser executable representation.
- **Reported compatibility claim:** `.poubin` compiled streams nearly identical across SMART V1/V2/V3 and Micro/WIN v4 SP9.
- **Evidence limitation:** No raw files, experimental output, binary diff, or manual pages are available in this conversation for verification. Do not treat these as newly validated findings.

### LT-F002 — LAD versus STL translation

- **Subject:** Representation boundary.
- **Status:** **Proposed design reasoning**.
- **Details:** STL branch stack operations are not one-to-one LadderText constructs; to convert STL to LT, analyze execution/stack effects, reconstruct topology, and emit textual ladder elements. LT-to-STL may generate such operations. The draft emphasizes that the language is not “textual STL with different mnemonics.”
- **Diagram from draft:**

```text
STL
 ↓
execution / stack analysis
 ↓
reconstructed ladder topology
 ↓
Ladder intermediate representation
 ↓
LadderText
```

### LT-F003 — Draft document itself and user-edited state

- **Subject:** Status of authored artifact.
- **Status:** **Observed**.
- **Details:** The assistant generated a 27-section draft titled “LadderText Specification,” labeled **Status: Draft**, with target model “IEC 61131-3 Ladder Diagram, initially targeting Siemens S7-200 SMART.” The user-edited writing-block state retains the draft's technical content and includes the line `LadderText ⁴ a textual reptation of PLC Ladder Diagram (LAD).` This appears anomalous compared with the assistant's original `LadderText is a textual representation ...` wording, but the archival record must preserve the existence of that edit rather than silently correcting it. No technical intent can safely be inferred from the anomalous fragment.
- **Coverage:** This extraction records the draft's major claims, examples, proposed rules and open items, but does not reprint the entire draft verbatim. The original draft and edited state remain the authoritative evidence for their exact wording.

## 6. Examples and Edge Cases

The following are literal examples from the draft or from the conversation summary; indentation and spacing are meaningful. They are not all confirmed valid grammar.

### LT-E001 — Basic series path (assistant draft)

```text
XNO(Start)
XNC(Stop)
OUT(Motor)
```

Assistant's LAD illustration:

```text
Start --| |-- Stop --|/|-- ( Motor )
```

Claimed meaning: normally-open `Start` and normally-closed `Stop` in series energize `Motor` if both power-flow conditions hold. The draft also showed `XNO(A)`, `XNO(B)`, `OUT(C)` with explanatory Boolean `C := A AND B`; this is illustrative, not syntax for LT assignment.

### LT-E002 — Basic parallel path (assistant proposal)

```text
OR A
OR B
END C
```

Intended topology:

```text
       +-- A --+
-------+       +-- C --
       +-- B --+
```

Explicitly **not** intended topology:

```text
       +-- A --
-------+-- B --
       +-- C --
```

The distinction is that `END` converges branches, not a third alternative path.

### LT-E003 — Motor self-hold example (assistant proposal)

```text
XNC(Stop)
OR XNO(Start)
OR XNO(Motor)
END
    OUT(Motor)
```

LAD drawing:

```text
             +-- Start --+
-- Stop NC --+           +-- Motor coil
             +-- Motor --+
```

Meaning: the stop condition is in series with parallel start and holding contacts; output is the merged result. This illustrates intent, not a confirmed parser fixture.

### LT-E004 — Invalid branch with one alternative (assistant proposal)

```text
OR XNO(A)
END OUT(B)
```

Claimed invalid: fewer than two alternatives.

### LT-E005 — Invalid convergence without branches (assistant proposal)

```text
END OUT(B)
```

Claimed invalid: no branches to join.

### LT-E006 — Invalid unclosed branch (assistant proposal)

```text
OR XNO(A)
OR XNO(B)
```

Claimed invalid: missing convergence.

### LT-E007 — Invalid over-indentation (assistant proposal)

```text
OR XNO(A)
OR XNO(B)
END
        OUT(C)
```

Claimed invalid: downstream instruction two levels deeper rather than exactly one.

### LT-E008 — Blank/comment lines (assistant proposal)

```text
OR XNO(A)
OR XNO(B)
END

    // comment syntax TBD

    OUT(C)
```

Claimed behavior: blank lines and comments do not affect structural association. The `//` token is expressly not fixed; the draft also used `<comment>` as a placeholder.

### LT-E009 — Recalled punctuation syntax (summary-only)

```text
| A
| B
+   C
```

```text
| A
| B
+
    C
```

The spacing after `+` is exact in the recovered earlier account. These are archival examples, **not current accepted keyword syntax**.

### LT-E010 — Validation separation (assistant proposal)

```text
MOV_W(A, B)
```

Claimed structurally valid despite a possibly invalid operand; instruction/operand validation occurs after topology parsing.

### LT-E011 — Native loop and stack-instruction placeholders (assistant draft)

```text
FOR
NEXT
```

```text
LPS
LRD
LPP
AENO
```

These are mentions of target instructions / implementation opcodes, not established LT syntax. The draft did not provide a complete loop example.

## 7. Unresolved Questions and Ambiguities

### LT-U001 — Final branch keywords

- **Status:** **Unresolved**.
- **Details:** Assistant proposed `OR`/`END`; also named `BR`/`JOIN`, `OR`/`JOIN`, and other possible names. No direct user choice is visible.

### LT-U002 — Precise indentation and whitespace grammar

- **Status:** **Unresolved**.
- **Details:** Python-inspired indentation confirmed, but exact tab expansion, canonical width, mixed tabs/spaces, same-line join spacing, and nested-branch grammar were not accepted.

### LT-U003 — Comments, network declarations, and file format

- **Status:** **Unresolved**.
- **Details:** Canonical comment delimiter; network declaration/title syntax; encoding and line endings; identifier grammar; string/other literals; hexadecimal spelling; instruction argument grammar all TBD in the draft.

### LT-U004 — Special coils, loops, nested structures

- **Status:** **Unresolved**.
- **Details:** Set/reset coils, control flow, target-dependent FOR/NEXT support, nested branches, and parser diagnostics require further specification.

### LT-U005 — Target-specific behavior and source representation

- **Status:** **Unresolved**.
- **Details:** Exact Siemens S7-200 SMART instruction signatures, address validity, execution semantics for boxes and power flow, and fidelity to invalid graphical LAD were not resolved in this conversation.

### LT-U006 — Draft's normative language versus user acceptance

- **Status:** **Unresolved**.
- **Details:** The assistant draft frequently uses “shall” and “must” despite being unapproved. Such language records what the assistant proposed, not a binding project-wide decision. The user's edits to the draft do not establish endorsement of unchanged sections.

## 8. Cross-Conversation Dependencies

### LT-X001 — Previously discussed grammar

- **Status:** **Observed reference, not independently available**.
- **Details:** The assistant explicitly said it had “recovered the prior LadderText design” but lacked enough exact grammar to call the draft definitive. The summary preserved earlier branch rules and symbols. The original discussions were not reproduced in full in this conversation; a future consolidation must consult their separate archival extracts before treating the earlier rules as verified.

### LT-X002 — Siemens project reverse engineering

- **Status:** **Observed reference, unverified here**.
- **Details:** The summary mentions earlier compiled-STL and `.poubin` investigations. Their raw experimental evidence and original chronology are outside the accessible conversation.

### LT-X003 — Chronology warning

- **Status:** **Observed**.
- **Details:** The sequence visible here is: assistant reports incomplete earlier recollection; user confirms `OUT()` and alphabetic/Python-inspired syntax; assistant generates draft and proposes `OR`/`END`; user requests archival extraction. This is **conversation-local order only**, not project-wide precedence over discussions elsewhere.

## 9. Decision Index

| ID | Subject | Classification |
|---|---|---|
| LT-C001 | Coil `OUT()` | Confirmed |
| LT-C002 | Letters/function-like syntax preferred | Confirmed |
| LT-C003 | Python-inspired indentation | Confirmed |
| LT-C004 | Markdown draft requested | Confirmed |
| LT-P001 | `OR`/`END` branch keywords | Proposed |
| LT-P002 | Same-line/standalone convergence | Proposed |
| LT-P003 | Four-column indentation and tabs | Proposed |
| LT-P004 | Contacts and typed instruction calls | Proposed / summary-recalled |
| LT-P005 | Addressing and literals | Proposed / summary-recalled |
| LT-P006 | Branch execution and convergence semantics | Proposed |
| LT-P007 | Parser and IR architecture | Proposed |
| LT-P008 | Canonical formatting | Proposed |
| LT-P009 | Networks and control flow | Proposed / unresolved |
| LT-P010 | LAD-centric language scope | Proposed |
| LT-S001 | `=(...)` coil alternative | Superseded |
| LT-S002 | `|`/`+` branch proposal | Earlier proposal, potentially superseded |
| LT-S003 | Literal STL stack operators in LT | Rejected in draft model; user confirmation unavailable |
| LT-F001 | SMART compiled-block observations | Observed report, unverified |
| LT-F002 | LAD/STL translation boundary | Proposed reasoning |
| LT-F003 | Draft and edited state | Observed |
| LT-E001–E011 | Source examples and edge cases | Examples, mixed status |
| LT-U001–U006 | Open grammar/semantic issues | Unresolved |
| LT-X001–X003 | Earlier-discussion dependencies | Cross-conversation references |

## 10. Extraction Coverage Audit

### Captured

- Explicit user choices: `OUT()`, alphabetic/function-like syntax, Python-inspired indentation.
- Assistant's uncertainty over prior coil notation and the resulting resolution.
- Assistant's proposed `OR`/`END` replacement and alternative keyword suggestions.
- Draft's contacts, boxes, operands, literals, network and loop placeholders, branch semantics, validation, compilation model, and canonicalization goals.
- Exact meaningful whitespace for branch and indentation examples.
- Invalid-structure examples and explanation of intended topology.
- Earlier `|`/`+` rules and Siemens compiled-program observations **as reported in the available conversation summary**, with provenance and uncertainty flagged.
- User-edited draft's anomalous introductory phrase, without silent correction.

### Could not verify

- The full original messages underlying the assistant's recovered earlier-design account; only a condensed summary is available.
- Whether the earlier `|`/`+` grammar was definitively approved or later revised outside this conversation.
- The raw Siemens manuals, binary files, and experiments referenced by the summary.
- Any user approval of the assistant's full draft, including its `OR`/`END` proposal or its normative wording.
- A complete verbatim copy of every paragraph of the draft within this archival extract; technical claims and important examples have been extracted rather than wholesale reproduced.

### Potential omissions and interpretation risks

- The available summary may omit technical nuance from earlier conversation turns. It must not be treated as equivalent to the original transcript.
- Some draft claims are simplified models (especially side effects, branch evaluation, and Boolean convergence) and are not independently established PLC behavior.
- This extract covers **this conversation only** and must not be used to infer the most recent project-wide LadderText decisions.

**Archival conclusion:** The only newly explicit syntax decisions directly attributable to the user in this conversation are `OUT()` for coils, preference for letter-based/function-like constructs, and Python-inspired indentation. The assistant's extensive draft is preserved here as a set of proposals and examples, not as an accepted specification.
