# LadderText --- Project-Layer and Multi-PLC Architecture Conversation Extract

## 1. Conversation Overview

### Scope of this extract

This document is an archival extraction of all LadderText-related
technical content available in the current conversation. It is **not**
an authoritative LadderText specification and does not merge material
from other conversations.

The conversation focused on a design-boundary question raised by the
user:

> "If we combine LadderText and symbol tables, data pages etc, will it
> cease to be LadderText? What will it be? How do we move forward such
> that the system or framework can be used by multiple PLC systems and
> families?"

The substantive response proposed separating LadderText itself from a
larger PLC project representation and from PLC-family-specific target
machinery. Major topics were:

-   whether LadderText should remain narrowly a textual LAD
    representation;
-   whether symbols, data pages/blocks, POU declarations, CPU
    configuration, and project metadata belong inside LadderText;
-   introduction of a larger project model / PLC Project IR;
-   separation of source representation, semantic/project IR, and
    target-native models;
-   a generic LAD core plus target-specific extensions rather than an
    artificially universal lowest-common-denominator model;
-   target profiles for PLC-family/version-specific instruction sets and
    validation;
-   symbol resolution through project scope rather than embedding symbol
    tables into LadderText;
-   keeping data definitions outside LadderText;
-   bidirectional conversion between source/project IR and native PLC
    project formats;
-   portability to multiple PLC families, including the inevitability of
    non-lossless translation;
-   proposed capability classifications such as native,
    lowered/emulated, and unsupported;
-   classification of rules into LadderText core, generic LAD semantics,
    project semantics, and target-profile/backend behavior.

### Evidence and coverage limitations

Only the messages visible in this conversation were used as primary
evidence.

The assistant response explicitly referred to technical work and rules
from earlier discussions, including:

-   a "global-symbol discussion";
-   a "type-based instruction system we were just discussing";
-   previously established S7-200 SMART placement rules;
-   prior reverse engineering of Siemens native project structures.

Those earlier conversations are **not present in full here**.
Consequently, such material is recorded below as a **cross-conversation
dependency or reported prior result**, not independently verified as a
decision or finding of this conversation.

The user did not explicitly accept, reject, or modify the architectural
proposal after it was presented; the next user message requested this
archival extraction. Therefore, the central architecture in this
conversation remains **Proposed**, not Confirmed.

No substantive user-confirmed LadderText design decision was made in the
visible exchange beyond the fact that the user is considering combining
LadderText with symbol tables, data pages, and a multi-PLC framework.

------------------------------------------------------------------------

## 2. Confirmed Decisions

There are **no new architecture decisions explicitly confirmed by the
user in this conversation**.

This distinction is important. The assistant made a detailed
architectural recommendation, but the user did not explicitly accept it
before requesting archival extraction. Those recommendations therefore
appear in §3 as proposals.

### CONF-001 --- No new project-layer architecture accepted in this conversation

**Classification:** Confirmed (conversation-state finding)

**Subject:** Acceptance state of the proposed architecture

**Technical details:** The conversation contains a user question
followed by an assistant proposal. There is no subsequent user statement
accepting the proposed separation into LadderText Core, Ladder AST, PLC
Project IR, Target Profile, and Backend.

**Supporting reasoning:** Per the extraction requirement, lack of
objection must not be treated as acceptance.

**Relevant quotation:**

> "If we combine LadderText and symbol tables, data pages etc, will it
> cease to be LadderText? What will it be? How do we move forward such
> that the system or framework can be used by multiple PLC systems and
> families?"

**Dependencies:** None.

------------------------------------------------------------------------

## 3. Proposals and Alternatives

### PROP-001 --- Keep LadderText narrowly defined as textual Ladder Diagram logic

**Classification:** Proposed

**Subject:** Scope and identity of LadderText

**Technical details:** The assistant proposed retaining the name
**LadderText (LT)** for a narrow layer:

> "A textual representation of Ladder Diagram program logic."

Under this proposal, LadderText would describe ladder-program constructs
such as contacts, coils, boxes, branches, Networks, comments,
invalid/Grid LT, and source locations. It would **not** itself become
the representation of the complete PLC project.

An illustrative LadderText fragment was given:

``` text
NO(I0.0)
    NO(M0.0)
        OUT(Q0.0)
```

The proposed boundary excludes, at least conceptually:

-   whole-project symbol tables;
-   data blocks/pages;
-   CPU configuration;
-   project settings and metadata;
-   native project serialization details.

**Supporting reasoning:** The assistant compared this separation to the
distinction between the C language and surrounding tooling/artifacts
such as CMake, ELF, linker scripts, compiler configuration, and debug
metadata. The purpose is to avoid making the LadderText language
responsible for every aspect of a PLC project.

**Status note:** Not explicitly accepted by the user.

**Unresolved dependency:** Whether existing LadderText project-wide
decisions already define a broader scope cannot be determined from this
conversation alone.

------------------------------------------------------------------------

### PROP-002 --- Give the larger PLC-project system a separate identity/name

**Classification:** Proposed / Unresolved naming

**Subject:** Naming of the system above LadderText

**Technical details:** The assistant proposed that the complete system
containing LadderText plus symbols, data, POUs, target information, and
native backends should have a name distinct from LadderText.

A conceptual hierarchy was proposed:

``` text
PLC Project Framework
│
├── Project model
│   ├── PLC family / target
│   ├── CPU
│   ├── project settings
│   └── resources
│
├── Program organization
│   ├── POUs
│   │   ├── MAIN
│   │   ├── SBRs
│   │   └── INTs
│   └── local declarations
│
├── LadderText
│   ├── Network
│   ├── contacts
│   ├── coils
│   ├── boxes
│   └── branches
│
├── Symbols
│   ├── global symbol table
│   └── local symbols
│
├── Data
│   ├── data blocks/pages
│   ├── constants
│   └── initialization
│
└── Target backend
    ├── S7-200 SMART v2.8
    ├── S7-200 SMART v3.x
    ├── S7-200
    ├── ...
    └── eventually other vendors
```

The assistant explicitly recommended **not choosing a final name yet**,
because the architecture had not yet established whether the larger
system is primarily:

-   a language;
-   a project format;
-   a compiler framework; or
-   a PLC intermediate representation.

Temporary generic names suggested were:

-   **LT Project Model**
-   **PLC Project Model**

**Supporting reasoning:** Naming should follow the actual architectural
role rather than prematurely constraining the design.

**Status note:** The final name is unresolved.

------------------------------------------------------------------------

### PROP-003 --- Separate source representation, semantic PLC/project IR, and target-native model

**Classification:** Proposed

**Subject:** Layered architecture

**Technical details:** The assistant first illustrated a two-stage
abstraction around a project model and target backends:

``` text
        Source representation
                │
                ▼
        ┌───────────────┐
        │ Project Model │
        │   + LT AST    │
        └───────┬───────┘
                │
        target-independent
                │
        ┌───────┴────────┐
        ▼                ▼
 S7-200 SMART        Future PLC
 backend             backend
        │                │
        ▼                ▼
 .smart/...          native format
```

It then refined this to a proposed **three-model** separation:

#### A. Source model

The representation the programmer writes. A conceptual project layout
was shown:

``` text
project/
    project...
    symbols...
    data...
    main.lt
    motor.lt
```

The exact syntax and file layout were explicitly left for later design.

#### B. Semantic PLC model / IR

The parsed and validated representation, conceptually:

``` text
Project
 ├─ Target
 ├─ GlobalSymbols
 ├─ Data
 └─ POUs
     └─ POU
         ├─ Locals
         └─ Networks
             └─ Ladder AST
```

The assistant identified this layer as the key abstraction boundary.

#### C. Target model

A PLC-family-specific representation. For S7-200 SMART, illustrative
type names were:

``` text
Smart200Project
Smart200POU
Smart200SymbolTable
Smart200DataBlock
Smart200LADGrid
...
```

This target model would then be serialized into Siemens-native project
structures.

**Supporting reasoning:** The separation is intended to prevent
native-format details and PLC-specific constraints from contaminating
the source language and common semantic model.

**Status note:** Proposed, not accepted.

------------------------------------------------------------------------

### PROP-004 --- Use a generic core plus target extensions, not an artificially universal PLC AST

**Classification:** Proposed

**Subject:** Cross-vendor abstraction strategy

**Technical details:** The assistant warned against trying to create a
single generic PLC AST capable of representing every PLC feature
uniformly. Two failure modes were identified:

1.  the abstraction becomes enormous and target-specific in disguise; or
2.  the system collapses to a lowest-common-denominator language.

The proposed alternative is a **generic core + target extensions**
model.

An illustrative instruction hierarchy was given:

``` text
Instruction
    ├── Contact
    ├── Coil
    ├── Box
    └── TargetInstruction
```

Instruction definitions could carry capabilities such as:

``` text
InstructionType:
    id
    category
    operands
    placement_rules
    power_flow
    target_support
```

The assistant connected this to a previously discussed type-based
instruction system, with structural types such as:

``` text
type Contact
type Coil
type Box
type Standalone
```

and concrete instructions such as:

``` text
NO
NC
OUT
SET
RESET
NEXT
TON
...
```

**Supporting reasoning:** Structural concepts can remain generic while
instruction availability and detailed restrictions are supplied by
target definitions.

**Cross-conversation dependency:** The phrase "type-based instruction
system we were just discussing" refers to material not reproduced in
this conversation. The existence and exact status of that prior system
cannot be independently verified here.

------------------------------------------------------------------------

### PROP-005 --- Move Siemens-specific placement restrictions out of LadderText core grammar

**Classification:** Proposed, with reported prior findings as
dependencies

**Subject:** Language grammar versus target validation

**Technical details:** The assistant proposed revising how certain
previously discussed rules are classified.

The assistant reported that prior S7-200 SMART work had established
rules including:

``` text
Network first element:
    Contact
    except NEXT

Contact:
    cannot terminate a row

NEXT:
    must stand alone in its Network
```

The proposed reinterpretation is that these should **not automatically
be LadderText grammar rules**. Instead, they should be target/profile
validation rules for S7-200 SMART.

The assistant specifically suggested replacing wording such as:

> "LT requires the first instruction in a Network to be a contact."

with:

> "The S7-200 SMART LT profile requires the first instruction in a
> Network to be a contact, except for permitted standalone instructions
> such as NEXT."

Under this model, the generic LadderText parser could parse:

``` text
OUT(Q0.0)
```

into a valid generic AST, after which S7-200 SMART validation could
reject it:

``` text
LT parser
    ↓
valid AST
    ↓
S7-200 SMART validator
    ↓
ERROR:
Network cannot begin with OUT
```

**Supporting reasoning:** If every Siemens-specific legality rule is
embedded directly in the LadderText grammar, LadderText risks becoming
merely "S7-200 SMART written as text," which conflicts with the
multi-PLC objective.

**Important evidence qualification:** The S7-200 SMART rules themselves
are not demonstrated or verified within this conversation. They are
assistant-reported results from prior work and must be checked against
the source conversations or documentation before being treated as
established project-wide facts.

------------------------------------------------------------------------

### PROP-006 --- Introduce LadderText target profiles

**Classification:** Proposed

**Subject:** Target-specific instruction sets and semantics

**Technical details:** The assistant proposed the concept of
**LadderText Core** plus named profiles, illustratively:

``` text
LadderText Core
```

with profiles such as:

``` text
LT Profile: S7-200-SMART-v2.8
LT Profile: S7-200-SMART-v3
LT Profile: S7-200
LT Profile: IEC-LAD
...
```

A profile was proposed to define:

-   available instructions;
-   instruction signatures;
-   operand/address types;
-   placement restrictions;
-   Network restrictions;
-   power-flow behavior;
-   POU types;
-   symbol rules;
-   target-specific extensions.

The source might eventually declare target information conceptually as:

``` text
target = s7-200-smart
profile = 2.8
cpu = ST40
```

The assistant explicitly stated that this was illustrative and that
exact syntax should be designed later.

**Supporting reasoning:** Profiles allow errors to be categorized by
layer rather than conflating all failures with parsing.

The assistant proposed distinguishing:

``` text
LT syntax error
```

from:

``` text
valid LT, unsupported by target
```

from:

``` text
supported instruction, illegal placement
```

from:

``` text
invalid operand for this target
```

These should not all become one parser error.

**Status note:** Profile concept and names are proposals. No exact
profile schema or declaration syntax was decided.

------------------------------------------------------------------------

### PROP-007 --- Keep global and local symbol tables at the project/POU layer rather than inside LadderText

**Classification:** Proposed, based partly on a prior discussion

**Subject:** Symbol resolution architecture

**Technical details:** The assistant used the following LadderText
example:

``` text
NO(Motor_Enable)
    OUT(Motor_Run)
```

Under the proposed architecture, LadderText can represent symbolic
operands without itself owning the symbol tables.

Resolution would occur in project semantic processing, conceptually:

``` text
Motor_Enable
      │
      ▼
local scope?
      │ no
      ▼
global symbol table?
      │ yes
      ▼
M10.2
```

The project hierarchy was shown as:

``` text
Project
├── GlobalSymbols
└── POU
    ├── LocalSymbols
    └── LadderText
```

The proposed compiler/project semantic layer resolves symbolic
references.

**Supporting reasoning:** A source file can be syntactically valid while
requiring surrounding project context to be semantically complete; this
is normal for programming languages and avoids embedding whole-project
concerns in the LAD textual syntax.

**Cross-conversation dependency:** The assistant stated that a prior
"global-symbol discussion exposed this already." That earlier discussion
is not available in this conversation, so any stronger claim about prior
acceptance must be checked elsewhere.

------------------------------------------------------------------------

### PROP-008 --- Keep data pages/blocks outside LadderText

**Classification:** Proposed

**Subject:** Data representation boundary

**Technical details:** The assistant advised against extending
LadderText into a monolithic project DSL of the form:

``` text
SYMBOL ...
DATA ...
NETWORK ...
```

Instead, the proposed project organization is conceptually:

``` text
Project
├── symbols
├── data
└── programs
      └── *.lt
```

The assistant gave a purely illustrative naming split:

``` text
LadderText        — LAD
DataText          — data blocks/pages
Symbol table      — symbols
Project manifest  — project/target configuration
```

The assistant explicitly stated:

> "I'm **not proposing `DataText` as a final name**; it just illustrates
> the separation."

**Supporting reasoning:** This preserves LadderText as a focused textual
LAD language and permits independent representations for other project
resources.

**Status note:** No data-page textual syntax, storage format, or final
name was decided.

------------------------------------------------------------------------

### PROP-009 --- Use an intermediate project model between source files and Siemens-native project structures

**Classification:** Proposed

**Subject:** Native format conversion and reverse engineering

**Technical details:** The assistant proposed this forward path:

``` text
                  ┌──────────────┐
                  │ Source files │
                  │ LT + symbols │
                  │ + data etc.  │
                  └──────┬───────┘
                         │ parse
                         ▼
              ┌─────────────────────┐
              │ PLC Project IR      │
              │                     │
              │ POUs / Symbols/Data │
              │ Ladder AST          │
              └──────────┬──────────┘
                         │
                target lowering
                         │
                         ▼
             ┌──────────────────────┐
             │ S7-200 SMART Model   │
             │                      │
             │ Siemens-specific LAD │
             │ grids / DB / symbols │
             └──────────┬───────────┘
                         │
                    serialize
                         ▼
                    .smart file
```

Reverse engineering/import would run conceptually in the opposite
direction:

``` text
.smart
   ↓
Siemens native model
   ↓
PLC Project IR
   ↓
LT + symbols + data
```

**Supporting reasoning:** Keeping a Siemens-native model distinct from
the common project IR should make both native serialization and reverse
engineering cleaner and prevent native storage details from leaking into
the generic source representation.

**Cross-conversation dependency:** The assistant referred to "the actual
Siemens project structures we're reverse engineering." Details of that
reverse engineering are outside this conversation.

------------------------------------------------------------------------

### PROP-010 --- Reuse one LadderText parser across PLC-family backends

**Classification:** Proposed

**Subject:** Multi-PLC extensibility

**Technical details:** The assistant proposed avoiding a separate
LadderText parser per PLC vendor/family. The conceptual flow was:

``` text
                     LadderText parser
                            │
                            ▼
                         LT AST
                            │
                  Project semantic model
                            │
          ┌─────────────────┼─────────────────┐
          ▼                 ▼                 ▼
       Siemens          Mitsubishi        Rockwell
       backend           backend           backend
```

The intent is that target backends consume the common semantic
representation rather than each target having a separate source
language/parser.

**Supporting reasoning:** This isolates common textual LAD parsing from
target-specific lowering and validation, making additional PLC families
incremental rather than requiring source-language duplication.

**Status note:** No specific Mitsubishi or Rockwell target
implementation was committed; they were examples of future target
families.

------------------------------------------------------------------------

### PROP-011 --- Explicitly model non-lossless cross-target translation

**Classification:** Proposed

**Subject:** Portability and capability representation

**Technical details:** The assistant stated that translation among PLC
families cannot always be lossless. An instruction could be:

``` text
native on target A
emulatable on target B
unsupported on target C
```

A proposed capability classification was:

``` text
SUPPORTED_NATIVE
SUPPORTED_LOWERED
UNSUPPORTED
```

**Supporting reasoning:** PLC systems do not provide identical
instruction semantics or feature sets. A portable framework should
expose those differences rather than falsely presenting all targets as
equivalent.

**Status note:** The three capability labels were illustrative
proposals, not a finalized enum or API.

------------------------------------------------------------------------

### PROP-012 --- Formalize six architectural components before adding more syntax

**Classification:** Proposed

**Subject:** Recommended next design step

**Technical details:** The assistant recommended defining the
architecture before continuing to expand syntax, specifically:

1.  **LadderText Core** --- lexical syntax, indentation, branches,
    Networks, Grid LT, source mapping.
2.  **Ladder AST** --- target-neutral structural representation of LAD.
3.  **Instruction/type model** --- Contact, Coil, Box, standalone
    behavior, signatures, placement capabilities.
4.  **PLC Project IR** --- POUs, symbols, data, references, target
    information.
5.  **Target Profile** --- instruction set and semantic/structural
    restrictions for a PLC family/version.
6.  **Backend** --- conversion between the Project IR and a specific
    native PLC project representation.

The proposed architectural boundary was summarized as:

``` text
LadderText
    = textual LAD language

PLC Project IR
    = common semantic representation

Target Profile
    = what a particular PLC permits

Backend
    = how that representation becomes a native project
```

The assistant further proposed that existing S7-200 SMART-specific work
need not be discarded; instead, each rule should be classified into one
of:

-   LT core;
-   generic LAD semantics;
-   project semantics;
-   S7-200 SMART profile/backend behavior.

**Supporting reasoning:** This is intended to preserve existing work
while making the architecture portable across PLC families.

**Status note:** This is a recommended roadmap, not a user-confirmed
plan.

------------------------------------------------------------------------

## 4. Rejected and Superseded Designs

No design was explicitly rejected by the user in this conversation.
Several approaches were, however, explicitly advised against by the
assistant. They are classified as **Proposed rejection**, not
project-confirmed rejection.

### ALT-REJ-001 --- Monolithic LadderText as the entire PLC project language

**Classification:** Proposed rejection / Alternative

**Subject:** Folding symbols, data, CPU configuration, and metadata
directly into LadderText

**Technical details:** The assistant argued against allowing
"LadderText" to expand until it means both textual LAD and the complete
PLC project format/framework.

A representative monolithic direction was illustrated as:

``` text
SYMBOL ...
DATA ...
NETWORK ...
```

**Reason for proposed rejection:** It would blur the distinction between
LAD program text and project-level resources, and would make future
multi-PLC abstraction more difficult.

**Proposed replacement:** PROP-001, PROP-002, PROP-003, PROP-007, and
PROP-008: keep LT narrow and place symbols/data/project metadata in a
larger project model.

**Status note:** The user did not explicitly reject the monolithic
alternative.

------------------------------------------------------------------------

### ALT-REJ-002 --- One universal PLC AST that hides all target differences

**Classification:** Proposed rejection / Alternative

**Subject:** Universal target-neutral representation

**Technical details:** The assistant advised against a single AST that
tries to uniformly represent every PLC-specific feature without explicit
target extensions.

**Reason for proposed rejection:** Such a model risks becoming either:

-   excessively large and target-specific; or
-   a lowest-common-denominator language that cannot faithfully
    represent useful target capabilities.

**Proposed replacement:** PROP-004: generic core plus target extensions
and capabilities.

**Status note:** Not explicitly rejected by the user.

------------------------------------------------------------------------

### ALT-REJ-003 --- Encoding Siemens S7-200 SMART restrictions directly into generic LT grammar

**Classification:** Proposed rejection / Proposed reclassification

**Subject:** Grammar versus profile validation

**Technical details:** The assistant argued against making
target-specific legality constraints generic syntax rules, using the
reported first-element/contact/NEXT rules as examples.

**Reason for proposed rejection:** It would make LadderText effectively
an S7-200 SMART textual notation rather than a reusable LAD
representation.

**Proposed replacement:** PROP-005 and PROP-006: generic parsing
followed by target-profile validation.

**Status note:** This represents a proposed change in classification
relative to wording reportedly used in prior discussions. It is not a
confirmed supersession because those earlier decisions are not available
here and the user did not explicitly accept the change.

------------------------------------------------------------------------

### ALT-REJ-004 --- Separate LT parser for every PLC vendor/family

**Classification:** Proposed rejection / Alternative

**Subject:** Multi-target parser architecture

**Technical details:** The assistant proposed that Siemens, Mitsubishi,
Rockwell, and future targets should not each require their own
LadderText parser.

**Reason for proposed rejection:** Common source syntax and structural
LAD parsing can be shared, with target differences handled later by
profiles/backends.

**Proposed replacement:** PROP-010.

------------------------------------------------------------------------

## 5. Technical Findings and Implementation Details

This section separates actual findings from architectural proposals.
Most content in the conversation is architectural proposal rather than
verified implementation fact.

### FIND-001 --- The conversation identifies multiple distinct semantic layers that can fail independently

**Classification:** Observed from proposed architecture; not
implementation-verified

**Subject:** Error taxonomy

**Technical details:** The proposed architecture distinguishes at least
four failure categories:

``` text
LT syntax error
```

``` text
valid LT, unsupported by target
```

``` text
supported instruction, illegal placement
```

``` text
invalid operand for this target
```

This distinction implies separate responsibilities for:

-   parsing;
-   target capability checking;
-   structural/placement validation;
-   operand/type/address validation.

**Reasoning:** Conflating all of these into parser errors would prevent
the system from distinguishing target-neutral syntax from
target-specific legality.

**Status qualification:** This is a logical consequence of the proposed
design, not evidence that an implementation already exists.

------------------------------------------------------------------------

### FIND-002 --- Symbolic operands can be represented syntactically without immediate address resolution

**Classification:** Proposed technical behavior

**Subject:** Deferred symbol resolution

**Example:**

``` text
NO(Motor_Enable)
    OUT(Motor_Run)
```

The proposed architecture allows the LT AST to contain symbolic
references before resolving them against local and global symbol scopes.

Conceptual lookup:

``` text
Motor_Enable
      │
      ▼
local scope?
      │ no
      ▼
global symbol table?
      │ yes
      ▼
M10.2
```

**Implication:** Parsing and semantic name resolution can be separate
phases.

**Status qualification:** Proposed; the exact scoping rules and behavior
on ambiguity/missing symbols were not defined here.

------------------------------------------------------------------------

### FIND-003 --- Native project models and common project IR serve different purposes

**Classification:** Proposed architectural finding

**Subject:** Native serialization boundary

**Technical details:** A common `PLC Project IR` was proposed for
semantic project representation, while a target-specific model such as
`Smart200Project` / `Smart200LADGrid` would encode native Siemens
concepts needed for serialization.

**Implication:** Native project import/export can change without forcing
the source syntax or common semantic model to mirror native storage
layout.

**Status qualification:** No concrete class definitions, serialization
code, or native file schemas were provided in this conversation.

------------------------------------------------------------------------

### FIND-004 --- Cross-target translation requires explicit capability semantics

**Classification:** Proposed technical finding

**Subject:** Portability

**Technical details:** A source feature may have three qualitatively
different relationships to a target:

-   directly/native supported;
-   representable through lowering/emulation;
-   unsupported.

The proposed labels were:

``` text
SUPPORTED_NATIVE
SUPPORTED_LOWERED
UNSUPPORTED
```

**Implication:** A backend may need a lowering phase rather than a
simple one-to-one serializer.

**Status qualification:** No lowering algorithms were specified.

------------------------------------------------------------------------

### FIND-005 --- Reported S7-200 SMART LAD restrictions require external verification

**Classification:** Observed as a claim in this conversation; unverified
here

**Subject:** S7-200 SMART placement rules

**Reported rules:**

``` text
Network first element:
    Contact
    except NEXT

Contact:
    cannot terminate a row

NEXT:
    must stand alone in its Network
```

**Source status:** The assistant said these had "already \[been\]
established" in prior work. No documentation, experiment, or source
evidence was reproduced in this conversation.

**Required handling:** Treat them as cross-conversation dependencies
until verified from the originating discussion or authoritative
documentation.

------------------------------------------------------------------------

## 6. Examples and Edge Cases

### EX-001 --- Nested LadderText example

**Associated item:** PROP-001

Exact example:

``` text
NO(I0.0)
    NO(M0.0)
        OUT(Q0.0)
```

**Intended use in discussion:** Illustration of the sort of ladder
program logic that should remain within LadderText itself under the
proposed narrow scope.

**Semantic details:** The conversation did not formally define the
indentation semantics of this fragment. No additional interpretation
should be inferred here.

------------------------------------------------------------------------

### EX-002 --- Symbolic operand example

**Associated item:** PROP-007 / FIND-002

Exact example:

``` text
NO(Motor_Enable)
    OUT(Motor_Run)
```

**Intended use in discussion:** Demonstrates that LadderText can carry
symbolic operands while symbol definitions remain outside the LT source
in project/global/local symbol structures.

**Proposed semantic process:** `Motor_Enable` is looked up in local
scope first and, if absent, in global scope, where the illustrative
result is `M10.2`.

**Important limitation:** The lookup order was illustrative. This
conversation did not define shadowing, duplicate-name handling,
qualification syntax, unresolved-symbol behavior, or whether all PLC
targets use the same scope model.

------------------------------------------------------------------------

### EX-003 --- Syntactically representable but target-illegal Network

**Associated item:** PROP-005

Exact example:

``` text
OUT(Q0.0)
```

**Proposed semantics:** Generic LadderText would parse this into an AST.
The S7-200 SMART profile would then reject it because, according to the
reported prior rule, an S7-200 SMART Network cannot begin with `OUT`.

Conceptual diagnostic flow:

``` text
LT parser
    ↓
valid AST
    ↓
S7-200 SMART validator
    ↓
ERROR:
Network cannot begin with OUT
```

**Edge-case significance:** The example is used to separate syntax
validity from target-specific placement validity.

**Verification caveat:** The target rule itself is not independently
verified in this conversation.

------------------------------------------------------------------------

### EX-004 --- Conceptual target/profile declaration

**Associated item:** PROP-006

Exact illustrative syntax:

``` text
target = s7-200-smart
profile = 2.8
cpu = ST40
```

**Intended semantics:** Select a PLC family, profile/version, and CPU so
the project can apply the correct instruction set and restrictions.

**Status:** Illustrative only. The assistant explicitly deferred exact
syntax.

------------------------------------------------------------------------

### EX-005 --- Monolithic project DSL example advised against

**Associated item:** ALT-REJ-001

Exact example:

``` text
SYMBOL ...
DATA ...
NETWORK ...
```

**Intended use:** Illustration of the direction the assistant
recommended avoiding: folding symbols, data, and ladder Networks into
one LadderText language.

**Status:** Not an existing syntax and not explicitly rejected by the
user.

------------------------------------------------------------------------

### EX-006 --- Instruction structural categories

**Associated item:** PROP-004

Exact examples:

``` text
type Contact
type Coil
type Box
type Standalone
```

and concrete instruction examples:

``` text
NO
NC
OUT
SET
RESET
NEXT
TON
...
```

**Intended semantics:** Separate structural instruction categories from
concrete target-supported instruction definitions.

**Status:** Illustrative and dependent on an earlier "type-based
instruction system" discussion not included here.

------------------------------------------------------------------------

### EX-007 --- Proposed capability classification

**Associated item:** PROP-011

Exact conceptual relationship:

``` text
native on target A
emulatable on target B
unsupported on target C
```

Proposed labels:

``` text
SUPPORTED_NATIVE
SUPPORTED_LOWERED
UNSUPPORTED
```

**Intended semantics:** Express whether a source construct maps directly
to a target, can be compiled through a lowering transformation, or
cannot be represented.

**Status:** Proposed; no formal compatibility contract was defined.

------------------------------------------------------------------------

## 7. Unresolved Questions and Ambiguities

### UNRES-001 --- What should the larger system/framework be called?

**Classification:** Unresolved

The user explicitly asked what the combined LadderText + symbol tables +
data pages system "will be." The assistant recommended not selecting a
final name yet.

Temporary terms proposed:

-   LT Project Model
-   PLC Project Model
-   PLC Project Framework
-   PLC Project IR, for the semantic intermediate representation
    specifically

The relationship between "Project Model," "Framework," and "IR" was not
formalized into naming conventions.

------------------------------------------------------------------------

### UNRES-002 --- Is LadderText definitively limited to LAD source text?

**Classification:** Unresolved project-wide

The assistant proposed this boundary, but the user did not explicitly
accept it in this conversation. Existing project-wide definitions from
other discussions may affect the answer.

------------------------------------------------------------------------

### UNRES-003 --- What is the exact source-project format?

**Classification:** Unresolved

A conceptual directory was shown:

``` text
project/
    project...
    symbols...
    data...
    main.lt
    motor.lt
```

No decisions were made about:

-   directory versus single-file format;
-   file extensions other than illustrative `.lt`;
-   manifest syntax;
-   symbol-table syntax;
-   data-page syntax;
-   POU declaration syntax;
-   inclusion/import mechanisms;
-   project versioning.

------------------------------------------------------------------------

### UNRES-004 --- What belongs in LadderText Core versus generic LAD semantics?

**Classification:** Unresolved

The assistant recommended distinguishing:

-   LT core;
-   generic LAD semantics;
-   project semantics;
-   target-profile/backend behavior.

However, no complete classification table was produced. Existing rules
must be reviewed individually.

------------------------------------------------------------------------

### UNRES-005 --- What is the formal Ladder AST schema?

**Classification:** Unresolved

The conversation identifies a target-neutral Ladder AST as a desired
layer, but does not define:

-   node types;
-   branch representation;
-   Network representation;
-   source spans;
-   invalid/Grid LT representation;
-   power-flow semantics;
-   operand representation;
-   extension nodes;
-   serialization.

------------------------------------------------------------------------

### UNRES-006 --- How should target extensions be represented?

**Classification:** Unresolved

The assistant suggested `TargetInstruction` and capability metadata, but
did not decide whether target-specific constructs should use:

-   explicit extension nodes;
-   namespaced instruction definitions;
-   profile-provided schemas;
-   opaque target payloads;
-   a generic instruction node with typed metadata.

------------------------------------------------------------------------

### UNRES-007 --- What does an "IEC-LAD" profile mean?

**Classification:** Unresolved / Illustrative only

`LT Profile: IEC-LAD` appeared only as an example. No IEC
standard/version, semantics, instruction subset, or conformance
definition was specified. It must not be treated as a decided target
profile.

------------------------------------------------------------------------

### UNRES-008 --- How are target versions and CPU capabilities modeled?

**Classification:** Unresolved

The example separated:

``` text
target = s7-200-smart
profile = 2.8
cpu = ST40
```

but the conversation did not decide:

-   whether profile version equals programming-software version,
    firmware family, language profile, or another version;
-   whether CPU-specific restrictions are part of the profile or a
    separate capability layer;
-   how firmware differences are represented;
-   how compatible ranges are specified.

------------------------------------------------------------------------

### UNRES-009 --- Exact symbol scoping and resolution rules

**Classification:** Unresolved

The local-then-global lookup diagram was illustrative. The conversation
does not establish:

-   local/global shadowing rules;
-   duplicate symbol diagnostics;
-   namespace qualification;
-   symbol aliases;
-   case sensitivity;
-   target-specific address/type compatibility;
-   unresolved symbol representation.

------------------------------------------------------------------------

### UNRES-010 --- Data model and textual data representation

**Classification:** Unresolved

Data pages/blocks were proposed to live outside LT, but no common data
IR or textual data format was defined. `DataText` was explicitly **not**
proposed as a final name.

------------------------------------------------------------------------

### UNRES-011 --- Lossless versus lossy import/export guarantees

**Classification:** Unresolved

The assistant acknowledged that cross-target translation may not be
lossless, but the conversation did not define:

-   round-trip guarantees for native projects;
-   preservation of unknown native metadata;
-   warnings versus errors for lowering;
-   semantic-equivalence requirements;
-   how unsupported constructs are retained during import;
-   whether native extension nodes must survive source round trips.

------------------------------------------------------------------------

### UNRES-012 --- Validation phase ordering

**Classification:** Unresolved

The proposed examples imply:

1.  parse LT;
2.  build AST;
3.  apply target validation;
4.  lower to target model;
5.  serialize.

However, project-level symbol/type resolution and generic LAD semantic
validation were not precisely ordered relative to target validation and
lowering.

------------------------------------------------------------------------

### UNRES-013 --- Whether previously reported S7-200 SMART rules are current project decisions

**Classification:** Unresolved dependency

The assistant described several rules as already established elsewhere,
but this conversation cannot determine whether they were:

-   user-confirmed;
-   assistant proposals;
-   later superseded;
-   experimentally verified;
-   documentation-derived.

They must be reconciled with the original discussions.

------------------------------------------------------------------------

## 8. Cross-Conversation Dependencies

### XDEP-001 --- Prior global symbol table discussion

**Classification:** Cross-conversation dependency

The assistant said:

> "Our global-symbol discussion exposed this already."

This was used to support the proposal that symbol tables should be
project-level resources and that LT can carry unresolved symbolic
operands.

**What is unavailable here:** The actual prior discussion, its exact
symbol-table design, and its decision status.

**Required reconciliation:** Consult the original global-symbol
conversation before treating PROP-007 as consistent with established
project decisions.

------------------------------------------------------------------------

### XDEP-002 --- Prior type-based instruction system

**Classification:** Cross-conversation dependency

The assistant said:

> "This fits particularly well with the type-based instruction system we
> were just discussing."

It then gave:

``` text
type Contact
type Coil
type Box
type Standalone
```

and instruction examples:

``` text
NO
NC
OUT
SET
RESET
NEXT
TON
...
```

**What is unavailable here:** The originating type-system discussion,
exact definitions, whether these names are normative, and whether the
user accepted them.

**Required reconciliation:** Do not elevate these categories to
confirmed architecture solely from this extract.

------------------------------------------------------------------------

### XDEP-003 --- Prior S7-200 SMART validation rules

**Classification:** Cross-conversation dependency

The assistant reported:

``` text
Network first element:
    Contact
    except NEXT

Contact:
    cannot terminate a row

NEXT:
    must stand alone in its Network
```

and said:

> "we already established several"

**What is unavailable here:** Evidence, documentation, experiments, and
user acceptance.

**Required reconciliation:** Verify the original source and determine
whether the new proposal to classify these as S7-200 SMART profile rules
supersedes any earlier language-level classification.

------------------------------------------------------------------------

### XDEP-004 --- Prior wording that treated a target restriction as an LT rule

**Classification:** Cross-conversation dependency / Potential
supersession

The assistant referred to earlier wording such as:

> "LT requires the first instruction in a Network to be a contact."

and proposed revising it to:

> "The S7-200 SMART LT profile requires the first instruction in a
> Network to be a contact, except for permitted standalone instructions
> such as NEXT."

**Significance:** This is potentially a major architectural
reclassification.

**Limitation:** Because the earlier conversation is unavailable here and
the user did not explicitly accept the new wording, this extract cannot
declare the earlier rule superseded project-wide.

------------------------------------------------------------------------

### XDEP-005 --- Siemens project-format reverse engineering

**Classification:** Cross-conversation dependency

The assistant referred to:

> "the actual Siemens project structures we're reverse engineering"

and proposed target-specific types such as:

``` text
Smart200Project
Smart200POU
Smart200SymbolTable
Smart200DataBlock
Smart200LADGrid
...
```

**What is unavailable here:** Actual reverse-engineered structures, file
formats, schemas, or confirmed class names.

**Required reconciliation:** Treat the names above as illustrative
architecture, not established implementation APIs.

------------------------------------------------------------------------

### XDEP-006 --- Existing S7-200 SMART-specific LadderText work

**Classification:** Cross-conversation dependency

The assistant concluded that:

> "we do not have to abandon any of the S7-200 SMART-specific work we've
> already done"

and proposed reclassifying each rule as one of:

-   LT core;
-   generic LAD semantics;
-   project semantics;
-   S7-200 SMART profile/backend behavior.

**What is unavailable here:** The complete set of existing rules and
their current status.

**Required reconciliation:** A future consolidation pass should
inventory earlier rules and classify them individually rather than
assuming this proposed taxonomy has already been adopted.

------------------------------------------------------------------------

## 9. Decision Index

  ------------------------------------------------------------------------------------------
  ID                      Subject                               Status
  ----------------------- ------------------------------------- ----------------------------
  CONF-001                No new architecture explicitly        Confirmed conversation-state
                          accepted in this conversation         finding

  PROP-001                Keep LadderText as textual LAD logic  Proposed

  PROP-002                Separate name/identity for larger     Proposed; final name
                          project system                        unresolved

  PROP-003                Source model → semantic/project IR →  Proposed
                          target-native model                   

  PROP-004                Generic core plus target extensions   Proposed

  PROP-005                Move S7-200 SMART restrictions out of Proposed
                          generic LT grammar                    

  PROP-006                LadderText target profiles            Proposed

  PROP-007                Project/POU-level symbol tables and   Proposed
                          deferred symbol resolution            

  PROP-008                Keep data pages/blocks outside        Proposed
                          LadderText                            

  PROP-009                PLC Project IR between source and     Proposed
                          Siemens-native model                  

  PROP-010                One LT parser feeding multiple PLC    Proposed
                          backends                              

  PROP-011                Explicit native/lowered/unsupported   Proposed
                          capability states                     

  PROP-012                Formalize six architecture components Proposed
                          before more syntax                    

  ALT-REJ-001             Monolithic LT project DSL             Proposed rejection; not
                                                                user-rejected

  ALT-REJ-002             Artificially universal PLC AST        Proposed rejection; not
                                                                user-rejected

  ALT-REJ-003             Siemens restrictions embedded in      Proposed
                          generic LT grammar                    rejection/reclassification

  ALT-REJ-004             Separate LT parser per PLC family     Proposed rejection; not
                                                                user-rejected

  FIND-001                Independent                           Proposed architecture
                          syntax/capability/placement/operand   implication
                          error categories                      

  FIND-002                Deferred symbolic operand resolution  Proposed technical behavior

  FIND-003                Native model distinct from common     Proposed architectural
                          project IR                            finding

  FIND-004                Cross-target translation needs        Proposed technical finding
                          capability semantics                  

  FIND-005                Reported S7-200 SMART restrictions    Observed claim; unverified
                          require external verification         here

  UNRES-001               Name of combined framework            Unresolved

  UNRES-002               Final scope boundary of LadderText    Unresolved project-wide

  UNRES-003               Exact source-project format           Unresolved

  UNRES-004               LT Core vs generic LAD semantics      Unresolved
                          boundary                              

  UNRES-005               Formal Ladder AST schema              Unresolved

  UNRES-006               Target-extension representation       Unresolved

  UNRES-007               Meaning of IEC-LAD profile            Unresolved/illustrative

  UNRES-008               Target/profile/CPU/version modeling   Unresolved

  UNRES-009               Exact symbol scoping rules            Unresolved

  UNRES-010               Data IR/text representation           Unresolved

  UNRES-011               Round-trip/lossiness guarantees       Unresolved

  UNRES-012               Validation phase ordering             Unresolved

  UNRES-013               Status of prior S7-200 SMART rules    Unresolved dependency

  XDEP-001                Prior global symbol discussion        Cross-conversation
                                                                dependency

  XDEP-002                Prior type-based instruction system   Cross-conversation
                                                                dependency

  XDEP-003                Prior S7-200 SMART validation         Cross-conversation
                          findings                              dependency

  XDEP-004                Earlier language-level wording of     Potential cross-conversation
                          target rule                           supersession

  XDEP-005                Siemens project reverse engineering   Cross-conversation
                                                                dependency

  XDEP-006                Existing S7-200 SMART-specific LT     Cross-conversation
                          work                                  dependency
  ------------------------------------------------------------------------------------------

------------------------------------------------------------------------

## 10. Extraction Coverage Audit

### Major-topic verification

The following substantive topics from the visible conversation are
represented in this extract:

-   [x] User's question about whether adding symbols/data changes the
    identity of LadderText.
-   [x] Proposed narrow definition of LadderText as textual LAD logic.
-   [x] Proposed larger project/framework layer and temporary naming.
-   [x] Proposed source model, semantic/project IR, and target-native
    model.
-   [x] Proposed project hierarchy covering target/CPU, POUs, symbols,
    data, and backends.
-   [x] Generic core plus target extensions.
-   [x] Structural instruction categories and capability metadata.
-   [x] Reported S7-200 SMART placement restrictions.
-   [x] Proposed reclassification of target-specific restrictions out of
    LT core grammar.
-   [x] LadderText profile concept and illustrative profiles.
-   [x] Separation of parser errors from target
    capability/placement/operand errors.
-   [x] Symbol-table separation and local/global resolution example.
-   [x] Data-page separation and explicit non-adoption of `DataText` as
    a final name.
-   [x] PLC Project IR and S7-200 SMART native model conversion
    pipeline.
-   [x] Reverse import path from `.smart` to project IR to source
    representations.
-   [x] Multi-vendor backend architecture.
-   [x] Explicit recognition of non-lossless cross-target translation.
-   [x] Proposed `SUPPORTED_NATIVE`, `SUPPORTED_LOWERED`, `UNSUPPORTED`
    states.
-   [x] Recommended six-component architecture formalization.
-   [x] Proposed classification of existing rules into LT core, generic
    LAD semantics, project semantics, and target-specific
    profile/backend behavior.
-   [x] Cross-conversation dependencies and verification limitations.

### Decision-classification verification

No assistant architectural recommendation has been promoted to
**Confirmed** merely because the user did not object. The architecture
remains explicitly marked **Proposed**.

The only `CONF-001` item is a conversation-state finding: no new
architecture was explicitly accepted in the visible exchange.

Approaches criticized by the assistant are labeled **Proposed
rejection**, not **Rejected**, because the user did not explicitly
reject them.

Potential changes to prior rules are not marked as definitive
project-wide supersessions because the originating conversations are
unavailable and the user did not explicitly accept the reclassification
here.

### Syntax/whitespace verification

All substantive code/text diagrams and syntax examples from the
assistant's architectural response have been preserved in fenced blocks
with meaningful indentation retained, including:

-   nested LT examples;
-   project hierarchy;
-   source/IR/backend pipelines;
-   target/profile declaration;
-   symbol lookup flow;
-   reported S7-200 SMART validation rules;
-   capability-state examples.

No syntax example has been silently corrected.

### Contradiction and ambiguity verification

The main potential contradiction is between prior wording reportedly
treating some S7-200 SMART placement restrictions as generic LT rules
and the new proposal to treat them as target-profile rules. This has
been preserved as a potential reclassification rather than silently
resolved.

The use of "already established" by the assistant for prior rules is not
treated as proof within this extract.

### Coverage limitations

The visible conversation is short and consists principally of one user
architecture question and one detailed assistant response. There are no
hidden earlier turns available to this extraction process beyond the
explicit references made in that response.

Accordingly, this file **cannot verify**:

-   the exact design or acceptance status of the prior global symbol
    table work;
-   the exact prior type-based instruction model;
-   the evidence and acceptance status for reported S7-200 SMART LAD
    restrictions;
-   the exact earlier definition of LadderText grammar;
-   the state of Siemens `.smart` reverse engineering;
-   whether later conversations elsewhere accepted, rejected, or
    superseded any proposal recorded here.

Those dependencies are explicitly identified in §8 rather than filled
from outside knowledge.

### Potential omissions

No known substantive LadderText-related content from the visible
conversation was intentionally omitted. Conversational filler was
excluded. Because this is an extraction of the accessible conversation
only, project-wide information existing in other chats is deliberately
absent and must be consolidated separately by Codex.
