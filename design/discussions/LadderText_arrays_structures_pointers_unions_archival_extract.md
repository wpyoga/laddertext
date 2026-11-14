# LadderText — Arrays, Structures, Compound Lowering, Pointers, Unions, and Overlapping Storage

## 1. Conversation Overview

This document is an archival extraction of the LadderText-related technical discussion in the accessible conversation. It is not an authoritative LadderText specification and does not merge information from other conversations.

The conversation covered:

- Array access using `[]`.
- Structure/UDT member access using `.`.
- Making these features available on older targets such as S7-200 SMART V2 through LadderText metadata carried in symbol-table comments.
- The intended simplicity of array indexing: an index is a value, whether literal/constant or symbolic.
- The need for compiler-generated temporary memory and multi-element LAD lowering when a target lacks proper native array support.
- The concept of one LadderText line lowering to multiple LAD elements, discussed as a “compound” versus “virtual” instruction.
- Multidimensional array syntax, especially repeated brackets (`A[i][j]`) versus comma indexing (`A[i,j]`).
- Enums, with the user deferring enum access syntax to a separate discussion.
- Type aliases and constrained/subrange types, both questioned as unnecessary or potentially undesirable.
- Existing LadderText pointer syntax: `&Symbol` and `*Pointer`.
- Siemens-family differences in pointer/indirect-addressing syntax.
- Union definitions versus overlapping symbols, including a correction of an earlier conflation.
- Explicit declaration and diagnostics for overlapping storage.
- Potential use of symbol-table directives or a separate symbol-table column for LadderText-specific metadata.
- The origin and correction of an earlier `Union#Member`-style idea.

### Coverage limitation

This extraction is based on the complete conversation content visible in the current chat context. The conversation itself explicitly refers to earlier LadderText decisions—most importantly that pointers were already supported using `&` and `*`. Those earlier conversations are not reproduced here and are therefore recorded only as cross-conversation dependencies, not reconstructed from outside material.

No external web findings are treated as project decisions in this extraction. Where the assistant cited Siemens/IEC-platform behavior during the discussion, those statements are preserved as observed or proposed technical context rather than silently elevated into LadderText requirements.

---

## 2. Confirmed Decisions

### LT-ARR-001 — Array access uses bracket notation

**Status:** Confirmed

**Subject:** Array element syntax

**Technical details**

The user established that LadderText should support arrays using bracket notation:

```text
Array[Index]
```

The index should simply be a **value**. LadderText should not complicate the language by introducing a separate surface-language concept for constant indices versus symbolic indices.

The user stated:

> “Let's not complicate things too much by making the indices constants. It can suffice to just have it be a value, either constant or symbolic. LT is supposed to be simpler than STL.”

Therefore both of the following are instances of the same language construct:

```text
Array[3]
Array[Index]
```

Whether the index can be resolved at compile time or requires runtime address calculation is a compiler/backend matter, not a distinct LadderText syntax category.

**Reasoning**

The goal is to keep LadderText simpler than STL while retaining useful high-level functionality. A literal index and a symbolic index are both values from the programmer's perspective.

**Implementation consequence**

A symbolic index may require substantially more work on targets without native array support; this does not change the LadderText syntax.

---

### LT-STRUCT-001 — Structure/UDT member access uses dot notation

**Status:** Confirmed

**Subject:** Structure/UDT access syntax

**Technical details**

LadderText should support structures/UDTs using `.` member notation.

Examples discussed include:

```text
Motor.Speed
Motor.Status.Running
Motor[3].Speed
Machine.Line[2].Motor[3].Status.Running
```

The same member syntax can naturally apply to a union instance if unions are supported:

```text
U.AsWord
U.AsReal
```

**Reasoning**

Dot notation provides conventional and composable symbolic access and combines naturally with array indexing.

---

### LT-LEGACY-001 — Arrays and structures should also be available on older targets through compiler metadata/lowering

**Status:** Confirmed

**Subject:** Legacy-target support

**Technical details**

The user explicitly required that arrays and structures/UDTs not be limited to PLCs with native support:

> “Those features should also be available for older targets such as S7-200 SMART V2, by the use of compiler directives inside symbol table comments.”

This establishes a target-independent LadderText-level abstraction whose representation on a legacy PLC can be reconstructed or lowered using metadata carried in the native symbol table.

A conceptual mapping discussed for a structure was:

```text
Motor.Running -> V100.0
Motor.Fault   -> V100.1
Motor.Speed   -> VD102
Motor.Current -> VD106
```

For arrays of structures, the compiler would calculate member locations from the array base, element layout, and index.

**Important distinction**

The exact directive grammar was not established in this conversation.

---

### LT-ARR-002 — Symbolic array indexing is worth supporting even when it requires generated temporary state and compound lowering

**Status:** Confirmed

**Subject:** Dynamic/symbolic array indexing on legacy targets

**Technical details**

The user explicitly recognized that a symbolic array index on a target without proper array support cannot always be implemented as a trivial symbolic-address substitution:

> “When targeting a platform without proper array support, even supporting a symbolic array index will take up temporary memory, so this becomes more than just a simple LT -> LAD mapping.”

The compiler may need to:

1. reserve temporary memory for index/address calculation;
2. calculate the effective element location at runtime;
3. use indirect access or other target-specific mechanisms;
4. emit multiple LAD elements for what appears as one LadderText construct.

The user nevertheless explicitly judged this worthwhile:

> “Worth doing since it immensely increases the value of LT.”

**Reasoning**

Symbolic array indexing materially increases LadderText's expressive value and should not be excluded merely because older targets require more complex lowering.

---

### LT-LOWER-001 — LadderText need not preserve a one-line-to-one-LAD-element mapping

**Status:** Confirmed in substance; terminology unresolved

**Subject:** Compound lowering

**Technical details**

The user described the required mechanism as:

> “a compound (or virtual?) instruction -- an instruction that is a single line in LT but multiple elements in LAD.”

This establishes the semantic requirement that a single LadderText construct may expand into multiple target LAD elements.

The assistant proposed the term **compound instruction** rather than **virtual instruction**, because “virtual instruction” can imply a VM/intermediate ISA. The user did not explicitly accept that terminology.

Therefore:

- The multi-element lowering capability is confirmed.
- The canonical term “compound instruction” is only proposed.

A conceptual lowering discussed was:

```text
NO Motor[Index].Running
```

which on a legacy target might require logic equivalent to:

```text
calculate base + Index * sizeof(Motor)
store calculated address/offset in compiler temporary
perform indirect access
use resulting bit as contact condition
```

This is conceptual, not a finalized S7-200 SMART V2 lowering sequence.

---

### LT-ARR-003 — Repeated bracket indexing is preferred for multidimensional/nested arrays

**Status:** Confirmed preference; exact multidimensional type semantics not fully formalized

**Subject:** Multidimensional array syntax

**Technical details**

The user questioned whether LadderText needed comma indexing:

```text
Matrix[Row, Column]
```

and stated:

> “Using the bracket operator in series seems much simpler, does it limit us in any way?”

The analysis concluded that repeated brackets do not impose a fundamental target limitation and naturally compose:

```text
Matrix[Row][Column]
Array3D[i][j][k]
Machine[Line][Station].Motor[MotorNo].Speed
```

Repeated indexing has a simple recursive interpretation:

```text
A          : array[10] of array[20] of INT
A[i]       : array[20] of INT
A[i][j]    : INT
```

The assistant recommended repeated `[]` and found no need for comma syntax. This matches the user's stated preference for simplicity.

**Target support**

Whether the source syntax is `A[i][j]` or `A[i,j]` does not fundamentally alter target capability. A backend can linearize fixed rectangular arrays, for example conceptually:

```text
base + (i * dimension2 + j) * element_size
```

The exact layout convention (e.g. row-major) was used illustratively and was not separately confirmed as a LadderText rule.

---

### LT-PTR-001 — LadderText already supports pointer operations as `&Symbol` and `*Pointer`

**Status:** Confirmed; explicitly identified as a pre-existing decision

**Subject:** Pointer syntax

**Technical details**

The user corrected the assistant:

> “Pointers are already supported, remember? Using & and * operators.”

The user then made the intended syntax more precise:

> “To be more precise: &Symbol and *Pointer.”

Therefore the relevant LadderText forms are:

```text
&Symbol
*Pointer
```

The first obtains/denotes the address of a symbol; the second dereferences a pointer.

This decision predates the current conversation and is therefore also listed under cross-conversation dependencies.

---

### LT-OVERLAP-001 — Programmer-defined overlapping storage must be explicit

**Status:** Confirmed

**Subject:** Overlapping symbols / storage aliasing

**Technical details**

The user stated:

> “I think the programmer needs to be very explicit when they define overlapping storage.”

Independent symbols that overlap in physical memory should therefore not silently alias by default.

The user further required that otherwise:

> “the compiler should at least emit a warning or an error (configurable).”

This establishes:

- intentional overlap must be explicitly declared;
- undeclared overlap must produce a diagnostic;
- warning versus error should be configurable.

The assistant suggested error-by-default, but that default severity was not explicitly accepted by the user.

---

### LT-OVERLAP-002 — Explicit overlap metadata may be represented in the symbol table and serialized as directives

**Status:** Confirmed as an acceptable design direction; exact schema unresolved

**Subject:** Storage-overlap metadata

**Technical details**

The user proposed two possible representations:

> “Maybe use a directive within the symbol table for this. Or have a separate column and convert it into a directive during compilation.”

Thus an LT-native symbol table could potentially contain a dedicated overlap field/column, while compilation/export to a legacy native symbol table could serialize that metadata into the comment field.

A conceptual example proposed by the assistant was:

```text
Symbol          Address    Type     LT metadata
Raw             VD100      DWORD
AsReal          VD100      REAL     overlap=Raw
```

and legacy serialization might resemble:

```text
@LT overlap=Raw
```

The exact syntax `@LT overlap=Raw` is illustrative only and was not confirmed.

---

### LT-UNION-001 — Unions and overlapping symbols are mechanically distinct

**Status:** Confirmed correction

**Subject:** Union semantics versus storage aliasing

**Technical details**

The user explicitly corrected the assistant:

> “Unions and overlapping symbols seem similar in concept, but they are vastly different mechanics. Unions aren't true objects and don't occupy memory. Overlapping symbols are multiple symbols accessing the same memory offset. Recheck your analysis.”

The corrected distinction established in the discussion is:

#### Union definition

A union is a **type/layout definition**. Defining the union itself does not allocate storage.

Conceptually:

```text
UNION U
    D : DWORD
    R : REAL
    B : BYTE[4]
END
```

The union type defines alternative members at overlapping offsets, typically the same base offset.

If an instance is declared, that instance occupies storage:

```text
Value : U
```

Conceptually:

```text
Value
+0  D : DWORD
+0  R : REAL
```

Member access is relative to the instance base:

```text
Value.D
Value.R
```

#### Overlapping symbols

Overlapping symbols are independently named symbols mapped onto intersecting physical storage ranges:

```text
RawValue   VD100
RealValue  VD100
```

or partial overlap:

```text
Whole       VD100
UpperWord   VW100
LowerWord   VW102
Byte1       VB101
```

The overlap arises from storage mapping, not from a union type definition.

**Key consequence**

Union type layout and symbol-storage aliasing must not be treated as the same mechanism.

---

## 3. Proposals and Alternatives

### LT-PROP-001 — Treat `[]` and `.` as composable access operations

**Status:** Proposed

The assistant suggested modeling expressions such as:

```text
Machine.Line[2].Motor[3].Status.Running
```

as a composable access path, conceptually:

```text
Machine
    .Line
    [2]
    .Motor
    [3]
    .Status
    .Running
```

This would allow type resolution to process each operation in sequence.

The user did not explicitly accept an AST representation, so this remains an implementation proposal rather than a confirmed architecture.

---

### LT-PROP-002 — Explicit compiler lowering stage

**Status:** Proposed

Because one LT construct may emit multiple LAD elements, the assistant suggested an architecture resembling:

```text
LT
 ↓ parse
AST
 ↓ semantic/type resolution
Resolved AST
 ↓ target lowering
Target operations + temporaries
 ↓
LAD
```

This was offered as an implementation direction, not established by the user.

---

### LT-PROP-003 — Compiler-owned temporary storage requires explicit allocation rules

**Status:** Proposed / strongly implied requirement

Symbolic indexing on S7-200 SMART V2 may require compiler-generated scratch storage. The assistant identified future design questions:

- which V/M/AC resources the compiler may reserve;
- lifetime and reuse of temporary locations;
- collision avoidance with programmer storage;
- whether and how compiler-generated allocation must survive reversible LT ↔ native-project conversion.

The user established the need for temporary memory but did not resolve these allocation policies.

---

### LT-PROP-004 — Structures, arrays, and logical types should be separated from physical storage mapping

**Status:** Proposed architectural principle

The assistant proposed that:

> “The LT symbol has a logical type and a physical storage mapping.”

Under this model, the same logical construct could map differently by target:

```text
               LadderText logical model
                         |
              +----------+----------+
              |                     |
       modern target            old target
              |                     |
       native ARRAY/UDT       flatten/layout
              |                     |
       symbolic storage        V/M/etc. storage
```

This is consistent with the user's legacy-target requirement, but the exact abstraction was not explicitly adopted in this conversation.

---

### LT-PROP-005 — Metadata in native comments should be viewed as serialization, not necessarily LT's canonical internal representation

**Status:** Proposed

The assistant suggested:

> “Directives in native symbol-table comments are a serialization mechanism for LT metadata, not necessarily LT's canonical representation of that metadata.”

This fits the user's suggestion of a separate symbol-table column that can be converted into a directive during compilation.

The exact LadderText project representation remains unresolved.

---

### LT-PROP-006 — Formal union types can use ordinary `.` member access

**Status:** Proposed, consistent with confirmed syntax

If LadderText supports formal union types, the assistant proposed using the same member operator as structures:

```text
U.AsWord
U.AsReal
```

The distinction between a struct and a union would then be in member layout rather than access syntax:

```text
STRUCT Example
    A : WORD      // offset 0
    B : WORD      // offset 2
END
```

versus:

```text
UNION Example
    A : WORD      // offset 0
    B : DWORD     // offset 0
END
```

No separate union-member operator was established.

---

### LT-PROP-007 — Static union access need not require compound instructions

**Status:** Proposed technical conclusion

After correcting the union/overlap conflation, the assistant noted that a statically addressed union instance can often resolve member addresses at compile time.

For example:

```text
U : SomeUnion
```

with:

```text
U.AsWord
U.AsReal
```

can map to different typed accesses at the same known base address.

Compound lowering is more likely when union/member access is combined with dynamic addressing such as:

```text
*Pointer
Array[Index]
```

This was not explicitly confirmed by the user but follows the corrected mechanics discussed.

---

### LT-PROP-008 — Dynamic union access using accumulator/indirect mechanisms can reuse the compound-lowering facility

**Status:** Proposed / based on user observation

The user stated:

> “Unions can be implemented using overlapping symbols, and dynamic access unions using AC. But this requires compound instructions.”

This statement occurred before the subsequent correction distinguishing unions from overlapping symbols. Therefore the exact phrase “unions can be implemented using overlapping symbols” should not be treated as the final conceptual model.

However, the underlying implementation observation remains relevant: dynamic access/reinterpretation using accumulator/indirect-addressing mechanisms can require generated multi-element logic.

The assistant later generalized the possible compound-lowering facility to cover constructs such as:

```text
Array[Index]
*Pointer
dynamic structured access
some union/reinterpretation operations
```

The exact lowering rules remain unresolved.

---

### LT-PROP-009 — Constants as a separate LadderText feature

**Status:** Proposed, not adopted in this conversation

The assistant initially suggested constants such as:

```text
MAX_MOTORS
MAX_SPEED
DEFAULT_TIMEOUT
```

and use such as:

```text
Motor[MAX_MOTORS]
```

The user subsequently emphasized that array indices should simply be values and should not be complicated by making indices “constants” as a special concept.

This does **not** necessarily reject constants as a general language feature, but this conversation did not establish a separate constants feature.

---

### LT-PROP-010 — Enums via symbol-table directives

**Status:** Partly proposed; discussion explicitly deferred

The user stated:

> “Enums can be implemented in a symbol table directive inside a comment for a constant symbol definition. But how to access the enum is another matter entirely. Let's discuss in a separate chat.”

Thus the implementation idea of encoding enum-related information in symbol-table comment directives was raised by the user, but enum access syntax and full enum semantics were explicitly deferred.

No enum syntax should be inferred from this conversation.

---

## 4. Rejected and Superseded Designs

### LT-REJ-001 — Do not complicate array syntax by distinguishing constant indices from symbolic indices

**Status:** Rejected

The assistant initially emphasized that array indices should be expressions and discussed constant versus dynamic indexing as distinct implementation cases.

The user rejected adding unnecessary conceptual complexity at the language surface:

> “Let's not complicate things too much by making the indices constants. It can suffice to just have it be a value, either constant or symbolic.”

Replacement:

```text
Array[value]
```

where the value may be literal/constant or symbolic. Compile-time versus runtime resolution is a backend concern.

---

### LT-REJ-002 — Comma-based multidimensional indexing is unnecessary unless a later need appears

**Status:** Rejected as unnecessary / superseded by repeated brackets

The syntax:

```text
Matrix[Row, Column]
```

was considered.

The user preferred:

```text
Matrix[Row][Column]
```

because it is simpler.

The discussion found no target-support disadvantage inherent in repeated brackets.

No reason was established to add the comma form.

---

### LT-REJ-003 — Type aliases should not be added merely because larger PLCs support them

**Status:** Rejected for current scope

The assistant initially suggested type aliases such as:

```text
MotorNumber : UINT
Temperature : REAL
```

The user questioned their value:

> “Not sure about the value of Type aliases. Won't that be detrimental, i.e. create confusion?”

The assistant agreed that aliases can obscure the actual representation and concluded that they should be left out unless a concrete LadderText use case later justifies them.

Thus type aliases are not part of the current design established in this conversation.

---

### LT-REJ-004 — Constrained/subrange types should not be included now

**Status:** Rejected for current scope

The assistant suggested bounded/subrange types such as:

```text
Percentage : INT 0..100
```

The user asked whether this meant bounded value types and pointed out the runtime problem:

> “During compilation this can be checked, but it won't be monitored without some (heavy?) overhead during runtime.”

The discussion distinguished:

- compile-time checks where a violation is statically provable;
- runtime enforcement for values only known at runtime.

Runtime enforcement would require generated checks and undefined policy choices such as clamp/fault/reject/diagnostic behavior.

Conclusion in the conversation: do not include constrained/subrange types now.

---

### LT-SUP-001 — Earlier pointer discussion incorrectly treated pointers as a future feature

**Status:** Superseded

The assistant initially said:

> “I would not put pointers/references into core LadderText yet.”

The user corrected this because pointers had already been decided in earlier LadderText work:

> “Pointers are already supported, remember? Using & and * operators.”

The current understanding is:

```text
&Symbol
*Pointer
```

are already LadderText pointer syntax.

---

### LT-SUP-002 — Earlier union analysis conflated unions with overlapping symbols

**Status:** Superseded

The assistant initially suggested that the immediate need might be overlapping symbols rather than formal unions and stated:

> “A union is a type-level construct saying several interpretations deliberately occupy the same storage. An overlapping symbol is a storage-layout property.”

Although that sentence began to distinguish the concepts, the surrounding analysis still treated overlapping-symbol metadata as potentially substituting for union support.

The user explicitly corrected this:

> “Unions and overlapping symbols seem similar in concept, but they are vastly different mechanics. Unions aren't true objects and don't occupy memory. Overlapping symbols are multiple symbols accessing the same memory offset. Recheck your analysis.”

The corrected model is recorded under **LT-UNION-001**.

---

### LT-SUP-003 — `Union#Member` was not validly grounded as union-member syntax

**Status:** Superseded / corrected

The user asked:

> “Your previous Union#Member syntax is interesting though. Where did it come from?”

The assistant explained that it had been carried over from IEC-style type-qualified/typed-literal notation rather than from established union-member syntax.

Examples of the source idea included forms conceptually like:

```text
TypeName#Value
TIME#5s
INT#10
```

The assistant acknowledged that applying this to unions was an overgeneralization.

For actual instance member access, the conventional and currently appropriate form remains:

```text
Value.Member
U.AsDWORD
```

A possible distinction such as:

```text
UnionType#Member
```

for referring to a type-level member was mentioned only as a hypothetical idea. No concrete need was identified, and it was **not adopted**.

---

## 5. Technical Findings and Implementation Details

### LT-FIND-001 — S7-200 / S7-200 SMART uses `&` and `*` for the pointer model relevant to LadderText

**Status:** Observed in the discussion

The user believed S7-200 already used `&` and `*` and asked which Siemens platforms did not.

The assistant confirmed the relevant S7-200 / S7-200 SMART model as:

```text
&VB100
*AC1
*VD200
```

and related it to LadderText's intended:

```text
&Symbol
*Pointer
```

The assistant described `&` as selecting/obtaining an address and `*` as dereferencing a location containing a pointer.

This supports the existing LadderText syntax as especially natural for the S7-200 family.

---

### LT-FIND-002 — Siemens pointer/indirect-addressing notation is not uniform across families

**Status:** Observed technical context; not a LadderText design decision

The discussion identified that Siemens families differ:

- S7-200 / S7-200 SMART uses the `&` / `*` style relevant to this design.
- S5 predates this syntax and uses different indirect-addressing mechanisms, including the historical `DO` mechanism.
- Classic S7-300/400 uses mechanisms including pointer formats, memory/register indirect addressing, AR1/AR2, `P#...`, `ANY`, etc., rather than being simply an `&Symbol` / `*Pointer` environment.
- S7-1200/1500 again differs, with stronger symbolic mechanisms and other facilities.

The project implication proposed by the assistant is that LadderText can retain:

```text
&Symbol
*Pointer
```

as its language-level syntax while individual backends lower those operations according to target capability.

The exact support matrix for every Siemens target was not exhaustively verified within this conversation.

---

### LT-FIND-003 — Repeated indexing composes naturally with nested types

**Status:** Observed / proposed type-model reasoning

Repeated indexing supports a recursive interpretation:

```text
A          : array[10] of array[20] of INT
A[i]       : array[20] of INT
A[i][j]    : INT
```

This allows combinations such as:

```text
ArrayOfStruct[i].Member
Struct.Array[i]
Array2D[i][j]
Array3D[i][j][k]
Struct.Array[i][j].Member
```

The discussion found no inherent target limitation caused by this source syntax.

---

### LT-FIND-004 — Symbolic indexing changes LadderText from a simple textual LAD mapping into a higher-level compilation problem

**Status:** Observed / confirmed consequence

Once:

```text
Array[Index]
```

must work on a target lacking native arrays or convenient indexed symbolic access, the compiler may have to generate:

- effective-address calculations;
- temporary values;
- indirect accesses;
- multiple LAD elements.

Thus LadderText cannot assume:

```text
1 LT instruction == 1 LAD element
```

This is a major architectural consequence of supporting symbolic array indices on older PLCs.

---

### LT-FIND-005 — Union definitions do not themselves allocate memory; instances do

**Status:** Observed / corrected technical finding

The user emphasized that unions are not themselves storage objects.

The corrected analysis treats a union definition analogously to a UDT definition: it specifies a type/layout but does not allocate storage.

An instance of that union does occupy storage, with alternative members mapped relative to the same instance base.

This is distinct from multiple independent symbols being assigned overlapping physical addresses.

---

### LT-FIND-006 — Overlapping symbols may overlap fully or partially

**Status:** Observed

Examples include full aliasing:

```text
RawValue   VD100
RealValue  VD100
```

and partial aliasing:

```text
Whole       VD100
UpperWord   VW100
LowerWord   VW102
Byte1       VB101
```

This reinforces why storage overlap is not equivalent to a union definition: independent symbols can intersect in arbitrary address ranges.

---

### LT-FIND-007 — Static overlap can be detected by physical range intersection

**Status:** Proposed implementation detail

Once symbol storage ranges are known, the compiler can detect accidental overlap conceptually by comparing ranges:

```text
A = [100,104)
B = [102,104)

intersection != ∅
```

The required diagnostic behavior is confirmed by LT-OVERLAP-001; this exact interval-based implementation was proposed rather than mandated.

---

### LT-FIND-008 — Static union member access and dynamic union access have different lowering costs

**Status:** Proposed technical finding

If a union instance has a statically known base address, member access can generally be resolved to a fixed address/type at compile time.

Dynamic access through a pointer, accumulator-based indirection, or symbolic array location may require runtime address calculation and therefore compound lowering.

This distinction became clearer after the union/overlap correction.

---

## 6. Examples and Edge Cases

### 6.1 Basic composable array and structure access

Examples discussed:

```text
Motor.Speed
Motor.Status.Running

Motor[3]
Motor[3].Speed
Machine.Line[2].Motor[3].Status.Running
```

Intended meaning:

- `.` selects a member of a structured value.
- `[]` indexes an array value.
- The operations can be composed.

---

### 6.2 Constant/literal versus symbolic array index

Both should use the same syntax category:

```text
Array[3]
Array[Index]
```

The language should not force the programmer to think in terms of two different indexing constructs.

The backend may nevertheless lower them differently:

- `Array[3]`: often statically resolvable.
- `Array[Index]`: may require runtime calculation and temporary storage.

---

### 6.3 Multidimensional/nested indexing

Preferred:

```text
Matrix[Row][Column]
```

Also naturally extensible:

```text
Array3D[i][j][k]
Machine[Line][Station].Motor[MotorNo].Speed
```

Alternative considered but not needed:

```text
Matrix[Row, Column]
```

---

### 6.4 Conceptual symbolic-index lowering

Source:

```text
NO Motor[Index].Running
```

Possible conceptual work required on a legacy target:

```text
calculate base + Index * sizeof(Motor)
store calculated address/offset in compiler temporary
perform indirect access
use resulting bit as contact condition
```

This is not a finalized LAD sequence and should not be interpreted as one.

---

### 6.5 Pointer syntax

Established LadderText forms:

```text
&Symbol
*Pointer
```

S7-200-family examples discussed:

```text
&VB100
*AC1
*VD200
```

---

### 6.6 Union versus overlapping symbols

Union type concept:

```text
UNION U
    D : DWORD
    R : REAL
    B : BYTE[4]
END
```

Instance:

```text
Value : U
```

Conceptual member layout:

```text
Value
+0  D : DWORD
+0  R : REAL
```

Member access:

```text
Value.D
Value.R
```

Independent overlapping symbols:

```text
RawValue   VD100
RealValue  VD100
```

Partial overlap:

```text
Whole       VD100
UpperWord   VW100
LowerWord   VW102
Byte1       VB101
```

The latter is storage aliasing, not a union type.

---

### 6.7 Struct versus union layout

Illustrative struct:

```text
STRUCT Example
    A : WORD      // offset 0
    B : WORD      // offset 2
END
```

Illustrative union:

```text
UNION Example
    A : WORD      // offset 0
    B : DWORD     // offset 0
END
```

The access operator can remain `.`; the layout rules differ.

---

### 6.8 Overlap metadata

Possible LT-native representation discussed conceptually:

```text
Symbol          Address    Type     LT metadata
Raw             VD100      DWORD
AsReal          VD100      REAL     overlap=Raw
```

Possible legacy comment serialization:

```text
@LT overlap=Raw
```

The exact column names, directive prefix, grammar, and relationship semantics remain unresolved.

---

### 6.9 Corrected `#` idea

The assistant had previously floated or implied a form resembling:

```text
Union#Member
```

This was corrected.

The `#` idea came from typed/type-qualified notation conceptually like:

```text
TypeName#Value
TIME#5s
INT#10
```

It was not grounded in union member access.

Current ordinary member access remains:

```text
Value.Member
U.AsDWORD
```

A hypothetical type-level form:

```text
UnionType#Member
```

was mentioned but not adopted.

---

## 7. Unresolved Questions and Ambiguities

### LT-UNRES-001 — Exact compiler-generated temporary-memory policy

**Status:** Unresolved

Symbolic indexing on legacy targets requires temporary memory, but the conversation did not determine:

- which memory classes may be reserved;
- whether AC registers should be preferred or only used where required;
- how temporary lifetimes are calculated;
- whether temporaries can be reused across networks/instructions;
- how user/compiler memory collisions are prevented;
- how generated temporaries are represented for round-trip import/export.

---

### LT-UNRES-002 — Canonical terminology: “compound instruction” versus “virtual instruction”

**Status:** Unresolved

The user proposed:

> “compound (or virtual?) instruction”

The assistant preferred **compound instruction**, but the term was not explicitly accepted.

The underlying semantics—one LT construct lowering to multiple LAD elements—are established.

---

### LT-UNRES-003 — Exact declaration syntax for arrays, structures, and unions

**Status:** Unresolved

The conversation established access notation but did not establish authoritative declaration grammar.

Examples such as:

```text
Motor[0..7] : MotorData
```

and:

```text
UNION U
    ...
END
```

were illustrative.

They must not be treated as finalized LadderText declaration syntax.

---

### LT-UNRES-004 — Exact multidimensional array type/layout model

**Status:** Unresolved in detail

Repeated brackets are preferred, but the conversation did not fully formalize whether multidimensional arrays are:

- literally nested array types;
- a distinct rectangular array type presented through repeated indexing;
- guaranteed contiguous;
- guaranteed row-major or another layout.

The discussion showed that repeated `[]` is compatible with a nested-array interpretation and does not inherently restrict target support.

---

### LT-UNRES-005 — Enum access syntax and semantics

**Status:** Explicitly deferred

The user stated that enum information could be encoded through a symbol-table directive on a constant symbol definition, but:

> “how to access the enum is another matter entirely. Let's discuss in a separate chat.”

No enum access syntax is established here.

---

### LT-UNRES-006 — Whether formal union types should be included in LadderText

**Status:** Unresolved

The conversation corrected the mechanics of unions and showed that they can be cleanly modeled as type/layout definitions with `.` member access.

However, the user did not explicitly state that formal union declarations must be added to LadderText.

Dynamic union access and accumulator-based implementation were discussed, but no complete union feature was finalized.

---

### LT-UNRES-007 — Exact overlap declaration representation

**Status:** Unresolved

Two user-proposed possibilities remain:

1. a directive in the symbol-table comment;
2. a dedicated symbol-table column that is converted into a directive during compilation/export.

The exact syntax and whether overlap is declared pairwise, by group, by region, or through another mechanism remain open.

---

### LT-UNRES-008 — Default severity for undeclared overlap

**Status:** Unresolved

The user established that undeclared overlap should produce a configurable warning or error.

The assistant suggested error-by-default.

The user did not explicitly choose a default.

---

### LT-UNRES-009 — Exact Siemens backend support for `&Symbol` / `*Pointer`

**Status:** Unresolved at full target-matrix level

The conversation established S7-200/S7-200 SMART relevance and noted that S5, S7-300/400, and S7-1200/1500 use differing indirect-addressing facilities.

A complete per-target lowering/support matrix was not developed.

---

### LT-UNRES-010 — Round-trip metadata requirements

**Status:** Unresolved

The assistant proposed that legacy symbol-table directives contain enough information to reconstruct higher-level access such as:

```text
Motor[3].Speed
```

rather than merely recovering a flattened address such as:

```text
VD124
```

The user required comment directives for legacy support but did not explicitly establish the full reversibility requirement in this conversation.

---

## 8. Cross-Conversation Dependencies

### LT-XDEP-001 — Pointer support was decided before this conversation

The user explicitly referred to an earlier decision:

> “Pointers are already supported, remember? Using & and * operators.”

The precise form was clarified here as:

```text
&Symbol
*Pointer
```

This extraction records that syntax because it was explicitly restated in this conversation, but the original design reasoning and any edge cases from the earlier discussion are not available here.

---

### LT-XDEP-002 — Enum design is intentionally moved to another conversation

The user explicitly deferred enum access semantics:

> “Let's discuss in a separate chat.”

Therefore any later project-wide enum decision may supersede or refine the limited enum observations in this extraction.

---

### LT-XDEP-003 — S7-200 SMART V2 is an important legacy target, but broader target architecture exists elsewhere

This conversation repeatedly uses S7-200 SMART V2 as the key example of a platform where LadderText may need to synthesize higher-level constructs through metadata, indirect addressing, temporaries, and multi-element LAD generation.

Other target-specific LadderText decisions may exist in other conversations and are not imported here.

---

## 9. Decision Index

| ID | Subject | Status |
|---|---|---|
| LT-ARR-001 | `[]` array indexing; index is simply a value | Confirmed |
| LT-STRUCT-001 | `.` structure/UDT member access | Confirmed |
| LT-LEGACY-001 | Arrays/structures on legacy targets via metadata/lowering | Confirmed |
| LT-ARR-002 | Symbolic indexing worth temporary memory/compound lowering | Confirmed |
| LT-LOWER-001 | One LT construct may emit multiple LAD elements | Confirmed in substance; terminology unresolved |
| LT-ARR-003 | Prefer repeated `[][]` indexing over comma form | Confirmed preference |
| LT-PTR-001 | Existing pointer syntax `&Symbol`, `*Pointer` | Confirmed; pre-existing |
| LT-OVERLAP-001 | Intentional storage overlap must be explicit | Confirmed |
| LT-OVERLAP-002 | Overlap metadata in symbol table/directives | Confirmed direction; schema unresolved |
| LT-UNION-001 | Union definitions and overlapping symbols are mechanically distinct | Confirmed correction |
| LT-PROP-001 | Composable access-path AST | Proposed |
| LT-PROP-002 | Explicit target-lowering compiler stage | Proposed |
| LT-PROP-003 | Formal temporary allocation rules | Proposed / implied requirement |
| LT-PROP-004 | Separate logical type from physical storage mapping | Proposed |
| LT-PROP-005 | Native comment directives as metadata serialization | Proposed |
| LT-PROP-006 | Union instance members use `.` | Proposed |
| LT-PROP-007 | Static union access need not be compound | Proposed |
| LT-PROP-008 | Dynamic union/indirect access can reuse compound lowering | Proposed |
| LT-PROP-009 | General constants feature | Proposed; not adopted |
| LT-PROP-010 | Enum metadata via comment directives | Proposed/deferred |
| LT-REJ-001 | Separate language-level constant vs symbolic index concepts | Rejected |
| LT-REJ-002 | Comma multidimensional indexing | Rejected as unnecessary |
| LT-REJ-003 | Type aliases in current scope | Rejected for now |
| LT-REJ-004 | Constrained/subrange types in current scope | Rejected for now |
| LT-SUP-001 | Pointers treated as future feature | Superseded |
| LT-SUP-002 | Union/overlapping-symbol conflation | Superseded |
| LT-SUP-003 | `Union#Member` as union-member syntax | Superseded/corrected |
| LT-FIND-001 | S7-200-family `&` / `*` pointer model | Observed |
| LT-FIND-002 | Siemens indirect-addressing syntax differs by family | Observed |
| LT-FIND-003 | Repeated indexing composes naturally | Observed/proposed reasoning |
| LT-FIND-004 | Symbolic indexing requires higher-level compilation | Observed/confirmed consequence |
| LT-FIND-005 | Union definition allocates no storage; instance does | Observed/corrected |
| LT-FIND-006 | Symbol overlap may be full or partial | Observed |
| LT-FIND-007 | Detect overlap by address-range intersection | Proposed implementation |
| LT-FIND-008 | Static vs dynamic union access have different lowering costs | Proposed technical finding |
| LT-UNRES-001 | Temporary-memory allocation policy | Unresolved |
| LT-UNRES-002 | “compound” vs “virtual” terminology | Unresolved |
| LT-UNRES-003 | Declaration grammar | Unresolved |
| LT-UNRES-004 | Exact multidimensional layout/type model | Unresolved |
| LT-UNRES-005 | Enum access syntax | Deferred |
| LT-UNRES-006 | Whether formal unions are a required LT feature | Unresolved |
| LT-UNRES-007 | Exact overlap declaration schema | Unresolved |
| LT-UNRES-008 | Default overlap diagnostic severity | Unresolved |
| LT-UNRES-009 | Full Siemens pointer backend matrix | Unresolved |
| LT-UNRES-010 | Full round-trip metadata requirements | Unresolved |

---

## 10. Extraction Coverage Audit

### Major topics captured

The extraction includes all major LadderText topics visible in the conversation:

- arrays and `[]`;
- structures/UDTs and `.`;
- symbolic versus literal indexing;
- repeated-bracket multidimensional access;
- legacy S7-200 SMART V2 lowering;
- compiler-generated temporary memory;
- one-to-many LT-to-LAD lowering;
- “compound” versus “virtual” instruction terminology;
- enums and their explicit deferral;
- type aliases and why they were left out;
- constrained/subrange types and runtime-check overhead;
- existing `&Symbol` / `*Pointer` pointer syntax;
- Siemens-family pointer/indirect-addressing differences;
- union mechanics;
- overlapping-symbol mechanics;
- explicit overlap declarations and diagnostics;
- symbol-table directives/columns for metadata;
- correction of the `Union#Member`/`#` idea.

### Confirmed-versus-proposed audit

Care was taken not to elevate assistant suggestions into user-approved decisions. In particular, the following remain proposals or unresolved:

- an explicit AST access-path representation;
- a formal compiler lowering pipeline;
- the term “compound instruction” as canonical terminology;
- exact union declaration syntax;
- formal inclusion of unions as a required LadderText feature;
- error-by-default for accidental overlap;
- the exact `@LT ...` directive grammar;
- the exact multidimensional physical layout;
- full round-trip reconstruction requirements.

### Supersession audit

Three important corrections are explicitly preserved:

1. Array indices should not be split into separate constant/symbolic language constructs.
2. Pointers are not a future feature; `&Symbol` and `*Pointer` were already supported from earlier LadderText work.
3. Unions must not be conflated with overlapping symbols.
4. `Union#Member` was not grounded as actual union-member syntax; `.` remains the appropriate member-access form discussed here.

### Source availability

The accessible conversation appears complete for the messages shown. However:

- earlier conversations containing the original pointer decision are unavailable here;
- the future/separate enum discussion is unavailable by design;
- external Siemens documentation cited by the assistant during the conversation was not re-researched for this archival extraction;
- no project-wide precedence is inferred from this conversation relative to other LadderText conversations.

### Potential omissions

No substantive LadderText topic visible in this conversation was intentionally omitted. Repeated explanations were consolidated where they expressed the same technical point, while corrections and distinct reasoning were retained.

This document should therefore be used as a faithful conversation-level archival input for later consolidation, not as the final LadderText language specification.
