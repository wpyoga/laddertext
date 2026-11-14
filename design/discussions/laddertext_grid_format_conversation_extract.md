# LadderText — Grid Format and Invalid LAD: Conversation Archival Extraction

## 1. Conversation Overview

This extract covers the **accessible messages in this conversation** concerning the LadderText (LT) grid representation for structurally invalid Siemens LAD networks, particularly multi-cell boxes, cell types, vertical wiring metadata, and call-parameter storage. It is **not an authoritative specification**. Statuses distinguish explicit user statements from assistant proposals. The accessible conversation begins with the user's request, “Let's define the grid format.” Earlier discussions about normal LT, branch syntax, and invalid-LAD fallback are referenced in the conversation but are **not reproduced here as original messages**; they are therefore treated as cross-conversation dependencies, not independently verified decisions in this extract.

The discussion proceeded from a sparse coordinate-list proposal, to multi-cell spans, to a Siemens-like per-cell matrix, and finally to a normalized box declaration at the top cell with `SPAN` continuation cells. The final exchange left right-edge metadata on `SPAN` unresolved.

## 2. Confirmed Decisions

### LT-GRID-001 — Multi-cell box span is mandatory
**Status: Confirmed.** **Subject:** Box geometry.

User: “Element span is a must for multi-cell boxes.” Thus the grid representation must encode the extent of a multi-cell box; an anchor instruction alone is insufficient. The assistant suggested `BOX(3)` for a one-column, three-row box, and `BOX 1x3` or `BOX 3x2` as alternatives. **No exact span syntax was explicitly accepted.** The conversation later describes Siemens boxes as growing downward, but whether all relevant boxes are strictly one column wide remains unverified.

### LT-GRID-002 — Siemens grid stores cell type together with right-edge configuration
**Status: Confirmed as user-reported source-format behavior; independently unverified.** **Subject:** Source grid data model.

User: “Siemens stores cell type (contact/coil/box) in the same place as right edge configuration. So a cell can also be empty/connector type.” The user subsequently clarified: “Siemens stores LAD data strictly per-cell.” The model must therefore account for each cell's type and right-edge configuration, rather than storing only a collection of graph elements. Discussed cell types: `EMPTY`, `CONNECTOR`, `CONTACT`, `COIL`, `BOX`, with later `SPAN` as an LT normalization. The exact underlying Siemens enumeration, encoding, and allowed right-edge values were not inspected in this conversation.

### LT-GRID-003 — Siemens stores multi-row box connectors per cell
**Status: Confirmed as user-reported source-format behavior; independently unverified.** **Subject:** Original box storage.

User: “for a multi-cell box, the following cells (it grows downwards) becomes some kind of continuation or span. Siemens stores box connectors (input / output parameters) in each cell, not the parent (top) cell.” This is the reason a literal transcription of Siemens cell records would distribute call parameters across multiple rows. The user did not provide binary/XML records or a sample file in the accessible conversation.

### LT-GRID-004 — Grid LT consolidates box call data in the topmost cell
**Status: Confirmed.** **Subject:** Deliberate normalization from Siemens representation.

User: “This is one aspect we need to store differently in Grid LT: the call parameters (and the instruction/subroutine) should all be written in the first (topmost) cell. Then the spans can just be labeled SPAN or something similar. This increases readability a bit.”

The first/top cell holds the instruction/subroutine identity and the complete call parameter list. Subsequent vertically occupied cells carry a continuation marker (`SPAN` or equivalent), not duplicated call data. The exact keyword is not conclusively fixed because the user said “SPAN or something similar.” This is a deliberate divergence from Siemens' per-cell connector placement. The assistant's interpretation that `SPAN` carries no duplicated call data is consistent with the user's statement; whether it also carries right-edge flags is unresolved.

### LT-GRID-005 — No explicit row numbers needed for call parameters
**Status: Confirmed.** **Subject:** Parameter placement syntax.

User: “I don't think we need explicit row numbers for call parameters.” The assistant had offered indexed connector examples such as `0: IN=M0.0`; the user rejected the need for that indexing. The exact reconstruction rule for parameter-to-row mapping remains dependent on the instruction/POU definition and connector order.

### LT-GRID-006 — Parameter names may be reconstructed from the POU definition
**Status: Unresolved factual premise; user preference provisionally expressed.** **Subject:** Named versus positional parameters.

User: “Not sure about the parameter names, I need to check if Siemens stores those -- but most likely not, since those can be reconstructed from the corresponding POU definition.” This does **not** confirm whether Siemens stores names. The assistant proposed omitting names from canonical Grid LT if they are not present in source data and using positional arguments. This omission rule was not explicitly confirmed by the user. Missing or unresolved POU definitions are a potential obstacle to reconstructing names, count, and connector positions.

## 3. Proposals and Alternatives

### LT-GRID-007 — Grid mode should describe cells rather than infer ladder semantics
**Status: Proposed.** **Subject:** Representation objective.

The assistant opened with: “Grid LT represents the LAD editor's grid, not the electrical graph inferred from that grid.” Motivation: preserve malformed/disconnected topology without repairing it. The user subsequently supplied a per-cell Siemens model, but did not explicitly approve this general statement as a formal rule.

### LT-GRID-008 — Dense matrix and sparse coordinate-list syntaxes
**Status: Proposed, with changes in preference.** **Subject:** Canonical text layout.

Initial coordinate list:

```text
GRID
    CELL(0, 0, NO(I0.0))
    CELL(0, 1, LINE)
    CELL(0, 2, OUT(Q0.0))
```

Dense visual alternatives:

```text
GRID
    NO(I0.0)    LINE    OUT(Q0.0)
    EMPTY       LINE    EMPTY
```

```text
GRID {
    | NO(I0.0) | - | OUT(Q0.0) |
    | .        | - | .         |
}
```

```text
GRID {
    NO(I0.0), -, OUT(Q0.0)
    .,        -, .
}
```

The `|` delimiter was criticized for looking like a vertical wire; commas can appear inside instruction calls. The assistant then preferred explicit `[x,y]` coordinates and row-major order. It proposed `x` as column (rightward) and `y` as row (downward):

```text
GRID(3, 2) {
    [0,0] NO(I0.0)
    [1,0] -
    [2,0] OUT(Q0.0)

    [0,1] .
    [1,1] -
    [2,1] .
}
```

Neither coordinates nor grid dimensions, braces, row-major ordering, or canonical text layout were explicitly finalized by the user.

### LT-GRID-009 — Sparse omission versus explicit `EMPTY`
**Status: Proposed; assistant preference superseded within conversation.** **Subject:** Unoccupied cells.

First proposal: `GRID(W,H)` declares dimensions and omitted coordinates implicitly mean empty, e.g.:

```text
GRID(3, 1) {
    [0,0] NO(I0.0)
    [2,0] OUT(Q0.0)
}
```

This preserves a missing horizontal connector at `[1,0]` mathematically. Later, after the user emphasized Siemens' per-cell type, the assistant favored **every cell explicit** in canonical Grid LT to make missing connectors and cell-type sequences apparent. Example:

```text
GRID(5, 2) {
    [0,0] CONTACT NO(I0.0)
    [1,0] CONNECTOR
    [2,0] EMPTY DOWN
    [3,0] CONNECTOR
    [4,0] COIL OUT(Q0.0)

    [0,1] EMPTY
    [1,1] EMPTY
    [2,1] CONNECTOR UP
    [3,1] EMPTY
    [4,1] EMPTY
}
```

This was an **assistant preference change**, not an explicitly user-confirmed canonical-format decision. The user never settled sparse versus dense records.

### LT-GRID-010 — Right-edge flags independent of cell type
**Status: Proposed based on user-reported source model.** **Subject:** Vertical wiring metadata.

Proposed states: `NONE`, `UP`, `DOWN`, `BOTH`; proposed compact spelling `:U`, `:D`, `:UD`, or verbose `V(UP)`, `V(DOWN)`, `V(BOTH)`. Examples:

```text
[1,2] NO(I0.0) :D
[2,2] - :D
[4,2] OUT(Q0.0) :U
```

```text
[2,0] NC(M0.0) V(DOWN)
[2,1] LINE V(BOTH)
[2,2] LINE V(UP)
```

The assistant argued for independent type and right-edge fields so even invalid combinations, such as `EMPTY DOWN`, can be preserved. **The exact encoding, whether UP and DOWN can coexist, and applicability to every cell including SPAN are unresolved.**

### LT-GRID-011 — `CONNECTOR` versus `EMPTY`
**Status: Proposed semantics grounded in the user's reported type distinction.** **Subject:** Horizontal wiring.

The assistant interpreted `CONNECTOR` as a horizontal wire cell and `EMPTY` as no horizontal conduction. It illustrated a contact, connector, empty, connector, coil sequence, where the empty cell is a missing wire. The user confirmed the existence of empty/connector cell types but did not independently verify all electrical semantics in this conversation.

### LT-GRID-012 — Box anchor, dimensions, and span representations
**Status: Proposed, progressively revised.** **Subject:** Multi-cell occupancy.

First, the assistant proposed an element-centric rectangle:

```text
GRID(8, 4) {
    [0,0] NO(I0.0)
    [1,0] LINE

    [2,0 3x2] TON(T37, 100)

    [5,0] LINE
    [6,0] OUT(Q0.0)
}
```

Then it proposed an element-instance model with separate per-cell edge records:

```text
GRID(8, 4) {
    [0,0] NO(I0.0)
    [1,0] LINE

    [2,0 3x2] TON(T37, 100)

    EDGE[1,0] DOWN
    EDGE[1,1] UP
}
```

And an alternative nested edge modifier:

```text
[2,0 3x2] TON(T37, 100) {
    [0,0] DOWN
    [0,1] UP
}
```

After the user said Siemens stores cell type and right-edge configuration together, the assistant shifted to a cell-centric model. It discussed two possible treatments of covered cells: preserving separate source cell records, or introducing `COVERED` only if the source distinguishes it. Later, the user clarified the source's continuation rows and explicitly proposed moving all call data to the first cell and labeling subsequent cells `SPAN`. This superseded the earlier uncertainty about whether to represent continuation rows at all, but did not settle the right-edge metadata issue.

### LT-GRID-013 — Box syntax alternatives and parameter representation
**Status: Proposed; some alternatives explicitly disfavored by user.** **Subject:** Box declaration.

Assistant examples:

```text
[2,0] BOX(3) TON(T37, PT=100, IN=M0.0)
```

```text
[2,0] BOX(3) TON(
    IN=M0.0,
    PT=100,
    Q=M10.0
)
```

```text
[2,0] BOX(3) TON(
    0: IN=M0.0,
    1: PT=100,
    2: Q=M10.0
)
```

The user subsequently said explicit row numbers were unnecessary and questioned whether names should be stored. The assistant's final compact positional proposal was:

```text
[2,0] BOX(3) TON(M0.0, 100, M10.0)
[2,1] SPAN
[2,2] SPAN
```

This example is **illustrative only**, not a confirmed TON signature or Siemens parameter order. The assistant also illustrated `TON(M0.0, T37, 100)` versus named `TON(IN=M0.0, T=T37, PT=100)`; these are illustrative variants, not verified instruction definitions.

### LT-GRID-014 — Named tokens versus punctuation
**Status: Proposed.** **Subject:** Readability/consistency.

The assistant preferred `LINE` or `CONNECTOR` over `-` to align with the named-instruction style of normal LT, while acknowledging `-` is visually compact. `CONTACT NO(...)` and `COIL OUT(...)` were suggested to expose the cell type explicitly; elsewhere the assistant used `NO(...)` and `OUT(...)` directly. The user did not select a spelling or determine whether cell type is inferred from instruction syntax.

## 4. Rejected and Superseded Designs

### LT-GRID-015 — Element-only model without box spans
**Status: Superseded.** A one-record-per-element model without explicit box span cannot satisfy the user's mandatory span requirement. Replaced by span-aware, ultimately cell-centric representation.

### LT-GRID-016 — Distributed call data mirroring Siemens per-cell box connectors
**Status: Rejected for Grid LT by explicit user preference.** Siemens reportedly stores each box connector/parameter in its respective cell. The user instead required the instruction/subroutine and all call parameters to appear together in the topmost cell, with continuation cells marked `SPAN` or similar. This is a conscious normalization rather than a byte-for-byte Siemens record dump.

### LT-GRID-017 — Explicit row-number prefixes for call parameters
**Status: Rejected by user as unnecessary.** The assistant's `0:`, `1:`, `2:` parameter example was not adopted. Parameter order without row labels is preferred; the exact connector-order reconstruction contract remains open.

### LT-GRID-018 — Sparse omission as preferred canonical form
**Status: Superseded as assistant recommendation only.** The assistant initially advocated omitting empty cells, then preferred explicit cells after the user emphasized the per-cell source representation. **No user-confirmed resolution exists**, so this is not a language-level rejection of sparse syntax.

### LT-GRID-019 — Universal element-level right-edge flags
**Status: Superseded as assistant model.** The first multi-cell model attached edge metadata to element instances. It was revised to allow per-cell edge metadata because multi-cell boxes can have different cell-level configurations. The final treatment of `SPAN` edges remains unresolved.

### LT-GRID-020 — `COVERED` as a continuation state
**Status: Superseded as an exploratory alternative, not expressly rejected by the user.** The assistant considered `COVERED` only if Siemens source data represented that distinction. The user then proposed `SPAN` (or similar) for lower box cells and described Siemens continuation rows. `SPAN` is the current user-preferred concept, but the exact token is not fixed.

## 5. Technical Findings and Implementation Details

### LT-GRID-021 — Proposed cell schema
**Status: Proposed, based on user-reported source behavior.** The assistant described:

```text
Grid
 ├─ Width
 ├─ Height
 └─ Cells[x,y]
     ├─ Type
     │   ├─ EMPTY
     │   ├─ CONNECTOR
     │   ├─ CONTACT
     │   ├─ COIL
     │   └─ BOX
     │
     ├─ RightEdge
     │   ├─ NONE
     │   ├─ UP
     │   ├─ DOWN
     │   └─ BOTH
     │
     └─ ElementData       # when applicable
```

And:

```text
GridCell :=
    CellType
    RightEdge
    [ElementData]
```

`BOX` requires span and instruction/call data; `SPAN` was added later as a Grid LT representation for continuation cells. These diagrams are proposed logical schemas, not verified Siemens binary structures or finalized LT grammar.

### LT-GRID-022 — Cell occupancy and omitted-cell ambiguity
**Status: Proposed observation.** With multi-cell spans, an unspecified coordinate inside a box's rectangle cannot automatically mean an empty cell. The assistant formulated: “An unspecified coordinate is empty only if it is not covered by the span of another declared element.” This mattered under the sparse representation; later explicit `SPAN` records provide a different mechanism. Whether span dimensions and explicit `SPAN` records should both be required and how to validate mismatches were not settled.

### LT-GRID-023 — Reconstructability and missing POU definitions
**Status: Proposed implementation concern.** If call-parameter names and connector positions are reconstructed from instruction/POU definitions, unresolved POU references may prevent reconstruction. The assistant proposed retaining raw ordered arguments rather than requiring successful POU resolution. It was not established whether ordered values alone suffice to reconstruct all Siemens per-cell connector placement, especially with optional, omitted, invalid, or unusual parameters.

### LT-GRID-024 — Grid fallback for structurally invalid LAD
**Status: Referenced background, not independently established in accessible messages.** The conversation is framed around structurally invalid LAD, such as a missing horizontal connector, for which a grid representation preserves the actual cells. A broader policy—ordinary LT for structurally representable networks even with invalid operands, grid LT for structurally unrepresentable networks—was established in earlier discussions referenced by the current conversation's context, but those original messages are not available as direct evidence here. No new rule for selecting grid mode was explicitly finalized during this exchange.

### LT-GRID-025 — Source fidelity versus normalized readability
**Status: Confirmed in part, unresolved in scope.** The user's top-cell consolidation is an explicit exception to literal Siemens per-cell storage. Other fields should remain reconstructable, but the conversation does not establish a byte-exact round-trip requirement, handling of unknown source cell types, nonvisual metadata, or source-order preservation. The assistant proposed avoiding injected metadata when it is reconstructable; the user did not formally endorse that as a general principle.

## 6. Examples and Edge Cases

Examples are preserved from the accessible conversation. They are **not all valid or accepted LT syntax**; see the identifiers above for status.

### LT-GRID-EX01 — Missing connector (sparse proposal)

```text
GRID(3, 1) {
    [0,0] NO(I0.0)
    [2,0] OUT(Q0.0)
}
```

The omission of `[1,0]` was intended to represent a missing horizontal wire, not to repair it. The assistant later shifted preference toward explicit `EMPTY` cells.

### LT-GRID-EX02 — Explicit cell type and right-edge state

```text
GRID(5, 2) {
    [0,0] CONTACT NO(I0.0)
    [1,0] CONNECTOR
    [2,0] EMPTY DOWN
    [3,0] CONNECTOR
    [4,0] COIL OUT(Q0.0)

    [0,1] EMPTY
    [1,1] EMPTY
    [2,1] CONNECTOR UP
    [3,1] EMPTY
    [4,1] EMPTY
}
```

This shows the difference between an empty cell carrying a vertical-edge flag and a horizontal connector carrying one. Whether such combinations are legal in Siemens data was not independently tested.

### LT-GRID-EX03 — Assistant's illustrative box before user clarification

```text
GRID(6, 4) {
    [0,0] CONTACT NO(I0.0)
    [1,0] CONNECTOR
    [2,0] BOX 1x3 TON(T37, PT=100, IN=M0.0)
    [3,0] CONNECTOR
    [4,0] COIL OUT(Q0.0)
    [5,0] EMPTY

    [0,1] EMPTY
    [1,1] EMPTY
    [2,1] SPAN
    [3,1] EMPTY
    [4,1] EMPTY
    [5,1] EMPTY

    [0,2] EMPTY
    [1,2] EMPTY
    [2,2] SPAN
    [3,2] EMPTY
    [4,2] EMPTY
    [5,2] EMPTY
}
```

Illustrates top-cell call data plus two `SPAN` rows. Note the declared grid height is 4 but only rows 0–2 are shown. This is **an incompletely populated example** if all cells must be explicit; the conversation did not correct that discrepancy. Its named TON arguments are not verified Siemens syntax.

### LT-GRID-EX04 — Compact box and continuation

```text
[2,0] BOX(3) TON(T37, 100)
[2,1] SPAN
[2,2] SPAN
```

Assistant proposed this when discussing downward-only boxes; exact spelling not approved.

### LT-GRID-EX05 — Final positional-parameter proposal

```text
[2,0] BOX(3) TON(M0.0, 100, M10.0)
[2,1] SPAN
[2,2] SPAN
```

This was the assistant's final example after the user disfavored explicit row numbers and questioned parameter names. It does **not** establish the true signature of `TON` or the final grammar.

### LT-GRID-EX06 — Named versus unnamed arguments

```text
TON(M0.0, T37, 100)
```

versus:

```text
TON(IN=M0.0, T=T37, PT=100)
```

The assistant preferred the first **conditionally**, if names are absent from Siemens storage. The user explicitly said this fact needs checking. Neither is a verified canonical call signature.

### LT-GRID-EX07 — Different cell types with vertical state

```text
EMPTY       + DOWN
CONNECTOR   + DOWN
CONTACT     + DOWN
COIL        + DOWN
BOX         + DOWN
```

The assistant used these as conceptual combinations, subject to Siemens permitting/storing them. Their purpose is to prevent grid conversion from silently normalizing structurally unusual cases.

### LT-GRID-EX08 — Multi-cell box schematic

```text
        +-----------+
--------|   BOX     |--------
        |           |
        +-----------+
```

This illustrated a box extending over more than one grid row; it did not specify the exact source cell encoding.

### LT-GRID-EX09 — Example of combined edge flags

```text
GRID(5, 3) {
    [0,0] NO(I0.0)
    [1,0] -
    [2,0] NC(M0.0) :D
    [3,0] -
    [4,0] OUT(Q0.0)

    [2,1] - :UD
    [3,1] NO(I0.1)

    [2,2] - :U
    [3,2] NO(I0.2)
}
```

This was a **sparse example** using punctuation for horizontal connectors and edge flags, not an approved grammar. Whether its cell-edge flags reconstruct the intended topology correctly was not tested.

## 7. Unresolved Questions and Ambiguities

### LT-GRID-026 — Right-edge metadata on `SPAN`
**Status: Unresolved; explicitly raised last.** The final assistant question was whether `SPAN` retains its own right-edge configuration. Given the user's statement that Siemens stores data strictly per-cell, preserving such metadata may be necessary, but **the user has not answered**. Do not infer that `SPAN` has no metadata merely because it has no duplicated call data.

### LT-GRID-027 — Exact Siemens box-cell data and connector mapping
**Status: Unresolved.** Need to inspect whether continuation cells have their own types, right-edge flags, pin directions, ordering, parameter values, or other metadata that cannot be recovered from a single ordered argument list. The source behavior is user-reported, not independently examined here.

### LT-GRID-028 — Parameter names and interface resolution
**Status: Unresolved.** Verify whether Siemens stores names in LAD cell data; whether built-in instructions and subroutine calls use the same scheme; how to reconstruct names/rows from POU definitions; and how to preserve calls when the referenced POU is missing or invalid.

### LT-GRID-029 — Canonical syntax and completeness
**Status: Unresolved.** No confirmed choice among `GRID(W,H)`, braces, `[x,y]`, `BOX(3)`, `BOX 1x3`, `SPAN`, `LINE`, `CONNECTOR`, `EMPTY`, `-`, `:U`, `:D`, `:UD`, `V(...)`, `EDGE[...]`, or `CONTACT NO(...)`. Explicit versus omitted empty cells and row-major ordering remain proposals. `SPAN` is user-preferred terminology but not necessarily the final literal token.

### LT-GRID-030 — Span validation
**Status: Unresolved.** No rules for overlaps, out-of-range spans, missing/extra `SPAN` rows, malformed boxes, boxes with zero/invalid height, or grid dimensions inconsistent with listed cells. These questions matter especially because Grid LT is intended to preserve invalid LAD structure without repairing it.

### LT-GRID-031 — Width and anchoring
**Status: Unresolved.** The user stated boxes grow downward. The assistant suggested a single-column vertical span may be enough, but did not verify whether all relevant Siemens boxes occupy one column, whether topmost equals top-left, or whether horizontal spans exist.

### LT-GRID-032 — Losslessness boundary
**Status: Unresolved.** The normalization of parameter data into the top cell is confirmed. Whether it can always reconstruct the exact Siemens source grid, including pin placement and invalid/missing parameter data, is not established. No formal serialization, parsing, escaping, or round-trip tests were discussed.

### LT-GRID-033 — Right-edge semantics
**Status: Unresolved.** The assistant hypothesized four states (`NONE`, `UP`, `DOWN`, `BOTH`) on the right edge of each cell. The actual Siemens representation and allowed combinations, especially on empty cells and continuation rows, were not verified.

## 8. Cross-Conversation Dependencies

### LT-GRID-034 — Normal LT grammar and invalid-LAD fallback
**Status: External dependency; not independently verified in this conversation.** The opening context assumes previous discussions about normal LT using indentation and branches, and the decision to use Grid LT when LAD topology cannot be represented structurally. The original earlier messages are unavailable in this extract. They must be compared with extracts from those conversations before consolidating the authoritative LT specification. No precedence across conversations is inferred.

### LT-GRID-035 — POU interface definitions and symbol resolution
**Status: External dependency.** The user's expectation that parameter names can be reconstructed from the corresponding POU definition presupposes an accessible instruction/subroutine interface. The representation of POU definitions and global/local symbols is not specified here. No earlier conversation content is imported to fill this gap.

## 9. Decision Index

| ID | Subject | Status |
|---|---|---|
| LT-GRID-001 | Mandatory box span | Confirmed |
| LT-GRID-002 | Siemens per-cell type and edge fields | Confirmed user report; unverified externally |
| LT-GRID-003 | Siemens box parameters per cell | Confirmed user report; unverified externally |
| LT-GRID-004 | Call data consolidated in top cell; continuation marker | Confirmed concept; spelling open |
| LT-GRID-005 | No explicit parameter row numbers | Confirmed |
| LT-GRID-006 | Parameter names stored/reconstructed | Unresolved |
| LT-GRID-007 | Grid describes cells, not inferred graph | Proposed |
| LT-GRID-008 | Dense vs coordinate syntax | Proposed |
| LT-GRID-009 | Sparse vs explicit empty cells | Proposed; assistant preference changed |
| LT-GRID-010 | Independent right-edge states | Proposed |
| LT-GRID-011 | Connector versus empty semantics | Proposed based on user report |
| LT-GRID-012 | Anchor/span/edge representation | Proposed; revised |
| LT-GRID-013 | Box call syntax | Proposed; indexed form rejected |
| LT-GRID-014 | Named tokens vs punctuation | Proposed |
| LT-GRID-015 | Element-only model without span | Superseded |
| LT-GRID-016 | Distributed per-row call data in Grid LT | Rejected |
| LT-GRID-017 | Explicit parameter row indices | Rejected |
| LT-GRID-018 | Sparse canonical preference | Superseded as assistant preference |
| LT-GRID-019 | Element-level-only edge metadata | Superseded |
| LT-GRID-020 | `COVERED` continuation alternative | Superseded exploratory proposal |
| LT-GRID-021 | Cell schema | Proposed |
| LT-GRID-022 | Omitted-cell/box-occupancy semantics | Proposed |
| LT-GRID-023 | Missing POU reconstruction concern | Proposed |
| LT-GRID-024 | Invalid LAD fallback context | Cross-conversation dependency |
| LT-GRID-025 | Source fidelity vs normalized readability | Partially confirmed; scope unresolved |
| LT-GRID-026 | Edge flags on `SPAN` | Unresolved |
| LT-GRID-027 | Exact box continuation storage | Unresolved |
| LT-GRID-028 | Parameter names and interface resolution | Unresolved |
| LT-GRID-029 | Canonical syntax | Unresolved |
| LT-GRID-030 | Span validation | Unresolved |
| LT-GRID-031 | Width and anchor convention | Unresolved |
| LT-GRID-032 | Losslessness | Unresolved |
| LT-GRID-033 | Actual edge-state encoding | Unresolved |
| LT-GRID-034 | Prior normal LT and fallback design | Cross-conversation dependency |
| LT-GRID-035 | POU definitions and symbols | Cross-conversation dependency |

## 10. Extraction Coverage Audit

- **Captured:** All substantive user statements and assistant proposals in the accessible grid-format discussion, including the chronology of changed models, dense/sparse alternatives, coordinate conventions, per-cell types, vertical flags, box spans, per-row Siemens connector storage, top-cell normalization, `SPAN`, positional versus named arguments, and the final unanswered `SPAN` edge question.
- **Status separation:** Explicit user requirements are distinguished from assistant preferences, inferred Siemens behavior, and unresolved source-format facts. User silence is not counted as acceptance.
- **Example fidelity:** Original illustrative code is reproduced with meaningful indentation and punctuation. Noted the `GRID(6,4)` example's omitted fourth row and that TON signatures/argument order were not verified. Some examples are repeated in shortened form only where useful to explain a different design issue.
- **Corrections and evolution:** Sparse omission was initially preferred by the assistant, then explicit cells; element-level box metadata evolved into a cell-centric representation; Siemens-distributed call data was intentionally replaced by top-cell consolidation in Grid LT. None of these transitions is silently rewritten as an original unified decision.
- **Unavailable material:** Earlier project conversations are not included in the accessible message transcript. Their detailed syntax, examples, and decisions cannot be verified here. The broader context that prompted this conversation is acknowledged only as a dependency. No project files, Siemens source data, screenshots, or external documentation were examined during this discussion.
- **Potential omissions:** No evidence of additional messages within the accessible grid discussion being truncated; however, this extraction cannot certify completeness for inaccessible prior conversations or hidden historical context. No timestamps or conversation identifiers were invented.
