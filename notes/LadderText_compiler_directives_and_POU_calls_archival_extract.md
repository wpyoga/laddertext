# LadderText — Compiler Directives, POU Calls, Instances, and IEC/Siemens POU Concepts

## 1. Conversation Overview

This archival extraction covers the LadderText-related technical discussion available in this conversation. The discussion began with **compiler directives** as a mechanism for preserving information that native LAD cannot represent directly, then moved into syntax allocation because `@` and `!` had previously been considered for FB and SBR calls. From there, the conversation developed a more general call syntax, discussed FB instance identifiers and multi-instances, and compared Siemens S7-200/S7-200 SMART G2 concepts (`SBR`, `FB`, `MAIN`, interrupt routines) with IEC 61131-3 and larger Siemens S7 concepts (`FUNCTION`, `FUNCTION_BLOCK`, `PROGRAM`, `FC`, `OB`).

A major design clarification from the user was that LadderText should have **unified syntax**, but is **not primarily intended to be a portable LAD representation across PLC families**. Its main audience is programmers working with one PLC family. Cross-family conceptual parallels should remain recognizable, but LadderText does not need to hide legitimate target-family implementation details or reduce all PLC families to a common abstract machine.

The principal syntax candidate emerging from the discussion is:

```text
!Name(...)
!Name:Instance(...)
```

with the first form representing a call without an explicit instance and the second representing a call with an explicit instance. The syntax intentionally does not encode `SBR`, `FC`, `FB`, or another vendor-specific POU category directly. The PLC-family definition would determine which callable kinds permit or require an instance.

This candidate was positively characterized by the user as a **“strong candidate”**, but was not explicitly frozen as a final project-wide decision.

The conversation also established or refined the following conceptual distinctions:

- compiler directives are metadata/compiler/round-trip constructs rather than normal ladder instructions;
- FB instance identity is distinct from the FB definition;
- an S7-200 SMART G2 FB instance ID is a symbolic instance object, not merely a numeric invocation ID;
- Siemens multi-instances are essentially nested FB instances stored within a parent FB instance's persistent/static storage;
- S7-200 `SBR` is not equivalent to IEC `FUNCTION`;
- S7-200 `SBR` is much closer conceptually to a larger-S7 `FC`;
- IEC `PROGRAM` is a POU, not the entire PLC project/application, and is more comparable to a runtime entry-point/program unit associated with task execution than to an SBR;
- IEC `FUNCTION`, `FUNCTION_BLOCK`, Siemens `SBR`/`FC`, and `PROGRAM`/`OB` should not be silently collapsed into exact equivalences.

### Coverage limitation

This extraction represents the complete conversation content accessible in the current context. The conversation itself explicitly referred to earlier LadderText discussions and tentative syntax from those discussions. Those earlier conversations were **not imported as evidence** here. Where the current discussion depends on or refers to earlier decisions, that dependency is recorded in Section 8 rather than filled in from external project memory.

---

## 2. Confirmed Decisions

### LT-CD-001 — LadderText syntax should be unified without requiring cross-family source portability

**Classification:** Confirmed

**Subject:** Scope of LadderText portability and target-family abstraction

**User clarification:**

> “LT syntax should be unified, but it is not meant to be a portable LAD representation across PLC families. It can be, but its main audience is single-PLC-family programmers. If a programmer is proficient with multiple PLC families, they will (and should) recognize the parallels immediately.”

**Technical details:**

LadderText should provide a coherent/common syntax framework across PLC families, but this does not imply that a LadderText source file for one PLC family must compile unchanged for another PLC family.

The target-family definition may legitimately expose or validate concepts specific to that PLC family. The language should not be forced into a least-common-denominator representation merely to hide differences between PLC programming models.

A useful architectural distinction developed in the discussion was:

```text
                LadderText
                    │
       common syntactic conventions
                    │
       ┌────────────┼────────────┐
       ↓            ↓            ↓
 S7-200 SMART    S7-1500      CODESYS
 definition      definition    definition
       │            │            │
       ↓            ↓            ↓
 instructions     POUs          IEC model
 rules            types         etc.
 addressing       calls
 etc.
```

The language framework may be common while the PLC-family definition determines which constructs exist, which are valid, and their target-specific semantics.

**Reasoning:**

- Hiding every implementation difference would require an excessively abstract universal PLC model.
- Programmers proficient in multiple PLC families should be able to recognize analogous concepts even if the native implementations differ.
- Some implementation detail leakage is acceptable when it improves readability for the primary single-family audience.

**Relationship to other findings:** Supports the `!Name(...)` / `!Name:Instance(...)` proposal without requiring that all targets implement calls identically.

---

### LT-CD-002 — Do not assume SBR and FB names cannot collide merely because a particular target may prohibit it

**Classification:** Confirmed design direction

**Subject:** Namespace assumptions in LadderText call syntax

The user explicitly raised:

> “Maybe we should not assume that SBR and FB can't have the same name.”

The discussion accepted this as a sound language-design constraint: LadderText grammar should not depend on a target-specific namespace restriction such as S7-200 SMART G2 potentially requiring SBR and FB definitions to have distinct names.

A target that prohibits a particular name collision can reject it during target validation. The syntax itself should remain capable of distinguishing call forms without requiring the names to be globally unique across all callable categories.

**Relevant example:**

```text
!Motor(...)
!Motor:Motor1(...)
```

The presence or absence of an instance expression distinguishes the call structure even if both callable definitions are named `Motor` on a hypothetical target that permits that collision.

**Unresolved dependency:** The actual S7-200 SMART G2 namespace rule was not conclusively verified in this conversation.

---

## 3. Proposals and Alternatives

### LT-PR-001 — Compiler directives as an escape hatch for information not faithfully representable in native LAD

**Classification:** Proposed

**Subject:** Purpose and scope of compiler directives

The initial proposal was that directives should cover more than source comments. They can preserve or communicate information that cannot be represented faithfully in native LAD.

Proposed directive use categories were:

1. **Round-trip metadata** — comments, annotations, labels, formatting intentions, or source information that does not affect PLC runtime behavior.
2. **Virtual/compound instruction provenance** — recording that several generated target elements originated from one higher-level LT construct.
3. **Semantic annotations required for reversibility** — preserving distinctions between LT constructs that lower to indistinguishable target LAD.
4. **Target-independent intent** — information useful for retargeting that the current target representation loses, although the discussion cautioned that genuine semantic data-model information should normally belong in the AST/project model rather than directives.
5. **Target-specific preservation** — retaining unsupported or unknown vendor/project attributes for lossless round-tripping.
6. **Diagnostics/compiler control** — possible warning suppression, target/compiler controls, etc., but only when a concrete need exists.

A proposed design principle was:

> A directive should describe the LT representation or its mapping to/from the target. It should not normally describe PLC runtime behavior.

If a directive changes runtime meaning, that is evidence the construct may deserve to be a real LadderText language feature rather than metadata.

**Examples discussed:**

```text
@comment "Pump must be running before opening valve"
XNO(PumpRun)
    OUT(Valve)
```

and conceptual provenance metadata such as:

```text
@virtual begin array_access id=17
...
@virtual end id=17
```

The exact syntax above was not accepted and later collided with call-syntax considerations.

---

### LT-PR-002 — Separate ordinary source comments from compiler directives

**Classification:** Proposed

**Subject:** Human comments versus compiler metadata

The discussion proposed that comments should remain ordinary source syntax rather than forcing every human comment into a directive form.

Preferred conceptual separation:

```text
// Pump permissive
XNO(PumpRun)
    OUT(Valve)
```

versus compiler metadata.

The proposed categories were:

| Construct | Example | Meaning |
|---|---|---|
| LT syntax | `XNO(M0.0)` | Program semantics |
| Comment | `// explanation` | Human source annotation |
| Directive | directive syntax | Compiler/round-trip metadata |

Internally, a compiler may encode comments through metadata when converting to a target format, but that implementation mechanism should not force users to write comments as directives.

---

### LT-PR-003 — Directives should attach semantically to objects rather than depend on fragile positional counts

**Classification:** Proposed

**Subject:** Directive attachment model

The discussion argued against designs such as:

```text
@compound 4
XNO(...)
    MOV(...)
    ADD(...)
    MOV(...)
```

where `4` means that some number of following target elements belong to a generated construct. Such positional metadata becomes stale when elements are inserted or rearranged.

Instead, directives/provenance should conceptually attach to AST nodes or structural objects such as:

- file;
- POU;
- network;
- branch;
- instruction;
- symbol/declaration.

The serialized target representation may be positional if the vendor format requires it, but the LadderText data model should not define the metadata relationship positionally.

---

### LT-PR-004 — Namespace target-specific directives

**Classification:** Proposed

**Subject:** Vendor metadata preservation

Potential namespaces were suggested conceptually:

```text
@lt...
@siemens...
@ab...
@codesys...
```

The purpose would be to distinguish LadderText/compiler metadata from opaque or target-specific preservation data.

The `@` prefix itself was later reconsidered because it had previously been contemplated for FB calls. No final directive sigil was selected in this conversation.

---

### LT-PR-005 — Unified call syntax using `!` and optional `:Instance`

**Classification:** Proposed; strong candidate acknowledged by user

**Subject:** Calls to non-instanced and instanced callable program units

The strongest call syntax candidate developed in the conversation was:

```text
!Name(...)
!Name:Instance(...)
```

More abstractly:

```text
!<callable>(...)
!<callable>:<instance>(...)
```

The syntax itself does **not** say `SBR`, `FC`, `FB`, etc. The target-family definition determines which POU/callable category is represented and whether an instance is permitted or required.

For S7-200 SMART G2, the intended mapping discussed was approximately:

```text
SBR    → !Name(...)
FB     → !Name:Instance(...)
```

For a larger Siemens S7 target, a similar conceptual mapping could be:

```text
FC     → !Name(...)
FB     → !Name:Instance(...)
```

without claiming exact semantic equivalence between SBR and FC.

**Readability rationale:**

```text
!MotorControl:Motor1(...)
 │     │          │
 │     │          └ instance
 │     └ callable definition
 └ call
```

This keeps the executed definition visible at the call site while also making the instance explicit.

The user responded:

> “Your latest syntax proposal seems like a strong candidate.”

This is positive support, but not an explicit final freeze.

---

### LT-PR-006 — The portion after `:` should potentially be an instance expression, not only a bare identifier

**Classification:** Proposed

**Subject:** Nested/multi-instance support

To support nested instances and potentially arrays of instances, the discussion proposed allowing the instance operand to be an expression such as:

```text
!MotorControl:Line1.InfeedMotor(...)
```

and potentially:

```text
!MotorControl:Lines[i].InfeedMotor(...)
```

This would let the same call grammar represent:

- S7-200 SMART G2 global FB instances;
- larger-S7 single instances;
- larger-S7 multi-instances/nested instances;
- arrays of instances where supported;
- analogous mechanisms on other PLC families.

The target-family validator would determine which instance-expression forms are actually legal.

---

### LT-PR-007 — Keep definition first in instantiated call syntax

**Classification:** Proposed

**Subject:** Ordering of callable definition and instance

Two forms were considered:

```text
!MotorControl:Motor1(...)
```

and:

```text
!Motor1:MotorControl(...)
```

The discussion preferred **definition first** because it makes the executed code immediately visible without requiring lookup of the instance's declared type.

Comparison:

```text
Motor1 : MotorControl
```

answers “what type is `Motor1`?”, whereas:

```text
!MotorControl:Motor1(...)
```

answers “what am I executing, and with which instance?”

The reversal relative to declaration syntax was noted as potentially surprising and worth testing against larger LT examples before freezing.

---

### LT-PR-008 — `!` should be structural call syntax rather than permanently defined as “SBR”

**Classification:** Proposed

**Subject:** Meaning of the call sigil

The conversation moved away from defining:

```text
! = SBR
```

Instead, a more general structural interpretation was proposed:

```text
!Callable(...)
!Callable:Instance(...)
```

The PLC-family definition would assign actual POU semantics.

An intermediate formulation suggested that `!` denote a “program-unit call that occupies a ladder element,” leaving expression functions to ordinary expression syntax. Later, after the user clarified LadderText's portability goals, the preferred framing became even less universal: grammar defines the call notation; the family definition determines what callable kinds use it.

---

### LT-PR-009 — Expression functions should not automatically be forced into ladder-call `!` syntax

**Classification:** Proposed

**Subject:** IEC-style functions in expressions

Because IEC functions may naturally appear as value-producing expressions, the discussion proposed that they may use expression syntax rather than the ladder-element call sigil.

Example:

```text
ADD(SQRT(Value), Offset)
```

This differs structurally from a procedure-like ladder call:

```text
!Initialize(...)
```

No final LadderText FUNCTION syntax was decided.

---

### LT-PR-010 — Compiler directives should use syntax visually distinct from executable calls

**Classification:** Proposed requirement; exact sigil unresolved

**Subject:** Lexical separation of metadata and executable calls

The user explicitly required distinguishability between compiler directives and FB/SBR calls.

The discussion considered `@` attractive for directives because it visually resembles annotations/metadata, but no final assignment was made after recognizing that `@` had previously been contemplated for FB calls.

Other directive-prefix candidates discussed included:

```text
#compound ...
.compound ...
$compound ...
#pragma ...
```

with concerns including:

- `#` may be needed elsewhere and can have platform/local-variable associations;
- `.` looks assembler-like;
- `%` strongly suggests IEC/platform addresses;
- `$` often implies substitution/variables;
- `:` looks label-like;
- `#pragma` is explicit but C-like and verbose.

The discussion concluded that an operator/sigil inventory should be considered before permanently consuming punctuation.

---

## 4. Rejected and Superseded Designs

### LT-RS-001 — `@` as the recommended directive prefix was superseded after recognizing its prior FB-call use

**Classification:** Superseded

**Subject:** Directive sigil

The initial recommendation was to use:

```text
@comment ...
@compound ...
@preserve ...
@siemens ...
```

The user then pointed out that `@` was already being considered for FB calls, paired with `!` for SBR calls:

```text
@FB()
!SBR()
```

The assistant explicitly acknowledged that the original recommendation had overlooked that collision.

The directive prefix therefore remained unresolved rather than being finalized as `@`.

---

### LT-RS-002 — Separate `@FB()` and `!SBR()` call sigils were displaced by a unified call syntax

**Classification:** Superseded; not originally set in stone

**Subject:** Different sigils for FB and SBR calls

Earlier tentative syntax from another discussion was referenced as:

```text
@FB()
!SBR()
```

The user clarified:

> “@FB() and !SBR() is not set in stone. But we need something distinguishable from compiler directives.”

The conversation then moved toward a single call sigil with an explicit instance relationship:

```text
!Name(...)
!Name:Instance(...)
```

This avoids dedicating separate punctuation to SBR and FB and avoids encoding Siemens-specific POU names directly in core call syntax.

---

### LT-RS-003 — Using `!Name(...)` for both SBR and FB with instance inferred solely from symbol type was superseded

**Classification:** Superseded

**Subject:** Instance inference at call site

An intermediate proposal suggested:

```text
!Initialize(...)
!MotorControl(...)
```

with the compiler resolving whether the target name denotes an SBR or FB from the project symbol table.

This was weakened by the fact that an FB call has an explicit instance identity and by the desire not to rely on target-specific namespace assumptions. It was replaced by the stronger candidate:

```text
!MotorControl:Motor1(...)
```

which makes the instance relationship visible and readable.

---

### LT-RS-004 — Treating the instance as ordinary argument zero was rejected as semantically misleading

**Classification:** Rejected

**Subject:** FB call syntax

A possible syntax was considered:

```text
!MyFB(MyInstance, ...)
```

The discussion rejected this direction because the FB instance is not an ordinary call parameter. It has a distinct semantic role as the persistent state object used by the FB execution.

This motivated punctuation separating the definition and instance:

```text
!MyFB:MyInstance(...)
```

---

### LT-RS-005 — `!MyFB[MyInstance](...)` was rejected because `[]` is already needed for indexing

**Classification:** Rejected

**Subject:** Instance delimiter

The form:

```text
!MotorControl[Motor1](...)
```

was considered readable because it visually separates the instance from actual call parameters. It was rejected because square brackets already have a natural and important LadderText role for array indexing:

```text
Array[Index]
```

Overloading `[]` for FB instances would create unnecessary ambiguity and reduce consistency.

---

### LT-RS-006 — Explicit `FB` call keyword was displaced by the unified punctuation form

**Classification:** Superseded

**Subject:** FB call notation

Several explicit forms were considered:

```text
FB MotorControl:Motor1(...)
```

and more verbose alternatives such as:

```text
FB MotorControl WITH Motor1 (...)
```

The explicit `FB` keyword was attractive for readability and avoided consuming another sigil, but it encoded a particular POU taxonomy into the call site. The later `!Name:Instance(...)` proposal was preferred because the presence of an instance already expresses the relevant structural distinction while leaving target-family semantics to the family definition.

---

### LT-RS-007 — Two equivalent canonical syntaxes for FB calls were rejected

**Classification:** Rejected

**Subject:** Definition-oriented versus instance-oriented call forms

Because IEC-oriented systems may conceptually call an instance directly, the discussion considered whether LadderText should allow both:

```text
!MotorControl:Motor1(...)
```

and:

```text
!Motor1(...)
```

for the same FB execution.

This was rejected because two equivalent spellings would:

- create reader confusion;
- complicate canonicalization;
- create round-trip instability (`LT A → LAD → LT B`);
- require the compiler to choose one spelling on regeneration anyway.

The discussion favored one global/canonical syntax.

---

### LT-RS-008 — Equating S7-200 SBR with IEC FUNCTION was corrected

**Classification:** Rejected/corrected interpretation

**Subject:** POU taxonomy

The conversation explicitly corrected the idea that an S7-200 SBR is equivalent to IEC `FUNCTION`.

An SBR is procedure/subroutine-like: it is explicitly called, can execute arbitrary program logic, and can communicate through multiple `OUT`/`IN_OUT` parameters. IEC `FUNCTION` is a non-instanced function POU with a function result and no persistent per-instance state.

The later discussion concluded that S7-200 `SBR` is **much closer conceptually to a larger-S7 `FC`** than to an IEC `FUNCTION`.

---

### LT-RS-009 — Equating Siemens FC directly with IEC FUNCTION was also qualified/corrected

**Classification:** Superseded interpretation

**Subject:** Siemens/IEC terminology

The discussion noted that although `FC` means “Function,” Siemens FCs can be used procedurally, have multiple outputs and `IN_OUT`s, and need not be thought of solely as pure/value-returning functions.

Therefore:

```text
IEC FUNCTION ≈ Siemens FC
```

is too loose as a universal equivalence.

For the Siemens lineage specifically, the stronger conceptual parallel discussed was:

```text
S7-200 SBR ≈ larger-S7 FC
```

while still preserving differences in architecture and calling/data semantics.

---

## 5. Technical Findings and Implementation Details

### LT-TF-001 — S7-200 SMART G2 FB instance ID is a symbolic instance object, not merely a numeric ID

**Classification:** Observed; based on manual example discussed in conversation

**Subject:** FB instance identity

The discussion cited a SMART G2 example with an FB definition such as:

```text
FB_0
```

and instances:

```text
FB_0_1 : FB_0
FB_0_2 : FB_0
FB_0_3 : FB_0
```

The FB Instance Table was described as showing an instance such as `FB_0_1` with data type `FB_0`, storage in DB2, and expandable instance members.

Generated call form discussed:

```text
FBCALL FB_0, FB_0_1, ...
```

Thus:

```text
FB_0       FB definition/type/code
FB_0_1     instance of FB_0
```

The instance has allocated storage, but its source-level identity is symbolic rather than a bare numeric invocation number.

**Consequence for LT:** A syntax such as `FB_0(3)` where `3` means “instance number 3” does not correspond to the documented model discussed here.

---

### LT-TF-002 — FB definition implicitly determines the layout/type of its instance state

**Classification:** Observed/conceptual finding

**Subject:** FB instance data type

The conversation distinguished an FB instance from an ordinary user-declared UDT. Conceptually, an FB defines a state layout similar to an implicit instance type:

```text
FB_0_Instance {
    // persistent members associated with FB_0
}
```

but the target may expose the instance's data type directly as the FB name (`FB_0`) rather than as a separately declared UDT.

Preferred wording from the discussion:

> An FB definition implicitly defines the data layout/type of its instances.

Therefore it would be imprecise to state that an FB instance is simply “an instance of the instance UDT” unless the target actually models such a UDT explicitly.

---

### LT-TF-003 — Siemens multi-instance is essentially a nested FB instance in parent FB persistent/static storage

**Classification:** Observed/conceptual finding

**Subject:** Multi-instance semantics

A multi-instance was explained using:

```text
FB Conveyor
    MotorA : Motor
    MotorB : Motor
```

with an outer instance:

```text
Line1 : Conveyor
```

Conceptual storage:

```text
Line1
├── Conveyor state
├── MotorA : Motor
│   └── Motor state
└── MotorB : Motor
    └── Motor state
```

Thus `Line1.MotorA` is a nested instance of `Motor`.

The term **multi-instance** is Siemens terminology emphasizing that one parent instance DB/storage object contains the state of multiple FB instances. For target-independent reasoning, **nested instance** was considered clearer.

---

### LT-TF-004 — S7-200 SBR is procedure/subroutine-like, not IEC FUNCTION-like

**Classification:** Observed/conceptual finding

**Subject:** SBR semantics

The conversation characterized an SBR as a procedure/subroutine:

```text
caller
   │
   ├── CALL SBR
   │       │
   │       ├── execute arbitrary program logic
   │       │
   │       └── return
   │
   └── continue
```

Key characteristics discussed:

- explicitly called;
- no FB-style persistent instance required;
- procedure-like control-flow operation;
- can have `IN`, `IN_OUT`, `OUT`, and `TEMP` locals/parameters on S7-200 SMART;
- can communicate multiple outputs and side effects;
- does not need to be understood as a value-producing expression.

---

### LT-TF-005 — S7-200 SBR is much closer conceptually to larger-S7 FC

**Classification:** Observed/conceptual finding

**Subject:** Siemens family parallel

The final comparison in the conversation was:

```text
S7-200                         Larger S7
──────────────────────────────────────────
SBR        ≈                  FC
FB (G2)    ≈                  FB
MAIN       ≈                  OB1
INT        ≈                  interrupt OB
```

This was explicitly described as a conceptual mapping, not an exact identity.

Shared SBR/FC characteristics discussed:

| Property | S7-200 SBR | S7 FC |
|---|---|---|
| Explicitly called | Yes | Yes |
| Instance required | No | No |
| Persistent instance data | No | No |
| Inputs | Yes | Yes |
| Outputs | Yes | Yes |
| IN_OUT | Yes | Yes |
| Temporary locals | Yes | Yes |
| Substantial program logic | Yes | Yes |
| Reusable from multiple callers | Yes | Yes |

The conversation additionally noted that larger-S7 FCs may support function-style return behavior depending on platform/language, while they can also be used procedurally.

---

### LT-TF-006 — IEC FUNCTION, FUNCTION_BLOCK, and PROGRAM are distinct POU concepts

**Classification:** Observed/conceptual finding

**Subject:** IEC POU taxonomy

The conversation identified the principal IEC POU concepts as:

```text
PROGRAM
FUNCTION_BLOCK
FUNCTION
```

A useful conceptual table developed was:

| Concept | Instance | Primary result/role |
|---|---|---|
| Procedure/subroutine | No | control/output effects |
| Function | No | function result/value computation |
| Function block | Yes | persistent instance state + outputs |
| Program | persistent program unit / runtime entry role | task-associated program execution |

This was explicitly treated as conceptual guidance rather than a rigid universal ontology across every vendor implementation.

---

### LT-TF-007 — IEC FUNCTION should not be reduced to “exactly one OUT”

**Classification:** Corrected technical finding

**Subject:** Function outputs/interface

The conversation corrected an overly simple description of `FUNCTION` as merely “one return value.” The useful defining points were instead:

- a FUNCTION has a function result/return value;
- it has no persistent per-instance state;
- parameter modes and allowances can vary by implementation/version;
- the existence of a function result does not justify defining all FUNCTION interfaces as “exactly one output and nothing else.”

No final LadderText rule for FUNCTION parameter classes was established.

---

### LT-TF-008 — IN/IN_OUT/OUT are interface classes; TEMP/STATIC are storage classes

**Classification:** Observed/conceptual finding

**Subject:** POU variable organization

The conversation distinguished externally visible parameter direction from local storage duration:

```text
IN       caller → POU
OUT      POU → caller
IN_OUT   caller ↔ POU

TEMP     private working storage for this invocation
STATIC   persistent storage
```

Therefore `IN`, `IN_OUT`, `OUT`, and `TEMP` should not be treated as four equivalent categories of POU interface.

For SMART G2, the discussed model was:

```text
                 Interface                 Storage
                 ──────────────────────    ─────────────
MAIN / INT                                TEMP

SBR              IN IN_OUT OUT            TEMP

FB               IN IN_OUT OUT            STATIC TEMP
```

The conversation suggested that LadderText should not assume one universal fixed set of variable classes. The target/POU definition should specify which classes are valid.

---

### LT-TF-009 — IEC FUNCTION is not the same concept as an LT compound/virtual instruction

**Classification:** Observed/conceptual finding

**Subject:** Compiler abstraction versus user POU

A LadderText compound/virtual instruction was characterized as a compiler abstraction:

```text
SCALE(...)
```

possibly lowering into several target instructions:

```text
SUB(...)
MUL_R(...)
DIV_R(...)
ADD(...)
```

An IEC FUNCTION is instead a programmer-defined callable POU:

```text
Scale(...)
```

whose implementation may itself contain many operations.

The structural similarity is that one call-site element can correspond to substantial implementation logic, but ownership differs:

- **compound LT instruction:** compiler synthesizes/expands it;
- **FUNCTION:** program object defined by the programmer/project and called by the program.

A possible implementation strategy was noted: a compiler could lower a virtual instruction by synthesizing a helper FUNCTION rather than inlining its implementation. That would be a lowering strategy, not an equivalence between FUNCTION and compound instruction.

---

### LT-TF-010 — IEC PROGRAM is a POU, not the whole PLC project/application

**Classification:** Observed/conceptual finding

**Subject:** IEC PROGRAM semantics

The discussion represented an IEC application conceptually as:

```text
PLC Application
│
├── Program Main
├── Program Communications
├── Program Diagnostics
│
├── FB Motor
├── FB Valve
│
├── Function Scale
├── Function CalculateCRC
│
├── global variables
├── data types
├── I/O configuration
└── task configuration
```

Thus `PROGRAM` is one program unit within an application, not the entire application/project.

IEC PROGRAM was described as normally associated with task/execution configuration, e.g.:

```text
Cyclic Task, every 10 ms
    ├── Main
    └── Communications

Fast Task, every 1 ms
    └── Motion

Event Task
    └── EmergencyHandling
```

This makes `PROGRAM` conceptually closer to an execution entry-point/program unit than to an SBR.

---

### LT-TF-011 — IEC PROGRAM and Siemens OB are conceptual parallels, not exact equivalents

**Classification:** Observed/conceptual finding

**Subject:** Runtime entry points

The discussion described Siemens OBs as entry points invoked by the PLC operating system according to execution conditions, e.g. cyclic, startup, cyclic interrupt, or hardware interrupt behavior.

A rough comparison was:

```text
IEC                     Siemens S7
────────────────────────────────────────

Task                     OB execution/event context
  │
  └─ PROGRAM             code associated with it

FUNCTION                 FC (rough/qualified parallel)
FUNCTION_BLOCK           FB (close conceptually)

—                        S7-200 SBR
                         procedure/subroutine
```

The discussion explicitly cautioned against treating these as exact equivalences.

---

### LT-TF-012 — S7-200 execution organization is simpler than larger S7/IEC task models

**Classification:** Observed/conceptual finding

**Subject:** Program organization

S7-200/SMART was characterized approximately as:

```text
                PLC runtime
                     │
              ┌──────┴──────┐
              ↓             ↓
            MAIN          interrupt
              │
              ↓
             SBRs
```

Compared with an IEC-oriented model:

```text
                PLC runtime
                     │
                    Tasks
              ┌──────┼──────┐
              ↓      ↓      ↓
           Program Program Program
              │
              ├── Functions
              └── FB instances
```

and larger Siemens S7:

```text
                PLC runtime
                     │
                    OBs
              ┌──────┼──────┐
              ↓      ↓      ↓
             OB1    OBxx    OBxx
              │
              ├── FCs
              └── FBs
```

These diagrams were used to explain recurring concepts—runtime entry points, stateless callable code, stateful instantiated code, and storage—without claiming identical architectures.

---

## 6. Examples and Edge Cases

### LT-EX-001 — Current strongest call-syntax candidate

```text
!Initialize(...)
!MotorControl:Motor1(...)
```

Intended structural interpretation:

```text
!<callable>(...)
!<callable>:<instance>(...)
```

For SMART G2, the likely mapping discussed is SBR versus FB+instance. For another family, the same syntax framework may map to different native POU categories.

---

### LT-EX-002 — Same callable name across non-instanced and instanced categories

```text
!Motor(...)
!Motor:Motor1(...)
```

This example demonstrates why LadderText need not rely on a target rule prohibiting SBR/FB name collisions. The syntax carries the structural distinction.

---

### LT-EX-003 — Nested/multi-instance expression

```text
!MotorControl:Line1.InfeedMotor(...)
```

Potentially:

```text
!MotorControl:Lines[i].InfeedMotor(...)
```

These forms were proposed to let the instance operand scale from a global instance identifier to a nested or indexed instance expression.

---

### LT-EX-004 — Why instance-as-argument was considered inferior

Considered:

```text
!MyFB(MyInstance, ...)
```

Problem: `MyInstance` is not semantically an ordinary argument; it identifies persistent FB state. This motivated:

```text
!MyFB:MyInstance(...)
```

---

### LT-EX-005 — Why two equivalent FB call spellings were rejected

Potential native IEC-oriented mental model:

```text
Motor1(...)
```

Canonical LT candidate:

```text
!MotorControl:Motor1(...)
```

Allowing both as equivalent LT syntax was rejected because it would create ambiguity for readers and canonical round-trip output.

---

### LT-EX-006 — Function-like expression versus ladder-element procedure call

Value-producing expression example:

```text
ADD(SQRT(Value), Offset)
```

Procedure-like ladder call:

```text
!Initialize(...)
```

This distinction motivated leaving room for expression functions without forcing every callable POU through the `!` ladder-call notation.

---

### LT-EX-007 — Compound instruction versus FUNCTION

Compiler-level virtual instruction:

```text
SCALE(Input, Min, Max, Output)
```

Possible lowering:

```text
SUB(...)
MUL_R(...)
DIV_R(...)
ADD(...)
```

By contrast, a programmer-defined FUNCTION call remains a call to a POU even if its implementation contains many instructions.

---

### LT-EX-008 — Multi-instance/nested-instance storage model

```text
FB Conveyor
    MotorA : Motor
    MotorB : Motor
```

Outer instance:

```text
Line1 : Conveyor
```

Conceptual storage:

```text
Line1
├── Conveyor state
├── MotorA : Motor
│   └── Motor state
└── MotorB : Motor
    └── Motor state
```

This supports thinking of Siemens “multi-instance” as a nested instance for LadderText's target-independent conceptual model.

---

## 7. Unresolved Questions and Ambiguities

### LT-UQ-001 — Final compiler-directive sigil

**Classification:** Unresolved

`@` was initially preferred for directives because it visually communicates annotation/metadata, but `@` had also been considered for FB calls in an earlier LadderText discussion. Once call syntax moved toward `!Name[:Instance](...)`, `@` could theoretically become available again, but this conversation did **not** explicitly finalize it for directives.

Candidates mentioned included `@`, `#`, `.`, `$`, and `#pragma`-style forms.

A punctuation/operator inventory was suggested before assigning another character permanently.

---

### LT-UQ-002 — Exact directive grammar and serialization

**Classification:** Unresolved

No final choice was made between forms such as:

```text
@compound(...)
```

and:

```text
@compound ...
```

nor was a complete grammar established for attachment, scoping, namespacing, or preservation in target project files.

---

### LT-UQ-003 — Exact S7-200 SMART G2 namespace rules for SBRs, FBs, and FB instances

**Classification:** Unresolved / unverified claim

The user believed that SBRs and FBs in S7-200 SMART G2 may not be allowed to share the same name, while both may be able to share names with instructions. This was explicitly marked by the user as needing confirmation.

The conversation did not conclusively verify:

- whether SBR and FB definitions share one namespace;
- whether an instruction mnemonic may share a name with an SBR/FB;
- whether FB instance names share a namespace with global variables or other symbol classes.

The LadderText syntax discussion deliberately moved away from depending on these rules.

---

### LT-UQ-004 — Whether `!Name:Instance(...)` is formally accepted/frozen

**Classification:** Unresolved; strong candidate

The user said:

> “Your latest syntax proposal seems like a strong candidate.”

This is substantial positive feedback but not an explicit final acceptance. It should therefore remain classified as a proposal/strong candidate rather than a confirmed syntax rule.

---

### LT-UQ-005 — Allowed grammar of the instance operand

**Classification:** Unresolved

The conversation proposed allowing expressions such as:

```text
Line1.InfeedMotor
Lines[i].InfeedMotor
```

but did not formally decide whether every general expression is legal after `:`, or whether the grammar should restrict it to an “instance expression” subset such as identifiers/member access/indexing.

---

### LT-UQ-006 — LadderText representation of IEC FUNCTION calls and declarations

**Classification:** Unresolved

The discussion established that IEC-style value-producing functions may naturally belong in expression syntax, but no final syntax or AST distinction was specified.

Questions left open include:

- whether user-defined functions and native value-returning instructions share expression-call syntax;
- how function result types are declared;
- which parameter directions are legal per target;
- how graphical LAD function boxes map to expression-oriented LT forms.

---

### LT-UQ-007 — Universal versus target-specific POU ontology in the LT AST

**Classification:** Unresolved

The discussion leaned toward avoiding a rigid universal mapping such as `SBR == FC == FUNCTION`. It did not fully settle whether the core AST should define abstract categories such as:

- non-instanced callable;
- instanced callable;
- value-producing function;
- runtime entry-point/program;

or whether target-family POU categories should be retained more directly with only shared structural interfaces.

The user's clarification favors preserving target-family concepts rather than over-abstracting them.

---

### LT-UQ-008 — Exact IEC FUNCTION parameter capabilities across IEC editions/vendors

**Classification:** Unresolved / implementation-dependent

The conversation corrected the simplistic claim that a FUNCTION has only one output, but did not establish a normative cross-vendor matrix for `VAR_INPUT`, `VAR_OUTPUT`, `VAR_IN_OUT`, or other parameter classes for every IEC implementation/version.

This should be verified against the relevant IEC edition and each supported target before encoding validation rules in LadderText.

---

### LT-UQ-009 — Exact relationship between IEC PROGRAM/task configuration and target-specific entry points

**Classification:** Unresolved at language-design level

The conceptual parallels were discussed, but no LadderText syntax or project-model representation was decided for:

- IEC tasks;
- PROGRAM instances;
- Siemens OBs;
- S7-200 MAIN/interrupt routines;
- target-specific scheduling/event configuration.

---

## 8. Cross-Conversation Dependencies

### LT-XD-001 — Earlier tentative `@FB()` / `!SBR()` syntax

**Classification:** Cross-conversation dependency

This conversation explicitly referred to an earlier LadderText design in which:

```text
@FB()
!SBR()
```

had been considered. The user clarified that this design was **not set in stone**.

This extract does not import any additional rationale or decisions from that earlier discussion. Within this conversation, that tentative split syntax was displaced by the unified `!Name[:Instance](...)` candidate.

---

### LT-XD-002 — Existing LadderText operators and syntax from earlier discussions

**Classification:** Cross-conversation dependency

The conversation referenced existing or previously discussed syntax including:

```text
&Symbol
*Pointer
Array[Index]
Object.Member
```

These references were used when considering punctuation availability for directives and FB calls. This conversation did not independently establish those operators as confirmed project-wide syntax; therefore they are not promoted to confirmed decisions here.

---

### LT-XD-003 — Compound/virtual instruction design from earlier discussions

**Classification:** Cross-conversation dependency

The conversation assumed an existing concept of compound/virtual LadderText instructions that may lower into several native target instructions and may require provenance metadata for reversible LAD↔LT conversion.

This extract records how compiler directives could support that mechanism, but does not reconstruct or redefine the compound-instruction specification from earlier conversations.

---

### LT-XD-004 — Reversibility from LAD and source-preservation goals

**Classification:** Cross-conversation dependency

The opening question explicitly referred to:

> “comments within LT code (reversible from LAD), special notations not natively supported by the target”

Thus reversible LAD↔LT conversion and preservation of non-native source information were pre-existing project goals. This conversation elaborated possible directive roles but did not establish the complete round-trip architecture.

---

## 9. Decision Index

| ID | Subject | Status |
|---|---|---|
| LT-CD-001 | Unified LT syntax without requiring cross-family source portability | Confirmed |
| LT-CD-002 | Do not rely on target-specific SBR/FB namespace exclusivity | Confirmed design direction |
| LT-PR-001 | Directives as escape hatch for non-LAD metadata/provenance | Proposed |
| LT-PR-002 | Separate ordinary comments from directives | Proposed |
| LT-PR-003 | Attach metadata semantically, not via fragile positional counts | Proposed |
| LT-PR-004 | Namespace target-specific directives | Proposed |
| LT-PR-005 | `!Name(...)` / `!Name:Instance(...)` call syntax | Proposed; strong candidate |
| LT-PR-006 | Instance operand may be nested/indexed expression | Proposed |
| LT-PR-007 | Definition-first instantiated-call ordering | Proposed |
| LT-PR-008 | `!` as structural call notation, not specifically “SBR” | Proposed |
| LT-PR-009 | Expression functions need not use ladder-call `!` syntax | Proposed |
| LT-PR-010 | Directives must be visually distinct from executable calls | Proposed requirement |
| LT-RS-001 | `@` immediately finalized as directive prefix | Superseded/unresolved |
| LT-RS-002 | Separate `@FB()` and `!SBR()` sigils | Superseded |
| LT-RS-003 | Infer FB/SBR solely from `!Name(...)` symbol resolution | Superseded |
| LT-RS-004 | FB instance as ordinary first argument | Rejected |
| LT-RS-005 | `!FB[Instance](...)` | Rejected |
| LT-RS-006 | Explicit `FB Type:Instance(...)` call keyword | Superseded |
| LT-RS-007 | Two equivalent canonical FB call syntaxes | Rejected |
| LT-RS-008 | S7-200 SBR == IEC FUNCTION | Rejected/corrected |
| LT-RS-009 | Siemens FC == IEC FUNCTION without qualification | Superseded/corrected |
| LT-TF-001 | SMART G2 FB instance is symbolic state object, not numeric call ID | Observed |
| LT-TF-002 | FB implicitly defines instance-state layout/type | Observed |
| LT-TF-003 | Siemens multi-instance ≈ nested FB instance | Observed |
| LT-TF-004 | S7-200 SBR is procedure/subroutine-like | Observed |
| LT-TF-005 | S7-200 SBR is close conceptual analogue of larger-S7 FC | Observed |
| LT-TF-006 | IEC PROGRAM/FUNCTION_BLOCK/FUNCTION are distinct POU concepts | Observed |
| LT-TF-007 | IEC FUNCTION is not simply “exactly one OUT” | Corrected finding |
| LT-TF-008 | IN/OUT/IN_OUT are interface directions; TEMP/STATIC are storage classes | Observed |
| LT-TF-009 | IEC FUNCTION is not an LT compound instruction | Observed |
| LT-TF-010 | IEC PROGRAM is a POU, not whole application | Observed |
| LT-TF-011 | IEC PROGRAM/task and Siemens OB are conceptual parallels only | Observed |
| LT-TF-012 | S7-200 execution model is simpler than larger-S7/IEC task organization | Observed |
| LT-UQ-001 | Final directive sigil | Unresolved |
| LT-UQ-002 | Directive grammar/serialization | Unresolved |
| LT-UQ-003 | Exact SMART G2 SBR/FB/instance namespace rules | Unresolved |
| LT-UQ-004 | Formal acceptance of `!Name:Instance(...)` | Unresolved; strong candidate |
| LT-UQ-005 | Exact grammar of instance operand | Unresolved |
| LT-UQ-006 | LT representation of IEC FUNCTION | Unresolved |
| LT-UQ-007 | Core AST POU abstraction level | Unresolved |
| LT-UQ-008 | Cross-vendor IEC FUNCTION parameter rules | Unresolved |
| LT-UQ-009 | LT model for PROGRAM/tasks/OBs/MAIN/interrupt scheduling | Unresolved |
| LT-XD-001 | Earlier `@FB()` / `!SBR()` design | Cross-conversation dependency |
| LT-XD-002 | Previously discussed `&`, `*`, `[]`, `.` syntax | Cross-conversation dependency |
| LT-XD-003 | Existing compound/virtual instruction concept | Cross-conversation dependency |
| LT-XD-004 | Existing reversible LAD↔LT goal | Cross-conversation dependency |

---

## 10. Extraction Coverage Audit

### Topics captured

The extract includes all major LadderText-related subjects visible in this conversation:

- proposed purposes of compiler directives;
- comments versus directives;
- round-trip/provenance metadata;
- directive attachment and target-specific namespaces;
- punctuation/sigil allocation concerns;
- earlier `@FB()` / `!SBR()` tentative syntax;
- unified `!Name(...)` / `!Name:Instance(...)` proposal;
- readability and definition-first ordering;
- avoidance of target-specific namespace assumptions;
- SMART G2 FB instance identity;
- instance storage/type model;
- Siemens multi-instances/nested instances;
- SBR versus IEC FUNCTION;
- SBR versus larger-S7 FC;
- IEC FUNCTION/FUNCTION_BLOCK/PROGRAM distinctions;
- POU variable classes (`IN`, `IN_OUT`, `OUT`, `TEMP`, `STATIC`);
- compound instruction versus FUNCTION;
- IEC PROGRAM versus SBR/OB/program application;
- user's clarified LadderText portability philosophy;
- unresolved syntax and semantic questions.

### Corrections preserved

The extract explicitly preserves the following corrections rather than silently replacing earlier claims:

1. `@` was initially recommended for directives without accounting for its prior tentative FB-call use.
2. S7-200 SBR was initially compared too closely with IEC FUNCTION; this was corrected to a procedure/subroutine model.
3. Siemens FC was initially mapped too casually to IEC FUNCTION; later discussion qualified this and identified SBR↔FC as the stronger Siemens-lineage parallel.
4. IEC FUNCTION was initially described too simply in terms of a single return/output; the later discussion corrected this to focus on function result and lack of persistent per-instance state while leaving exact parameter capabilities target/edition dependent.
5. Separate FB/SBR sigils and symbol-table-only call resolution were displaced by an explicit optional-instance call syntax.

### Items intentionally not promoted to confirmed rules

The following were discussed favorably but were **not** treated as final decisions:

- `!Name(...)` / `!Name:Instance(...)` as final syntax;
- `:` accepting arbitrary nested/indexed instance expressions;
- `@` as the final directive sigil;
- `//` as the final comment syntax;
- exact directive names such as `@compound`, `@preserve`, or `@siemens`;
- exact AST taxonomy for POUs;
- exact syntax for IEC FUNCTIONs;
- exact SMART G2 namespace rules.

### Source/verification limitations

Some technical findings in the conversation were described as based on Siemens/CODESYS/Rockwell documentation, but this archival task did not independently re-open or re-verify those external documents. The extract therefore preserves the claims at the confidence/status level established in the conversation rather than presenting newly researched evidence.

The current conversation also references prior LadderText discussions. Those prior conversations were not used to fill gaps. Their relevant dependencies are explicitly listed in Section 8.

No inaccessible or truncated portion of **this visible conversation** was identified from the supplied context. However, because the discussion relies on earlier project decisions not reproduced here, this document should be consolidated with extracts from those conversations before producing any authoritative LadderText specification.
