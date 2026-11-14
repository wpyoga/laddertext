# LadderText — Target Instruction Types, Power-Flow Constraints, and AST Translation

## 1. Conversation Overview

This archival extract records the LadderText (LT) technical discussion accessible in this conversation. Its main subjects are (a) whether contacts, coils, boxes, and special instructions need distinct visible plain-LT syntax; (b) target-specific instruction classification and network placement; (c) S7-200 SMART V2.8 power-flow and network legality rules; (d) extensible types in PLC target definitions; and (e) parsing, semantic resolution, validation, and translation between LT and vendor LAD.

**Coverage limitation:** The earliest portion of this conversation is available here only through a conversation summary, not verbatim turns. Its points are identified as **summary-only** below. The later exchange, beginning with the question about contacts/coils/instructions and continuing through the architecture agreement, is available in conversational form, though some of the earlier assistant's source citations refer to documents that are not independently available in this extraction. This is an archival record, **not** a consolidated or authoritative LT specification. No other conversations were consulted to fill gaps.

**Status terminology:** **Confirmed** = explicitly accepted/established by the user; **Proposed** = assistant proposal without explicit user adoption; **Rejected** = explicitly discarded; **Superseded** = replaced by a later formulation in this conversation; **Unresolved** = not settled; **Observed** = reported/documented behavior, with verification limits stated. A user's agreement to an architectural direction does not automatically approve every illustrative keyword, property name, or example in the assistant's reply.

## 2. Confirmed Decisions

### LT-C01 — Target-aware rather than target-neutral plain LT
**Status:** Confirmed.

The user explicitly explained that LT is for someone already familiar with the original programming environment who wants additional capabilities. LT is “inseparable” from that environment: the current target is Siemens, and a future IEC target would use different instruction names in IEC mode. The user did not expect someone unfamiliar with the selected PLC instruction set to fully understand the program. Thus the target's instruction catalog may determine the meaning and graphical class of an instruction rather than requiring visible type markers in plain LT.

**Boundary:** This does not establish the full format or feature set of a hypothetical IEC target.

### LT-C02 — SBR/FB calls do not continue power flow
**Status:** Confirmed.

The user stated: “subroutines and function blocks do not continue power flow. Any computation result and state should be captured by symbols, and then used as necessary in the following rungs.” The prefixes `!` for SBR and `@` for FB were established in the earlier accessible summary. A user-defined SBR named `XNO` is called `!XNO(...)`, distinct from the built-in contact `XNO(...)`.

The assistant interpreted calls as terminal statements along an LT power-flow path and proposed forbidding indented successors beneath `!SBR(...)` and `@FB(...)`. The user did not separately confirm the exact validator wording or AST representation, but did explicitly confirm the non-continuation semantics.

### LT-C03 — `NEXT()` must occupy its own Network
**Status:** Confirmed (user-stated target constraint).

The user corrected the assistant's generic coil model: “The NEXT coil has to stand alone in a Network.” No contact may precede it, and it cannot share its Network with any other element. The user was **uncertain** whether this implies `NEXT` does not accept power flow internally; a standalone direct-rail element may still be treated as receiving power from the rail. Therefore *standalone placement* is the confirmed observable rule; the internal accepts-power interpretation is unresolved.

### LT-C04 — S7-200 SMART instruction legality belongs in target definitions
**Status:** Confirmed.

The user accepted that rules such as legal network starts, contacts requiring a following element, `NEXT` standalone placement, and vendor graphical shapes are PLC-family implementation details. The scope at this point was **S7-200 SMART V2.8 only**. The user agreed that such constraints should be encoded in the S7-200 SMART target definition, not universally hard-coded into LT's syntax.

### LT-C05 — Contact cannot terminate a row
**Status:** Confirmed (user-stated S7-200 constraint).

The user specified that a contact cannot be at the end of a row; the row must end in a box or coil. This must be expressible in the target definition. The assistant proposed a `successor = required` property for contacts. The exact name and treatment of branches/row endings were not finalized. The user's assertion is preserved as stated; its exact exceptions and editor-specific interpretation were not independently tested here.

### LT-C06 — Extensible, type-based target instruction definitions
**Status:** Confirmed direction; exact DSL unresolved.

The user requested “a better syntax. Maybe type-based, and types can be extended, and then instructions (contact, coil, box) can be defined as belonging to a type.” The assistant proposed reusable instruction types, derivation/inheritance, and individual instructions assigned to those types. The subsequent discussion proceeded on that basis, and the user later agreed to the overall architecture. **However, neither the example DSL syntax nor the exact inheritance/property model was explicitly ratified.**

### LT-C07 — Parser, AST, target resolution/validation, target translator
**Status:** Confirmed architectural direction.

The user asked whether LT is parsed into an AST and then translated into PLC-family LAD. The assistant proposed the refined pipeline:

```text
LT source
   |
   v
LT parser
   |
   v
Syntactic LT AST
   |
   v
Target resolution / validation
   |
   v
Resolved LT AST
   |
   v
PLC-family-specific LAD translator
   |
   v
S7-200 SMART LAD representation
```

The user explicitly responded “Agreed. Keep that in mind when we generate the spec.” This confirms the architectural separation, but does not settle AST class names, serialization, precise validation order, or Siemens binary format.

### LT-C08 — Plain LT and Grid LT have different purposes [summary-only]
**Status:** Confirmed in available prior-conversation summary; verbatim acceptance unavailable.

Plain LT is a semantic, structured textual LAD representation, using Python-inspired indentation for series/power-flow continuation. Grid LT preserves raw grid/cell topology, including invalid LAD. Plain LT need not encode malformed graphical topology. Grid LT is not the topic of the later syntax discussion.

### LT-C09 — Built-in and user-defined call notation [summary-only]
**Status:** Established in accessible summary; verbatim turns unavailable.

Plain LT built-ins use `MNEMONIC(arguments)`, including `XNO(...)`, `XNC(...)`, and `OUT(...)`; `OUT()` is preferred to a symbolic coil glyph. SBR calls use `!Name(...)`, FB calls `@Name(...)`. Built-in and user-defined namespaces are therefore distinguishable even if names coincide. The discussion favored no additional contact/coil/box punctuation in plain LT; exact strength of user acceptance for that no-marker choice cannot be verified from the summary alone.

### LT-C10 — Curly-brace branch direction [summary-only]
**Status:** Reported as current conclusion in available summary; precise syntax and user acceptance not independently verifiable.

Branch syntax moved toward curly braces rather than slash/backslash notation. Statements after a branch merge are indented one level deeper. The summary says there is no valid multiple-branch merge without a subsequent statement. Exact brace examples and full rationale are not present in the accessible verbatim record, so this extract cannot reproduce them faithfully.

## 3. Proposals and Alternatives

### LT-P01 — Uniform call syntax plus target-resolved presentation classes
**Status:** Proposed, favored in prior summary.

Keep `MNEMONIC(arguments)` for all built-in contacts, boxes, and coils; use the target catalog to classify graphical rendering (`CONTACT`, `BOX`, `COIL`, possibly more detailed subtypes). Benefits: concise source, consistent syntax, no redundant shape annotation; instruction definitions are needed anyway for operands and semantics. Costs: an unknown mnemonic cannot be fully resolved without the selected target catalog. The alternative was distinct punctuation, e.g. `?XNO`, `=OUT`, or other delimiters; it makes shape explicit but adds noise and risks disagreement between the marker and instruction catalog. SBR/FB `!`/`@` prefixes solve a genuine namespace issue, unlike shape markers.

### LT-P02 — Initial start/continue/placement flags
**Status:** Superseded as a sufficient model; retained as design history.

The assistant first suggested properties like `start = allowed`, `continue = allowed`, `placement = network_only`, and a matrix of predecessor/successor permission. Example:

```text
type ELEMENT

type CONTACT extends ELEMENT
    start = allowed
    continue = allowed

type BOX extends ELEMENT
    start = forbidden
    continue = allowed

type COIL extends ELEMENT
    start = forbidden
    continue = forbidden

type STANDALONE_COIL extends COIL
    placement = network_only
```

```text
instruction XNO  : CONTACT
instruction XNC  : CONTACT
instruction MOVW : BOX
instruction TON  : BOX
instruction OUT  : COIL
instruction SET  : COIL
instruction RST  : COIL
instruction NEXT : STANDALONE_COIL
```

This was an illustrative DSL, not approved syntax. The later contact-end rule showed that “can continue” is insufficient: an element can **require** a successor, **optionally** have one, or **forbid** one.

### LT-P03 — Successor cardinality and network placement
**Status:** Proposed refinement; motivation confirmed by user.

The assistant refined the example types to:

```text
type CONTACT
    shape = contact
    start = allowed
    successor = required

type BOX
    shape = box
    start = forbidden
    successor = optional

type COIL
    shape = coil
    start = forbidden
    successor = forbidden
```

These are **approximate examples**, not verified exhaustive S7-200 SMART rules. In particular, `BOX successor = optional` and `COIL start = forbidden` may require instruction/context-specific exceptions. The names were explicitly left open. `NEXT` also requires `placement = network_only` rather than only a predecessor/successor flag.

### LT-P04 — Inheritance and graphical specialization
**Status:** Proposed.

The assistant considered separating graphical classifications from structural traits, avoiding complicated multiple inheritance, and deriving specialized types:

```text
type CONTACT
    shape = contact
    start = allowed
    continue = allowed

type BOX
    shape = box
    start = forbidden
    continue = allowed

type COIL
    shape = coil
    start = forbidden
    continue = forbidden

type NETWORK_ONLY_COIL extends COIL
    placement = network_only
    start = allowed

instruction NEXT : NETWORK_ONLY_COIL
```

Possible further specialization:

```text
type CONTACT

type BIT_CONTACT extends CONTACT
type COMPARE_CONTACT extends CONTACT

instruction XNO : BIT_CONTACT
instruction XNC : BIT_CONTACT
instruction LDW_EQ : COMPARE_CONTACT
```

```text
type BOX

type TIMER_BOX extends BOX
type COUNTER_BOX extends BOX
type MOVE_BOX extends BOX

instruction TON  : TIMER_BOX
instruction CTU  : COUNTER_BOX
instruction MOVW : MOVE_BOX
```

A future target could define `type IEC_FUNCTION extends BOX`. The assistant distinguished extensible **type names** from a smaller set of **primitive semantic properties** that the LT validator must understand. No syntax, override semantics, inheritance linearization, or list of primitives was settled.

### LT-P05 — Separate mnemonic, presentation, flow, and placement dimensions
**Status:** Proposed conceptual decomposition.

An instruction definition may distinguish: (1) spelling/namespace; (2) LAD graphical class; (3) whether it can start, continue, or terminate a power-flow path; (4) whether it is standalone or otherwise constrained within a Network; (5) operand/parameter definitions. The `NEXT` example motivated not deriving placement solely from graphical shape or “accepts power.” Context-sensitive legality (e.g. SCR regions) may require predicates beyond booleans.

### LT-P06 — Syntax AST versus resolved AST
**Status:** Proposed detail within accepted architecture.

A target-light parser recognizes generic calls and structural indentation. Semantic resolution maps a mnemonic to a target instruction/type and checks operands and legality. Syntax errors (e.g. unclosed `XNO(Start`) should be distinct from target legality errors (e.g. contact ending a path). Resolved nodes might carry `instruction`, `type`, and parsed `operands`. Exact AST layout and whether resolution mutates the AST or creates another tree remain open.

### LT-P07 — Reverse translation
**Status:** Proposed as desirable round-trip symmetry.

```text
S7-200 SMART LAD
        |
        v
Target LAD decoder
        |
        v
Resolved LT AST
        |
        v
LT formatter
        |
        v
Plain LT
```

The assistant described this as conceptually important for round-trip conversion. No precise reversibility guarantees, layout-preservation requirements for plain LT, or import algorithm were settled here.

## 4. Rejected and Superseded Designs

### LT-R01 — Visible contact/coil punctuation
**Status:** Not selected/favored against; **not explicitly rejected by user in available verbatim turns**.

Earlier alternatives included `?XNO`, `=OUT`, or differing delimiters. The assistant recommended uniform built-in call notation, using the target catalog for classification. The user's later explanation of target-aware LT supports the rationale, but an explicit formal rejection of all marker variants is not visible. Do not classify this as an irrevocable language prohibition.

### LT-R02 — Generic `continue=yes/no` alone
**Status:** Superseded.

It cannot distinguish a contact that **must** be followed by another element from a box that **may** terminate a row. The contact-end constraint prompted `successor = required|optional|forbidden` as a proposed replacement. Placement remains a separate dimension.

### LT-R03 — Treat `NEXT` as an ordinary non-continuing coil
**Status:** Corrected/superseded by explicit user statement.

The initial assistant model treated `NEXT` as a coil-like path terminator. The user corrected it: `NEXT()` must be the **only** element in its Network, with no preceding contact. The assistant replaced the weaker rule with `network_only` / `STANDALONE_COIL` proposals. Whether the rail supplies logical power remains unresolved.

### LT-R04 — “Every Network must begin with a contact except NEXT”
**Status:** Superseded as a universal S7-200 SMART formulation.

The user initially asserted that the first instruction in an S7-200 Network must be a contact, “unless it's NEXT, I guess.” The assistant responded that some Siemens LAD instructions can connect directly to the left power rail, citing SCR-related exceptions. The user agreed that legality should be target-defined. The narrower claim “ordinary Networks usually start with a contact” was retained as a working heuristic, **not** as a universal grammar rule. Specific exceptions need verification against the selected V2.8 manual/editor.

### LT-R05 — Universal hard-coded power-flow rules
**Status:** Superseded by target-definition approach.

The initial discussion risked expressing contact/coil/box constraints as intrinsic LT rules. The user identified these as PLC-family details; the accepted architecture places their validation in the selected target.

### LT-R06 — Earlier branch glyph notation [summary-only]
**Status:** Reported rejected/superseded in accessible summary.

Slash/backslash branch syntax was abandoned in favor of a curly-brace direction. The full competing examples and reasons are unavailable in the visible conversation and cannot be reconstructed exactly.

## 5. Technical Findings and Implementation Details

### LT-F01 — Vendor LAD conventions are not universal
**Status:** Observed/general technical discussion; not independently verified against multiple vendors here.

The assistant stated that IEC 61131-3 LAD supplies broad concepts (rails, connections, contacts, coils, functions and function blocks), but vendor implementations differ in allowable left-rail elements, network structures, and instruction presentation. The user explicitly suspected these rules were not universal. No systematic cross-vendor survey was conducted; this is a design rationale, not a verified portability matrix.

### LT-F02 — S7-200 logic-stack and rail examples
**Status:** Reported from assistant's manual reading; **source not reverified in this extraction**.

The assistant described S7-200 STL `LD`, `A`, and `O` as loading/combining Boolean logic, and cited a Siemens FOR/NEXT example where a contact-driven FOR network becomes:

```text
LD I2.0
FOR VW100, +1, +100
```

while a separate `NEXT` network becomes:

```text
NEXT
```

The assistant also claimed SCR-segment exceptions: boxes and output coils can be connected directly to the rail in an SCR segment, and `SCRE` can be connected directly to the rail for an unconditional end. Earlier assistant messages cited uploaded manuals, but their original citation targets are not independently accessible in this extraction. Preserve as **reported documentation findings, pending source recheck**; do not silently elevate them to independently verified facts.

### LT-F03 — Standalone is distinct from power acceptance
**Status:** Confirmed conceptual distinction; internal `NEXT` behavior unresolved.

`NEXT` may have a direct rail connection while still forbidding a preceding contact or any other element. The LT validator can enforce standalone placement without deciding whether the Siemens execution model regards the instruction as accepting power flow.

### LT-F04 — Parsing versus semantic legality
**Status:** Accepted architecture; diagnostic details proposed.

The parser should recognize structurally valid LT without requiring full vendor instruction semantics at lexing/parsing time. The target resolver should resolve names, instruction types, operands, and placement/power-flow rules. The translator then emits the target's LAD representation. This separates malformed syntax from syntactically valid but target-illegal code.

### LT-F05 — Grid LT implementation notes [summary-only]
**Status:** Reported design discussion; precise approvals unavailable.

Siemens LAD storage was described as per-cell, with contacts, coils, boxes, empty cells, connectors, and right-edge vertical-line information. Multi-cell boxes grow downward. A proposed Grid LT convention puts the call mnemonic and all parameters in the top cell, with lower cells marked `SPAN` (or equivalent), despite Siemens raw storage distributing box connector parameters across cells. Explicit parameter row numbers were considered likely unnecessary if reconstructable from the POU definition. Grid LT is intended to retain invalid LAD/raw topology; these details are **not** plain LT syntax decisions.

### LT-F06 — Branch merge semantics [summary-only]
**Status:** Reported prior conclusion, not verifiable from full source.

Plain LT indentation expresses horizontal series/AND continuation, including a one-level deeper successor after a branch merge. The summary says an empty merge (multiple branches joining without a subsequent element) is not valid. The prior discussion also preferred compact ASCII diagrams with vertically aligned `+` signs. Exact syntax and examples are unavailable.

## 6. Examples and Edge Cases

The following preserve examples from the accessible conversation, with their original meaningful indentation. They are **illustrative**, not all valid or accepted source programs. Names and operand ordering in examples should not be mistaken for verified S7-200 SMART V2.8 signatures.

### LT-E01 — Built-ins versus user-defined namespace [summary-only]

```text
XNO(...)
!XNO(...)
@FBName(...)
OUT(...)
```

`XNO(...)` is a built-in contact; `!XNO(...)` could call a user-defined subroutine named XNO; `@FBName(...)` calls an FB. Built-in visual shape is not signaled by punctuation.

### LT-E02 — Continuing built-in chain versus terminal SBR call

```text
XNO(Start)
    MOVW(Source, Dest)
    OUT(Run)

XNO(Start)
    !CalculateSomething(...)
```

The assistant used this to contrast a path of built-in elements with a subroutine call that does not continue LAD power flow. The user confirmed the latter property, not the exact illustrative program semantics.

### LT-E03 — Invalid continuation beneath SBR/FB calls

```text
XNO(Start)
    !Calculate(...)
        OUT(Result)
```

```text
XNO(Start)
    @Controller(...)
        XNO(ControllerDone)
            OUT(Motor)
```

Both were proposed as invalid because a subroutine/FB call does not provide a power-flow output for a nested successor. A proposed alternative places use of the output symbol in another rung:

```text
XNO(Start)
    @Controller(...)

XNO(ControllerDone)
    OUT(Motor)
```

**Important ambiguity:** The assistant used “following rungs” and illustrated separate top-level chains without explicit Network delimiters. This conversation does not define how multiple rungs/Networks are separated in complete LT source.

### LT-E04 — `NEXT` standalone and invalid variants

Valid as a standalone Network element:

```text
NEXT()
```

Invalid with a preceding contact:

```text
XNO(M0.0)
    NEXT()
```

Invalid with an indented successor:

```text
NEXT()
    OUT(Q0.0)
```

The assistant also stated that a parallel branch containing `NEXT()` alongside another element is invalid. The user confirmed `NEXT` must stand alone; the exact branch syntax is not present here.

### LT-E05 — Normal contact cannot terminate a row

```text
XNO(Start)
```

This is syntactically recognizable but, per the user's S7-200 constraint, invalid as a complete path because the contact needs a following box or coil. The example is only invalid **when it is the entire completed row/network path**, not merely as an intermediate editor state.

### LT-E06 — Invalid successor beneath coil

```text
XNO(Start)
    OUT(Motor)
        XNO(AnotherCondition)
```

Proposed invalidity: the coil does not provide an output path for another indented instruction.

### LT-E07 — Target-light parse and resolution example

Input:

```text
XNO(Start)
    XNC(Stop)
        TON(T1, 100)
        OUT(Motor)
```

Assistant's **conceptual**, not canonical, syntax tree:

```text
Network
└─ Call "XNO" ("Start")
   └─ Call "XNC" ("Stop")
      ├─ Call "TON" ("T1", "100")
      └─ Call "OUT" ("Motor")
```

Resolution example:

```text
XNO -> instruction XNO -> type CONTACT
XNC -> instruction XNC -> type CONTACT
TON -> instruction TON -> type TIMER_BOX -> BOX
OUT -> instruction OUT -> type COIL
```

**Potential inconsistency not resolved in conversation:** The displayed AST shows `TON` and `OUT` as siblings despite their source having the same indentation; the conversation does not formally define how sibling instructions at the same indent map to LAD connections, nor whether the illustrated tree is valid for the chosen network. Treat it as an informal parse illustration, not a normative AST or round-trip test.

### LT-E08 — Syntax versus target legality errors

Syntax error input:

```text
XNO(Start
```

Proposed diagnostic:

```text
Syntax error: expected ')' after operand Start
```

Syntactically valid but target-illegal input:

```text
XNO(Start)
```

Proposed diagnostic:

```text
S7-200 SMART V2.8: XNO cannot terminate a power-flow path.
```

Exact diagnostics were examples, not settled text.

### LT-E09 — Illustrative resolved node

```text
Call
    name = "XNO"
    instruction = S7_200_SMART.XNO
    type = CONTACT
    operands = [...]
```

This describes information semantic resolution might attach; it does not define an AST serialization format.

### LT-E10 — Target-specific type assignment examples

```text
instruction OUT  : COIL
instruction NEXT : STANDALONE_COIL
```

The distinction captures normal coil presentation versus a coil-like instruction with a stronger standalone placement rule. The type names are proposals.

## 7. Unresolved Questions and Ambiguities

### LT-U01 — Actual target-definition DSL
**Status:** Unresolved.

No binding grammar was chosen for `type`, `extends`, `instruction`, assignment syntax, indentation, type names, or overrides. Examples are pseudocode. Whether type inheritance is single/multiple, whether traits/mixins are needed, and how conflicting inherited properties are resolved remain open.

### LT-U02 — Primitive semantic property vocabulary
**Status:** Unresolved.

`start`, `continue`, `accepts_power`, `produces_power`, `successor`, `placement`, `shape`, and `network_only` were discussed, but not formally defined. In particular, path successors, row termination, rail attachment, graphical shape, network occupancy, and context-dependent legality must not be collapsed without further analysis.

### LT-U03 — Comprehensive V2.8 legality catalog
**Status:** Unresolved.

Which instructions may connect directly to the left rail, which may terminate a row, which must be alone, and how SCR/FOR/NEXT or other special contexts affect legality require instruction-by-instruction confirmation against the specific V2.8 target. The user-provided contact and `NEXT` rules are preserved, while manual-derived exceptions require re-verification.

### LT-U04 — Meaning of power acceptance for `NEXT`
**Status:** Explicitly unresolved by user.

Standalone network occupancy is certain for the intended target. Whether `NEXT` internally “accepts power flow” from the rail is not settled and need not be inferred from standalone placement.

### LT-U05 — Plain LT source structure and branches
**Status:** Partly summary-only and unresolved in this extract.

Precise Network delimiters, representation of successive rungs, curly-brace branch grammar, and exact AST topology are not available verbatim. Do not infer them from illustrative examples.

### LT-U06 — Translation and round-trip guarantees
**Status:** Unresolved.

The architecture is accepted, but no canonical IR schema, encoding details, vendor project serialization, lossless round-trip criteria, diagnostics contract, or treatment of unknown instructions has been specified in the accessible exchange.

### LT-U07 — IEC extension and cross-target semantics
**Status:** Unresolved.

The user envisioned a future IEC mode with IEC-specific instruction names. The discussion does not establish whether LT would retain identical branch syntax, how IEC EN/ENO and FB behavior would map, or whether all target families could share the same validation primitives.

### LT-U08 — Classification of boxes and coils in exceptional contexts
**Status:** Unresolved.

Illustrative defaults such as `BOX successor = optional` and `COIL start = forbidden` may be wrong for some instructions or contexts. `NEXT` and SCR behavior demonstrate why blanket rules should not be silently promoted into specifications.

## 8. Cross-Conversation Dependencies

- The accessible summary references **earlier discussions in this same conversation** about global symbols, local POU symbols, branch syntax, invalid LAD, and Grid LT. These were not reintroduced as if fully documented in the later visible turns.
- The assistant's manual-related claims refer to Siemens S7-200/S7-200 SMART documentation cited in earlier responses. Exact original pages, edition-specific passages, and source artifacts cannot be reverified from the accessible conversation material here. A future consolidation should check those primary sources rather than treating the earlier assistant's claims as verified evidence.
- The user explicitly framed IEC support as **future** and S7-200 SMART V2.8 as **current**. No later project-wide precedence is inferred from this conversation's ordering.
- The user said to preserve the accepted architecture when the specification is eventually generated. This archival file records that instruction; it does not claim that a subsequent specification was generated or that another conversation adopted these exact illustrative types.
- No information from other LadderText conversations was used to fill missing syntax or historical details.

## 9. Decision Index

| ID | Subject | Status |
|---|---|---|
| LT-C01 | Target-aware plain LT | Confirmed |
| LT-C02 | SBR/FB calls do not continue power flow | Confirmed |
| LT-C03 | `NEXT()` sole element in Network | Confirmed |
| LT-C04 | Vendor legality in target definitions | Confirmed |
| LT-C05 | Contact cannot terminate row | Confirmed |
| LT-C06 | Extensible instruction types | Confirmed direction; DSL unresolved |
| LT-C07 | AST/resolution/validation/translation architecture | Confirmed direction |
| LT-C08 | Plain LT versus Grid LT | Summary-only confirmed report |
| LT-C09 | Built-in, SBR, FB call notation | Summary-only established report |
| LT-C10 | Curly-brace branch direction | Summary-only report |
| LT-P01 | Uniform built-in syntax, catalog-resolved shape | Proposed/favored |
| LT-P02 | Initial start/continue flags | Superseded as sufficient model |
| LT-P03 | Required/optional/forbidden successor | Proposed refinement |
| LT-P04 | Type inheritance and specialization | Proposed |
| LT-P05 | Separate graphical, flow, placement dimensions | Proposed |
| LT-P06 | Syntactic versus resolved AST | Proposed detail |
| LT-P07 | Reverse translation | Proposed |
| LT-R01 | Distinct shape punctuation | Not selected; explicit rejection unverified |
| LT-R02 | `continue` boolean alone | Superseded |
| LT-R03 | `NEXT` as ordinary terminating coil | Superseded |
| LT-R04 | Every Network begins with contact except NEXT | Superseded as universal rule |
| LT-R05 | Hard-coded universal legality rules | Superseded |
| LT-R06 | Slash/backslash branch notation | Summary-only rejected report |
| LT-F01 | LAD vendor conventions vary | Observed general discussion; not surveyed |
| LT-F02 | S7-200 STL, FOR/NEXT, SCR documentation claims | Reported; source not reverified |
| LT-F03 | Standalone versus accepts-power distinction | Confirmed conceptual distinction |
| LT-F04 | Parsing versus semantic legality | Accepted architecture; details proposed |
| LT-F05 | Grid LT per-cell details | Summary-only reported |
| LT-F06 | Branch merge/indentation details | Summary-only reported |
| LT-U01 | DSL grammar | Unresolved |
| LT-U02 | Primitive property semantics | Unresolved |
| LT-U03 | V2.8 legality catalog | Unresolved |
| LT-U04 | `NEXT` power acceptance | Unresolved |
| LT-U05 | Complete plain LT network/branch grammar | Unresolved / partial coverage |
| LT-U06 | Round-trip guarantees and serialization | Unresolved |
| LT-U07 | IEC future extension | Unresolved |
| LT-U08 | Exceptional box/coil constraints | Unresolved |

## 10. Extraction Coverage Audit

**Captured from visible turns:** The user's purpose for target-aware LT; non-continuing SBR/FB semantics; the `NEXT` standalone correction and uncertainty about power acceptance; target-specific network starts; contact row-end constraint; extensible type definitions; example DSLs and their revisions; syntactic/resolved AST distinction; vendor validation and translation; reverse-direction proposal; example invalid cases; example diagnostics; and the user's final agreement to retain the architecture for specification work.

**Captured only from the supplied conversation summary:** Earlier debates on uniform contact/coil/box syntax, `!`/`@` namespaces, plain LT versus Grid LT, branch syntax, grid-cell storage, and global/local symbols. Because the original turns are not accessible verbatim, their full examples, exact chronology, precise wording, and acceptance/rejection evidence cannot be audited. These items are explicitly labeled summary-only rather than asserted as fully verified extraction.

**Not independently verified:** Siemens manual citations and the exact V2.8 applicability of SCR direct-rail exceptions; the precise Siemens LAD-to-STL examples; completeness of the instruction legality catalog; full original source of any truncated/summary-only material.

**Contradictions and revisions retained:** “first element is a contact except NEXT” versus SCR/direct-rail exceptions; ordinary terminal-coil model versus standalone `NEXT`; generic `continue` versus required successor; graphical classification versus independent placement/flow semantics. The earlier interpretations are identified as superseded or qualified rather than silently deleted.

**Whitespace and syntax check:** All preserved source examples use fenced code blocks and meaningful indentation. Example pseudocode is explicitly distinguished from adopted LT grammar. The informal AST drawing is flagged as potentially inconsistent rather than corrected silently.

**Completeness statement:** This file is complete **for the substantive visible exchange plus the limited summary provided for earlier material**, not necessarily for the entire original untruncated conversation. A fully faithful archival extraction of the earliest turns requires access to their original messages. No GitHub repository or external project file was modified.
