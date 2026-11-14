# LadderText — IEC FUNCTION Semantics and POU Modeling — Conversation Archival Extraction

## 1. Conversation Overview

### Scope of this extract

This document archives the LadderText-related technical material available in this conversation. The substantive discussion consists of a user request for a detailed explanation of IEC `FUNCTION`, followed by an assistant response that connected IEC 61131-3 `FUNCTION` semantics to LadderText's possible generic semantic model, S7-200 SMART subroutines, compound instruction lowering, and future multi-PLC-family support.

This is an **archival extraction**, not an authoritative LadderText specification. In particular, most LadderText-specific design statements in the substantive response were assistant recommendations. The user did not explicitly accept or reject those recommendations in this conversation. They are therefore classified as **Proposed** or **Unresolved**, not Confirmed.

### Major technical topics covered

- IEC 61131-3 POU categories:
  - `FUNCTION`
  - `FUNCTION_BLOCK`
  - `PROGRAM`
- The defining semantics of an IEC `FUNCTION`:
  - one function return value;
  - expression-like invocation;
  - lack of persistent function-instance state;
  - distinction between local/temporary storage and persistent instance storage;
  - distinction between statelessness and mathematical purity;
  - structured return types;
  - nested function calls and composability.
- Graphical LAD/FBD representation of functions.
- `EN`/`ENO` as a control-flow/power-flow channel distinct from a function's data result.
- Comparison of IEC `FUNCTION` with:
  - S7-200 SMART SBR;
  - IEC `FUNCTION_BLOCK`;
  - IEC `PROGRAM`;
  - Siemens FC/FB/OB concepts;
  - object-oriented IEC methods.
- Parameter-direction considerations, especially `VAR_IN_OUT`.
- Recursion as a target capability rather than an automatic assumption.
- Proposed LadderText semantic distinctions among:
  - callable procedural units;
  - value-producing operations;
  - stateful instance-bearing units.
- Proposed AST distinction between:
  - `FunctionDefinition`;
  - `FunctionCall`;
  - `ProcedureCall`;
  - `FunctionBlockCall`.
- Relationship between a user-visible function abstraction and LadderText's previously discussed compound-instruction/lowering abstraction.
- A proposed boundary for S7-200 SMART LadderText: generic infrastructure could understand function semantics without necessarily exposing IEC `FUNCTION` in the SMART dialect.

### Source-availability limitation

Only the messages actually present in this conversation are treated as source material. The substantive assistant response explicitly referred to earlier LadderText discussions and prior concepts, including:

- a previously discussed S7-200 SMART SBR comparison;
- a previously discussed "compound/virtual instruction" idea;
- a previously established array-related principle;
- an initial S7-200 SMART v2.8 target;
- future possible S7-1200, CODESYS, or other IEC-oriented dialects.

Those earlier conversations are **not imported into this extract**. Their content and decision status cannot be verified here. Such references are recorded under **Cross-Conversation Dependencies**.

No user message in the accessible conversation explicitly accepted a LadderText design proposal made in the IEC `FUNCTION` explanation. Consequently, there are no new confirmed LadderText language-design decisions attributable solely to this conversation.

---

## 2. Confirmed Decisions

### No new LadderText design decisions were explicitly confirmed in this conversation

There is no accessible user response accepting a particular LadderText representation, AST architecture, POU taxonomy, or S7-200 SMART dialect rule after the assistant's IEC `FUNCTION` analysis.

Accordingly, the following must **not** be treated as confirmed merely because they were stated strongly in the assistant response:

- preserving FUNCTION/procedure/FB distinctions in the LadderText generic model;
- representing `FunctionCall` as an expression in a generic AST;
- keeping compound instructions orthogonal to functions;
- withholding IEC `FUNCTION` from the S7-200 SMART dialect;
- using target-specific lowering or emulation for unsupported semantic constructs.

These are archived below as proposals.

---

## 3. Proposals and Alternatives

### [LT-FUNC-P01] Preserve three independent callable/computational concepts in LadderText

**Classification:** Proposed

**Subject:** Generic semantic distinction among procedures, functions, and stateful instance-bearing units.

The assistant proposed that LadderText preserve three independent concepts:

```text
A. Callable code unit
B. Value-producing operation
C. Stateful instance-bearing code unit
```

The approximate conceptual mapping given was:

```text
                  conceptual role

SBR               callable procedure
IEC FUNCTION      value-producing operation
IEC FB            stateful instance-bearing unit
```

The reasoning was that reducing all three concepts to a generic:

```text
CALL something
```

would discard useful source-language semantics.

In particular:

- a traditional SBR call is procedural/call-oriented;
- an IEC `FUNCTION` call produces a value and can participate directly in expressions;
- an IEC `FUNCTION_BLOCK` invocation acts on a persistent instance with state/history.

**Status note:** This was an assistant recommendation. The user did not explicitly accept it in this conversation.

---

### [LT-FUNC-P02] Model function definitions separately from function-call expressions

**Classification:** Proposed

**Subject:** Generic LadderText AST structure for functions.

The assistant proposed a generic AST distinction between a function definition:

```text
FunctionDefinition
├── name
├── return_type
├── parameters
├── locals
└── body
```

and a function call:

```text
FunctionCall
├── function
├── arguments[]
└── result_type
```

The central proposed semantic rule was:

> `FunctionCall is an EXPRESSION.`

Consequently, a function call could occur anywhere its result datatype is legal, with examples such as:

```text
A + F(B)
```

```text
F(G(X))
```

```text
F(X) > Limit
```

```text
Array[F(Index)]
```

The assistant contrasted this with a proposed procedural-call AST:

```text
ProcedureCall
├── procedure
├── input_arguments[]
├── inout_arguments[]
└── output_arguments[]
```

and an FB invocation AST:

```text
FunctionBlockCall
├── instance
├── inputs[]
└── outputs[]
```

**Rationale:** The AST should preserve the source-level distinction between an expression-valued function call and a statement-like procedure/subroutine call, even if both can lower to similar machine instructions.

**Status note:** Proposed only; not accepted by the user in this conversation.

---

### [LT-FUNC-P03] Do not equate S7-200 SBR with IEC FUNCTION

**Classification:** Proposed

**Subject:** Mapping S7-200 SMART SBR semantics into a generic LadderText model.

The assistant argued that the equivalence:

> `S7-200 SBR = IEC FUNCTION`

would be too strong.

The proposed conceptual distinction was:

```text
S7-200 SBR
     │
     └── callable procedure
```

versus an IEC function as a value-producing operation:

```text
Result := F(A, B)
```

The procedural model was illustrated as:

```text
CALL Hypot
    X := X
    Y := Y
    R => Temp

Hypotenuse := Temp
```

whereas the function model was:

```text
Hypotenuse := Hypot(X, Y)
```

The assistant's reasoning was that these differ at the language-abstraction level even if their generated machine operations can be similar.

**Status note:** This is a proposed interpretation for LadderText architecture. It was not explicitly accepted by the user here.

---

### [LT-FUNC-P04] Keep FUNCTION and compound-instruction/lowering abstractions orthogonal

**Classification:** Proposed

**Subject:** Relationship between a user-visible function and compiler lowering.

The assistant explicitly proposed:

> **"FUNCTION" and "compound instruction" are related abstractions, but they are not the same thing.**

The distinction was:

- a `FUNCTION` is a **user-visible POU abstraction**;
- a compound instruction is a **compiler/lowering abstraction**.

The response used a previously discussed array-indexing example:

```text
ArrayValue := Array[Index]
```

On a target lacking a direct primitive operation, the translator might need to lower that semantic operation into something resembling:

```text
calculate byte offset
+
construct indirect address
+
dereference pointer
+
move value
```

Likewise:

```text
Result := Clamp(Value, Min, Max)
```

could conceptually lower as:

```text
          LT source
              │
              ▼
       semantic operation
         Clamp(...)
              │
              ▼
      compound lowering
      /       |       \
 compare    move     branch
      \       |       /
              ▼
         S7-200 LAD
```

The key orthogonality argument was that a function could itself contain a semantic construct such as:

```text
Array[Index]
```

that independently requires compound lowering.

**Status note:** Proposed only. The existence and exact semantics of the earlier "compound instruction" concept are a cross-conversation dependency and cannot be independently verified here.

---

### [LT-FUNC-P05] Separate generic semantic POU concepts from PLC-family-specific POU kinds

**Classification:** Proposed

**Subject:** Multi-family LadderText architecture.

The assistant proposed distinguishing:

```text
generic semantic POU model
```

from:

```text
PLC-family-specific POU kinds
```

rather than forcing every vendor block type into a single IEC taxonomy.

The argument arose from the observation that Siemens OB/FB/FC/DB architecture and S7-200 SBR semantics do not map perfectly 1:1 onto IEC `PROGRAM`, `FUNCTION_BLOCK`, and `FUNCTION`.

**Tradeoff identified:** A generic model can retain cross-family semantic distinctions, while each target dialect can expose only constructs appropriate to the actual PLC family.

**Status note:** Proposed only.

---

### [LT-FUNC-P06] Generic LadderText may understand FUNCTION even if S7-200 SMART dialect does not expose it

**Classification:** Proposed

**Subject:** Separation between generic LadderText capabilities and SMART-specific syntax.

The assistant proposed the following conceptual architecture:

```text
LT semantic model
        │
        ├── function/value operation
        ├── procedure/subroutine call
        └── instance-bearing FB call
        │
        ▼
target translator
        │
        ├── native mapping, if available
        │
        └── lowering/emulation, if necessary
```

However, the assistant also proposed a boundary:

> LT does **not** need to pretend every target supports IEC FUNCTION natively.

For the initial S7-200 SMART target, the recommendation was that if SMART exposes only SBR-like semantics, its normal LadderText textual representation should normally expose SBR semantics rather than inventing an IEC `FUNCTION` construct.

The stated concern was:

> Otherwise LT starts becoming a higher-level programming language rather than a textual representation of that PLC family's LAD.

At the same time, the assistant proposed that the generic framework could still understand a function abstraction for future S7-1200, CODESYS, or other IEC-oriented dialects.

**Status note:** Proposed only. The user did not confirm the boundary in this conversation.

---

### [LT-FUNC-P07] Treat recursion as a target capability

**Classification:** Proposed

**Subject:** Generic handling of recursive functions.

The assistant noted that IEC capabilities and vendor support vary, and PLC execution imposes practical constraints including:

- deterministic execution time;
- bounded stack/memory;
- watchdog limits;
- real-time scheduling.

The LadderText-specific recommendation was:

> recursion should therefore be treated as a **target capability**, not something implied automatically by introducing a FUNCTION abstraction.

**Status note:** Proposed only.

---

### [LT-FUNC-P08] Do not reduce FUNCTION to "SBR + special return parameter"

**Classification:** Proposed

**Subject:** Parameter and return-value semantics.

The assistant cautioned against inferring from vendor extensions, `VAR_IN_OUT`, or output-like parameters that a function is merely:

```text
SBR + special return parameter
```

The reasoning was that doing so would lose the expression/value-producing semantic distinction that makes an IEC function useful.

**Status note:** Proposed only.

---

## 4. Rejected and Superseded Designs

### No user-confirmed rejected or superseded LadderText design occurred in this conversation

The accessible user messages do not contain an explicit rejection, abandonment, or replacement of a LadderText design.

However, several interpretations were explicitly argued against by the assistant. These are not project-level rejections unless separately accepted elsewhere.

### [LT-FUNC-A01] `S7-200 SBR = IEC FUNCTION`

**Classification:** Unresolved / assistant-opposed interpretation

The assistant stated:

> "This is why I would not define:  
> `S7-200 SBR = IEC FUNCTION.`  
> That equivalence is too strong."

The reasoning was that SBR is fundamentally a callable procedural unit, while IEC `FUNCTION` is fundamentally value-producing and expression-like.

Because the user did not explicitly accept this conclusion in this conversation, it cannot be promoted to **Rejected** at the project level.

---

### [LT-FUNC-A02] Collapse all callable forms into generic `CALL something`

**Classification:** Unresolved / assistant-opposed interpretation

The assistant argued that reducing procedure calls, functions, and FB invocations to:

```text
CALL something
```

would discard useful semantics.

Again, this is an assistant design argument, not an explicitly user-rejected design.

---

### [LT-FUNC-A03] Expose IEC FUNCTION in SMART LadderText regardless of target support

**Classification:** Unresolved / assistant-opposed interpretation

The assistant recommended against automatically introducing IEC `FUNCTION` into the S7-200 SMART dialect simply because the generic framework might understand it.

The concern was preservation of the dialect's role as a textual representation of the PLC family's LAD rather than an unrelated higher-level language.

No user decision followed.

---

## 5. Technical Findings and Implementation Details

The findings in this section primarily concern IEC semantics and their relevance to LadderText modeling. They are recorded because they materially informed the LadderText proposals above.

### [LT-FUNC-F01] IEC FUNCTION is value-producing and expression-like

**Classification:** Observed / technical characterization

The assistant characterized IEC `FUNCTION` as a POU intended to behave like a computation:

- it receives inputs;
- executes an algorithm;
- produces one function return value;
- does not have a persistent instance analogous to a function-block instance.

Example:

```iecst
FUNCTION CelsiusToFahrenheit : REAL
VAR_INPUT
    Celsius : REAL;
END_VAR

CelsiusToFahrenheit := Celsius * 1.8 + 32.0;
END_FUNCTION
```

Invocation:

```iecst
TemperatureF := CelsiusToFahrenheit(TemperatureC);
```

The declaration:

```text
FUNCTION CelsiusToFahrenheit : REAL
```

was explained as meaning that:

```text
CelsiusToFahrenheit(...)
```

is an expression whose result type is `REAL`.

The function's own name is used in the shown syntax to assign its return value:

```iecst
CelsiusToFahrenheit := ...
```

This return-value property was central to the proposed LadderText distinction between a function call and a procedural SBR call.

---

### [LT-FUNC-F02] One function result does not imply one scalar machine value

**Classification:** Observed / technical characterization

The response emphasized that an IEC function has one return value, but that value can itself be structured.

Example type:

```iecst
TYPE Vector2 :
STRUCT
    X : REAL;
    Y : REAL;
END_STRUCT
END_TYPE
```

Example function declaration:

```iecst
FUNCTION Normalize : Vector2
VAR_INPUT
    V : Vector2;
END_VAR
...
END_FUNCTION
```

Invocation:

```text
R := Normalize(V);
```

The single result can then contain fields such as:

```text
R.X
R.Y
```

The assistant listed possible result categories, depending on IEC edition and implementation:

- `BOOL`
- `INT`
- `DINT`
- `REAL`
- enumeration
- array
- structure
- reference/pointer-like type
- another derived datatype

The important semantic distinction was:

> one return value

does not mean:

> one machine word.

---

### [LT-FUNC-F03] FUNCTION lacks persistent function-instance state

**Classification:** Observed / technical characterization

Example:

```iecst
FUNCTION Add : INT
VAR_INPUT
    A : INT;
    B : INT;
END_VAR

Add := A + B;
END_FUNCTION
```

Invocation:

```iecst
X := Add(10, 20);
```

The conceptual model given was that this does not create a persistent object such as:

```text
Add_Instance_17
```

that remains available after the invocation.

The assistant contrasted this with an FB instance:

```iecst
VAR
    Timer1 : TON;
END_VAR
```

where `Timer1` has independent persistent state.

This distinction was used to motivate a generic LadderText separation between stateless value-producing functions and stateful FB instances.

---

### [LT-FUNC-F04] Temporary/local storage is not the same as persistent instance state

**Classification:** Observed / technical characterization

Example:

```iecst
FUNCTION Average3 : REAL
VAR_INPUT
    A : REAL;
    B : REAL;
    C : REAL;
END_VAR

VAR
    Sum : REAL;
END_VAR

Sum := A + B + C;
Average3 := Sum / 3.0;
END_FUNCTION
```

`Sum` is working storage for the invocation. The response cautioned against treating it like a retained field:

```text
Average3.Sum retains the previous invocation's value
```

The conceptual distinction shown was:

```text
FUNCTION invocation
┌──────────────────────────┐
│ Inputs                   │
│ temporary/local storage  │
│ algorithm                │
│ return value             │
└──────────────────────────┘
            │
            ▼
          gone
```

versus:

```text
FUNCTION_BLOCK instance
┌──────────────────────────┐
│ Inputs                   │
│ persistent variables     │◄──── retained across calls
│ temporary variables      │
│ Outputs                  │
│ algorithm                │
└──────────────────────────┘
```

The assistant explicitly noted that physical memory allocation is compiler/platform dependent; a compiler may reuse fixed storage rather than literally allocating a runtime stack frame. The distinction being discussed is language semantics, not physical RAM implementation.

---

### [LT-FUNC-F05] Statelessness and mathematical purity are distinct

**Classification:** Observed / technical characterization

The response distinguished a function's lack of persistent instance state from mathematical purity.

Example:

```iecst
FUNCTION GetAdjustedSpeed : REAL
VAR_INPUT
    Speed : REAL;
END_VAR

GetAdjustedSpeed := Speed * GlobalCorrectionFactor;
END_FUNCTION
```

Even if the function itself has no persistent instance, the result of:

```text
GetAdjustedSpeed(100.0)
```

can vary with `GlobalCorrectionFactor`.

The response summarized three separate concepts:

```text
FUNCTION
    │
    ├── no persistent FUNCTION instance
    │
    ├── produces one function result
    │
    └── may or may not be pure
```

This distinction matters if LadderText later models side effects or optimization assumptions.

---

### [LT-FUNC-F06] Function composition directly represents a computational tree

**Classification:** Observed / technical characterization

Examples included:

```iecst
Output := Clamp(Input, 0.0, 100.0) * Scale;
```

and:

```iecst
Result := SQRT(ABS(Value));
```

and:

```iecst
Output :=
    Clamp(
        Gain * Error,
        MinOutput,
        MaxOutput
    );
```

The response contrasted this with a procedural subroutine style requiring explicit temporary outputs and calls.

The LadderText relevance is that an expression-valued `FunctionCall` node can preserve the computational tree directly.

---

### [LT-FUNC-F07] LAD/FBD can expose function data flow graphically

**Classification:** Observed / technical characterization

A function such as `LIMIT` was represented conceptually as:

```text
        ┌─────────┐
Value --│ IN      │
Min   --│ MIN     │
Max   --│ MAX     │-- Result
        │  LIMIT  │
        └─────────┘
```

Equivalent ST-style expression:

```iecst
Result := LIMIT(Min, Value, Max);
```

A nested expression:

```iecst
Y := MUL(ABS(X), Scale);
```

was shown conceptually as:

```text
X --->[ABS]---+
              |
Scale --------[MUL]---> Y
```

The finding was that graphical function boxes and expression semantics are compatible views of the same value/data-flow relationship.

---

### [LT-FUNC-F08] `EN`/`ENO` is distinct from a function's data result

**Classification:** Observed / technical characterization

The response highlighted a complication in graphical PLC languages: vendor functions/instructions often expose:

- `EN` — enable input;
- `ENO` — enable output.

Conceptual box:

```text
             ┌────────────┐
power ------>| EN      ENO|------> power
A ---------->| A          |
B ---------->| B       OUT|------> Result
             └────────────┘
```

The assistant explicitly distinguished:

```text
function result
```

from:

```text
ENO
```

and described them as separate semantic channels:

```text
control flow: EN ─────────────── ENO
                         │
data flow:       A,B ─── operation ─── Result
```

This was identified as relevant when translating LAD into LadderText.

No concrete LadderText syntax for representing these two channels was decided in this conversation.

---

### [LT-FUNC-F09] Built-in and user-defined functions can share expression semantics

**Classification:** Observed / technical characterization

Examples:

```iecst
X := ABS(Y);
```

versus:

```iecst
X := MyAbs(Y);
```

and:

```iecst
Z := MAX(X, Y);
```

versus:

```iecst
Z := MyMaximum(X, Y);
```

The assistant's abstraction was:

> A user-defined FUNCTION lets the programmer create an operation that behaves syntactically much like a built-in operation.

This observation motivated the proposed relationship between functions and instruction-like semantic operations in LadderText, while still keeping functions distinct from compiler-only compound lowering.

---

### [LT-FUNC-F10] Procedural multiple outputs and structured function results have different composition semantics

**Classification:** Observed / technical characterization

Procedural interface example:

```text
ConvertCoordinates(
    X,
    Y,
    Radius,
    Angle
)
```

with:

```text
IN:
    X
    Y

OUT:
    Radius
    Angle
```

Function-oriented alternative:

```text
Polar := CartesianToPolar(X, Y)
```

where:

```text
Polar
├── Radius
└── Angle
```

The structured result is still one return value.

The assistant noted that, where supported, this enables expressions such as:

```iecst
Magnitude := CartesianToPolar(X, Y).Radius;
```

The point was not that all IEC systems support identical syntax, but that structured function results are semantically composable in a way a procedural multi-output call is not.

---

### [LT-FUNC-F11] Persistent history is a useful heuristic for FUNCTION vs FUNCTION_BLOCK

**Classification:** Observed / design heuristic

A low-pass filter was used:

```text
y[n] = a*x[n] + (1-a)*y[n-1]
```

Because it requires previous output:

```text
y[n-1]
```

the assistant argued that it naturally fits an FB with persistent state.

A simple scaling operation:

```text
y = m*x + b
```

does not require history and naturally fits a function.

The heuristic was:

```text
Does this abstraction need identity/history between invocations?

       no                     yes
        │                      │
        ▼                      ▼
    FUNCTION             FUNCTION_BLOCK
```

The assistant explicitly characterized this as a useful heuristic rather than an absolute rule.

---

### [LT-FUNC-F12] Timers illustrate why stateful instances matter

**Classification:** Observed / technical characterization

IEC `TON` was used as an example of a stateful reusable machine.

Two timer instances:

```iecst
TimerMotor(
    IN := MotorCommand,
    PT := T#5s
);

TimerValve(
    IN := ValveCommand,
    PT := T#2s
);
```

must retain independent timing state:

```text
TimerMotor                 TimerValve
┌──────────────┐          ┌──────────────┐
│ state A      │          │ state B      │
│ ET           │          │ ET           │
│ Q            │          │ Q            │
└──────────────┘          └──────────────┘
```

This supported the semantic distinction between a function call and an instance-bearing FB call.

---

### [LT-FUNC-F13] FUNCTION complexity is not limited to a single primitive operation

**Classification:** Observed / technical characterization

Example:

```iecst
FUNCTION CalculateDoffLength : REAL

VAR_INPUT
    RPM          : REAL;
    Diameter     : REAL;
    SlipFactor   : REAL;
END_VAR

VAR
    Circumference : REAL;
    SurfaceSpeed  : REAL;
END_VAR

Circumference :=
    Diameter * 3.14159265;

SurfaceSpeed :=
    RPM * Circumference;

CalculateDoffLength :=
    SurfaceSpeed * SlipFactor;

END_FUNCTION
```

The assistant noted that a function implementation can contain:

- arithmetic;
- Boolean logic;
- comparisons;
- branches;
- loops;
- calls to other functions;
- conversions;
- substantial algorithms.

The externally visible abstraction remains value-producing:

```text
value := CalculateDoffLength(...)
```

Thus, `FUNCTION` describes interface/execution semantics rather than algorithmic simplicity.

---

### [LT-FUNC-F14] Functions can call functions

**Classification:** Observed / technical characterization

Example:

```iecst
FUNCTION NormalizePercentage : REAL
VAR_INPUT
    Raw : REAL;
    Min : REAL;
    Max : REAL;
END_VAR

NormalizePercentage :=
    Clamp(
        (Raw - Min) / (Max - Min) * 100.0,
        0.0,
        100.0
    );
END_FUNCTION
```

Conceptually:

```text
Raw,Min,Max
    │
    ▼
 normalization arithmetic
    │
    ▼
  Clamp()
    │
    ▼
REAL result
```

The assistant used this to support the idea that nested function calls form a hierarchy/tree of computational abstractions.

---

### [LT-FUNC-F15] `VAR_IN_OUT` can make a function observably side-effecting without giving it persistent instance state

**Classification:** Observed / technical characterization

Conceptual example:

```text
FUNCTION Something : BOOL
VAR_IN_OUT
    Buffer : SomeBuffer;
END_VAR
```

The function can then have two observable effects:

```text
1. return value
2. mutation of Buffer
```

The response emphasized:

```text
purity
    ≠
statelessness
    ≠
single return-value semantics
```

This matters for any future LadderText semantic or optimization model that needs to distinguish expression-valued calls from side-effect-free calls.

---

### [LT-FUNC-F16] IEC METHOD introduces an owning instance/type context

**Classification:** Observed / contextual technical characterization

The assistant noted that modern IEC object-oriented extensions can introduce methods such as:

```text
SomeObject.Calculate(...)
```

and summarized:

```text
FUNCTION
    no owning instance

METHOD
    belongs to some instance/type context

FUNCTION_BLOCK
    defines instance-bearing reusable behavior
```

The response explicitly noted that S7-200 SMART v2.8 does not expose this full modern IEC object model, but that it could matter if LadderText's abstract model is intended eventually to cover newer PLC families.

---

### [LT-FUNC-F17] IEC PROGRAM is application-level, not analogous to a reusable function

**Classification:** Observed / contextual technical characterization

The response gave the conceptual hierarchy:

```text
PLC Resource
│
├── Task / execution configuration
│
└── PROGRAM instance
    │
    ├── machine sequencing
    ├── I/O processing
    ├── calls FBs
    └── calls functions
```

and:

```text
PROGRAM
  │
  ├── coordinates application
  │
  ├── FB instances
  │     ├── Motor1
  │     ├── Motor2
  │     └── PID1
  │
  └── FUNCTION calls
        ├── Scale(...)
        ├── Clamp(...)
        └── Calculate(...)
```

The assistant warned against mapping IEC `PROGRAM` directly to S7-200 `SBR`.

---

### [LT-FUNC-F18] Siemens FC is conceptually closer to IEC FUNCTION than S7-200 SBR is

**Classification:** Observed / comparative technical characterization

The response described Siemens S7-300/400/1200/1500 concepts:

```text
OB
FC
FB
DB
```

and gave the approximate conceptual correspondence:

```text
IEC                    Siemens conceptual analogue

FUNCTION        <----> FC
FUNCTION_BLOCK  <----> FB + instance data
PROGRAM         <----> not a simple 1:1 mapping
```

The assistant explicitly cautioned that even `FUNCTION ↔ FC` should not be treated as language identity because Siemens calling conventions and parameter facilities are not simply identical to the IEC definition.

This comparison was used to support a generic-vs-family-specific LadderText model.

---

### [LT-FUNC-F19] IEC PROGRAM and Siemens OB should not be equated literally

**Classification:** Observed / comparative technical characterization

The response said that, at a broad architectural level, an IEC `PROGRAM` is closer to cyclic/application organization constructs than to a reusable subroutine, but warned:

```text
IEC PROGRAM = Siemens OB
```

should not be treated as a literal equivalence.

The reasoning was that Siemens OB/FB/FC/DB architecture has Siemens-specific execution and storage semantics, while IEC defines language/POU concepts that vendors map differently.

---

## 6. Examples and Edge Cases

This section consolidates the most LadderText-relevant examples without changing their meaningful syntax.

### [LT-FUNC-E01] Function expression versus procedure call

**Classification:** Observed example

Function form:

```text
Z := Max(X, Y)
```

Proposed AST:

```text
Assignment
├── destination: Z
└── value
    └── FunctionCall Max
        ├── X
        └── Y
```

Procedural SBR-like form:

```text
MaxSBR(X, Y, Z)
```

Proposed AST:

```text
ProcedureCall MaxSBR
├── IN X
├── IN Y
└── OUT Z
```

The response noted that these might compile into nearly identical machine operations but are not semantically identical source constructs.

The function form composes directly:

```text
W := Max(X, Y) + 10
```

The procedural form needs an explicit result location:

```text
MaxSBR(X, Y, Temp)
W := Temp + 10
```

A nested function example was:

```text
W := Clamp(
    Scale(Input),
    Min,
    Max
);
```

This example was used to show that function-oriented syntax directly represents a computational tree.

---

### [LT-FUNC-E02] Hypotenuse as function versus SBR

**Classification:** Observed example

Function-style abstraction:

```text
Hypotenuse := Hypot(X, Y)
```

Procedural abstraction:

```text
CALL Hypot
    X := X
    Y := Y
    R => Temp

Hypotenuse := Temp
```

The intended semantic contrast is expression-valued computation versus statement-like procedure invocation.

No exact LadderText syntax was chosen.

---

### [LT-FUNC-E03] Compound lowering of a semantic operation

**Classification:** Proposed example dependent on earlier LadderText discussions

Semantic LT-like operation:

```text
ArrayValue := Array[Index]
```

Potential target lowering:

```text
calculate byte offset
+
construct indirect address
+
dereference pointer
+
move value
```

Another semantic operation:

```text
Result := Clamp(Value, Min, Max)
```

Potential lowering:

```text
          LT source
              │
              ▼
       semantic operation
         Clamp(...)
              │
              ▼
      compound lowering
      /       |       \
 compare    move     branch
      \       |       /
              ▼
         S7-200 LAD
```

The example's purpose was to distinguish source semantics from target primitive instructions.

**Dependency:** The response referred to a previously discussed LadderText array and compound-instruction design. This conversation alone does not establish that design's authoritative status or exact syntax.

---

### [LT-FUNC-E04] Function result and `ENO` are different channels

**Classification:** Observed example

```text
             ┌────────────┐
power ------>| EN      ENO|------> power
A ---------->| A          |
B ---------->| B       OUT|------> Result
             └────────────┘
```

Semantic channels:

```text
control flow: EN ─────────────── ENO
                         │
data flow:       A,B ─── operation ─── Result
```

The unresolved LadderText question is how, if at all, the textual language should encode this distinction for graphical PLC targets.

---

### [LT-FUNC-E05] Structured return versus multiple procedural outputs

**Classification:** Observed example

Procedural interface:

```text
ConvertCoordinates(
    X,
    Y,
    Radius,
    Angle
)
```

with:

```text
IN:
    X
    Y

OUT:
    Radius
    Angle
```

Function interface:

```text
Polar := CartesianToPolar(X, Y)
```

structured result:

```text
Polar
├── Radius
└── Angle
```

Possible compositional use where supported:

```iecst
Magnitude := CartesianToPolar(X, Y).Radius;
```

This example reinforces that "one return value" can still encode multiple logical fields.

---

### [LT-FUNC-E06] Stateful filter versus stateless scale operation

**Classification:** Observed example / design heuristic

Stateful equation:

```text
y[n] = a*x[n] + (1-a)*y[n-1]
```

Because it depends on:

```text
y[n-1]
```

it naturally requires persistent history and was characterized as FB-like.

Stateless equation:

```text
y = m*x + b
```

was characterized as naturally function-like.

The assistant summarized the heuristic:

```text
Does this abstraction need identity/history between invocations?

       no                     yes
        │                      │
        ▼                      ▼
    FUNCTION             FUNCTION_BLOCK
```

---

### [LT-FUNC-E07] Generic POU conceptual hierarchy

**Classification:** Observed explanatory model

```text
                         POU
                          │
          ┌───────────────┼────────────────┐
          │               │                │
      FUNCTION      FUNCTION_BLOCK      PROGRAM
          │               │                │
     computation       reusable         application
          │             machine           logic
          │               │                │
    returns value      instances        execution
          │               │             context
          │          retains state
          │
     expression-like
```

The S7-200 concept was then shown separately:

```text
S7-200 SBR
     │
     └── callable procedure
```

The assistant's point was that SBR does not map cleanly onto exactly one of the IEC POU categories.

---

## 7. Unresolved Questions and Ambiguities

### [LT-FUNC-U01] Should LadderText's generic semantic model formally contain FUNCTION, procedure, and FB as separate node families?

**Classification:** Unresolved

The assistant recommended this separation, but the user did not explicitly accept it.

Questions left open include:

- whether the generic LadderText IR/AST should use these exact categories;
- whether there should instead be a more general callable abstraction with semantic flags;
- how vendor-specific callable types map into that model;
- whether these concepts belong in source syntax, IR only, or both.

---

### [LT-FUNC-U02] Should S7-200 SMART LadderText expose a FUNCTION construct?

**Classification:** Unresolved

The assistant recommended **not** automatically exposing IEC `FUNCTION` in the SMART dialect if the target natively provides only SBR semantics.

The unresolved project decision is whether SMART LadderText is intended to be:

1. a close textual representation of native LAD semantics;
2. a higher-level portable language that may introduce abstractions absent from the target;
3. a layered system supporting both.

The response favored the first approach for normal SMART dialect syntax while permitting richer generic semantics internally, but this was not user-confirmed.

---

### [LT-FUNC-U03] How should `EN`/`ENO` be represented in LadderText?

**Classification:** Unresolved

The discussion established the semantic distinction between:

- the data result of a function/instruction;
- `EN`/`ENO` power/control flow.

It did not establish:

- concrete LadderText syntax;
- whether `ENO` is explicit or implicit;
- how errors or disabled execution propagate;
- whether all function calls can appear as expressions when LAD power flow is involved.

---

### [LT-FUNC-U04] What exact parameter classes should LadderText functions support?

**Classification:** Unresolved

The response discussed:

- ordinary inputs;
- a single return value;
- local variables;
- `VAR_IN_OUT`;
- vendor extensions with output-like parameters.

No LadderText rule was established for:

- `VAR_INPUT`;
- `VAR_OUTPUT`;
- `VAR_IN_OUT`;
- references;
- aliasing;
- copy-in/copy-out versus reference semantics;
- restrictions needed for expression-valued calls.

---

### [LT-FUNC-U05] Should LadderText functions be required to be pure?

**Classification:** Unresolved

The response explicitly distinguished purity from statelessness and noted that IEC functions may access external/global state depending on implementation.

No LadderText rule was chosen regarding:

- global reads;
- global writes;
- I/O access;
- mutation through `IN_OUT`;
- compiler optimization assumptions;
- common-subexpression elimination;
- deterministic reevaluation.

---

### [LT-FUNC-U06] What return types are valid in LadderText functions?

**Classification:** Unresolved

The response explained that IEC function results can conceptually be structured or derived values, not merely scalar words.

No LadderText-specific decision was made about:

- scalar-only returns for some targets;
- structures;
- arrays;
- references/pointers;
- target-specific lowering of aggregate returns.

---

### [LT-FUNC-U07] How should recursive calls be represented and validated?

**Classification:** Unresolved

The assistant proposed treating recursion as a target capability, but no concrete LadderText validation or diagnostic rule was established.

---

### [LT-FUNC-U08] How should a generic function lower to S7-200 SMART if the dialect or IR permits one?

**Classification:** Unresolved

The response proposed the general possibility of native mapping or lowering/emulation but did not define:

- calling convention;
- temporary allocation;
- parameter passing;
- return-value transport;
- nested-call handling;
- recursion prohibition;
- reentrancy;
- scan-cycle behavior;
- debug/source mapping.

---

### [LT-FUNC-U09] Exact status of the previously discussed compound/virtual instruction model

**Classification:** Unresolved / cross-conversation dependency

The response referred to a concept "you've been calling a **compound/virtual instruction**" and treated it as previously discussed.

This conversation does not contain the originating definition or user acceptance. Therefore:

- its exact name;
- syntax;
- IR representation;
- lowering rules;
- whether it is confirmed project-wide

cannot be established from this conversation.

---

### [LT-FUNC-U10] Exact status of prior array-indexing semantics

**Classification:** Unresolved / cross-conversation dependency

The assistant said:

> "That is consistent with the principle you've established for arrays: **LT can expose a useful semantic construct even when the target requires several primitive LAD operations to implement it.**"

This statement explicitly relies on an earlier discussion. The underlying decision is not reproduced or verified here, so this extract does not classify that array principle as newly confirmed.

---

## 8. Cross-Conversation Dependencies

### [LT-FUNC-X01] Earlier S7-200 SMART SBR discussion

**Classification:** Cross-conversation dependency

The assistant wrote:

> "This is the connection to our earlier discussion."

The substantive claim was that S7-200 SBR had previously been discussed in relation to IEC functions/subroutines.

This extract records only the dependency. It does not reconstruct the earlier discussion.

---

### [LT-FUNC-X02] Earlier compound/virtual-instruction discussion

**Classification:** Cross-conversation dependency

The assistant wrote:

> "This is particularly interesting."

and connected IEC functions to:

> "your compound-instruction idea"

as well as the phrase:

> "**compound/virtual instruction**"

The exact prior proposal, decision status, syntax, and implementation design are unavailable within this conversation.

---

### [LT-FUNC-X03] Earlier array semantic/lowering principle

**Classification:** Cross-conversation dependency

The assistant referred to a prior principle that LadderText could expose array indexing even where the target PLC needs multiple primitive operations to implement it.

Example repeated in this conversation:

```text
ArrayValue := Array[Index]
```

This dependency should be checked against the authoritative extract from the earlier array discussion before consolidation.

---

### [LT-FUNC-X04] Initial S7-200 SMART v2.8 target

**Classification:** Cross-conversation dependency / contextual premise

The response said:

> "even though the initial target is only **S7-200 SMART v2.8**."

That target status was not established by a user statement within this conversation itself. It is therefore preserved as a referenced prior project premise rather than a new decision.

---

### [LT-FUNC-X05] Possible future S7-1200, CODESYS, or other IEC-oriented dialects

**Classification:** Proposed future scope / cross-conversation context

The assistant suggested that a generic framework understanding `FUNCTION` semantics could support:

- S7-1200;
- CODESYS;
- other IEC-oriented dialects.

No user commitment to those targets was made here.

---

## 9. Decision Index

| ID | Subject | Status |
|---|---|---|
| LT-FUNC-P01 | Preserve procedure/function/stateful-instance distinctions | Proposed |
| LT-FUNC-P02 | Separate `FunctionDefinition`, `FunctionCall`, `ProcedureCall`, and `FunctionBlockCall` in generic AST | Proposed |
| LT-FUNC-P03 | Do not equate S7-200 SBR with IEC FUNCTION | Proposed |
| LT-FUNC-P04 | Keep FUNCTION and compound-instruction lowering orthogonal | Proposed |
| LT-FUNC-P05 | Separate generic semantic POU model from PLC-family-specific POU kinds | Proposed |
| LT-FUNC-P06 | Generic LT may understand FUNCTION without exposing it in SMART syntax | Proposed |
| LT-FUNC-P07 | Treat recursion as a target capability | Proposed |
| LT-FUNC-P08 | Do not model FUNCTION merely as SBR plus a return parameter | Proposed |
| LT-FUNC-A01 | Interpretation `S7-200 SBR = IEC FUNCTION` | Unresolved / assistant-opposed |
| LT-FUNC-A02 | Collapse all callable forms into `CALL something` | Unresolved / assistant-opposed |
| LT-FUNC-A03 | Always expose IEC FUNCTION in SMART LT | Unresolved / assistant-opposed |
| LT-FUNC-F01 | FUNCTION is value-producing and expression-like | Observed |
| LT-FUNC-F02 | One result can be structured, not merely scalar | Observed |
| LT-FUNC-F03 | FUNCTION lacks persistent function-instance state | Observed |
| LT-FUNC-F04 | Local/temporary storage differs from persistent instance state | Observed |
| LT-FUNC-F05 | Statelessness differs from mathematical purity | Observed |
| LT-FUNC-F06 | Function composition represents computational trees directly | Observed |
| LT-FUNC-F07 | LAD/FBD function boxes expose graphical data flow | Observed |
| LT-FUNC-F08 | `EN`/`ENO` is distinct from a function's data result | Observed |
| LT-FUNC-F09 | Built-in and user-defined functions can share expression semantics | Observed |
| LT-FUNC-F10 | Structured function return differs compositionally from procedural multiple outputs | Observed |
| LT-FUNC-F11 | Identity/history is a useful FUNCTION-vs-FB heuristic | Observed / heuristic |
| LT-FUNC-F12 | Timers illustrate the need for persistent FB instances | Observed |
| LT-FUNC-F13 | FUNCTION may contain substantial algorithms | Observed |
| LT-FUNC-F14 | Functions can compose/nest through calls | Observed |
| LT-FUNC-F15 | `VAR_IN_OUT` can cause side effects without persistent function state | Observed |
| LT-FUNC-F16 | METHOD introduces owning instance/type context | Observed |
| LT-FUNC-F17 | IEC PROGRAM is application-level, not a reusable function | Observed |
| LT-FUNC-F18 | Siemens FC is conceptually closer to IEC FUNCTION than S7-200 SBR | Observed / comparative |
| LT-FUNC-F19 | IEC PROGRAM and Siemens OB are not literal equivalents | Observed / comparative |
| LT-FUNC-U01 | Exact generic callable/POU node taxonomy | Unresolved |
| LT-FUNC-U02 | Whether SMART LT should expose FUNCTION | Unresolved |
| LT-FUNC-U03 | LadderText representation of `EN`/`ENO` | Unresolved |
| LT-FUNC-U04 | Function parameter classes | Unresolved |
| LT-FUNC-U05 | Function purity/side-effect rules | Unresolved |
| LT-FUNC-U06 | Allowed function return types | Unresolved |
| LT-FUNC-U07 | Recursion validation | Unresolved |
| LT-FUNC-U08 | Generic-function lowering to S7-200 SMART | Unresolved |
| LT-FUNC-U09 | Exact compound/virtual-instruction model | Unresolved / dependency |
| LT-FUNC-U10 | Exact prior array-lowering principle | Unresolved / dependency |
| LT-FUNC-X01 | Earlier S7-200 SBR discussion | Cross-conversation dependency |
| LT-FUNC-X02 | Earlier compound/virtual-instruction discussion | Cross-conversation dependency |
| LT-FUNC-X03 | Earlier array semantic/lowering discussion | Cross-conversation dependency |
| LT-FUNC-X04 | S7-200 SMART v2.8 as initial target | Cross-conversation premise |
| LT-FUNC-X05 | Future S7-1200/CODESYS/IEC dialect scope | Proposed future scope |

---

## 10. Extraction Coverage Audit

### Coverage completed

The extract captures all major LadderText-related topics present in the accessible substantive discussion:

- IEC `FUNCTION` semantics insofar as they informed LadderText design;
- the distinction between function return values and procedural outputs;
- persistent versus non-persistent state;
- purity versus statelessness;
- expression composition;
- LAD/FBD data-flow representation;
- `EN`/`ENO` as a separate semantic channel;
- S7-200 SBR comparison;
- FUNCTION vs FUNCTION_BLOCK;
- PROGRAM and Siemens architecture comparisons relevant to generic POU modeling;
- the proposed AST model;
- the proposed generic-vs-target-specific separation;
- the relationship between FUNCTION and compound lowering;
- array-indexing lowering example;
- target-capability treatment of recursion;
- unresolved parameter, side-effect, return-type, lowering, and dialect questions.

### Decision-status verification

No LadderText-specific assistant proposal was promoted to **Confirmed** because the accessible user messages do not explicitly accept those proposals.

No design was marked **Rejected** or **Superseded** at the project level because the user did not explicitly reject or replace a design in this conversation. Assistant statements arguing against certain interpretations are instead labeled as assistant-opposed/unresolved.

### Syntax preservation

The technical examples have been preserved in the formatting and punctuation in which they appeared in the substantive response, except that this archival document groups them by topic rather than reproducing the conversational order verbatim. Examples whose whitespace carries explanatory structure, including ASCII trees and diagrams, remain fenced and whitespace-preserved.

### Contradictions and ambiguity

No explicit user/assistant contradiction over a LadderText design was resolved in this conversation. The primary ambiguity is decision status: the assistant made several strong recommendations, but the user did not subsequently accept or reject them. Those recommendations remain proposals.

### External verification limitation

The IEC technical statements in the assistant response were not accompanied by cited IEC standard clauses or external documentation in this conversation. Therefore this extract records them as technical characterizations made in the discussion; it does **not** independently certify every statement against a particular IEC 61131-3 edition or vendor implementation.

Vendor/edition variability was itself acknowledged in the conversation for areas including:

- recursion;
- parameter directions/extensions;
- structured/reference-like return types;
- methods/object-oriented features;
- Siemens mappings.

These details should be checked against the intended IEC edition and target vendor documentation before becoming normative LadderText rules.

### Cross-conversation limitation

Several statements depend explicitly on prior LadderText conversations. Those prior conversations are not available as source material within this extraction and were not used to fill gaps. In particular, this document cannot independently establish:

- the authoritative definition/status of "compound instruction" or "virtual instruction";
- the exact previously established array syntax or lowering rules;
- the complete earlier S7-200 SBR discussion;
- the project-wide status of S7-200 SMART v2.8 as the initial target;
- whether subsequent conversations changed any of the proposals recorded here.

### Potential omissions

Within the accessible conversation, no known substantive LadderText topic has intentionally been omitted. Generic IEC explanatory material was retained where it materially supports the LadderText modeling discussion. Purely conversational framing was omitted.

Because this is a conversation-local archival extract, it must not be treated as proof that these are the latest project-wide decisions. Later or earlier conversations revisited out of chronological order may supersede or contradict proposals documented here.
