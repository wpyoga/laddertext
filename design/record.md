# LadderText (LT) — Consolidated Design Record

- **Status:** consolidation of design material; not a normative spec.
- **Sources:** `design/drafts/spec1.md`, `design/drafts/spec_n.md`, 19 archived chat extracts in `design/discussions/` (Appendix C); decisions made after the extracts are dated.
- **Chronology:** chat order and file dates do not establish precedence. The user revisits old chats.
- **Tags** used throughout:
  - **[C]** confirmed by an explicit user statement.
  - **[P]** proposed (mostly by the assistant); not accepted.
  - **[O]** observed or reported fact about a PLC or tool; unverified unless stated.
  - **[U]** undecided or open.
- Quotes are the user's words unless stated otherwise.

---

## 1. Purpose and scope

- [C] Textual representation of PLC Ladder Diagram (LAD), so that programs are git-diffable. Easy LLM-assisted generation is a side benefit.
- [C] Represents ladder **topology** (contacts, coils, boxes, series, parallel, convergence), not STL stack operations. `LPS`/`LRD`/`LPP`/`AENO` are not LT.
  - LAD → LT: structurally direct.
  - LT → STL: may generate stack ops.
  - STL → LT: reconstruct topology from stack analysis.
- [C] Target-aware, "inseparable" from the original programming environment. Audience: people already familiar with that environment and its instruction set.
- [C] "LT syntax should be unified, but it is not meant to be a portable LAD representation across PLC families. It can be, but its main audience is single-PLC-family programmers. If a programmer is proficient with multiple PLC families, they will (and should) recognize the parallels immediately."
  - Common syntax framework; each PLC family's definition decides which constructs exist, are valid, and what they mean.
  - No lowest-common-denominator model.
- [C] Each target has its own "flavor", like Pascal or Fortran dialects. Cross-family portability is a later goal, done by converters through an IR "like LLVM IR": source-target LT → semantic IR → destination-target LT.
- [C] "LT is supposed to be simpler than STL."
- [C] Initial target: Siemens S7-200 SMART, Micro/WIN SMART **v2.8**.
  - Legacy v2.8 / CPU 0AA0–0AA1 constraints take priority over G2 features.
  - G2 (V3.1 and later, with V3.0 as a hardware variant; §2) and S7-200 Classic are also intended.
  - Future: S7-1200/1500, IEC 61131-3 LD, Rockwell, Beckhoff/CODESYS, others.
- [C] Lossless conversion LAD ↔ LT for programs that compile in the native editor (spec1 goal). Exact policy: §19. Non-structurable LAD goes to Grid LT; compile-invalid LAD with a representable structure stays LT (§16).%%explain this%%
- [U] Fundamental tension: LT as a close textual form of the target's LAD, or a higher-level language (arrays, compounds, IEC FUNCTION)? Options:
  1. close representation;
  2. higher-level portable language;
  3. layered (rich internal semantics; target dialect exposes only native constructs) — [P] favored.
  - Related [C]: LT is "a textual representation of ladder, first and foremost" (§8 naming rule).
- [U] Does "LadderText" name only the LAD language, or the whole project format? See §18.%%this should be consolidated%%

## 2. Terminology

- [C] Use common terms: **POU**, **network**, **row**, **network comment**. LT need not be 100% vendor-neutral.
  - POU = collection of networks to be evaluated in order.
  - Network = ladder logic; may span several rows, with branches.
  - Rockwell routine ≈ POU; rung ≈ network.
- [O] Siemens STEP 7 docs also say "rung" inside "network". Terminology is not exclusive.
- [P] "Compound instruction" over "virtual instruction" (the latter implies a VM/ISA). [U] The user said "compound (or virtual?)".
- [P] "Nested instance" is clearer than Siemens "multi-instance".
- [C] (user, 2026-11-18) Three targets: **S7-200 Classic**, **V2**, **G2**. V3 is a hardware variant of G2: "From a programming perspective, V3 and G2 are basically equivalent."
  - V3 has a different instruction list. LT does not cater to it now; it can become a sub-variant later.
  - Siemens expanded the instruction list "almost every one or two point releases even in V2". One target per release would give more than 10 variants, so release-specific instruction lists are sub-variants.
  - V1 is part of V2. V1.x compatibility is planned for a later sub-variant.
- [C] (user, 2026-11-15) Nicknames for the S7-200 SMART product generations:
  - **V2** = the original S7-200 SMART: V1.0, then V2.0 through V2.8 (the final version). V1 hardware is the same as V2 hardware (the same order number), and V1.0 firmware can be upgraded to V2.5. Firmware V2.6 through V2.8 needs a newer CPU hardware variant. Both are in the V2 ecosystem. In 2026, "V2" is a backward-looking name.
  - **V3** = V3.0, a bridge version: V2 hardware (physically and electrically compatible with the older "G1" expansion modules and signal boards) with G2 software. Not popular. LT treats it as a hardware variant of G2 (above).
  - **G2** = the newer hardware design, from V3.1.
  - [O, user] Verifiable in the Siemens China website archives (not verified by the assistant).
  - [O, user] The S7-200 Classic also had an older and a newer design for the expansion module connection, apparently without a clear indication.

## 3. Architecture and pipeline

- [C] Parse → AST → target resolution/validation → resolved AST → PLC-family LAD translator → native LAD. User: "Agreed. Keep that in mind when we generate the spec."
  ```text
  LT source → LT parser → syntactic AST → target resolution/validation → resolved AST → family LAD translator → S7-200 SMART LAD
  ```
- [C] One LT construct may lower to several LAD elements: "a compound (or virtual?) instruction -- an instruction that is a single line in LT but multiple elements in LAD." 1 LT line ≠ 1 LAD element.
- [C] LT source is syntactically independent of the project and semantically dependent on it.
  - The parser needs no project.
  - Global symbols and target data are needed only for full validation and compilation.
- [C] Validation runs in stages (2026-11-15): the first pass checks syntax, the second checks the target. Combining them is possible later but costs more to implement.
- [P] Validation layers (spec_n §22; project-layer chat). Each is a distinct error class:
  1. lexical;
  2. syntactic;
  3. topology;
  4. instruction (supported by target?);
  5. placement;
  6. operand/type/address.
  - Example: `MOV_W(A, B)` is structurally valid even if `A` is a bad operand.
- [P] Diagnostics examples: `Syntax error: expected ')' after operand Start`; `S7-200 SMART V2.8: XNO cannot terminate a power-flow path.`
- [P] Reverse: native LAD → target decoder → resolved AST → formatter → LT.
- [P] Lexer keeps source coordinates (line/column spans on tokens and AST nodes). Comments and blanks are skipped semantically but not deleted, so line numbers survive. Generated code maps back to source spans. No separate preprocessing pass needed.
- [P] Python-style INDENT/DEDENT tokenization, but with LT wire semantics, not Python suites.
  - Branch delimiters must not trigger Python-style implicit line joining.
  - Branch delimiters must be distinguished from argument parentheses.
- [P] Layered model (§18): LT Core / Ladder AST / instruction-type model / PLC Project IR / Target Profile / Backend.
  - One LT parser shared by all backends.
  - Each existing rule to be classified as LT core, generic LAD semantics, project semantics, or target profile.

## 4. Lexical structure

### 4.1 Indentation
- [C] "The indentation syntax is Python-inspired."
- [C] Indentation = horizontal wire = series = logical AND. "indentation is already used for a horizontal line, which means a logical AND is achieved by the indentation." "Every time we move in ladder, every time we move to the right side, it should be nested deeper than the previous one."
- [C] Indentation is **not** block scope. Indentation may decrease when closing an outer branch set.
- [P] One level = 4 columns by default; the unit is per file (below).
- [P] Indentation analysis (assistant, 2026-11-15; nothing decided, tabs were never forbidden — only proposed):
  - Principle: strict where whitespace is semantic (indentation), lenient where it is not (after `|`). The second part is superseded by the marker rule below.
  - A free Python-style indent (any deeper amount = one level) is unsafe in LT: one stray space turns a sibling (parallel output) into a child (series), silently for ENO boxes.
  - Proposal: the indent unit is free but consistent per file.
    - unit = the first indented line; every indent is a multiple of it; a line may go at most one level deeper than its predecessor;
    - tabs allowed if the file uses only tabs (one tab = one level); mixing tabs and spaces = error;
    - ~~the formatter writes 4 spaces~~ (superseded below).
  - LAD does not store the indent style, so LT → LAD → LT returns the formatter's style (covered by AST-level comparison, §19).
- [C] "Mostly agreed on indentation" (2026-11-15), with these changes:
  - The formatter **must respect the handwritten indentation** unless told otherwise. This replaces "the formatter writes 4 spaces".
  - LT → LAD → LT carries a formatter hint in a directive, "probably in the POU comment in MAIN".
  - [P] Put the hint in each POU's own comment (indentation is per file, one POU per file); value = 2, 4 or 8 spaces, or tab; no hint (project born in LAD) → 4 spaces. Spelling [U].
- [O, user] With tab indentation, a tab after `|` puts the arm's first instruction in the same column as its series child, so they read as siblings:
  ```text
  A
      {
      |   B      <- | + tab
          C      <- child of B, looks like a sibling
      |   D
      }
          E
  ```
  - [P] The cause is any marker padding that reaches the next indent stop, not tabs as such: `|   B` in a 4-space file and the canonical `| B` in a 2-space file look the same.
  - [Superseded by the next bullet] Resolution: the parser stays lenient (whitespace after `|` is never semantic); the formatter always rewrites it to one space, also in tab files; the linter warns when the content after `|` reaches the next indent stop; the indent unit must be at least 3 columns (3+ spaces, or tabs).
  - [C] "Indent: agree" (2026-11-15). User proposal: allow a 2-space unit but "disallow space after | if the indent is 2 spaces" (`|B`). Accepted as the unit-2 case of one rule: the instruction after `|` must start before the next indent stop (unit 2: no space; unit 4: 0–2 spaces; tab indent: spaces only). Violation = error. Tab files have no measurable stop; decided in the next bullet: at most one space. Formatter: one space, or none when the unit is 2. Drops the minimum-unit proposal.
- [C] (2026-11-15) Indent units: 1 tab, 2 spaces, 4 spaces, or 8 spaces. Any other unit is an error; this narrows the free unit of the proposal above. In a tab file: at most one space after `|`; a tab after `|` is an error.
- Tabs: allowed when the file indents only with tabs (agreed proposal above). Earlier proposals:
  - accept tabs if each is ≥ 4 columns and unambiguous;
  - forbid tabs in indentation;
  - 4- vs 8-column tab stops;
  - mixed ambiguous indentation invalid.
- [O] The user prefers 2-space indent in C/Python but 4+ in LT.
- [U] Exact dedent rules and indentation error diagnostics.

### 4.2 Lines
- [C] One element per line (spec1): every contact, coil, box on its own line.
- [U] Same-line output, e.g. `LD(StartButton) OUT(Motor)` [P, assistant].
- [P] At most one structural marker per physical line.
- [U] Logical vs physical newline; wrapping long calls.

### 4.3 Comments and blank lines
- [C] Full-line comments and blank lines are ignored structurally. They may appear at any indentation, any number, anywhere: between branches, before a convergence marker, after a standalone marker.
- [P/strong] `//` comment marker. It was kept free deliberately; slash branch delimiters were rejected because of it.
- [C] LT comments are not logic but must survive the round trip; they are encoded as a directive in the network comment block (2026-11-15). Gaps: §19.
  - [C] (user, 2026-11-15) In LT they are comments. In LAD they are preserved as directives in the network comment of their network. LAD → LT strips the directives from the network comment and puts the comments back at the correct positions.
- [U] Trailing/inline comments; comments on delimiter lines; comment-only marker lines. Some examples use `#` as an annotation. spec_n has "comment syntax TBD".

### 4.4 Sigils and punctuation inventory
- [C] `#name` = local (POU) symbol (spec1, spec_n). `#` is mandatory in LT because it is mandatory in LAD (user, 2026-11-15). This is target-specific: only Siemens PLCs use it. "We follow the syntax of whatever PLC family the project file belongs to."
- [C] `&Symbol` = address-of; `*Pointer` = dereference. Pre-existing: "Pointers are already supported, remember? Using & and * operators." "To be more precise: &Symbol and *Pointer."
- [C] `[]` = array index; `.` = member access.
- [C] `()` = instruction/call arguments.
- [C] `@` = call (§9.4; 2026-11-15). `!` is retired: it reads as NOT.
- [C] Branch markers: `{`, `|`, `}` (§6.2). `+` belonged to the B-PIPE-PLUS variant (history).
- [C] `%...;` = directive inside native comments (§15; decided 2026-11-15).
- [P] Make a full sigil/operator inventory before assigning more punctuation.
- [C] (2026-11-15) LT source has no directive system for now: "a directive in LAD can and should be expanded to a parameter in LT". If the need arises, another syntax is to be found.
- History: source-level directive sigil candidates and their concerns:
  - `@` — annotation look, but is now the call sigil (§9.4);
  - `#compound` — clashes with locals;
  - `.compound` — looks like assembler;
  - `$` — suggests substitution;
  - `%` — suggests IEC addresses;
  - `:` — looks like a label;
  - `#pragma` — verbose, C-like.

### 4.5 Identifiers, literals, file
- [O] Decimal literals `0 1 100 -123 32767`; `16#ABCD`, `2#11001010` (spec_n). spec_n §7 says "decimal literals" yet lists hex/binary.
- [U] Hex/binary spelling not decided ("hexadecimal literal syntax" listed TBD).
- [U] Strings, REAL literals, ASCII/char literals and quote rules (deferred by the user), typed literals (IEC `TIME#5s`, `INT#10`).
- [U] Identifier grammar, case sensitivity, max length.
  - [O] SMART v2.8 symbol names ≤ 23 single-byte chars (unverified; not to become a universal LT limit).
- [U] Direct-address grammar (target-dependent).
- [U] File encoding, line endings.
- [O] Extension `.lt` (spec1).
- [U] Lexical clash: `#` used by `#SymbolTable` (header), `#Local`, `16#ABCD`, `TIME#5s`.

## 5. POU and network structure

### 5.1 POU file
- [C] Local symbols are declared inside the POU and travel with it.
- [O] One POU per `.lt` file is implied (MAIN.lt, SBR_Motor.lt, INT_0.lt in examples).
- [P] spec1 local symbol table:
  ```text
  #SymbolTable
      VAR_INPUT
          Execute     BOOL
          Port        BYTE
      VAR_OUTPUT
          Done        BOOL
      VAR_TEMP
          Buffer      BYTE[0..15]
  ```
  - 4-space scope levels.
  - Whitespace-separated columns: token1 = name, token2 = type.
  - `//` comment lines discarded (conflicts with §4.3 [C]: comments must be preserved; the symbol table has no carrier yet, §19).
  - No colons, semicolons or closers.
  - Arrays `INT[0..9]`, `BYTE[-2..4]`.
  - No local initialization (VAR_TEMP holds stack noise; initialize in logic).
- [O] Valid variable classes are target/POU specific (SMART G2):
  - MAIN/INT: TEMP;
  - SBR: IN, IN_OUT, OUT + TEMP;
  - FB: IN, IN_OUT, OUT + STATIC, TEMP.
- [P] Interface classes (IN/OUT/IN_OUT) are distinct from storage classes (TEMP/STATIC). The target/POU definition lists the valid ones.
- [C] (user, 2026-11-15) Class names: `IN`, `IN_OUT`, `OUT`, `TEMP`, `STATIC` (`STATIC` only in V3 and G2). The spec1 names (`VAR_INPUT` …) are obsolete. The table syntax is not decided. The address assignment is automatic: the editor shows the addresses, but they cannot be edited.
- [P] (assistant, 2026-11-15) Suggestion for the table:
  - the class name is a section header; one declaration per line, one level deeper (the indent unit of the file);
  - `Name Type`, then an optional `// comment` that maps to the comment column of the editor;
  - [C] (user, 2026-11-18) The names in the table keep `#`: LT uses `#Varname`, so `#` keeps consistency and readability, although it is redundant. One spelling for one name everywhere; a text search for `#Name` finds the declaration and every use. The editor shows the names without `#`, so the converter adds `#` on export to LT and removes it on import.
- [C] (user, 2026-11-18) No addresses in LT. The editor assigns addresses from the declaration order, with no gaps (user-confirmed). The converter computes them and, at import, compares them with the stored addresses (mismatch = error, as for the optimal layout, §19).
- [U] spec1 scopes lack STATIC (needed for FB). Declaration syntax `Name : Type` vs `Name Type` is inconsistent across sources.

### 5.2 Networks
- [C] A POU is an ordered sequence of networks. Networks execute in program order and are evaluated independently. No power flow passes between networks. Amended 2026-11-15: networks interact through data and through program control instructions (`JMP`/`LBL`, `SCR`, `FOR`/`NEXT`): "networks' activation may be controlled by preceding instructions." "In LAD, a FOR..NEXT loop consists of a few networks in itself."
- [P] spec1 header `* Network 1: Title`.
  - Rockwell/TIA: the text maps to the title.
  - Micro/WIN: the text maps to the network comment.
- [U] Network delimiter/declaration/title/comment syntax (spec_n TBD). Options: blank line, explicit marker, metadata. `*` also means dereference.
- [U] How several top-level chains ("rungs") in one network are separated.

## 6. Topology: series and parallel branches

### 6.0 Current rule set (consistency check, 2026-11-15)

Where this list and §6.1 disagree, this list is current; §6.1 is the decision trail.

**Structure — syntax pass, no instruction types needed**
1. [C] A network is a tree. A node is an instruction or a group. A line one level deeper than a node is its child: series.
2. [C] Several children of one node are siblings: a fork that does **not** merge. Textual order = row order (top to bottom).
3. [C] A group is `{`, two or more arms each starting with `|`, and `}`, all in one column, one level deeper than the group's parent. The arms merge at `}`. Nothing else merges.
4. [C] An arm has one root instruction, on the `|` line. Its children sit one level deeper than the `|` column. [P] Any other line in the group's column that is not `|` or `}` is a syntax error.
5. [C] What follows the merge is a child of the group: one level deeper than `}`. A group may have no child (duplicated-D, #2); its merged power flow then ends the enclosing arm.
6. [P] The left rail is the root: several top-level nodes are siblings (the user's valid LAD `-+-A… / +-B---D---(Y)`). Depends on the network delimiter (§5.2, open).

**Power flow — target pass (S7-200 values)**
7. [C] (user, 2026-11-15) Everything in LT and in LAD is an instruction. There are only two types: instructions that emit power flow and instructions that do not. All contacts emit. No coil emits. Some boxes emit (`MOV_W`), some do not (SBR, FB, `LBL`). SBR and FB are not special. §9.1, §9.2. Refined by rule 8: the power flow of a contact must be consumed; the power flow of a box is optionally consumed.
   - [C] The type is target-specific: a lookup list keyed by the instruction symbol. LAD→LT translation needs target information anyway, so `plctextconv` has it.
8. [C] "power flow must always flow to another instruction." A contact with no child, or a group with no child, is an open end. Outside any arm an open end is an error. (The old "mandatory continuation" is this rule applied to a top-level group.)
   - [C] (user, 2026-11-15) A box that emits power flow may end a row: its ENO can stay open (`MOV_W`). Whether the power flow of an instruction may stay unused is a property of the instruction type in the target list. A contact has no such property.
   - [C] (user, 2026-11-15) "Box or any other element that emits power flow: if not in a branch (just sequential independent execution) then the power flow can stop there or it can go to another element"; "if in a branch, the power flow must merge and then go to the next element." Rule 10 thus has no exception for a box in an arm.
   - [C] (user, 2026-11-15, correction) "Any other element" does not include contacts: "A contact always emits power flow and the power flow must be consumed. This is in contrast to a box, where the emitted power flow, if any, is optionally consumed".
9. [C] Every arm delivers power flow to its merge. A terminal instruction is never an arm; a terminal row beside a merging path is a sibling inside the arm (#3).
10. [C] Follows from the user's merge rules: inside an arm, every emitting instruction with nothing after it sends its power flow to the merge. Two or more such instructions in one arm would combine, and a combine must be written as a group, so that text is an error. Each arm therefore has exactly one end that reaches the merge. The earlier "box leaves" gap is closed (user: "There is no ambiguity here").
    - [C] (user, 2026-11-15) LT does not know whether an instruction is a box. A LAD row may end in an instruction that emits no power flow. This violates no rule and is not an exception. An emitting instruction with nothing after it, outside any arm, is an error unless its type permits an open ENO (rule 8).
    - [C] (user, 2026-11-15) "That list may be wrong. The general rules apply, no exceptions." A wrong entry in a target list is a defect of the list. It does not change the rules. Entry to check when the S7-200 list is built: `MOV_W` and similar boxes with ENO (answered: open ENO, rule 8).

**User's statement of the merge rules (2026-11-15) — [C]**
- "If there is a branch merge in LAD, then there is a branch merge in LT. Otherwise there is no branch merge."
- "A branch merge happens when two or more power flows combine."
- "A power flow must either be consumed by another instruction or combine."
- "The box has no 'child'. If it emits a power flow, then the power flow must go somewhere."
  - [C] Answered 2026-11-15: a row may end only in an instruction that emits no power flow. See rules 7 and 10. Amended the same day: or in a box whose ENO can stay open (rule 8). The amendment also applies to the third quote: outside a branch, the power flow of a box can stop.

**Known costs and things to verify**
- Under-indenting a coil inside an arm (sibling of a contact instead of its child) silently yields a side output; only the target pass of some families can catch it.
- Row order: a terminal row between two merging rows of the same fork cannot be written (siblings come before or after the group).
- §7 says textual order = execution order. Unverified against the compiled STL for arms that mix a merging path and a terminal sibling (#3).

### 6.1 Decision trail
- [C] Indentation = series (§4.1); a branch marker = parallel alternative (OR).
  - `| B` + indented `C` ⇒ B AND C.
  - `| B` + `| C` ⇒ B OR C.
- [C] Every branch, including the first, carries the branch marker (curly chat). [P] in the bracket chat.
- [C] Branches always reconverge: "In ladder we will merge the branches. Otherwise, they are not branches."
- [C, refined by §6.0 rules 5 and 8] After convergence there is a **mandatory** continuation one indentation level deeper than the branch structure: "The next statement after that is always after the branch merge, which means there is a horizontal line, which means it should be indented one level deeper." Merging with nothing after it is invalid.
- [C] Structured, reconverging branches only. "Ladder is not a graph." "let's not add graph connectivity ... That's outside of our scope." No junction labels or cross-edges. Duplicate elements instead:
  - want A→C, A→D, B→D, but not B→C;
  - outer {A, B}; after A, inner {C, D}; after B, D in series.
- [C] Nested branch sets are supported.
- [C, §6.0 rule 3] At least 2 branches per set.
  - Invalid: one branch; convergence without branches; branches without convergence.
- [P] Empty arm invalid (`|` followed by nothing). Wire bypass notation not designed.
- [P] Missing marker must be a syntax error, not silently series: an instruction at branch level without a marker is an error.
- [C] Fan-out allowed: several instructions at the same indent under one parent = parallel outputs (e.g. `TON` and `OUT` both under `XNC`). "Parallel outputs are in reality never executed in parallel. In PLC world, parallel outputs are executed sequentially. Thus having multiple instructions on the same indent level is fine." They execute in textual order.
- [C, §6.0 rule 2] Consequence: a statement that dedents back to the branch-structure level after the continuation is a sibling of the branch structure under the same parent, i.e. another parallel output.
- Branch at network start: used in confirmed examples (`{` at level 0). Outputs inside branches, which endpoints feed a merge: §6.0 rules 9–10.
- [C] Duplicated-D, optimal LAD and its LT (user, 2026-11-15). A–D may be any instructions, e.g. `INC_W`, not only contacts; D then executes twice (unless A or B fails), and that intent is clear from the LAD. Duplication is semantic, not just notation.
  ```text
  -X-+-A-+-C-+-(Y)        X
     |   +-D-|                {
     +-B---D-+                | A
                                  {
                                  | C
                                  | D
                                  }
                              | B
                                  D
                              }
                                  OUT(Y)
  ```
  - The inner group ends its arm; its merge is the enclosing merge wire. So the continuation rule cannot require a line directly after every `}`.
- [C] Only optimal LAD is translated to LT (2026-11-15). The drawing with a separate inner merge (`-+-A-+-C-+-+-(Y)`) is valid LAD and compiles to the same topology, but it is not optimal and "should not be translated into LT" (§19: refused; later Grid LT). The assistant's claim that both drawings give the same LT was wrong.
- [Superseded by the merge rules below] Terminal instructions in groups (user, 2026-11-15, correcting their earlier example):
  ```text
  invalid                 valid
  {                       {
  | XNO(A)                | XNO(A)
      {                       {
      | XNO(C)                | !C()
      | !Z()                  | !Z()
      }                       }
  | XNO(B)                | XNO(B)
      XNO(D)                  XNO(D)
  }                       }
      OUT(Y)                  OUT(Y)
  ```
  - "If some ending instruction in a merge provides power flow, there must be a continuation."
  - [C] The valid example as LAD (user confirmed 2026-11-15):
    ```text
    -+-A-+-C
     |   +-Z
     +-B---D---(Y)
    ```
  - [C] "If there is power flow coming out of one branch, or multiple branches (power flow combined), then the power flow is continued. This is LAD syntax territory, LT does not modify LAD syntax in this case. power flow must always flow to another instruction."
    - Consequence: the LT grammar does not encode this; the target pass applies the family's LAD rules (§6.0 rules 7–10).
  - [C] Forks that do not merge are written as same-indent siblings, without braces (user, 2026-11-15: "it should be written like this in LT"; the brace spelling was "another mistake"). A–E contacts; S, X, Z subroutines; Y coil (the legend has spare letters):
    ```text
    -A-+-B-+-X        A
       |   +-Z            B
       +-C---D---Y            X
                              Z
                          C
                              D
                                  Y
    ```
    - To check on real projects: can optimal LAD place a terminal row between two merging rows of the same fork? Siblings cannot express that order.
- [P] Can split and merge be inferred from instruction types, with no branch syntax? (user question, 2026-11-15). Assistant: the split yes (siblings); the merge no.
  - Types say **that** open ends must merge, not **where**. Minimal case, one text for two valid circuits:
    ```text
    A              -A-+-B-+-D-Y      -A-+-B---+-Y
        B             +-C-+             +-C-D-+
        C
            D      A·(B+C)·D         A·(B+C·D)
                Y
    ```
  - The user's #2 text (`A / B / E,D / C / D / Y`) reads as `A·(B·(E+D)+C·D)·Y` or `A·(B·(E+D)+C)·D·Y`.
  - Same defect as the rejected delimiter-free `|A |B … E` (§21.1).
  - Other costs: the parser would need the target catalog to build the topology (against §3 and staged validation); changing an instruction's type would silently rewire the network.
  - So `}` (where the merge happens) is the irreducible part; `{` and `|` are typo protection (Appendix D).
- [C] Merge rules (user, 2026-11-15): "we still need {|} for merge operation. Without {|}, power flow should never merge."
  - Siblings never merge; arms of a group always merge. A terminal instruction is therefore never an arm.
  - LAD #2 (E and D merge; the B and C branches merge) and #3 (E and Z do not merge):
    ```text
    -A-+-B-+-E-+-Y    A              -A-+-B-+-E-+-Y    A
       |   +-D-|          {             |   +-Z |          {
       +-C---D-+          | B           +-C---D-+          | B
                              {                                E
                              | E                              Z
                              | D                          | C
                              }                                D
                          | C                              }
                              D                                Y
                          }
                              Y
    ```
  - Invalid LT for #3: `{ | E | Z }` under B, "because E and Z doesn't merge".
  - Supersedes the earlier examples above that put `!C()` / `!Z()` in a group (both columns are now invalid LT; that LAD is written with siblings).
  - The user's #3 text had `Y` two levels deeper than `}`; corrected by the user to one level. The corrected `{ | E | Z }` form stays invalid "because of the extra merge".

### 6.2 Branch syntax — **DECIDED 2026-11-15: B-CURLY** (`{`, `|`, `}`). Other candidates kept for history

**B-CURLY** — [C] "Let's drop / and \ then, just use {|}" (2026-11-15); earlier chat decision "let's stick to the curly braces for now":
```text
X
    {
    | A
    | B
        C
    | D
    }
        OUT(Y)
```
- [C] `{` and `}` on their own lines.
- [C] `{`, every `|`, and `}` align at the same column; braces add no indentation. "The pipe is not indented relative to the forward slash to the backward slash."
- [C] `{` follows its predecessor in series, so it sits one level deeper than `X`.
- [C] Continuation sits one level deeper than `}`.
- Nested example = `A AND (B OR (C AND (D OR E) AND F))`:
  ```text
  A
      {
      | B
      | C
          {
          | D
          | E
          }
              F
      }
          OUT(Y)
  ```

**B-PIPE-PLUS** (history; the tags show the status in that chat) — chat decision "We are now back on '`+` is the convergence point, not the final branch'":
```text
| A
| B
+   C
    D
E
```
equivalent to
```text
| A
| B
+
    C
    D
E
```
- [C] `|` starts a branch; `+` = convergence (never a final branch).
- [C] Inline `+   C` and standalone `+` are both allowed; the programmer chooses.
- [P] `|` + one space; inline `+` + exactly three spaces or one tab.
- [P] After a standalone `+`, the next meaningful line is exactly one level deeper.
- spec1 variant: `|  ` (two spaces), branch lines indented under the parent:
  ```text
  XIC(#Start)
      |  XIC(#MotorLatch)
      +
  XIO(#Stop)
  ```
- [U] Nested-group grammar (no opener); how a group attaches to the preceding instruction.

**B-BRACKET** — [P] assistant's final recommendation in another chat; not accepted:
```text
XNO(Enable)
    [
    |   XNO(A)
            XNO(B)
    |   XNO(C)
    ]   OUT(Result)
```
- `[` standalone; every arm `|`; `|` and `]` may carry an inline instruction.
- Inline instruction = one logical level deeper.
- Formatter pads to 3 spaces after a 1-char marker; any spacing ≥ 1 has the same meaning.
- Grammar sketch: `branch_group: "[" branch_arm branch_arm+ "]"`; `branch_arm: "|" path`.
- `|` is a branch-arm operator, not infix OR.
- [C elsewhere] Curly preferred over square brackets (§21).

**B-KEYWORD** — **rejected** 2026-11-15: "Branches are not instructions, so we don't use OR." See §21.1.

**Marker spacing** — narrowed later the same day: the instruction must start before the next indent stop (§4.1). Before that — [C] 2026-11-15: any amount of whitespace after `|` is accepted; the formatter normalizes it to one space (`| A`). "allowing any amount of whitespace and the formatter normalizing it to one space sounds like a good tradeoff." Supersedes the curly chat's strict `|A` (§21.1).
- [C] Zero spaces (`|A`) accepted ("`|A` should be accepted I think", 2026-11-15).
  - Pros: one rule, no special case; the curly chat's `|A` examples stay valid; never a syntax error for something the formatter fixes.
  - Cons: `|@Call()`, `|*Ptr`, `|#Local` look like compound operators (lex unambiguously); diff noise from unformatted files (run the formatter in CI/pre-commit).
- [C, §6.0 rule 4] Indentation of following lines is measured from the `|` column, never from the content column; [P] whitespace after `|` is non-semantic.
- Moot since the B-CURLY decision: the same rule for inline content after `+` / `]`.

**Typo analysis and prior art** — Appendix D.

**Open points across candidates** (closed by the B-CURLY decision, except the last):
- Explicit opener (`{`/`[`) vs none (`|`…`+`): explicit `{`.
- Inline continuation on the closer (`}` never; `]   X`; `+   X`): never.
- [U] Formatter canonical form (§19).

### 6.3 ASCII diagrams (documentation convention, not LT syntax)
- [C] Compact: minimal hyphens, no padding around labels, `+` junctions vertically aligned, `(Y)` = coil. The user's client does not scroll wide code blocks horizontally.
  ```text
      +-A-+     +-D-+
  -X--+   +-C---+   +-(Y)
      +-B-+     +-E-+
  ```

## 7. Execution semantics

- [C] Parallel topology, sequential evaluation.
  - Branches are evaluated in textual order (left to right, then each branch in turn).
  - Side effects of an earlier branch are visible to later branches in the same scan.
  - Not concurrent; not independent Boolean expressions.
- [C] Convergence ORs branch results (R = R1 | … | Rn); the result feeds the downstream path.
- [P] Detailed rules:
  - capture incoming power flow once; every arm starts from it;
  - no short-circuit (later arms run even if an earlier one is true);
  - boxes contribute their actual ENO, not contact truth.
- [O] Example: the timer computes into `#tmpDW` and commits to `#TimeBase` only after convergence, because of branch side effects (Appendix B).
- [C] Row topology matters semantically: chained arithmetic in series disables downstream power flow on overflow ("power flow being disabled if a calculation overflows"). One-row LAD also generates longer STL ("Placing multiple instructions in one rung in LAD is simple. But the generated STL is longer.").
- [U] Formal power-flow/RLO model for non-contact instructions (boxes, timers, MOV, S/R): consume, transform or pass RLO? Partly decided: §6.0 rules 7–8.

## 8. Ladder elements: contacts, coils, inversion

- [C] Everything is an instruction in function-call form `MNEMONIC(args)`. No graphical glyphs.
- [P] No shape punctuation (`?XNO`, `=OUT`). The target catalog decides contact/coil/box.
- [C] Naming rule (2026-11-15): copy the LAD box label literally, changing it as little as possible; LT is "a textual representation of ladder, first and foremost".
  - `ADD_DI` = LAD box label, copied. `BGN_ITIME` (LAD label), not `BITIM` (STL mnemonic).
  - Invent a name only where LAD has no letter label, e.g. `EQD` ("our own invention"; LAD shows a symbol [O, unverified: `==D`]).
  - Examples are specific to the S7-200 family (Classic, V2, G2; §2).
  - Reference = the **Siemens LAD editor** labels (menu: "Normally Open" `--| |--`, "Normally Closed" `--|/|--`).
  - All instruction names use letters and underscores only; an underscore appears when the LAD label has one (`ADD_DI`) and not in invented names (`EQD`). A digit is permitted when it comes from the LAD label: `ADD_DI(V2)` becomes `ADD_DI_V2`, because `()` is the argument list (§8.1).
  - Branch markers are not instructions, so they stay symbolic (§6.2).
  - STL mnemonics are not used (S7-300/400 `A`/`AN`/`O`/`ON`/`FP`/`FN`; S7-200 `LD`/`LDN`/`EU`/`ED`): "they encode STL logic and not ladder logic" (user, 2026-11-18).
- [C] (user, 2026-11-18) Contact set: `XNO`/`XNC` (NO/NC), `XNOI`/`XNCI` (NO/NC immediate), `P()`/`N()` (edge up/down).
- [C] `XNO(bit)` = normally open, true when bit = 1; `XNC(bit)` = normally closed, true when bit = 0. These are logical tests, not physical wiring.
- [C] "Inversion is NOT": `NOT()` inverts power flow. The form `NOT()` is decided (2026-11-15).
- [C] `OUT(bit)` = output coil ("Use `OUT()` for coil output"), not `=(...)`.
- [C] Immediate contacts `XNOI`/`XNCI` (confirmed 2026-11-15; root + `I` suffix; LAD shows `I` inside the contact; parallels `SI`/`RI`/`OUTI`).
- [C] Edges `P()`/`N()` (user, 2026-11-15): the LAD labels, "Similar to NOT". "P and N have no operand." This replaces `XP`/`XN` ("XP/XN is compelling", earlier the same day). The reason for `XP`/`XN` was that single letters are easy to misread and that `X` keeps contacts in one family; but the comparison contacts and `NOT()` have no `X`.
  - [U] Edge state retention, first scan. The operand is target-specific (no operand on the S7-200 family).
- [C] Set/reset: `S`, `R`, `SI`, `RI`, as shown in Siemens LAD (2026-11-15, per the naming rule). Replaces spec_n `SET/SETI/RST/RSTI`.
  - Semantics: set/reset when power flow is true, else unchanged.
- [C] (2026-11-15) `OUTI` = immediate output. Process-image interaction [U].
- [P] `X` prefix = contact/test namespace (`XAND`, `XOR`, `XNOT` were hypothetical only). [U] Formal reservation of `X`. Weaker since `P()`/`N()`: not all contacts start with `X`.
- [U] Lints for valid-but-wrong substitutions (`S` ↔ `R`, missing `I`).
- [U] Bare symbol as coil (`Motor_Run` alone in an example) — unverified; `OUT(...)` is the norm.

### 8.1 spec_n instruction tables (draft, S7-200 SMART)
- Contacts:
  - `XNO XNC XNOI XNCI`;
  - compare byte `EQB NEB LEB GEB LTB GTB`;
  - compare int `EQI NEI LEI GEI LTI GTI`;
  - compare dint `EQD NED LED GED LTD GTD`;
  - compare real `EQR NER LER GER LTR GTR`;
  - compare string `EQS NES`;
  - `NOT()`, `P()`, `N()` (draft: `XP()`, `XN()`).
- Coils: `OUT OUTI ALT(bit) ALTP(bit) DISI() ENI() NEXT() JMP(word) END() RET() RETI() S R SI RI SCRE(bit) SCRT(bit) STOP() WDR()`.
  - `JMP` and `LBL` take a WORD restricted to 0–255.
  - [C] (user, 2026-11-15, system manual) `SCRE` has no operand; the draft `SCRE(bit)` is a slip. The draft table lacks `SCR` and `CSCRE` (§9.1).
  - [C] (user, 2026-11-15) `ALT` and `ALTP` are coils that take a bit operand.
- Boxes:
  - `ADD_DI(dint,dint,dint)`, `MUL_DI`: one STL statement on SMART V3.0/G2; earlier needed internal temps.
  - [C] (2026-11-15) `ADD_DI_V2`, `MUL_DI_V2`: exist only in G2 and V3 (§2 nicknames). They are the `ADD_DI`/`MUL_DI` instructions from V2, kept to help program migration from V2. The STL is different from the G2 `ADD_DI`/`MUL_DI`.
  - [C] (user, 2026-11-15) The LAD label is `ADD_DI(V2)`. LT writes `_V2`, because `()` is the argument list. G2 defines "ADD/SUB/MUL/DIV_I/D/R(V2)" and the corresponding instructions without `(V2)` (the user's shorthand; `D` = `DI`, confirmed).
  - `LBL(word)`.
  - Typed suffixes `MOV_B/W/DW`, `ADD_I/DI`.
- [C] Comparison contacts: `EQ`, `NE`, `GE`, `GT`, `LT`, `LE` + a data-type suffix, as in the table above (2026-11-14).
- [C] Comparison contacts take two operands, e.g. `EQB(a, b)` (2026-11-15). The one-operand form in spec_n is a draft slip.
- [U] Catalogue, signatures, canonical capitalization. (Names: §8 naming rule.)

## 9. Power-flow and placement rules; calls

### 9.1 Target-defined legality
- [C] Placement and power-flow legality belongs in the **target definition**, not LT grammar. Scope at the time: SMART v2.8.
- [C] (SMART) A contact cannot end a row; a row ends in a box or coil. Restated 2026-11-15 in §6.0 rules 7, 8 and 10 as properties of the instruction type (LT itself has no box/contact/coil distinction): a row ends in an instruction that emits no power flow, or in a box whose ENO can stay open (rule 8).
  - `XNO(Start)` alone parses but is target-illegal.
- [C] (SMART) "The NEXT coil has to stand alone in a Network." No preceding contact, nothing else, not in a branch with another element. Answered 2026-11-15: `NEXT` must connect directly to the rail (below).
- [O] User: "the first instruction in a Network must be a contact, unless it's NEXT". Superseded as a universal rule. The older reason ("in SCR segments boxes and coils may connect to the rail") was wrong: see the next bullet. It remains a working heuristic.
- [C] (user, 2026-11-15) `SCR`, `SCRE`, `LBL` and `NEXT` are exceptions to "contact first": "they must connect directly to the power rail."
  - [C] (user, from the system manual) `SCRT` and `CSCRE` behave like a regular coil. Other instructions in an SCR block behave normally. `SCRE` has no operand.
  - [C] The left-rail connection is a property of the instruction type in the target list (required, permitted, or not permitted), not a rule with exceptions.
- [P] Coils and terminal boxes have no successor (`OUT(...)` followed by a deeper child is invalid).
- [C] (S7-200, 2026-11-15) Coils and subroutine calls are terminal: "There is no power flow out of the box." No instruction may follow them. They are never an arm of a group (§6.0 rule 9).
- [O, user] S7-200 LAD: an output is terminal; there is no line to its right. "The OUT instruction is just another instruction" — terminality is a target rule, not grammar.
- [O, web search 2026-11-15, weak sources, unverified] Other families:
  - Rockwell Logix 5000: output instructions may be placed in series on a rung; SLC/RSLogix 500 is more restrictive.
  - Siemens TIA (S7-1200/1500): sources conflict on instructions after a coil; the midline output `-(#)-` exists for passing power flow on.
  - Schneider Control Expert: contacts after coils possible if "Right-justify coils" is off; discouraged.
  - CODESYS, Mitsubishi GX Works: nothing conclusive found.

### 9.2 Instruction type model
- [C] "a better syntax. Maybe type-based, and types can be extended, and then instructions (contact, coil, box) can be defined as belonging to a type." [U] DSL not ratified.
- [C] (user, 2026-11-15) A descriptive list of instruction types is "necessary for target support". Format [U]. Properties decided so far:
  - emits power flow, or does not (§6.0 rule 7);
  - the emitted power flow must be consumed (contacts), or is optionally consumed (boxes) (§6.0 rule 8);
  - left-rail connection: required, permitted, or not permitted (§9.1).
- [P] Example DSL (older and shape-based; the properties above replace `shape` and `successor`):
  ```text
  type CONTACT  shape=contact start=allowed   successor=required
  type BOX      shape=box     start=forbidden successor=optional
  type COIL     shape=coil    start=forbidden successor=forbidden
  type NETWORK_ONLY_COIL extends COIL  placement=network_only start=allowed
  instruction XNO : CONTACT
  instruction NEXT : NETWORK_ONLY_COIL
  ```
  - Further subtypes: `BIT_CONTACT`, `COMPARE_CONTACT`, `TIMER_BOX`, `COUNTER_BOX`, `MOVE_BOX`, future `IEC_FUNCTION extends BOX`.
- [P] Separate dimensions: spelling/namespace; graphical class; start/continue/terminate; placement (standalone/network); operands; context predicates (SCR).
  - Extensible type names over a small fixed set of primitive properties.
  - Candidate primitives: `start`, `continue`, `accepts_power`, `produces_power`, `successor`, `placement`, `shape`, `network_only` [U].
- [P] Generic `InstructionType{id, category, operands, placement_rules, power_flow, target_support}`.
- [U] Inheritance (single/multiple/traits), overrides, complete V2.8 legality catalogue.

### 9.3 Calls do not continue power flow
- [C] (S7-200 family) "subroutines and function blocks do not continue power flow. Any computation result and state should be captured by symbols, and then used as necessary in the following rungs."
  - [P] No indented successor beneath a call.
  - Use the result symbol in a later rung.

### 9.4 Call syntax — **DECIDED 2026-11-15**: `@Name()` / `@Name:Instance()`
- [C] "Let's use @Name() for SBR and @Name:Instance() for FB then." (2026-11-15). Shape from the earlier `!Name[:Instance]` proposal ("a strong candidate"); only the sigil changed.
  ```text
  @Name(...)                 // no instance  (SMART: SBR; S7: FC)
  @Name:Instance(...)        // instance     (SMART G2 / S7: FB)
  @MotorControl:Line1.InfeedMotor(...)
  @MotorControl:Lines[i].InfeedMotor(...)
  ```
  - The syntax does not encode the POU kind; the family definition decides whether an instance is allowed or required.
  - Definition first (what runs + with which instance). Reversed vs the declaration `Motor1 : MotorControl`; test on larger examples.
  - [U] Instance-operand grammar (full expression vs restricted subset).
- Reason for the sigil change (2026-11-15), user: "Let's revisit ! as the subroutine operator. Doesn't it look like a NOT operation?" [P] Yes: prefix `!` is NOT in the C family and LT has a `NOT` instruction, so `!Enable()` reads as inverted. Replaced with `@`. `@` has no operator meaning, is unassigned (§4.4), and the user typed `@Z()` unprompted. Directives keep `%` (§15); the proposed `@lt…` directive namespaces would need another prefix.
  - History check: `@` was never rejected for calls. It was the FB sigil (spec_n `@FB_0(inst, …)`, spec1 `@ModbusDriver(…)`); the unified `!` + `:Instance` form replaced the `@FB`/`!SBR` pair and freed it; it was then turned down as the directive prefix only because of the FB association (§21.3).
  - FB uses the same sigil: `@Name:Instance(...)`. The `:Instance` part marks the instance call; the family definition decides whether it is allowed or required.
- [C] "@FB() and !SBR() is not set in stone. But we need something distinguishable from compiler directives."
- [C] "Maybe we should not assume that SBR and FB can't have the same name." The grammar must not depend on target namespace rules; `@Motor(...)` and `@Motor:Motor1(...)` can coexist.
- [C] (spec1/spec_n, then with `!`) The sigil distinguishes a user SBR named like a built-in (`@XNO(...)`) from the built-in `XNO(...)`.
- [O] Older drafts:
  - `!SBR_0(args)`;
  - `@FB_0(inst, args)` — instance = arg 0, internally 0–127, FBs V3.0/G2 only (spec_n);
  - `@ModbusDriver(#Port, …)` without instance (spec1).
- [U] SMART G2 namespace rules (SBR vs FB vs instruction mnemonic vs instance vs globals).

## 10. Operands

- [C] Direct addresses `I0.0`, `Q0.0`, `M0.0`, `VW100`. They bypass symbol lookup; validity is target-specific.
- [C] Symbolic names `Motor_Run`; locals `#Temp`.
- [C] Pointers `&Symbol`, `*Pointer`. [O] S7-200 family `&VB100`, `*AC1`, `*VD200`, `*#tmpPtr`.
- [C] Arrays and members (§13): `Machine.Line[2].Motor[3].Status.Running`.
- [P] `[]` and `.` form a composable access path for type resolution.
- [O] Siemens indirect addressing differs by family: S5 `DO`; S7-300/400 `P#`, `ANY`, AR1/AR2; S7-1200/1500 differ. Backends lower `&`/`*` per target. [U] Full matrix.
- [U] Address grammar; constants; strings; signed vs unsigned literal rules.

## 11. Symbols and name resolution

- [C] Locals travel with the POU. The project context supplies globals; the target supplies system symbols.
- [C] Resolution order: (1) POU locals, (2) project user globals, (3) target system symbols. Locals shadow globals. On Siemens targets the mandatory `#` (§4.4) separates locals from globals, thus a local cannot shadow a global there.
- [C] Unresolved names: parsing may still succeed; full compilation reports an error.
- [C] Single global namespace. Multiple global tables only organize; no qualified names (`Motor_Symbols.Motor_Run` not needed).
- [C] An `.lt` POU is portable with its locals; globals are external dependencies.
- [O] SMART v2.8 facts:
  - Symbol Table is global;
  - Local Variable Table is per POU, and locals take precedence;
  - global tables share one namespace (no duplicates);
  - a System Symbol Table holds SM addresses.
- [O] G2 v3.2 migration splits into Global Variable Tables + Constant Tables.
- [O] Classic S7-200: locals scoped to SBR/INT.
- [P] `LTContext{target, globals, systems, locals}`; tabular globals `Name Address Comment`; constants as a binding kind; avoid a strong type system for v2.8; tool that lists a POU's external symbols.
- [U] Global/project file format: `.lt`, `.ltsym`, CSV, YAML, Micro/WIN import, manifest. Constants representation; v2.8 vs G2 normalization; system-symbol loading/versioning; standalone lint mode; global vs system collision.

## 12. Data types

- [C] Readable type names: `BOOL BYTE INT WORD DINT DWORD REAL STR`. The user chose `STR` over `STRING` ("INT is already an abbreviation"). Variable-length tokens.
- [O] User: BYTE unsigned 8-bit; INT signed 16 vs WORD unsigned 16; DINT/DWORD likewise. [U] Unsigned-integer vs bit-string semantics of WORD/DWORD.
- [U] String length syntax (`S(20)` tried), encoding, header, capacity; string arrays need a fixed max length per element.
- Rejected for now: type aliases, subrange types (§21).

## 13. Arrays, structs, UDTs, unions, overlap, enums

### 13.1 Arrays
- [C] `Array[Index]`. An index is just a value (literal or symbolic); constant vs dynamic is a backend concern. "Let's not complicate things too much by making the indices constants. It can suffice to just have it be a value, either constant or symbolic."
- [C] Must work on legacy targets (SMART V2) "by the use of compiler directives inside symbol table comments".
- [C] Symbolic index on targets without arrays needs temporary memory and compound lowering: "Worth doing since it immensely increases the value of LT." Deferred together with compound instructions (§14; 2026-11-15).
- [C] The array base may be runtime/configurable ("There is no guarantee"); fixed-base-only is rejected.
- [C] Multi-dimensional: repeated brackets `A[i][j]` ("Using the bracket operator in series seems much simpler"). Nested meaning: `A : array[10] of array[20] of INT` → `A[i] : array[20] of INT`.
- [C] Element symbols are sparse. Only statically accessed elements get native symbols (e.g. `Temps_5`); the parent declares the full array.
- [C] Directive roles: `%ARR,BASE,...;` (parent: element type, inclusive bounds) and `%ARR,ELEM,...;` (element: parent, index). First argument = role. Payload/order [U].
- [C] Reserved names: once a base array exists, `ArrayName_<digits>` is reserved (even with an out-of-bounds index), unless the symbol carries a valid element directive ("the directive ... also exempts it from the rule"). [U] Leading zeros, negatives, case, namespace.
- [C] Element validation: directive, integer index, bounds, type and address against the parent. The array definition is authoritative; no auto-fix; errors aggregated (qualified by §17).
- [P] Address = base + index × element size. Capture base and index once into temporaries.
- [U] Lower-bound adjustment, negative bounds, bit arrays, layout (nested? contiguous? row-major?), declaration grammar (`Motor[0..7] : MotorData` illustrative; spec1 `INT[0..9]`).

### 13.2 Structs and UDTs
- [C] `.` member access: `Motor.Speed`, `Motor[3].Speed`.
- [C] Inline struct directives `%STRUCT,BASE` / `%STRUCT,MEMBER` ("let's just go with it"). The inline struct layout must be complete. [U] Whether native member symbols can be sparse.
- [O] Legacy mapping example: `Motor.Running→V100.0`, `Motor.Fault→V100.1`, `Motor.Speed→VD102`, `Motor.Current→VD106`.
- [C] Reusable UDT defined once, instances with their own base. A type definition allocates no storage.
- [C] UDT scope is project-global: "it's simplest to just make it global" — a design choice, not a PLC necessity.
- [C] `%UDT,<Name>,<member/type list...>` comma-separated; "not intended to be exhaustive".
  - [P] Pair notation:
    ```text
    %UDT,MotorData,Speed:INT,Running:BOOL;
    %UDT,SectionData,Drive:MotorData,Temps:ARR[0..9] OF REAL;
    %UDT,MachineData,Sections:ARR[1..4] OF SectionData,Status:STRUCT{Ready:BOOL,Code:INT};
    ```
    The colon, `OF` and braces are not confirmed.
- [C] Arrays, structs and UDTs nest; cycles are forbidden, including indirect ones: "the graph must not be cyclic".
- [P] Order-independent resolution; `Cyclic type definition: A → B → C → A`; undefined/duplicate types and members are errors, reported together; the target decides size, alignment and offsets.
- [P/U] UDT storage: an unused symbol-table row (user idea, untested) vs symbol-table/program/network comments; pick one standard place.

### 13.3 Unions vs overlapping symbols
- [C] Distinct mechanisms: "Unions aren't true objects and don't occupy memory. Overlapping symbols are multiple symbols accessing the same memory offset."
  - Union = type/layout; the declaration occupies no memory, an instance does ([C] user, 2026-11-15); members share the base offset; access `Value.D`.
  - Overlap = independent symbols on intersecting ranges.
    - Full: `RawValue VD100` / `RealValue VD100`.
    - Partial: `Whole VD100`, `UpperWord VW100`, `LowerWord VW102`, `Byte1 VB101`.
- [C] Overlap must be declared explicitly. Otherwise "the compiler should at least emit a warning or an error (configurable)". [U] Default severity (assistant suggested error).
- [C] Overlap metadata goes in a symbol-table directive, or a separate column converted to a directive at compile. [P] `overlap=Raw` column, legacy `@LT overlap=Raw` (this spelling is older than `%...;`).
- [P] Detection by address-range intersection; static union access needs no compound; dynamic (pointer/index/AC) access uses compound lowering.
- [U] Whether formal unions are an LT feature at all; union declaration syntax (`UNION U … END` illustrative); overlap schema (pairwise/group/region).

### 13.4 Enums
- [O/P] User: "Enums can be implemented in a symbol table directive inside a comment for a constant symbol definition. But how to access the enum is another matter entirely. Let's discuss in a separate chat."
- [P] `%ENUM`; named constant sets lowered to plain constants. [U] Everything else.

## 14. Compound instructions

- [C] **Deferred: not needed for the MVP** (2026-11-14).
- [C] Ideally a compound instruction emits no NOP marker.
- [C] Hand-coded LAD that matches a compound form **is translated into the compound** on import ("That makes it much simpler to implement"). Ambiguous matches emit a warning.
- [P] Self-verifying recognition (follows from §19): collapse a pattern P only if expand(recognize(P)) = P, checked at import.
  - Exact canonical expansions only (elements, order, rows, layout); a near-miss stays primitives, with a warning.
  - "Ambiguous" = two matches claim overlapping elements.
  - Temporaries (`__lt0`) allocated deterministically.
  - LAD from an older expansion version stays primitives (no silent rewrite).
  - LT primitives → LAD → LT may come back as a compound (allowed by §19).
- [U] Canonical expansion per compound and target.

Still valid:
- [C] "Think of a compound instruction as analogous to a C macro or inlined function. Except in our case we need it to be reversible."
- [C] "Metadata for compound instructions should not be entered by hand. They should be generated by the compiler."
- [C] "Compound instruction should never cross networks. At least not until we find a valid and compelling reason to do so."
- [C] Implementation and layout are per target: native op where available, hand-defined expansion otherwise; one row vs several rows is the target's choice.
- [C] Failure contract (provisional: "let's work with that for now"): extra error reporting is optional; power flow, outputs and continuation on failure are target-defined.
- [P] Compound = first-class AST node, expanded at target lowering.
- [P] Canonical lowering topology per compound/target (row/rows/branches, one network).
- [P] FUNCTION (user POU) and compound (compiler lowering) are orthogonal. A compound may be lowered via a helper FUNCTION.

Parked (marker-based design; superseded by recognition, kept for later):
- [C, superseded] "not all sets of instructions that resemble a compound instruction is one."
- [O] SMART `NOP(byte)`: "NOP is a box but not a ladder instruction, it's a coil, so it doesn't continue power flow. Therefore it might be more suitable to let it live on its own row." "I think NOP(byte) is valid."
- [P] Never collapse native LAD into a compound without provenance. Optional recognition/refactoring is a separate feature from lossless reconstruction.
- [P] Reverse: the marker identifies a candidate, then validate the actual ladder.
  - An edited operand inside a valid expansion is reconstructed with the live operand.
  - A structural change (e.g. MUL→DIV, `MUL(__lt0,2)`→`4`) is imported as primitives, with a diagnostic.
- [P] Compiler temporaries (`__lt0`; reserved V range or locals; liveness; collision checks; must survive round trip).
- Marker mechanism — two chats disagreed:
  - Chat A: `NOP(byte)` marker on its own row. Byte = compound **type** (assistant preference: 256 types vs 256 instances; selects the reverse recognizer) or **instance**. Possible split 0–127 types / 128–255 internal (not final). Marker + canonical expansion may be self-describing (no sidecar). Target-specific: SMART=NOP; others comment/metadata/none.
  - Chat B [C]: markers "should ideally not generate code"; NOP only if no other option; **sidecar file rejected**; prefer native-project metadata or structured comments; directive at the end of the network comment.
    - [P] `@LT1 AR/s1 r2c3 n3` = format v1, array-read pattern s1, row 2 / col 3, 3 instructions; operands stay in the ladder. Not accepted.
    - [P] Anchor = network-local position + structural validation; prefer native persistent IDs if they exist; search the network on mismatch; reconstruct only if unambiguous; regenerate on export.
- [U] NOP universality/encoding/range/preservation; region boundary detection (end marker?); partial edits (keep orphan marker? warn?); temporary allocation policy; target-implementation component name ("driver"?) and authoring format.

## 15. Metadata and compiler directives

- [C] Sidecar metadata files are rejected. Metadata is embedded in native-project comments (preferred) or native metadata. No NOP (2026-11-14); NOP stays an option for later (2026-11-15).
- [C] (decided 2026-11-15) Directive syntax in native comments: `%` starts, `;` ends, at the **end** of the comment. Origin lost (chat gap). User: sounds good; parsing is an implementation detail ("fuzzy parser"). [P] Alternative: a strict suffix parser.
- [C] JSON in comments is rejected: too verbose for limited comment size.
- [P] A directive describes the LT representation or its mapping to/from the target, not runtime behavior; if it changes runtime meaning it should be a language feature.
- [P] Directive uses: round-trip metadata; compound provenance; reversibility annotations; target-specific preservation of unknown vendor attributes; diagnostics control (only on need).
- [P] Keep human comments (`//`) separate from directives. Refined by §4.3 [C]: an LT comment is a comment in LT and a directive in LAD.
- [P] Attach directives to objects (file/POU/network/branch/instruction/symbol), not positional counts (`@compound 4` rejected).
- [P] Namespaces `@lt… @siemens… @ab… @codesys…`. The `@` spelling is obsolete: `@` is the call sigil (§9.4).
- [P] Native comments are a serialization of LT metadata, not its canonical internal form.
- [C] No source-level directives for now (§4.4). The earlier question `@compound(...)` vs `@compound ...` is closed.
- [U] Escaping; multiple directives per comment; comment length limits.

## 16. Invalid LAD and Grid LT

- [C] Structured LT stays topology-only. Invalid or non-structurable LAD gets a **separate lossless grid representation** ("invalid" is refined by the three classes below) ("Agreed. All good ideas. I'll open another chat to define invalid LAD representation.").
- [C] Compile failure alone does not force grid mode. Three classes:
  1. valid structured;
  2. structurally representable but compile-invalid (bad operands, unresolved symbols, unsupported arrangements) — stays LT;
  3. non-structurable — goes to grid.
- [O] Siemens saves non-compilable LAD; such a POU lacks compiled STL. Examples: network without a starting contact; missing horizontal wire.
- [O] Siemens stores LAD "strictly per-cell" in an M×N grid.
  - Cell type (contact/coil/box/empty/connector) is stored together with the right-edge vertical up/down flags.
  - A multi-cell box grows **downward**; Siemens stores each box connector (in/out parameter) in its own cell.
- [C] "Element span is a must for multi-cell boxes."
- [C] Grid LT deliberately diverges from Siemens: instruction/subroutine + **all** call parameters in the top cell; lower cells marked `SPAN` ("or something similar").
- [C] No explicit row numbers for call parameters.
- [U] Parameter names: "most likely not [stored], since those can be reconstructed from the corresponding POU definition." [P] Positional args; keep raw ordered args if the POU is missing.
- [P] Raw grid is for preservation, not normal authoring.
- [P] Proposed syntax (not adopted):
  ```text
  GRID(5, 2) {
      [0,0] CONTACT NO(I0.0)
      [1,0] CONNECTOR
      [2,0] EMPTY DOWN
      [3,0] CONNECTOR
      [4,0] COIL OUT(Q0.0)
      [2,1] CONNECTOR UP
  }
  [2,0] BOX(3) TON(M0.0, 100, M10.0)
  [2,1] SPAN
  [2,2] SPAN
  ```
  - `x` = column (rightward), `y` = row (downward); row-major.
  - Cell types `EMPTY CONNECTOR CONTACT COIL BOX` + `SPAN`.
  - Right edge `NONE/UP/DOWN/BOTH` (`:U :D :UD` or `V(UP)`), independent of type (so `EMPTY DOWN` is preservable).
  - Sparse (omitted = empty unless covered by a span) vs every cell explicit (later assistant preference).
  - Schema: `Grid{Width, Height, Cells[x,y]{Type, RightEdge, ElementData?}}`.
- [U] Right-edge flags on `SPAN` (last open question); continuation-cell metadata; box width (always 1 column?); span validation (overlap, out of range, missing SPAN, zero height, dimension mismatch); canonical syntax and token names; losslessness of top-cell normalization.
- [U] Where raw LAD lives (inside LT / container / companion); granularity (per network is the strong candidate); failure and version policy.
- [C] Exact vs semantic round trip for valid LAD: byte-exact for optimally formatted LAD only, else error (§19).

## 17. Native editor round trip and diagnostics

- [C] The native editor (Micro/WIN) remains a legitimate editing environment. The current native project is authoritative and represented faithfully.
- [C] On conversion back to LT: warn when faithful output is possible but suspicious; error when it cannot be represented faithfully.
- [C] An array link that is gone → ordinary symbol, "no error, no warning". [U] Conflict with the reserved-name rule when the name stays.
- [C] Name collisions: "Just error". "We should not ... handle it for the user." Collect **all** collisions project-wide and report them together. No auto-rename (`Temps_5_1` rejected), no guided repair.
- [P] Preservation tests per target: save/reopen, insert/delete, copy/paste, export/import, PLC upload; comment length limits.

## 18. Project layer and multi-PLC architecture — [P] unless tagged otherwise (no user acceptance)

- LT narrow = "A textual representation of Ladder Diagram program logic" (contacts, coils, boxes, branches, networks, comments, Grid LT, source locations).
  - Excludes project symbol tables, data pages/blocks, CPU config, settings, native serialization.
  - Analogy: C vs CMake/ELF/linker scripts.
  - Note: `#SymbolTable` locals inside the POU stay (§5.1).
- The larger system needs its own name [U]: "LT Project Model", "PLC Project Model", "PLC Project Framework", "PLC Project IR". Is it a language, a project format, a compiler framework, or an IR?
- Three models:
  - source (`project/ symbols… data… main.lt motor.lt`);
  - semantic IR `Project{Target, GlobalSymbols, Data, POUs{Locals, Networks{Ladder AST}}}`;
  - target model (`Smart200Project`, `Smart200POU`, `Smart200SymbolTable`, `Smart200DataBlock`, `Smart200LADGrid`) → `.smart`.
  - Reverse path is symmetric.
- Generic core + target extensions (no universal AST: it ends up huge or lowest-common-denominator).
- Target profiles, e.g. `S7-200-SMART-v2.8`, `S7-200-SMART-v3` (= G2, §2), `S7-200`, `IEC-LAD`.
  - [C] (2026-11-18) The S7-200 family targets are S7-200 Classic, V2 and G2 (§2). Release-specific instruction lists are sub-variants.
  - A profile defines instructions, signatures, operand/address types, placement, network restrictions, power flow, POU types, symbol rules, extensions.
  - Illustrative `target = s7-200-smart` / `profile = 2.8` / `cpu = ST40`.
  - Restate SMART rules as profile rules: "The S7-200 SMART LT profile requires the first instruction in a Network to be a contact, except for permitted standalone instructions such as NEXT." Replaced 2026-11-15 by the left-rail property of the instruction type (§9.1): `SCR`, `SCRE`, `LBL` and `NEXT` must connect directly to the rail.
- Capability classes `SUPPORTED_NATIVE / SUPPORTED_LOWERED / UNSUPPORTED`; cross-target translation is not always lossless.
- Data pages live outside LT ("DataText" only illustrative). No monolithic `SYMBOL … DATA … NETWORK …`.
- Next step: formalize 6 components before more syntax — LT Core, Ladder AST, instruction/type model, PLC Project IR, Target Profile, Backend.
- [U] Project format (directory vs single file, manifest, symbol/data/POU declaration syntax, imports, versioning); AST schema; extension representation; profile version vs software version vs CPU vs firmware.

### 18.1 POU taxonomy (IEC/Siemens) — [P]/[O]
- [O] S7-200 SBR = procedure: explicitly called, no instance, IN/IN_OUT/OUT/TEMP, multiple outputs, side effects. **SBR ≠ IEC FUNCTION**; SBR ≈ larger-S7 FC (conceptual).
- [O] Conceptual map S7-200 → larger S7: SBR≈FC, FB(G2)≈FB, MAIN≈OB1, INT≈interrupt OB. IEC PROGRAM = task-associated POU (≈ OB context), not SBR, not the whole project.
- [O] IEC FUNCTION: one result (may be a struct), no persistent instance, expression-valued; stateless ≠ pure; VAR_IN_OUT side effects; recursion is a target capability.
- [O] SMART G2 FB instance is a symbolic object: `FB_0` definition; `FB_0_1 : FB_0` in the FB Instance Table, storage DB2; STL `FBCALL FB_0, FB_0_1, ...`. A numeric instance (`FB_0(3)`) does not match. The FB definition implicitly defines the instance layout. Multi-instance = nested instance in the parent's static storage (`Line1.MotorA`).
- [P] Keep three concepts: procedure call, value-producing function (expression), instance-bearing FB call.
  - AST nodes `FunctionDefinition`, `FunctionCall` (an expression: `F(G(X))`, `Array[F(i)]`), `ProcedureCall`, `FunctionBlockCall`.
  - Don't collapse them to `CALL x`. FUNCTION ≠ SBR + return parameter.
- [P] The SMART dialect exposes only SBR semantics ("Otherwise LT starts becoming a higher-level programming language rather than a textual representation of that PLC family's LAD"); generic LT may understand FUNCTION for IEC targets.
- [P] Expression functions use expression syntax `ADD(SQRT(Value), Offset)`, not `@`.
- [U] EN/ENO in text (explicit/implicit; vs data result); parameter classes; purity; return types; recursion validation; lowering FUNCTION to SMART (calling convention, temporaries, reentrancy, debug map); tasks/OB/MAIN/INT representation.

## 19. Versioning and canonical form

- [C] Round-trip policy (2026-11-15):
  - LAD → LT → LAD **must be identical**. "Its main purpose is to make sure conversion to LT never breaks any project file."
  - LT → LAD → LT need not be byte-identical. It must be semantically identical, except for a **closed set** of cases, each with a warning.
    - Known member: compound instructions (§14). "Right now compound commands is the only thing I can think of."
    - [P] Compare at AST level (instructions, operands, order, topology, comments), so formatting differences are excluded without being listed.
    - [O, user] LAD stores the radix: `16#FF` and `255` are different number types in the project file. Radix is therefore part of the AST and round-trips; it is not a member of the closed set.
    - [O, user] General rule: anything the original editor preserves across reloads is saved in the project file (except editor settings).
    - [O, user] The editor (not the compiler) reformats hex literals: stored = hexadecimal number type + data type (DWORD, WORD, BYTE, BOOL) + value; the digit count follows the data type. `16#00ff` → `16#ff`; `16#123` → `16#0123` (user to confirm; case and padding corrected by the confirmed observation below). The user also wrote "`16#01` becomes `16#0`", probably a slip for `16#1` (BOOL). Target-specific.
    - [P] So the AST literal is (radix, value); spelling is derived by the target from the operand type. LAD → LT emits the editor's spelling; the LT formatter leaves literals alone (it has no type information). `16#ff` → LAD → `16#00FF` (WORD) is equal at AST level, so no warning.
    - [O, user, confirmed in the editor 2026-11-15] `16#12a` is committed as `16#012A` as soon as input finishes: upper case, zero-padded. Binary literals: leading zeros are always stripped, whatever the length; `2#0` stays `2#0`.
  - LT comments must survive both directions (§4.3).
  - [C] Later: a Grid LT → LT converter that preserves the optimal representation.
- [C] Layout policy (2026-11-15; the user recalls an earlier discussion, which is not in the archived extracts — only the open question LT-INV "retain original grid geometry or reconstruct canonically?"):
  - Byte-for-byte LAD → LT → LAD integrity is guaranteed **only for optimally formatted LAD**.
  - Non-optimal layout: best effort, with a warning "at best". That needs more logic, so **initially the converter emits an error and refuses**.
  - The user fixes the layout in the original PLC editor first. [O, user-confirmed] Compiling reformats the network to the optimal layout (shortest branches, sometimes reordered box parameters; no logic change), so a downloaded project is effectively always optimally formatted.
  - [O, user] Compiling also generates the intermediate STL (**ISTL**, working name, by analogy with IR), which converts losslessly back to the optimal LAD.
  - [U] Whether editing the LAD after compiling removes the stored ISTL (unverified).
  - [O, user 2026-11-15] "non-optimized LAD is never saved as ISTL, so we might be able to check that to verify if the LAD was optimized." [U] Depends on whether an edit after compiling leaves stale ISTL behind (open item 14).
  - [P] Operational definition of "optimal": g(f(L)) = L cell for cell (f = LAD→LT, g = LT→LAD); checked at import, mismatch = the error above.
  - [P] Risk: g's layout algorithm must reproduce the editor's exactly, or valid compiled projects are refused. Test against the existing (smallish) corpus of real projects.
  - [C] Second version: non-optimal networks fall back to Grid LT (cell-exact, §16) instead of the error.
- [P] Round-trip analysis (assistant, 2026-11-15):
  - After one LT → LAD → LT round trip the text should be stable (a second round trip changes nothing).
  - Compound recognition: §14.
  - Comment directive gaps [U]:
    - position anchor per comment; anchors go stale after native-editor edits;
    - one canonical directive spelling (else LAD → LT → LAD is not lossless); malformed directives preserved verbatim as comment text;
    - network comment length limits unverified;
    - comments outside networks (file header, between networks, symbol table) have no carrier.
  - Scope: LT is lossless per network only; symbol tables, data blocks, system configuration need the project layer (§18).
  - Every distinction in optimally formatted LAD (element order, row placement, network comments) must be representable in LT.

- [C] Alpha/beta evolution, not frozen at 1.0. Conversion scripts must recognize old versions and migrate them. A small **format version marker** [U spelling/location/scope; relation to metadata/expansion versions].
- [P] Canonical formatter: indentation (but [C] the formatter keeps the handwritten indent unit, §4.1), mnemonic case, argument spacing, literal format, branch format, whitespace normalization. A permissive parser vs a canonical formatter. "Semantically identical → identical text" is aspirational.
- [P] One canonical spelling per construct (two equivalent call forms rejected for round-trip stability).

## 20. Consolidated open items (must be decided before an EBNF)

1. ~~Branch syntax family~~ decided: `{ | }` (§6.2). The continuation / terminal-arm rule is closed (§6.0 rules 5, 8–10). Open: the items to verify in §6.0.
2. Comment syntax (full-line `//`? trailing?); comment directive anchors; carrier for comments outside networks (§19).
3. Network declaration/title/delimiter.
4. Indentation: formatter hint directive spelling/location; dedent errors. The unit set is decided (§4.1).
5. Identifier, literal (hex/bin/real/string/char), address grammar; `#` overloading.
6. ~~Edge operands~~ decided: `P()`/`N()`, no operand (§8). Open: immediate contact semantics; `X` namespace.
7. ~~Call syntax~~ decided: `@Name[:Instance]` (§9.4). Open: instance-operand grammar. Directives: `%...;` in native comments is decided; LT source has none (§4.4).
8. Symbol-table/declaration syntax (`Name Type` vs `Name : Type`; STATIC; arrays).
9. Power-flow model: two types and open ENO are decided (§6.0 rules 7–8). Open: the S7-200 type list and its format (§9.2); EN/ENO in text.
10. Grid LT syntax and SPAN edge flags.
11. Project/global-symbol format; LT scope vs project framework; name of the framework.
12. Version marker.
13. Pathological topology test corpus (10–15 cases: seal-in, multiple coils, parallel outputs, nested, series in branch, branch around an instruction, set/reset, timers/counters, multi-depth reconvergence, permissive chains with bypass, alternative sequences). Separate from the real-project corpus (§19).
14. Does editing LAD after compiling remove the stored ISTL (§19)?
15. Typing ergonomics of `{ | }` (user, Zed: "somewhat pleasant", "doesn't feel ideal and smooth"). [P] Editor support, not syntax: group snippet; list-style Enter behaviour via on-type formatting; tree-sitter grammar with indent rules.
- Deferred past the MVP: compound instructions (§14); symbolic array index (§13.1); Grid LT fallback for non-optimal layout (§19).

## 21. History: rejected and superseded ideas (with reasons)

### 21.1 Branch syntax
- Slash delimiters `/ | \` — rejected "for now":
  - `/` looks like the `//` comment; a missing slash can silently change a line's lexical class;
  - `\` is an escape in JSON/strings/regex/Markdown;
  - slashes suggest diagonal wires; nesting gets noisy.
  - Re-raised by the user 2026-11-15 ("looks good but I worry the backslash might be misinterpreted as an escape sequence"). [P] The worry holds wherever LT is quoted, not in `.lt` files: a line-final `\` is a line continuation in Python/C strings and unquoted shell heredocs (silently joins lines), a hard break in Markdown, and needs doubling in JSON (LLM tool calls). Recommendation: stay with `{ }`. [C] Dropped for good: "just use {|}".
- `// | \\` — consumes the `//` comment marker; doubled `\` adds little.
- Square brackets `[ | ]` (curly chat) — `[` resembles `|`; too much "verticality" when nested. (The bracket chat still recommended them; see B-BRACKET.)
- Parentheses `( | )` — clash with call parentheses.
- Angles `< | >` — comparison operators; `>A` reads as an operator; HTML.
- Other branch symbols: `+A` (unary plus/arithmetic), `>A` (flow/compare), `:A` (label/Python block), `-A` (minus), `*A` (multiply/pointer), `/A` (division/comment/negation), `;A` (terminator), `@A` (decorator), `||` (short-circuit), `= => >` (assignment/compare). `|` was judged best.
- Asymmetric split/merge (`+ … =`, `> … <`) — cryptic; discards familiar pairing.
- Delimiter-free `|A |B … E` — unclear whether E is in the last branch; a merge token would only be half a delimiter.
- Unmarked or special first branch (`{A`, bare first arm, `[ A`) — special case; weakens redundancy and error detection; reordering not mechanical.
- Strict `|A` with no whitespace (curly chat; arbitrary whitespace was rejected there as competing with semantic indentation and inviting inconsistent styles) — superseded 2026-11-15: any amount accepted, formatter normalizes to one space; narrowed later the same day: the instruction must start before the next indent stop (§4.1).
- Keyword branches `OR … END` / `BR`/`JOIN`/`MERGE` — branches are not instructions, so no letter keywords (2026-11-15); `END` also collides with the Siemens `END` (conditional end) coil.
- K&R opener `X {` on the predecessor line — "doesn't work and actually makes the code less readable" (2026-11-15); also breaks "braces on their own lines".
- `|` indented relative to the opener — braces must not add indentation.
- Standalone `|` separator with indented contents (in the slash chat) — misread of the grammar.
- `+ D` as the final branch — ambiguous; fails to identify the first post-convergence instruction (timer example).
- Continuation at the same level as the closer / statement-suite (Python block) indentation model — contradicts "indentation = wire".
- "Least non-ambiguous nesting depth" after a merge — retracted by the user ("that's wrong"); replaced by one-level-deeper.
- Implicit siblings without `|` as merging arms — an accidental dedent turns A AND B into A OR B silently. (Siblings as a fork that does not merge are valid, §6.0 rule 2.)
- Individually bracketed arms `BR: [A] [B] MERGE` — unnecessary once the one-root-per-arm rule exists.
- Bridge/graph topology, junction labels — "Ladder is not a graph".
- Earlier `[`/`]` markers in the `|`/`+` chat — bulky, near-empty marker lines.
- Fused `/A |B \C` — misread of the experiment.

### 21.2 Mnemonics
- `XIC`/`XIO` (Allen-Bradley; spec1) — the user confuses them (Examine If Closed = NO). Replaced by `XNO`/`XNC`.
- `=(...)` coil — replaced by `OUT()`.
- `O` as output — collides with STL `O` (OR).
- `INO`/`INC` — break the root+suffix scheme. `XTP`/`XTN` — `T` redundant. `XEP`/`XEN` — `E` ambiguous. `XP`/`XN` → `P`/`N` (LAD labels, as `NOT`; 2026-11-15).
- `RES` — `RST` is shorter. `SET`/`SETI`/`RST`/`RSTI` → `S`/`SI`/`R`/`RI` (LAD labels; naming rule, 2026-11-15).
- spec1 `OTE`, `LDB>`, `LDEQ`, `MOVB` — older vocabulary.

### 21.3 Calls and directives
- Separate `@FB()` / `!SBR()` — not set in stone; replaced by unified `!` + `:Instance`.
- `!` as the call sigil — looks like NOT, and LT has a `NOT` instruction; replaced by `@` (2026-11-15). Entries below keep the `!` they were written with.
- `!Name(...)` with the instance inferred from the symbol table — the instance identity is hidden.
- Instance as argument 0 (`!MyFB(MyInstance, …)`, spec_n `@FB_0(inst,…)`) — an instance is not an ordinary parameter.
- `!MotorControl[Motor1](...)` — `[]` is for indexing.
- `FB MotorControl:Motor1(...)` / `FB … WITH …` — encodes the POU taxonomy at the call site.
- Two equivalent spellings (`!Def:Inst()` and `!Inst()`) — confusion; canonicalization and round-trip instability.
- Numeric FB instance IDs — G2 instances are symbolic.
- `@` as directive prefix — collided with the FB sigil at the time.
- Positional directive counts (`@compound 4`) — go stale on insert/delete.

### 21.4 Compounds and metadata
- `@compound array_get … @end` hand-written region — metadata must be compiler-generated.
- Stable element UUIDs — Siemens has no persistent IDs.
- Absolute positional identity (`network=8 elements=4..7`) — breaks when rungs/networks are inserted.
- Fingerprint + positional hints — displaced by the embedded marker.
- NOP placed serially before the expansion — NOP is terminal.
- Blanket single-row lowering — STL overhead; overflow disables downstream power flow.
- A compound as a runtime entity — it is a reversible macro.
- Sidecar metadata file — fragile, separate.
- Layout preservation for valid LAD (extra indentation; geometry hints in a directive; "lossless modulo layout") — ambiguous or unnecessary; byte-exact for optimal layout only (§19).
- NOP marker row; "never collapse matching LAD without provenance" — replaced by pattern recognition with ambiguity warnings (simpler to implement). NOP stays an option for later.
- JSON in comments — too verbose.
- Universal failure contract (report + suppress + false ENO) — target-defined instead.
- Fixed array base assumption — the base may be configurable.

### 21.5 Data model
- Separate constant vs symbolic index concepts — unnecessary complexity.
- Comma indexing `A[i,j]` — repeated brackets are simpler; no target limit.
- Type aliases — confusing ("Won't that be detrimental, i.e. create confusion?").
- Subrange types (`INT 0..100`) — runtime checks cost overhead; policy undefined.
- Pointers as a "future feature" — they already exist (`&`, `*`).
- Union = overlapping symbols — different mechanisms.
- `Union#Member` — borrowed from IEC typed literals (`TIME#5s`), not union access; `UnionType#Member` not adopted.
- Constants as a special index concept — not adopted (a general constants feature is still open).
- Directive spellings `%A`/`%E`, `%ARR`/`%ELEM` → `%ARR,BASE` / `%ARR,ELEM`. `%STRUCT,TYPE` → `%UDT`.
- Fixed one-letter type codes (B/I/W/DI/DW, X for BOOL) → readable names.
- Auto-rename on collision; guided-repair mode — errors only.
- Every mismatch an error — native-fidelity severity instead.
- "Types must be global" as a necessity — it is a choice.

### 21.6 Architecture
- Every network starts with a contact (universal) — SCR exceptions; now the left-rail property of the instruction type (§9.1).
- `continue=yes/no` flag alone — needs required/optional/forbidden successor.
- `NEXT` as an ordinary terminating coil — it must stand alone.
- Hard-coded universal legality rules — target-defined.
- Every broken geometry in structured LT; every compile-invalid network to grid; a single validity boolean — rejected in favor of three classes plus dimensions.
- Grid: element-only model without spans; edge flags per element only; `COVERED` cells; distributed per-row call data; row-indexed parameters `0: IN=...`.
- Generic "logical group" vocabulary — common terms (POU/network) suffice.
- [P] Monolithic LT project DSL; universal PLC AST; per-vendor parser — advised against, not ruled on by the user.

## 22. Conflicts between existing drafts and later decisions

- `spec1.md` vocabulary (`XIC/XIO/OTE/LDB>/LDEQ/MOVB` and `MOV_B`) contradicts `XNO/XNC/OUT`.
- `spec1.md` §4.1 uses `NOT` as an "else" path. In LT/LAD `NOT` inverts power flow. Its Boolean equations treat `MOVB`/`JMP` as conditions.
- `spec1.md` example: `!ValidatePort` has a sibling successor; calls must not continue power flow (siblings are now defined, §6.0).
- `spec1.md` section order is §1, §6, §2–§5; `spec_n.md` skips §5 and §11.
- `spec_n.md` mixes branch notations: `|`+`END` (§9), `=` (§9.3, §13), `OR`/`END` (§22/§24, now rejected), `|`+`+` (§26).
- `spec_n.md` §15 "invalid indentation" shows the valid one-level form.
- `spec_n.md` §8 indents by 8 columns vs §10 4 columns.
- `spec_n.md` comparison contacts have one operand; edges are `XP()`/`XN()` (decided: `P()`/`N()`, also without operand); `SET/RST` vs the decided `S/R`; `@FB_0(inst,...)` vs the rejected instance-as-argument.
- `spec_n.md` §7 "decimal literals" lists `16#`/`2#`.
- `*` = network header (spec1) vs dereference (spec_n).
- Branch marker spacing: `|  X` (spec1) vs `| X` (`|`/`+` chat) vs `|X` (curly chat). Resolved 2026-11-15: the instruction must start before the next indent stop (§4.1); the formatter writes `| X`, or `|X` when the unit is 2.
- Compound marker: NOP row (compound chat) vs no-code comment suffix (metadata chat). Resolved 2026-11-14: no NOP for now (kept as an option for later); recognize patterns (deferred).
- Repo scope: skeleton README puts tooling in separate repos (e.g. `plctextconv`); an earlier README draft listed "language tooling" in scope but native converters / reverse engineering as separate projects.

## 23. Process

- [C] Keep rejected designs and their reasons separately ("avoid revisiting dead ends").
- [C] One extract per chat; consolidate later; dates are not authoritative.
- [O] "Initially I would expect more documentation work than code."
- [C] Discuss conversationally, generate artifacts, review them in text later (spoken review was ineffective).
- [P] Agent branch → PR → human review → merge to `main`; protect `main`; agents must flag semantic discrepancies, not resolve them silently; spec before implementation; a `design-decisions/` directory.
- [O] Repo: https://github.com/wpyoga/laddertext. Skeleton (zip): `spec/{structure,lexical,networks,instructions,operands,branches,pous,grid-lt,conformance}.md`, `design/decisions.md` (Problem / Alternatives / Decision / Rationale / Consequences), `examples/{basic,branches,calls}`, `tests/{valid,invalid}`.

---

## Appendix A — Reference findings ([O] unless tagged otherwise; assistant-reported, unverified)

### A.1 Siemens instruction-set differences
- Manuals: S7-200 System Manual 08/2008 (A5E00307987-04); S7-200 SMART System Manual V2.8 (08/2023); S7-200 SMART G2 System Manual V3.2 (03/2026).
- S7-200 → SMART V2.8, absent: `NETR`, `NETW` (PPI), `LED`, IEC `TP`, IEC `CTU/CTD/CTUD`, IEC `TON/TOF`. SIMATIC `TON/TOF/CTU/CTD/CTUD` remain. Same mnemonic ≠ same instruction.
- SMART V2.8 → G2 V3.2: "I cannot find any" removals (non-exhaustive).
- G2 additions: `IECTON IECTOF IECTONR CTUDINT CTDDINT CTUDDINT`, generic `MOVE`, new edge triggers.
- STL arithmetic forms: V2.8 `+I IN1, OUT` vs G2 `+I IN1, IN2, OUT` (cf. spec_n `ADD_DI` vs `ADD_DI_V2`).
- Micro/WIN SMART V3.1/V3.2 migrates V2.8 projects to G2.
- Portability needs more than a mnemonic match: operand count/types, SIMATIC vs IEC forms, address ranges, SM/hardware, firmware.
- Wizards and libraries (USS, Modbus, PID autotune, …) were not compared.

### A.2 Siemens project internals (reported from earlier work)
- Blocks compile to STL; compiled STL uses offsets/literals, not symbol names.
- Invalid LAD is kept as the editor representation without compiled data.
- SMART V3 (here = G2, §2) project = encrypted ZIP containing XML/binary: `MAIN.poubin`, `SBR_0.poubin`, `INT_0.poubin`, `FB_0.poubin`; symbols/UDTs/allocator stored separately.
- `.poubin` compiled streams are nearly identical across SMART V1/V2/V3 (software versions; V1 and V2 = the V2 target, V3.x = G2, §2) and Micro/WIN v4 SP9.
- Adding instructions grew the STL stream by ~100 B and the executable by ~11 B.

### A.3 Network-comment carriers by vendor (documentation survey, nothing validated)
- Siemens: network comments.
- Rockwell: rung comments (SLC/MicroLogix, Logix, Micro800).
- Mitsubishi: GX Works2/3 line statements.
- Omron: CX/Sysmac rung comments.
- Schneider: M221 rung comment; M340/M580 Control Expert text objects only.
- Beckhoff TwinCAT, CODESYS: network title/comment/label.
- Delta ISPSoft: network comments.
- LS: rung comments.
- KEYENCE: rung comments.
- Panasonic: FPWIN Pro network header.
- Inovance: H5U/Easy AutoShop network note; AM600 = CODESYS.
- Compatibility list [C]: Siemens, Rockwell, Mitsubishi, Omron, Schneider, Beckhoff, CODESYS, Delta, LS, KEYENCE, Panasonic, Inovance.
- [O] Bounds faults differ: a TwinCAT handler may correct the index; S7-300/400 stops without OB121.
- [O] Rockwell hierarchy: Controller > Task > Program > Routine > Rung (rung ≈ network).

## Appendix B — Reference example (historical, `|`/`+` syntax; unverified)

```lt
XNO(Always_On)
    LTD(#TimeBase,2147470000)
        GED(#TimeBase,0)
            ADD_DI(#TimeDelta,#TimeBase,#tmpDW)
    | GED(#TimeBase,2147470000)
    | LTD(#Timebase,0)
    +   WAND_DW(16#FFFF,#TimeBase,#DW_L)
        SHR_DW(#TimeBase,16,#DW_H)
        ADD_DI(#TimeDelta,#DW_L,#DW_L)
        GED(#DW_L,65536)
            SUB_DI(#DW_L,65536,#DW_L)
            ADD_DI(1,#DW_H,#DW_H)
        SHL_DW(#DW_H,16,#tmpDW)
        WOR_DW(#DW_L,#tmpDW,#tmpDW)
    MOV_DW(#tmpDW,#TimeBase)
    ADD_DI(#TimerTbl,Offset_TimeBase,*#tmpPtr)
        MOV_DW(#TimeBase,*#tmpPtr)
```
- `+   WAND_DW` is the first post-convergence instruction.
- `#Timebase` (case) is a possible typo, preserved.
- `ADD_DI(...,*#tmpPtr)` corresponds to STL `MOVD` + `+D` (a compound/lowering question).
- Corresponding STL: `LD Always_On / LPS / AD< / AD>= / MOVD / +D / LRD / LDD>= / OD< / ALD / LPS / MOVD 16#FFFF / ANDD / MOVD / SRD / +D / AD>= / -D / +D / LPP / MOVD / SLD / ORD / LPP / MOVD #tmpDW,#TimeBase / MOVD #TimerTbl,*#tmpPtr / AENO / +D Offset_TimeBase,*#tmpPtr / AENO / MOVD #TimeBase,*#tmpPtr`.

## Appendix C — Source map

| Topic | Source file(s) |
|---|---|
| Curly branches | `laddertext_branch_structure_conversation_archive.md`, `LadderText_branch_syntax_conversation_extract.md`, `laddertext_branch_delimiter_alternatives_archival.md` |
| Pipe/plus branches, comments | `laddertext-branch-convergence-discussion.md` |
| Square-bracket branches, error detection | `laddertext-branch-syntax-indentation-archival-extract.md` |
| Draft spec, `OUT()`, `OR`/`END` | `laddertext_conversation_archival_extraction.md`, `spec_n.md` |
| Mnemonics | `laddertext_contact_coil_mnemonics_conversation_extract.md` |
| Placement, type model, AST | `laddertext_target_types_ast_archival_extract.md` |
| Invalid LAD / Grid LT | `laddertext_invalid_lad_archival_extract.md`, `laddertext_grid_format_conversation_extract.md` |
| Compounds | `LadderText_compound_instructions_reversible_lowering.md`, `LadderText_metadata_compounds_arrays_structs_UDT_conversation_archive.md` |
| Data model | `LadderText_arrays_structures_pointers_unions_archival_extract.md`, `LadderText_metadata_compounds_arrays_structs_UDT_conversation_archive.md` |
| Calls, directives, POU taxonomy | `LadderText_compiler_directives_and_POU_calls_archival_extract.md`, `LadderText_IEC_FUNCTION_POU_Modeling_Conversation_Extract.md` |
| Symbols | `laddertext_global_symbols_project_context_archival.md` |
| Project layer | `laddertext_project_layer_multi_plc_architecture_extract.md` |
| Instruction compatibility | `laddertext_plc_instruction_compatibility_conversation_extract.md` |
| Workflow | `laddertext_repository_workflow_archival_extract.md` |
| Earliest drafts | `spec1.md`, `spec_n.md` |

## Appendix D — Branch syntax: typo analysis and prior art (2026-11-15, [P] assistant analysis)

### D.1 Variants compared
Letters = contacts. Target logic: `X·(A + B·C + D)·Y`.
```text
P (pipe-only)        C (curly + |)        C0 (curly, no |)
X                    X                    X
    | A                  {                    {
    | B                  | A                  A
        C                | B                  B
    | D                      C                      C
    +                    | D                  D
        OUT(Y)           }                    }
                             OUT(Y)               OUT(Y)
```
- P1 = pipe-only with `|` allowed at the parent's own level (no indent under the parent).

### D.2 Single-typo outcomes
| # | Typo | P / P1 | C | C0 |
|---|------|--------|---|----|
| 1 | first `\|` deleted | P: `A` becomes a parallel output of X; result `X·(B·C+D)·Y`. Caught only if the target rejects a contact with no output. P1: `A` becomes the parent: `A·(B+C)` instead of `A+B+C`. **Silent** | error | n/a |
| 2 | middle `\|` deleted | error (`\|` or `+` expected) | error | n/a |
| 3 | closer deleted | error (group never closed) | error | error |
| 4 | opener deleted | n/a | error (`\|` outside a group) | error |
| 5 | `C` dedented to the arm column | error | error | **silent**: `A+B+C+D` |
| 6 | `D` over-indented under `B` | error (inner group without `+`) | error (`\|` without `{`) | **silent?** `D` becomes a parallel output inside arm B (undefined when written; now a target-pass error for contacts, §6.0 rule 10) |
| 7 | continuation dedented to the closer level | error (no continuation) | error | error |
| 8 | closer of the first of two sibling groups deleted (see D.3) | **silent** if outputs inside arms are allowed | error (`{` inside a group at the arm column) | error |

### D.3 Case 8 (exposed by the fan-out decision)
```text
X                     X
    | A                   {
    | B                   | A
    +   <- deleted        | B
        OUT(Y)            }   <- deleted
    | C                       OUT(Y)
    | D                   {   <- error: only | or } allowed here
    +                     | C
        OUT(Z)            | D
                          }
                              OUT(Z)
```
- Intended: `Y = X·(A+B)`, `Z = X·(C+D)`.
- P parses: one group, arms `A`, `B·OUT(Y)`, `C`, `D`; `Z = X·(A+B+C+D)`, `Y = X·B`.

### D.4 Conclusions
- The difference between P and C is **only the opener**; both need an explicit closer, because indentation already means series, so a dedent cannot close a group (unlike Python/YAML).
- `{}` catches group-boundary errors (cases 1, 8); `|` catches indentation errors (cases 5, 6). C0 is valid but loses the latter, so `|` on every arm stays useful even with braces.
- Cost: C costs 2 lines per group vs P with an inline `+   X` (seal-in: 6 lines vs 4).
- Correction (2026-11-15): on S7-200 the target rules catch most of P's silent cases, at validation instead of parsing.
  - Case 1: the orphaned arm ends in a contact → "contact cannot end a row" (§9.1; now §6.0 rule 8).
  - Case 8 as drawn: `OUT` inside an arm is followed by the merge → "coil must be terminal".
  - Still silent: an arm ending in a box with ENO (e.g. `MOV_W`), which is valid both as a parallel output and inside an arm.
  - A parser-only tool (formatter, linter without the target catalog) catches none of these; with C they are syntax errors.

### D.5 Prior art (not necessarily PLC)
| Language / format | Branch scheme | Lesson for LT |
|---|---|---|
| Python | `:` opener + indent; dedent closes | Redundant opener catches a missing block; dedent-close is unavailable to LT |
| YAML block sequence | parent `key:` opens; every item `- `; dedent closes | Marker on every item; the parent line acts as the opener |
| Haskell guards, ML `match` | every alternative `\|`, no opener/closer | Works only because layout closes the construct |
| Erlang | `;` between clauses, `.`/`end` closer | Separators (not per-item markers) are a classic typo source |
| Shell `case` | `case…in`, `pat)`, `;;`, `esac` | Full redundancy is robust but noisy |
| Lisp / S-expressions | `(or a (and b c) d)` | Fully delimited; closer pile-up `)))` |
| Parinfer (Lisp editors) | parens and indentation kept consistent | Two redundant encodings cross-checked = what C does |
| CommonMark lists | marker + indent; lazy continuation | Whitespace-only nesting needed a huge spec to stop parsers disagreeing |
| PlantUML activity | `split` / `split again` / `end split`; `fork`… | Same open/next/close shape as C, in words |
| JS/Go trailing commas | per-item terminator | Same marker on every arm → add/remove/reorder touches only that arm's lines |
| gofmt / Black | permissive input, one canonical output | Matched the first marker-spacing decision; the later rule is stricter (§4.1) |
| Rockwell RLL text (D.7) | `BST … NXB … BND`; L5X `[ , ]` | Industrial existence proof: open/next/close maps losslessly to LAD |
| S7-200 STL | `LD`/`O`/`OLD`/`ALD` stack ops | Every block start explicit (postfix); the convergence is an explicit op |
| tree(1) `├──`/`└──` | last item marked differently | = the rejected "`+ D` as final branch" |

### D.6 Further option [P]
- **P + strict rules**: forbid outputs inside arms; make a contact leaf a syntax error. Closes cases 1 and 8 for contacts only.

### D.7 L5X rung text [O, from memory, unverified]
```xml
<Rung Number="0" Type="N">
  <Comment><![CDATA[Motor seal-in]]></Comment>
  <Text><![CDATA[XIO(Stop)[XIC(Start) ,XIC(Motor) ]OTE(Motor);]]></Text>
</Rung>
```
- Series = juxtaposition; `[` opens a branch group, `,` separates arms, `]` closes; `;` ends the rung.
- `X·(A + B·C + D)·Y`: `XIC(X)[XIC(A) ,XIC(B)XIC(C) ,XIC(D) ]OTE(Y);`
- Parallel outputs use the same brackets: `XIC(A)[OTE(Y) ,TON(T1,?,?) ];`
- Older ASCII form: `BST XIC A NXB XIC B BND OTE Y`.
- Opener + closer + separator, no per-arm marker; one-line expression, so no evidence about indentation typos.
