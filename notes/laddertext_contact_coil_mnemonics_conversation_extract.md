# LadderText — Contact, Edge, and Coil Mnemonics: Conversation Archival Extraction

## 1. Conversation Overview

This document extracts the LadderText-related technical discussion in the accessible conversation, in message order. Its scope is the naming of normally-open and normally-closed contacts, immediate contacts, edge contacts, inversion, and output/set/reset coils. It also records arguments about matching Siemens LAD labels versus Siemens STL and Allen-Bradley terminology, the importance of mnemonic readability, and illustrative LadderText examples.

**Source and coverage:** The user and assistant turns of this conversation are available in the supplied conversation context. The transcript includes some assistant citations to manuals, but the underlying cited passages are not independently available here. The transcript also includes references to LadderText conventions from earlier discussions; those earlier discussions are **not** imported into this extract. This is an archival record, **not** an authoritative language specification. No timestamps or external conversation identifiers are asserted.

**Status discipline:** “Confirmed” denotes an explicit user endorsement of a choice or fact in this conversation. “Proposed” denotes an assistant recommendation not explicitly accepted. “Observed” denotes a stated editor behavior or terminology, with verification level identified. “Superseded” means a recommendation changed during this conversation, not that the project-wide design was formally changed. “Unresolved” denotes an unsettled design choice.

## 2. Confirmed Decisions

### LT-C01 — Use `XNO` and `XNC` for normally-open and normally-closed contacts

- **Status:** Confirmed (user endorsement, contextual rather than a formal grammar ratification).
- **Subject:** Basic contact instruction names.
- **Details:** The user proposed `XNO` for an NO contact and `XNC` for an NC contact. The assistant supported both. The user subsequently affirmed the motivation: “Yes, especially since Siemens LAD gives us the menu choice of” NO and NC contact symbols.
- **Mapping:** `XNO(bit)` conducts when the addressed Boolean bit is true; `XNC(bit)` conducts when false.
- **Reasoning:** These names map directly to the terminology in the Siemens LAD editor, avoiding the mnemonic confusion the user experiences with Allen-Bradley `XIC` and `XIO`.
- **Dependency:** The conversation does not define the complete syntax/grammar or whether these tokens are already committed in a project-wide specification.

### LT-C02 — Siemens LAD terminology is the reference for contact naming

- **Status:** Confirmed as user-expressed design preference; observed editor terminology is user-reported, not independently tested here.
- **Subject:** Naming rationale.
- **Details:** User supplied the following LAD labels:

```text
--| |--  Normally Open
--|/|--  Normally Closed
```

- **Reasoning:** Matching the graphical editor's own menu descriptions makes LAD-to-text translation more immediately recognizable than using Allen-Bradley terminology.

### LT-C03 — `NOT` denotes inversion

- **Status:** Confirmed as an explicit user statement: “Inversion is NOT.”
- **Subject:** Power-flow/Boolean inversion mnemonic.
- **Details:** `NOT` is distinct from contact instructions and is intended for inversion of the current logic/power-flow state, rather than addressing a new contact operand.
- **Open detail:** The precise grammar and restrictions for standalone `NOT` were not discussed.

### LT-C04 — Siemens LAD uses `S`, `R`, `SI`, and `RI` labels

- **Status:** Observed (user-reported LAD editor behavior), **not** confirmation that LadderText must adopt those exact tokens.
- **Subject:** Set/reset and immediate set/reset graphical labels.
- **Details:** User corrected the assistant: “LAD shows set and reset as S and R, and set immediate and reset immediate as SI and RI though.”
- **Consequence:** The assistant reconsidered its earlier preference for `SET`, `RST`, `SETI`, `RSTI` and later preferred the shorter names for LadderText, but the user did not explicitly finalize this selection.

## 3. Proposals and Alternatives

### LT-P01 — Immediate contact names `XNOI` and `XNCI`

- **Status:** Proposed; user did not explicitly accept the exact tokens.
- **Alternatives raised by user:** `INO`, `INC`, `XNOI`, `XNCI`.
- **Assistant preference:** `XNOI` and `XNCI` because they preserve the `XNO`/`XNC` root and add a consistent `I` suffix for immediate access.
- **Rationale:** `INO`/`INC` obscure the relationship with standard contacts and could be interpreted differently; `I` aligns with the Siemens immediate mnemonic convention.
- **Semantics discussed:** Immediate contacts read the physical input state rather than relying on the ordinary process-image state; examples used `I0.0` as operand. The precise supported address classes and timing guarantees were not established.

### LT-P02 — Edge contact names `XP` and `XN`

- **Status:** Proposed; no explicit user acceptance.
- **Alternatives raised by user:** `P`/`N`, `XP`/`XN`, `XTP`/`XTN`, `XEP`/`XEN`; user recalled Siemens STL `EU` and `ED`.
- **Assistant preference:** `XP` and `XN`, reflecting positive and negative transition LAD symbols while retaining the `X` prefix for contact-like instructions.
- **Reasoning:** `P`/`N` already map to Siemens LAD symbols; the `T` in `XTP`/`XTN` was judged redundant; `E` in `XEP`/`XEN` was judged ambiguous (edge/event/enable/examine).
- **Semantics claimed in discussion:** `XP(A)` is true for a scan on a `0 → 1` transition; `XN(A)` is true for a scan on a `1 → 0` transition. This was a simplified explanation, not a full definition of PLC edge memory or rung-power-flow behavior.
- **Open details:** Whether the edge instruction takes an explicit operand, how its previous state is retained, and whether the Siemens-specific LAD edge behavior is faithfully represented by `XP(A)`/`XN(A)` were not resolved.

### LT-P03 — Initial descriptive output family

- **Status:** Proposed, subsequently superseded as assistant preference for set/reset mnemonics.
- **Initial assistant proposal:** `OUT`, `OUTI`, `SET`, `SETI`, `RST`, `RSTI`.
- **Rationale:** Descriptive names improve lexical salience and are recognizable independently of the Siemens graphical abbreviations. `OUT` was preferred to `O`, since Siemens STL uses `O` for OR. `RST` was preferred to `RES` for compactness.
- **Distinction:** These are coil operations, not general-purpose assignments.

### LT-P04 — Revised compact output family

- **Status:** Proposed; latest assistant preference in this conversation, **not explicitly accepted by user**.
- **Tokens:** `OUT`, `OUTI`, `S`, `SI`, `R`, `RI`.
- **Reasoning:** `S`, `R`, `SI`, and `RI` are already visually familiar from Siemens LAD; they are short and systematically related by the `I` suffix. `OUT` avoids the ambiguity of `O` with OR.
- **Tradeoff:** The compact forms can be easier to overlook, particularly the single-character difference between `S`/`SI` and `R`/`RI`; longer `SET`/`RST` have greater lexical salience. Short tokens also have fewer opportunities for character transposition and misspelling, although a single-character substitution between valid `S` and `R` is possible; the assistant's categorical statement that they are “almost impossible to mistype as another valid instruction” was overstated.

### LT-P05 — `X` prefix as a mnemonic namespace

- **Status:** Proposed explanation, not formally defined.
- **Details:** Assistant described `X` as marking contact/test or contact-like operations and distinguishing them from output operations. It illustrated hypothetical `XAND`, `XOR`, `XNOT` to show possible naming consistency.
- **Important limitation:** Those hypothetical names were **not** proposed as adopted LadderText features. The assistant also observed that, absent systematic meaning for `X`, shorter `NO`/`NC` could be cleaner.

## 4. Rejected and Superseded Designs

### LT-S01 — Allen-Bradley `XIC`/`XIO` as LadderText contact names

- **Status:** Not selected in assistant recommendation; not an explicit formal user rejection.
- **Details:** The user said they regularly confuse `XIC` (`XNO`) and `XIO` (`XNC`) because they appear inverted. Assistant explained `XIC` = *Examine If Closed*, `XIO` = *Examine If Open*. The words describe the tested logical contact condition, not whether the LAD symbol is normally open/closed.
- **Replacement proposed and user-supported:** `XNO`/`XNC`, matching Siemens LAD labels.

### LT-S02 — `INO`/`INC` versus `XNOI`/`XNCI`

- **Status:** Assistant-disfavored alternative; no explicit user rejection.
- **Reason:** Breaks consistent root-plus-immediate-suffix naming and can be misread.
- **Preferred proposal:** `XNOI`/`XNCI`.

### LT-S03 — `XTP`/`XTN` and `XEP`/`XEN`

- **Status:** Assistant-disfavored alternatives; no explicit user rejection.
- **Reason:** `T` adds length without much distinction; `E` is semantically overloaded.
- **Preferred proposal:** `XP`/`XN`.

### LT-S04 — `SET`/`SETI` and `RST`/`RSTI` as preferred set/reset names

- **Status:** Superseded **as assistant preference**, not explicitly rejected by user.
- **Chronology:** Assistant first favored descriptive tokens; user pointed out Siemens LAD labels `S`, `R`, `SI`, `RI`; assistant initially still defended descriptive names; user asked specifically about readability and typing risks of short forms; assistant then revised its preference to `S`, `SI`, `R`, `RI`.
- **Replacement proposal:** `OUT`, `OUTI`, `S`, `SI`, `R`, `RI`.

### LT-S05 — `O` as output mnemonic

- **Status:** Assistant-disfavored alternative.
- **Reason:** Potential collision/confusion with STL `O` for OR; `OUT` is clearer.

## 5. Technical Findings and Implementation Details

### LT-F01 — Logical versus physical NO/NC terminology

- **Status:** Observed conceptual distinction; no physical experiment.
- **Details:** In electrical hardware, NO/NC describes a contact's normal mechanical condition. In LAD, an NO contact symbol is a logical test true when the addressed bit is `1`; an NC symbol is true when the addressed bit is `0`. A physical normally-closed switch wired to an input is not automatically equivalent to the LAD NC instruction: the addressed input bit and the instruction are separate concepts.
- **Importance:** The LadderText documentation should explicitly define logical contact semantics to avoid conflating field wiring with LAD tests.

### LT-F02 — Allen-Bradley naming and mapping

- **Status:** Observed terminology as explained by assistant; no manual independently examined in this extraction.
- **Details:** `XIC B` examines whether the logical contact is closed, true when `B = 1`, equivalent to LAD NO (`XNO`). `XIO B` examines whether it is open, true when `B = 0`, equivalent to LAD NC (`XNC`). The apparent inversion comes from confusing “closed/open” with “normally closed/normally open.”

### LT-F03 — Siemens STL versus LAD terminology

- **Status:** Observed/reported, not independently reverified from source manuals.
- **Details:** The assistant cited standard Siemens STL bit-logic instructions `LD`, `A`, `O` for positive tests and `LDN`, `AN`, `ON` for negated tests. Immediate variants mentioned were `LDI`, `AI`, `OI`, `LDNI`, `ANI`, `ONI`. The user recalled edge mnemonics `EU` and `ED`; assistant agreed these correspond to graphical positive/negative transition symbols `P` and `N` in LAD/FBD. These are **target-specific mnemonic observations**, not language-level LadderText instructions.
- **Verification limit:** Prior assistant responses included manual citations, but the cited source text is not available as an inspectable source in this extraction. Exact PLC-family/version applicability should be checked during specification consolidation.

### LT-F04 — Output versus set/reset semantics

- **Status:** Proposed semantic definitions reflecting standard coil behavior.
- **Details:** `OUT(B)` writes the current rung/power-flow Boolean to `B` each execution. `S(B)` or `SET(B)` sets `B` when power flow is true and otherwise leaves it unchanged. `R(B)` or `RST(B)` resets `B` when power flow is true and otherwise leaves it unchanged. Immediate variants were described as immediately writing an output, but the exact interaction with process images, permissible addresses, and execution ordering was not specified.
- **Implementation dependency:** These are coil-like instructions, not arbitrary unconditional bit writes.

### LT-F05 — Edge contacts and scan behavior

- **Status:** Assistant technical description, simplified.
- **Details:** Assistant described edge instructions as conditionally passing power flow for one scan at a transition. The full state model (per-instruction storage, whether edge detection applies to operand state or incoming rung state, first-scan behavior, and compilation constraints) remains unspecified. In particular, examples with `XP(A)` and `XN(A)` should not be taken as proof of direct Siemens LAD-to-LadderText mapping.

### LT-F06 — Output symbol representation

- **Status:** Assistant-provided illustrations, not independently verified against Siemens editor rendering.
- **Details:** Assistant illustrated graphical coils as `--( )--`, `--(S)--`, `--(R)--`, `--(I)--`, `--(SI)--`, `--(RI)--`. User explicitly affirmed the labels `S`, `R`, `SI`, `RI`, but did not verify the exact ASCII graphics or the `I` label for output immediate.

## 6. Examples and Edge Cases

The following reproduce meaningful syntax examples from the conversation. They are **illustrations**, not necessarily valid complete LadderText networks under a finalized grammar.

### LT-E01 — Basic contact mapping

```text
XNO(A)  → A
XNC(A)  → NOT A
```

An earlier assistant description also used:

```text
XNO(x)    Test x for TRUE
XNC(x)    Test x for FALSE
```

### LT-E02 — Contact chain and output, first illustrative form

```text
XNO(Start)
    XNC(Fault)
    Motor_Run
```

**Caveat:** `Motor_Run` without `OUT(...)` was an assistant example; it was not established as valid coil syntax. A later illustration used the explicit `OUT` form:

```text
XNO(A)
    OUT(B)
```

### LT-E03 — Contact naming contrast

```text
XIC B
```

and

```text
XIO B
```

These are Allen-Bradley mnemonic illustrations, not LadderText proposals. The intended equivalence is `XIC ≈ XNO`, `XIO ≈ XNC`.

### LT-E04 — Immediate contact examples

```text
XNO(A)   ≈ A
XNC(A)   ≈ NOT A

XNOI(I0.0)  ≈ physical I0.0
XNCI(I0.0)  ≈ NOT physical I0.0
```

These are simplified semantic approximations. The `I0.0` syntax was used as a Siemens-style input address.

### LT-E05 — Edge instructions

```text
XP(A)    Positive edge
XN(A)    Negative edge
```

```text
XP(A)    = 1 for one scan when A: 0 → 1
XN(A)    = 1 for one scan when A: 1 → 0
```

```text
XP(Start)
    Motor_Start
```

**Caveat:** `Motor_Start` alone as output is not verified syntax; edge storage semantics were not resolved.

### LT-E06 — Output, set, and reset semantics

```text
XNO(A)
    OUT(B)
```

Means approximately `B := A`.

```text
XNO(A)
    SET(B)
```

Means approximately `if A then B := 1`.

```text
XNO(A)
    RST(B)
```

Means approximately `if A then B := 0`.

### LT-E07 — Initial descriptive output family

```text
OUT(M)
OUTI(Q0.0)

SET(M)
SETI(Q0.0)

RST(M)
RSTI(Q0.0)
```

### LT-E08 — Compact set/reset alternative and readability comparison

```text
XNO(Start)
    S(Motor_Run)

XNO(Stop)
    R(Motor_Run)
```

```text
SI(Q0.0)
RI(Q0.1)
```

```text
S(Motor_Run)
R(Motor_Run)
```

Compared with:

```text
SET(Motor_Run)
RST(Motor_Run)
```

The compact forms map to familiar Siemens LAD labels; the longer forms are more visually conspicuous in dense text.

### LT-E09 — Last assistant-preferred vocabulary (not ratified)

```text
// Contacts
XNO
XNC
XNOI
XNCI

// Edges
XP
XN

// Logic
NOT

// Coils
OUT
OUTI
S
SI
R
RI
```

### LT-E10 — Other illustrative names, not language features

```text
XAND(...)
XOR(...)
XNOT(...)
```

These were hypothetical examples of a possible `X` naming convention, **not** accepted instructions.

## 7. Unresolved Questions and Ambiguities

### LT-U01 — Final output mnemonic selection

- **Status:** Unresolved.
- **Question:** Does LadderText formally use `S`/`SI`/`R`/`RI` or `SET`/`SETI`/`RST`/`RSTI`? The assistant's latest preference is the compact family, but the user only asked about its readability and error risks.

### LT-U02 — Immediate and edge mnemonic ratification

- **Status:** Unresolved.
- **Question:** Whether `XNOI`/`XNCI` and `XP`/`XN` are final names; the user proposed alternatives and received recommendations but did not explicitly accept them.

### LT-U03 — Operand model for edge instructions

- **Status:** Unresolved.
- **Question:** Does an edge instruction inspect an operand, incoming power flow, or a combination? How is edge state retained? How are repeated instances, initial scan, and branch semantics handled?

### LT-U04 — Exact immediate semantics

- **Status:** Unresolved.
- **Question:** Allowed addresses and target-specific behavior for immediate contacts and coils; whether the output process image is also updated; whether the same syntax generalizes beyond Siemens S7-200 SMART.

### LT-U05 — Complete LadderText syntax and legality

- **Status:** Unresolved within this conversation.
- **Question:** Whether example snippets constitute complete networks, whether bare symbols can be coil instructions, and how indentation, nesting, and contacts/coils interact. Some examples are shorthand.

### LT-U06 — Meaning of `X` and collision policy

- **Status:** Unresolved.
- **Question:** Whether `X` is formally reserved as a contact/test prefix, and whether future operators may share it. No formal namespace policy was accepted.

### LT-U07 — Error detection for compact tokens

- **Status:** Unresolved.
- **Question:** Whether compiler diagnostics, editor completion, highlighting, or lints should guard against valid-but-wrong substitutions (`S` versus `R`) or accidental omission of `I`. No implementation was discussed.

## 8. Cross-Conversation Dependencies

### LT-D01 — Prior choice of `OUT()`

- **Status:** Referenced dependency, not reverified from earlier conversations.
- **Details:** The conversation treats `OUT` as an established or strongly preferred output name, and assistant examples use `OUT(...)`. Its formal origin, exact adoption status, and full grammar are outside this conversation.

### LT-D02 — LadderText intended relationship to Siemens LAD

- **Status:** Referenced design context.
- **Details:** The assistant repeatedly framed LadderText as a textual representation close to Siemens LAD and targeting S7-200 programmers. The user confirmed that Siemens LAD labels matter to naming. Broader portability and compiler architecture are not specified here.

### LT-D03 — Manuals and prior assistant citations

- **Status:** External dependency, unverified in this extraction.
- **Details:** Earlier assistant responses referred to Siemens manuals and cited excerpts via transient file citations. The documents and their exact cited passages are not reproduced in this conversation's accessible text. Consolidation should verify the exact STL instruction set and immediate/edge semantics against the appropriate target manual.

## 9. Decision Index

| ID | Subject | Status |
|---|---|---|
| LT-C01 | `XNO` / `XNC` contact names | Confirmed (user endorsement) |
| LT-C02 | Siemens LAD NO/NC labels as naming reference | Confirmed preference / observed user report |
| LT-C03 | `NOT` inversion | Confirmed |
| LT-C04 | Siemens LAD `S`, `R`, `SI`, `RI` labels | Observed (user report) |
| LT-P01 | `XNOI` / `XNCI` | Proposed |
| LT-P02 | `XP` / `XN` | Proposed |
| LT-P03 | Descriptive output family | Proposed; later assistant preference superseded |
| LT-P04 | Compact output family | Proposed; latest assistant preference |
| LT-P05 | `X` as contact/test prefix | Proposed explanation |
| LT-S01 | `XIC` / `XIO` instead of `XNO` / `XNC` | Not selected |
| LT-S02 | `INO` / `INC` | Assistant-disfavored |
| LT-S03 | `XTP` / `XTN`, `XEP` / `XEN` | Assistant-disfavored |
| LT-S04 | Descriptive set/reset as latest preference | Superseded as assistant preference |
| LT-S05 | `O` as output | Assistant-disfavored |
| LT-F01 | Physical vs logical NO/NC | Observed conceptual distinction |
| LT-F02 | `XIC` / `XIO` mapping | Observed explanation |
| LT-F03 | Siemens STL vs LAD mnemonics | Reported, externally unverified |
| LT-F04 | Coil semantics | Proposed semantic definition |
| LT-F05 | Edge scan semantics | Simplified explanation |
| LT-F06 | Graphical coil symbol rendering | Assistant illustration / partial user confirmation |
| LT-E01–E10 | Preserved examples and edge cases | Illustrative |
| LT-U01–U07 | Outstanding ambiguities | Unresolved |
| LT-D01–D03 | Prior discussions and manuals | External dependencies |

## 10. Extraction Coverage Audit

- **Covered:** Initial contact names and rationale; XIC/XIO confusion; Siemens LAD NO/NC symbols; immediate contact alternatives; edge instruction alternatives; `NOT`; output, immediate output, set, reset and their immediate variants; Siemens LAD set/reset labels; assistant preference changes; lexical salience and typo tradeoffs; output semantics; all distinct meaningful examples, including shorthand examples that may not compile.
- **Classification check:** Only the user's clear endorsements and statements are treated as confirmed; the assistant's preferred immediate, edge, and final compact output tokens are not misrepresented as user-ratified decisions.
- **Chronology check:** The change from descriptive to compact set/reset names is recorded explicitly. This is **conversation-local** chronology, not project-wide decision precedence.
- **Syntax check:** Examples preserve the meaningful indentation and punctuation as originally shown; formatting-generated code-block IDs are omitted because they are display metadata, not LadderText syntax.
- **Contradictions/uncertainties:** The conversation alternates between bare-symbol output examples and explicit `OUT(...)` examples; this is flagged, not silently normalized. The claim that one-letter tokens are almost impossible to mistype into other valid instructions is qualified. Edge-operand semantics remain unsettled.
- **Source limitation:** All substantive visible messages in **this conversation** were available. The underlying Siemens manual passages previously cited by the assistant were not available for independent verification in this extraction. Prior LadderText discussions and any project-wide decisions made elsewhere were deliberately not imported. No GitHub repository changes were made.
