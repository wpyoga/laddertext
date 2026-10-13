# LadderText — Global Symbols and Project Context: Conversation Archival Extraction

> **Archive, not specification.** This document extracts LadderText-related information from the accessible record of this conversation only. It is not an authoritative or consolidated project-wide design.
>
> **Coverage limitation:** The full earlier message transcript of this conversation is not available in the present context. An internal conversation summary describes the earlier question, assistant response, manual references, and examples. The user's subsequent agreement and the assistant's restatement are directly visible. Material reconstructed from that summary is explicitly marked **summary-reported**, rather than independently verified against the original messages. This limitation prevents certification of verbatim completeness or exact historical wording of the earlier exchange.

## 1. Conversation Overview

The conversation addressed whether LadderText (LT) must be inherently coupled to a PLC project because a POU often references global symbols, even though its local symbols are declared inside the POU. The principal architectural distinction was between independently parseable LT source and project-dependent semantic resolution/compilation. Associated subjects included global symbol tables, local/global/system name resolution, absolute operands, portability, Siemens S7-200 SMART v2.8 versus G2 v3.2 symbol models, and the as-yet-undecided physical project format.

The user's earlier question is reported in the accessible conversation summary as:

> “For LT, there may be (is usually) a need to access global symbols. How do we define this global symbol table? This also means that LT is inherently tied to the project structure -- or does it? Local symbols are defined within each POU so that's fine.”

The user subsequently replied **“Agreed.”** The assistant then restated the architecture as a set of points. The agreement is direct evidence of acceptance of the immediately preceding architecture, but does not independently establish acceptance of every implementation option mentioned earlier.

## 2. Confirmed Decisions

### GS-001 — Separation of LT source grammar from project context

- **Status:** Confirmed by the user's explicit “Agreed” following the architectural proposal; reinforced by the assistant's directly visible restatement.
- **Subject:** LT source/POU remains syntactically independent of the project.
- **Technical details:** An LT source file contains executable logic and POU-local symbol declarations. The parser can parse source without a complete project. Project context supplies global symbols and target-specific information for semantic resolution and compilation. Thus LT is *syntactically independent* but *semantically dependent* on external bindings when a POU references global names.
- **Reasoning:** A standalone POU is useful for editing, diffing, generation, and reuse. Requiring the complete Micro/WIN SMART project to parse the source would unnecessarily couple the language grammar to one engineering tool's file format.
- **Dependency:** The format and acquisition of project context remain unresolved (GS-010).

### GS-002 — Local symbols travel with their POU

- **Status:** Confirmed. The user's original question explicitly states that local symbols are defined within each POU; the accepted architecture retains this.
- **Technical details:** POU-local declarations are part of the portable source unit. Moving the POU does not require extracting its locals from a global project symbol table.

### GS-003 — Project-level global symbol context

- **Status:** Confirmed at the architectural level.
- **Technical details:** The LT project/compiler context supplies global user symbols. A POU may reference these by name without redeclaring them locally. Such references require bindings when performing complete semantic validation or compilation.
- **Not decided:** Whether global symbols are written in LT syntax, stored in another file format, or imported from an engineering project.

### GS-004 — Single global namespace; tables are organizational

- **Status:** Confirmed in the assistant's post-agreement restatement; consistent with the earlier proposal and summary-reported Micro/WIN SMART behavior.
- **Technical details:** Multiple global symbol tables, if supported, organize entries rather than create qualified namespaces. A reference such as `Motor_Run` need not be written as `Motor_Symbols.Motor_Run`.
- **Scope caution:** This is the accepted LT architecture in this exchange, not a claim that all PLC programming environments use a single global namespace.

### GS-005 — Name resolution order

- **Status:** Confirmed in the assistant's post-agreement restatement.
- **Resolution precedence:**
  1. Current POU's local symbols.
  2. Project-wide user global symbols.
  3. Target-provided system symbols.
- **Technical consequence:** A local symbol can shadow a same-named global symbol. Full semantic resolution should report an unresolved-symbol error if no applicable binding is found.
- **Ambiguity:** The treatment of a name collision between a user global and a system symbol was implied by precedence but not explored as a separate validation case.

### GS-006 — Target-provided system symbols

- **Status:** Confirmed in the post-agreement restatement.
- **Technical details:** System symbols are supplied by the selected PLC target; they need not be redeclared in each POU. The set of available symbols is target-specific.
- **Dependency:** Target definitions/adapters must supply the appropriate system symbols; their representation and versioning were not designed.

### GS-007 — Direct absolute operands

- **Status:** Confirmed in the post-agreement restatement.
- **Technical details:** Absolute operands such as `I0.0` and `VW100` can be used directly, bypassing symbolic-name lookup. Target-specific address validation is a separate concern not detailed in the exchange.

### GS-008 — Standalone parsing versus complete compilation

- **Status:** Confirmed in the post-agreement restatement.
- **Technical details:** Parsing may succeed while global references remain unresolved. Complete semantic validation and compilation require sufficient project context to resolve those references. Unresolved names are errors for complete compilation.
- **Not decided:** Whether a distinct standalone lint mode should explicitly tolerate unresolved references and what diagnostics it should emit.

### GS-009 — Portability and external dependencies

- **Status:** Confirmed in the post-agreement restatement.
- **Technical details:** An `.lt` POU can move between projects with its locals intact. Its global references remain external dependencies and must be supplied by the destination project before compilation.
- **Proposed but not explicitly settled:** Tooling could automatically enumerate required external symbols without adding new LT syntax.

## 3. Proposals and Alternatives

### GS-010 — Physical representation of LT projects and global symbols

- **Status:** Unresolved; multiple options were raised, none selected.
- **Alternatives discussed:** A separate `.lt` file, `.ltsym` file, CSV, YAML, or other project data; generation/import from a Micro/WIN SMART project; and a project manifest that associates POU files with symbol context.
- **Tradeoff:** A dedicated LT representation supports independence and version control; an imported engineering-project representation may reduce duplication but introduces tool-specific coupling and synchronization concerns. The discussion did not evaluate these alternatives to a final choice.
- **Open question:** Are globals explicitly declared in LT project files or provided solely as external compiler input?

### GS-011 — Minimal compiler context object

- **Status:** Proposed; conceptual, not a settled file format or API.
- **Summary-reported example:**

```text
LTContext
    target = S7_200_SMART_V2
    globals = project_symbols
    systems = s7200smart_system_symbols
    locals = current_pou.locals
```

This separates target-specific symbols, project globals, and POU locals. The exact identifiers and formatting are illustrative.

### GS-012 — Tabular global symbol representation

- **Status:** Proposed; not accepted as a physical syntax.
- **Summary-reported example:**

```text
Name        Address     Comment
Start_PB    I0.0        Start pushbutton
Stop_PB     I0.1        Stop pushbutton
Motor_Run   Q0.0        Main motor contactor
Speed_SP    VW100       Speed setpoint
```

The table illustrates a name-to-address mapping with comments. The summary also mentions constants as a possible binding kind. This example is not evidence of a finalized LT symbol-table grammar.

### GS-013 — Keep local, global, system, and absolute operands distinct

- **Status:** Proposed separation, substantially incorporated into confirmed GS-003/005/006/007.
- **Reasoning:** These have different origins, lookup requirements, portability behavior, and target dependencies. The assistant advised against conflating them into one source-level declaration mechanism.

### GS-014 — Avoid imposing an unnecessary strong type system on legacy v2.8 LT

- **Status:** Proposed, not independently accepted as a language-wide type-system rule.
- **Technical detail:** The earlier assistant suggested starting with name-to-address/constant mappings and avoiding a strong type system solely to express global symbols in the S7-200 SMART v2.8 target.
- **Caveat:** This does not eliminate the need for target-specific operand size/type checks. A prior manual citation supporting a broad claim about CPU type checking was flagged in the accessible summary as potentially invalid; that claim is not treated as verified here.

### GS-015 — External-symbol dependency reporting

- **Status:** Proposed.
- **Technical detail:** Tooling might inspect a standalone POU and report referenced globals that the destination project must provide, without requiring a new import syntax.
- **Unresolved:** Whether this is a compiler diagnostic, editor feature, explicit declaration, or generated manifest.

## 4. Rejected and Superseded Designs

No global-symbol/project-structure alternative was explicitly rejected by the user in the accessible exchange. In particular, **CSV, YAML, `.ltsym`, a manifest, and importing Micro/WIN SMART symbols remain options, not rejected designs**.

The accepted architecture does reject the *necessity* of binding LT grammar/parsing to a complete engineering project, but the record does not show the user explicitly rejecting a concrete project-bound syntax proposal. This distinction matters: GS-001 is a confirmed architectural separation, not evidence of a detailed rejected prototype.

No supersession sequence was established for the global-symbol architecture within the accessible conversation.

## 5. Technical Findings and Implementation Details

### GS-016 — Siemens S7-200 SMART v2.8 symbol behavior

- **Status:** Observed, **summary-reported manual findings; original manual pages not rechecked in this extraction**.
- Symbol Table entries are global and usable in all POUs.
- Local Variable Table assignments belong to a particular POU.
- A local symbol with the same name as a global symbol takes precedence.
- Multiple global symbol tables may be present, but duplicate global symbol names are not allowed; the tables share a global namespace.
- A System Symbol Table provides predefined symbols, including commonly used special memory (`SM`) addresses.
- The accessible summary reports a maximum symbol name length of 23 single-byte characters for the v2.8 manual. This limit was not independently verified here and should not automatically be made a universal LT grammar limit.
- The referenced manual was `s7-200_SMART_system_manual_en-US-v2.8-08-2023.pdf`.

### GS-017 — Siemens S7-200 SMART G2 v3.2 migration differences

- **Status:** Observed, summary-reported manual finding; original pages not rechecked.
- v3.2/G2 uses Global Variable Tables and separates constants into Constant Tables when migrating from v2.8 Symbol Tables.
- This is relevant to a target adapter and import/export design, not a reason to make v3.2's engineering-project representation mandatory for all LT source.
- The referenced manual was `s7-200-SMART-G2-system-manual-en-US-v3.2-03-2026.pdf`.

### GS-018 — Classic S7-200 symbol model

- **Status:** Observed, summary-reported manual finding; original pages not rechecked.
- The classic S7-200 manual describes global symbolic names as accessible throughout the program, with local variables scoped to subroutines or interrupts.
- The referenced manual was `s7-200_system_manual_en-US-08-2008.pdf`.

### GS-019 — Source parsing and semantic analysis as separate implementation stages

- **Status:** Confirmed architectural implication of GS-001 and GS-008.
- A parser can construct the syntax representation for a POU even when named operands lack bindings.
- A later semantic stage resolves names using POU locals, project globals, and target system symbols; absolute addresses do not require symbolic lookup.
- The target adapter must supply system-specific data. The discussion did not specify parser AST nodes, error codes, link phases, or a compilation pipeline API.

## 6. Examples and Edge Cases

All examples in this section except the explicit post-agreement restatement are preserved from the accessible **conversation summary**, not a verbatim transcript of the original assistant response. Their indentation and punctuation are reproduced as recorded in that summary.

### GS-020 — Conceptual project organization

- **Status:** Proposed illustration, not a selected on-disk layout.

```text
Project
├── Global symbols
│   ├── Motor_Run -> M0.0
│   ├── Start_PB  -> I0.0
│   └── Speed_SP  -> VW100
├── MAIN.lt
├── SBR_Motor.lt
└── INT_0.lt
```

The diagram shows a single project-wide global symbol collection shared by multiple POU files. It does not specify directory paths, file extensions for the symbol collection, or a manifest grammar.

### GS-021 — POU referencing global symbols

- **Status:** Proposed illustration of the confirmed architecture.

```text
NO(Start_PB)
    NO(Motor_Enable)
        OUT(Motor_Run)
```

`Start_PB`, `Motor_Enable`, and `Motor_Run` are symbolic references. The example does not state which of them are local versus global. The point is that the source can be parsed independently, but named operands must be resolved from the appropriate symbol scopes for compilation. `OUT()` is used as the output-coil instruction in the example.

### GS-022 — Shadowing and lookup edge cases

- **Status:** Partly confirmed by GS-005; detailed diagnostics unresolved.
- A local and global symbol sharing a name resolve to the local symbol.
- A global and system symbol sharing a name would follow the stated precedence (global first), although collision validation was not separately discussed.
- An unbound symbolic operand can remain unresolved during parsing but must not silently compile to an arbitrary address.
- An absolute operand such as `I0.0` bypasses symbolic lookup; whether an address is valid for a particular target remains a separate validation question.

## 7. Unresolved Questions and Ambiguities

### GS-023 — Project representation

- **Status:** Unresolved.
- What is the canonical project format, if any?
- How are `.lt` POU files associated with global symbol tables?
- Are tables authored in LT or imported from Micro/WIN SMART?
- Is a manifest required or optional?
- How are comments and address/data-type metadata preserved?

### GS-024 — Constants and target versions

- **Status:** Unresolved.
- How are global constants represented, especially given the reported v2.8-to-v3.2 migration difference?
- Should one project format support both legacy v2.8 and G2 v3.2, or should target adapters normalize their native tables into a common internal representation?
- How are symbol/address constraints and version differences validated?

### GS-025 — System symbol loading and unresolved references

- **Status:** Partially resolved architecturally, operational details unresolved.
- Target-provided system symbols were accepted, but the exact loading/versioning mechanism was not defined.
- The distinction between standalone parsing and full compilation was accepted, but standalone lint policy, warning/error severity, and dependency reporting were not specified.

### GS-026 — Scope of the user's agreement

- **Status:** Interpretive ambiguity.
- “Agreed” immediately followed the architectural answer. The assistant's next message explicitly enumerated the accepted architecture, and the user did not contradict it in the visible record.
- It is therefore appropriate to classify the enumerated architecture as confirmed, but **not** to classify illustrative storage formats, API pseudocode, or tooling suggestions as separately approved implementations.

## 8. Cross-Conversation Dependencies

The accessible conversation summary references other LadderText design discussions, but the current exchange did not re-establish their full specifications. They must not be silently merged into this extraction.

### GS-027 — Existing LT syntax conventions

- **Status:** Cross-conversation context, not a new decision in this exchange.
- The accessible summary says LT uses Python-like indentation for series connections, instruction-like names rather than graphical ladder glyphs, and `OUT()` for output coils.
- A separate branch-syntax discussion reportedly retained curly braces for parallel branches. No branch grammar or complete branch example was discussed in the global-symbol exchange, so none is asserted here.

### GS-028 — Target priority

- **Status:** Cross-conversation context.
- The summary indicates a preference for supporting legacy S7-200 SMART v2.8/0AA0–0AA1 constraints rather than assuming G2 v3.2 features. This is relevant to GS-014 and GS-024, but was not independently decided in the global-symbol discussion.

### GS-029 — Earlier manuals and source citations

- **Status:** Cross-conversation dependency / verification limitation.
- The earlier assistant reportedly referred to manual search results, but their turn-based identifiers and extracted page text are not available in the visible conversation. Accordingly, this archive identifies the manual titles and summary-reported findings, but does not invent page citations or present the original manual checks as freshly verified.

## 9. Decision Index

| ID | Subject | Status |
|---|---|---|
| GS-001 | Source/project separation | Confirmed |
| GS-002 | POU-local symbols | Confirmed |
| GS-003 | Project-supplied globals | Confirmed |
| GS-004 | One global namespace | Confirmed |
| GS-005 | Name resolution precedence | Confirmed |
| GS-006 | Target-supplied system symbols | Confirmed |
| GS-007 | Absolute operands | Confirmed |
| GS-008 | Parsing vs compilation | Confirmed |
| GS-009 | POU portability | Confirmed |
| GS-010 | Global symbol/project file format | Unresolved |
| GS-011 | `LTContext` object | Proposed |
| GS-012 | Tabular symbols | Proposed |
| GS-013 | Symbol-category separation | Proposed; incorporated in confirmed architecture |
| GS-014 | Avoid unnecessary strong typing | Proposed |
| GS-015 | Dependency reporting | Proposed |
| GS-016 | v2.8 symbol tables | Observed; summary-reported |
| GS-017 | G2 v3.2 migration | Observed; summary-reported |
| GS-018 | Classic S7-200 symbols | Observed; summary-reported |
| GS-019 | Parser/semantic-stage separation | Confirmed architectural implication |
| GS-020 | Conceptual project tree | Proposed example |
| GS-021 | Symbolic POU example | Proposed example |
| GS-022 | Shadowing and missing symbols | Partly confirmed; diagnostics unresolved |
| GS-023 | Project representation questions | Unresolved |
| GS-024 | Constants and target versions | Unresolved |
| GS-025 | System symbol loading/lint behavior | Partly resolved; details unresolved |
| GS-026 | Scope of agreement | Interpretive ambiguity |
| GS-027 | Prior LT syntax conventions | Cross-conversation dependency |
| GS-028 | Legacy target priority | Cross-conversation dependency |
| GS-029 | Earlier manual citations | Cross-conversation dependency / unverified |

## 10. Extraction Coverage Audit

### Captured

- The original architectural question as reproduced in the available conversation summary.
- The user's directly visible acceptance, “Agreed.”
- Every point of the directly visible assistant restatement following that agreement.
- The summary-reported original examples (project tree, POU source, global symbol table, `LTContext`) with meaningful whitespace preserved.
- Resolution precedence, shadowing, absolute addressing, standalone parsing, semantic compilation, and POU portability.
- Storage/import alternatives and outstanding design questions.
- The summary-reported distinctions among S7-200 SMART v2.8, G2 v3.2, and classic S7-200.
- Unverified citation warning and relevant cross-conversation boundaries.

### Could not be independently verified

- The complete earlier assistant response, exact phrasing, and whether any additional minor alternatives appeared in it.
- Exact manual page references or quoted passages behind the summary-reported observations.
- Whether the original exchange contained other code or explanatory examples omitted by the conversation summary.
- Whether an external conversation subsequently revised any of these decisions. This archive deliberately does not use external conversations to resolve project-wide precedence.

### Classification and consistency checks

- Confirmed architecture is separated from proposed file formats, representations, and tooling.
- No physical project format is incorrectly claimed as selected.
- No global-symbol alternative is incorrectly labeled rejected.
- The distinction between local symbols, global symbols, system symbols, and absolute addresses is retained.
- The source examples are fenced, preserving their recorded indentation.
- The broad CPU type-checking claim with questionable citation is not promoted to a verified fact.
- There is no identified internal contradiction among the directly visible accepted architecture points; remaining uncertainty is explicitly recorded rather than resolved by inference.

**Completeness assessment:** Complete with respect to the directly visible agreement/restatement and the technical details contained in the accessible conversation summary, but **not verifiably complete with respect to the entire original transcript** because the earlier full messages are unavailable.
