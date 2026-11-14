# LadderText — Archival Extraction: S7-200 / SMART / SMART G2 Instruction Compatibility

## 1. Conversation Overview

This extract covers the accessible conversation concerning **differences between the Siemens S7-200, S7-200 SMART, and S7-200 SMART G2 instruction sets**. The topic is relevant to LadderText's PLC-family-specific instruction definitions, translators, and source compatibility, but the visible user messages in this conversation do **not** establish new LadderText syntax or compiler design decisions.

The initial question, recoverable from the conversation context, was:

> What instructions are available S7-200 and not in S7-200 SMART? What instructions are available in S7-200 SMART and not in G2?

The user subsequently directed:

> Please check the system manuals attached. Please check.

An assistant then presented a comparison based on three Siemens manuals. The visible record contains that assistant's findings, but **not the complete underlying verification steps**. Consequently, findings reported by the assistant are archived as **Observed (reported; independently unverified in this extraction)**, not as user-confirmed technical facts.

**Scope limitation:** The available transcript includes the initial question through a conversation-context summary, the user's request to check the manuals, a substantial but truncated extraction from the original S7-200 manual, and the assistant's final comparison. Some intervening messages and earlier source-search results are not directly accessible here. This is not a verbatim full-transcript archive.

## 2. Confirmed Decisions

### LT-INS-001 — Use attached Siemens manuals as comparison basis

- **Status:** Confirmed (explicit user instruction).
- **Subject:** Evidence standard for instruction-set comparison.
- **Details:** The user explicitly requested examination of the attached system manuals rather than reliance on recollection.
- **Rationale:** The user asked to verify actual supported instructions across the three PLC generations.
- **Source wording:** “Please check the system manuals attached. Please check.”
- **Dependencies:** The accessible record names three manuals, but their complete texts are not all available in this extraction.

**No additional LadderText language, grammar, compiler, or portability design decision was explicitly accepted by the user in this conversation.**

## 3. Proposals and Alternatives

### LT-INS-002 — Audit compatibility at several levels rather than by mnemonic alone

- **Status:** Proposed (assistant recommendation; not accepted by the user in the visible record).
- **Subject:** LadderText/library portability analysis.
- **Details:** The assistant suggested checking (1) changed operand syntax and semantics, especially arithmetic, (2) memory/data types and UDT/FB behavior, (3) address ranges, (4) special-memory and hardware-resource assumptions, and (5) firmware-specific restrictions.
- **Reasoning:** Retention of an instruction mnemonic does not prove source-level compatibility, and CPU resources may differ even if an instruction exists.
- **Unresolved:** No user decision on implementation, compiler architecture, test procedure, or compatibility guarantees.

### LT-INS-003 — Project conversion versus direct STL reuse

- **Status:** Proposed distinction / observed claim (assistant; not user-confirmed).
- **Subject:** Migration workflow.
- **Details:** The assistant distinguished Siemens project conversion through Micro/WIN SMART from pasting old handwritten STL into a new G2 project. It proposed that a project migration facility may handle syntax changes, without demonstrating the exact transformation.
- **Tradeoff:** Project migration and instruction availability are not equivalent to identical source syntax.
- **Unresolved:** Exact supported conversion versions, scope, and treatment of hand-authored STL require source verification.

## 4. Rejected and Superseded Designs

No LadderText design was explicitly rejected or superseded by the user in the accessible conversation.

### LT-INS-004 — Earlier suggestion of broad instruction-set differences

- **Status:** Superseded **assistant characterization only**, not a user design decision.
- **Subject:** Scope of instruction-set differences.
- **Details:** The conversation-context summary describes an earlier assistant response as inconclusive, saying an exact comparison should be built rather than furnishing one. The later assistant response asserted a small set of removals from S7-200 to SMART and no identified removals from SMART V2.8 to G2 V3.2.
- **Reasoning:** The later answer purported to rely on manual comparison.
- **Limit:** The earlier response is only available through a summary; its exact text and degree of certainty cannot be reconstructed. The later assertion was not independently validated here.

## 5. Technical Findings and Implementation Details

### LT-INS-005 — Manuals and version boundaries

- **Status:** Observed (manual identities reported in visible assistant answer; original S7-200 manual metadata directly visible).
- **Subject:** Documentation baseline.
- **Details:**
  - **S7-200 Programmable Controller System Manual**, edition **08/2008**, document number **A5E00307987-04**, order number **6ES7298-8FA24-8BH0**, valid for STEP 7-Micro/WIN V4.0 and the S7-200 CPU family. The directly accessible parsed attachment shows this on pages 1 and 3.
  - **S7-200 SMART System Manual V2.8**, **08/2023**, named by the assistant; full source text not available in the accessible extraction.
  - **S7-200 SMART G2 System Manual V3.2**, **03/2026**, named by the assistant; full source text not available in the accessible extraction.
- **Implication:** Comparisons refer to these specific versions, not every SMART firmware or G2 release.

### LT-INS-006 — Reported S7-200 instructions absent from SMART V2.8

- **Status:** Observed (assistant-reported manual comparison; not independently verified against full SMART manual here).
- **Subject:** Removed instructions and instruction forms.
- **Details:** The assistant reported the following:

| Original S7-200 | Function | Reported SMART V2.8 status | Qualification |
|---|---|---|---|
| `NETR` | PPI network read | Absent | PPI-specific communication instruction |
| `NETW` | PPI network write | Absent | PPI-specific communication instruction |
| `LED` | CPU diagnostic LED control | Absent | Hardware-specific instruction |
| IEC `TP` | IEC pulse timer | Absent | IEC timer form |
| IEC `CTU` | IEC up counter | Absent as IEC form | SIMATIC `CTU` reportedly remains |
| IEC `CTD` | IEC down counter | Absent as IEC form | SIMATIC `CTD` reportedly remains |
| IEC `CTUD` | IEC up/down counter | Absent as IEC form | SIMATIC `CTUD` reportedly remains |
| IEC `TON` | IEC on-delay timer | Absent as IEC form | SIMATIC `TON` reportedly remains |
| IEC `TOF` | IEC off-delay timer | Absent as IEC form | SIMATIC `TOF` reportedly remains |

- **Reasoning:** The original S7-200 manual's visible table of contents (printed pages 81, 178, 201) explicitly lists Network Read/Write, Diagnostic LED, and IEC timer/counter sections. It separately identifies SIMATIC and IEC counter and timer instructions. Thus a shared mnemonic such as `TON` does not necessarily mean identical instruction semantics.
- **Caution:** The original manual establishes the S7-200 side of the comparison. The SMART absence assertions depend on the assistant's reported comparison and remain unverified within this extraction.

### LT-INS-007 — Reported retention of S7-200 core instructions in SMART V2.8

- **Status:** Observed (assistant-reported, not exhaustively independently verified).
- **Subject:** Broad continuity of the core instruction set.
- **Details:** The assistant reported retention of bit logic `LD`, `A`, `O`, `LDI`, `AI`, `OI`; logic-stack operations; edges `EU`, `ED`; `S`, `R`; immediate outputs; comparisons and conversions; arithmetic, `MUL`, `DIV`, `PID`; high-speed counter/pulse `HDEF`, `HSC`, `PLS`; interrupts `ATCH`, `DTCH`, `ENI`, `DISI`; immediate byte I/O `BIR`, `BIW`; moves `MOVB/W/D/R`, `BMB/W/D`; loops `FOR/NEXT`; branches `JMP/LBL`; SCR instructions; shifts/rotates; strings; tables; and interval timers `BITIM`, `CITIM`.
- **Reasoning:** The assistant characterized the evolution as mostly preserving the low-level instruction set rather than a wholesale redesign.
- **Caution:** The list is a reported set of retained families, not an exhaustive mnemonic-by-mnemonic verified compatibility matrix.

### LT-INS-008 — Reported SMART V2.8 to SMART G2 V3.2 instruction continuity

- **Status:** Observed (assistant-reported conclusion, with explicit uncertainty).
- **Subject:** Instructions present in SMART V2.8 but absent from G2 V3.2.
- **Details:** The assistant stated: **“I cannot find any.”** It characterized the SMART V2.8 core instruction set as “effectively a subset” of the G2 V3.2 set. This is **not** a proven exhaustive no-removals result.
- **Reported G2 retained mnemonics:** `LDI`, `LDNI`, `AI`, `ANI`, `OI`, `ONI`, `EU`, `ED`, `TON`, `TOF`, `TONR`, `BITIM`, `CITIM`, `CTU`, `CTD`, `CTUD`, `HDEF`, `HSC`, `PLS`, `TODR`, `TODW`, `TODRX`, `TODWX`, `END`, `STOP`, `WDR`, `JMP`, `LBL`, `CALL`, `CRET`, `FOR`, `NEXT`, `LSCR`, `SCRT`, `CSCRE`, `SCRE`, `GERR`, `MOVB/W/D/R`, `BIR`, `BIW`, `BMB/W/D`, and shifts/rotates.
- **Reasoning:** The assistant attributed the list to G2 Appendix E.4 and stated that STL remained supported.
- **Caution:** The complete G2 Appendix E.4 is not directly accessible in this extraction; the assertion remains assistant-reported.

### LT-INS-009 — Reported arithmetic operand-form change

- **Status:** Observed (assistant-reported example; not independently verified).
- **Subject:** STL syntax compatibility.
- **Details:** The assistant contrasted a SMART V2.8 two-operand arithmetic form that modifies `OUT` with a G2 three-operand form specifying both sources and a destination. Exact examples are preserved in Section 6.
- **Reasoning:** Identical instruction mnemonics may require different operand counts, making direct source reuse unsafe.
- **Unresolved:** Whether this is a universal version distinction, editor notation difference, or an overload/variant requires checking both manuals and a real compiler. No correction was made in the visible conversation.

### LT-INS-010 — Reported G2 additions

- **Status:** Observed (assistant-reported; not independently verified).
- **Subject:** Expanded instruction families.
- **Details:** The assistant listed `IECTON`, `IECTOF`, `IECTONR`, `CTUDINT`, `CTDDINT`, `CTUDDINT`, a generic `MOVE`, and newer edge-trigger instructions as G2 additions/restorations.
- **Reasoning:** The assistant interpreted these as IEC-style and extended-width counter/timer functionality.
- **Unresolved:** Exact introduction version, instruction parameters, and availability by CPU model are not established here.

### LT-INS-011 — Siemens migration tooling claim

- **Status:** Observed (assistant-reported).
- **Subject:** SMART V2.8 project migration to G2.
- **Details:** The assistant claimed Micro/WIN SMART V3.1/V3.2 offers migration of SMART V2.8 projects to G2.
- **Caution:** No full migration procedure, restrictions, or verified conversion result appears in the accessible conversation.

### LT-INS-012 — Source classification matters for LadderText

- **Status:** Observed inference from the conversation, **not a confirmed LadderText rule**.
- **Subject:** PLC-family-specific instruction metadata.
- **Details:** The comparison implies that LadderText compatibility cannot be inferred from mnemonic identity alone. Differences may arise in instruction *families/forms* (SIMATIC vs IEC), operand count, operand types, hardware-dependent availability, and migration semantics.
- **Boundary:** The user did not specify a metadata schema, parser rule, AST structure, translator implementation, or backward-compatibility policy in this conversation.

## 6. Examples and Edge Cases

### LT-INS-013 — Arithmetic syntax example (verbatim from assistant answer)

- **Status:** Observed (assistant example; unverified against manuals here).
- **Subject:** Two-operand versus three-operand arithmetic.

Reported SMART V2.8 STL:

```text
+I IN1, OUT
*D IN1, OUT
```

The assistant described this form as modifying `OUT`.

Reported G2 Appendix E.4 STL:

```text
+I IN1, IN2, OUT
*D IN1, IN2, OUT
```

**Intended distinction:** The first form uses an existing destination as an operand; the second names two inputs and an output. **Do not treat this as a verified LadderText syntax example:** both blocks are Siemens STL examples, not LadderText code.

### LT-INS-014 — IEC versus SIMATIC mnemonic collision

- **Status:** Observed (original S7-200 manual distinguishes the families; SMART removal claim is assistant-reported).
- **Subject:** False equivalence from mnemonic matching.
- **Example:** `TON`, `TOF`, `CTU`, `CTD`, `CTUD` appear in both IEC and SIMATIC families on the original S7-200. The assistant reported removal of IEC forms in SMART V2.8 while SIMATIC forms remain.
- **Edge case:** A name-only comparison could incorrectly mark an IEC instruction as supported by matching a SIMATIC instruction of the same name.

### LT-INS-015 — Communication/hardware-specific instruction edge cases

- **Status:** Observed (original manual contents verified; comparative absence assistant-reported).
- **Subject:** Instruction existence versus underlying platform feature.
- **Examples:** `NETR`/`NETW` depend on PPI networking; `LED` controls a CPU diagnostic LED; `HDEF`, `HSC`, `PLS`, `BIR`, and `BIW` depend on CPU hardware/runtime semantics.
- **Implication:** Portability of these operations requires more than lexical mapping.

### LT-INS-016 — Original S7-200 STL example visible in attachment

- **Status:** Observed (directly present in the accessible S7-200 manual excerpt, printed page 11).
- **Subject:** Timer, compare, and output-coil syntax.
- **Details:** The original manual includes the following sample networks. This is **Siemens STL**, not LadderText, and was **not** specifically used in the assistant's comparative answer, but it is directly present in the accessible conversation's attached-manual text:

```text
Network 1 //10 ms timer T33 times out after
//(100 x 10 ms = 1 s) M0.0 pulse is
// too fast to monitor with Status view.
LDN M0.0
TON T33, +100
Network 2 //Comparison becomes true at a
//rate that is visible with
//Status view. Turn on Q0.0 after
//(40 x 10 ms = 0.4 s), for a
// 40% OFF/60% ON waveform.
LDW>= T33, +40
= Q0.0
Network 3 //T33 (bit) pulse too fast to monitor with
//Status view. Reset the timer through
//M0.0 after the (100 x 10 ms = 1 s) period.
LD T33
= M0.0
```

- **Semantics:** `TON T33, +100` times for 100 × 10 ms = 1 second; the word comparison turns `Q0.0` on once the timer value reaches 40 (0.4 s); the timer bit drives `M0.0`, whose normally closed contact resets the timer. The manual describes a 40%-off/60%-on waveform.
- **Limit:** The example establishes S7-200 syntax only, not comparative support in SMART/G2.

## 7. Unresolved Questions and Ambiguities

### LT-INS-017 — Exhaustiveness of the removal lists

- **Status:** Unresolved.
- **Details:** The assistant presented a definitive-looking S7-200-to-SMART removal table but did not provide a machine-checkable exhaustive comparison in the accessible record. “I cannot find any” SMART-to-G2 removals is weaker than a verified zero-difference result.

### LT-INS-018 — Instruction versus library/wizard-generated block boundary

- **Status:** Unresolved.
- **Details:** The assistant explicitly excluded wizard-generated subroutines, intelligent-module-specific instructions, and libraries from its core-CPU comparison. The original S7-200 manual separately documents modem, USS, Modbus, recipe, data-log, position-control, and PID auto-tune wizards/libraries. These were **not** compared comprehensively.

### LT-INS-019 — Version-specific and CPU-model-specific support

- **Status:** Unresolved.
- **Details:** The discussion did not establish support matrices for individual S7-200 CPUs, SMART models, SMART firmware releases, or G2 CPU models. Claims apply only to the stated manual baselines, subject to verification.

### LT-INS-020 — Exact operand compatibility

- **Status:** Unresolved.
- **Details:** The reported `+I` and `*D` two- versus three-operand examples were not tested. No complete comparison of operand types, parameter order, status flags, overflow behavior, or generated LAD behavior was performed.

### LT-INS-021 — LadderText representation and compiler behavior

- **Status:** Unresolved / not discussed in the visible exchange.
- **Details:** No decisions on LadderText grammar, AST nodes, instruction declarations, family adapters, translation rules, round-trip fidelity, invalid LAD handling, or syntax for version-specific instruction variants were made in this conversation.

## 8. Cross-Conversation Dependencies

### LT-INS-022 — Prior LadderText work referenced indirectly

- **Status:** Observed reference, not incorporated as evidence.
- **Details:** The assistant concluded that the findings were favorable “for our libraries” and “our LadderText/library portability work,” mentioning **TIMER**, **STATE MACHINE**, and **MODBUS Task**. This establishes a reference to work outside the visible conversation, **not** their designs, contents, or acceptance status.
- **Dependency:** Consult those original conversations before attributing any library implementation or portability decision to this extract.

### LT-INS-023 — Other conversation history cannot establish decisions here

- **Status:** Observed extraction constraint.
- **Details:** The broader project may contain earlier or later LadderText syntax and architectural decisions. None are imported into this file. No precedence is inferred from message dates or order in other conversations.

## 9. Decision Index

| ID | Subject | Classification |
|---|---|---|
| LT-INS-001 | Attached manuals as comparison basis | Confirmed |
| LT-INS-002 | Multi-level portability audit | Proposed |
| LT-INS-003 | Project conversion vs direct STL reuse | Proposed / observed claim |
| LT-INS-004 | Earlier inconclusive comparison characterization | Superseded assistant characterization |
| LT-INS-005 | Manual baselines | Observed |
| LT-INS-006 | S7-200 instructions reportedly removed in SMART | Observed, unverified comparison |
| LT-INS-007 | Core S7-200 instruction retention in SMART | Observed, unverified comparison |
| LT-INS-008 | No identified SMART-to-G2 removals | Observed, non-exhaustive |
| LT-INS-009 | Arithmetic operand-form change | Observed, unverified |
| LT-INS-010 | G2 instruction additions | Observed, unverified |
| LT-INS-011 | Siemens project migration tooling | Observed, unverified |
| LT-INS-012 | Implications for instruction metadata | Observed inference; not decision |
| LT-INS-013 | Arithmetic STL example | Observed, unverified |
| LT-INS-014 | IEC/SIMATIC mnemonic collision | Observed |
| LT-INS-015 | Hardware-dependent instruction cases | Observed |
| LT-INS-016 | Original S7-200 timer STL example | Observed, directly sourced |
| LT-INS-017 | Exhaustiveness | Unresolved |
| LT-INS-018 | Core instructions vs libraries | Unresolved |
| LT-INS-019 | CPU and firmware variations | Unresolved |
| LT-INS-020 | Operand compatibility details | Unresolved |
| LT-INS-021 | LadderText compiler design implications | Unresolved / not discussed |
| LT-INS-022 | Referenced TIMER/STATE MACHINE/MODBUS work | Cross-conversation dependency |
| LT-INS-023 | No import of other project decisions | Coverage constraint |

## 10. Extraction Coverage Audit

### Captured

- Original instruction-set comparison question (available through conversation-context summary).
- User's explicit direction to inspect attached Siemens manuals.
- Manual titles, editions, and version-specific comparison scope.
- Every specific reported removed instruction/form and the IEC-versus-SIMATIC distinction.
- Reported retained core instruction families and SMART-to-G2 compatibility claim.
- Reported operand-form change, with both STL code blocks preserved.
- Reported G2 additions and migration-tool claim.
- Proposed portability audit categories, scope exclusions, caveats, and references to other work.
- A directly visible original S7-200 STL sample from the attached manual.
- Explicit separation of user-confirmed direction, assistant proposals, and reported technical findings.

### Could not verify or fully access

- The complete initial assistant response and any intermediate search/extraction steps; only a context summary describes some of these.
- The complete SMART V2.8 and G2 V3.2 manual texts in this extraction context.
- The complete original S7-200 manual (a long parsed excerpt was available but truncated).
- The assistant's original file citation targets, whose source content was not fully reopened here.
- A comprehensive instruction-by-instruction diff or compilation tests.
- The precise context and technical correctness of the alleged G2 arithmetic operand syntax change.
- Whether every instruction claimed absent is genuinely unavailable across all editor modes, firmware variants, and CPU models.

### Contradictions and interpretation safeguards

- The assistant's statement “I cannot find any” does **not** establish a formally exhaustive zero-removal result; this uncertainty is preserved.
- `TON`, `TOF`, `CTU`, `CTD`, and `CTUD` were reported as removed **only in their IEC forms**; treating them as globally absent from SMART would contradict the assistant's own qualification.
- Retention of a mnemonic is **not** equivalent to identical STL operand syntax or behavior.
- The example `+I IN1, IN2, OUT` is **not** silently adopted as a verified G2 syntax rule.
- No assistant recommendation is promoted to a user-confirmed LadderText design decision.

**Completeness statement:** This file preserves the substantive LadderText-relevant information available from this conversation's accessible record. It cannot certify completeness for messages or document sections that were truncated, summarized, or unavailable.
