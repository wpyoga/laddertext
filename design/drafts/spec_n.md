# LadderText Specification

**Language:** LadderText
**Abbreviation:** LT
**Status:** Draft
**Target model:** IEC 61131-3 Ladder Diagram, initially targeting Siemens S7-200 SMART

---

## 1. Purpose

LadderText is a textual representation of PLC Ladder Diagram (LAD).

Its purpose is to represent ladder logic in a form that is:

- human-readable;
- easy to generate programmatically;
- suitable for source control and textual comparison;
- structurally close to LAD;
- deterministic to parse;
- independent of the stack operations used by an STL implementation.

LadderText represents **ladder topology**, not the STL instructions that may be generated from that topology.

For example, STL instructions such as:

```text
LPS
LRD
LPP
AENO
```

are implementation details and are not part of LadderText syntax.

---

# 2. Design Principles

## 2.1 LAD semantics

LadderText represents the same fundamental objects as Ladder Diagram:

- contacts
- coils
- instruction boxes
- series connections
- parallel branches
- branch convergence

A LadderText program is therefore convertible to a LAD representation without first treating it as an STL program.

---

## 2.2 Python-inspired syntax

LadderText uses a Python-inspired textual style.

In particular:

- meaningful constructs use words or mnemonic names rather than symbolic operators where practical;
- instructions resemble function calls;
- indentation expresses structure;
- whitespace is deliberately constrained where it affects topology;
- the source should remain readable without graphical ladder rendering.

Examples:

```text
XNO(M0.0)
XNC(M0.1)
OUT(Q0.0)
```

and:

```text
MOV_W(VW100, VW200)
```

The names describe ladder elements or PLC instructions rather than mathematical operators.

---

# 3. Execution Model

A LadderText network follows normal LAD evaluation order.

Conceptually, evaluation proceeds:

1. from left to right through a ladder path, subject to power flow
2. from top to bottom through the network representation
3. through parallel branches in their textual order: from left to right, then each branch one by one
4. from a branch convergence into the common downstream path

Instructions within different branches are therefore evaluated sequentially, not simultaneously.

Any side effects produced by an earlier branch are visible to a later branch in the same PLC scan.

Parallel branching refers to **logical power-flow topology**, not concurrent execution.

---

# 4. Ladder Elements

Contacts, coils, and boxes are all treated as instructions, and written using function-like notation:

```text
INSTRUCTION(argument1, argument2, ...)
```

In general, one can expect a straightforward mapping between the symbols seen on LAD and the instruction name on LT. However, there exist special cases, which are described in the following sections.

## 4.1 Contacts

|   Contact   | Name                                 | LadderText    | Notes |
| :---------: | ------------------------------------ | ------------- | ----- |
|  `-\| \|-`  | Normally Open                        | `XNO(bit)`    |       |
|  `-\|/\|-`  | Normally Closed                      | `XNC(bit)`    |       |
| `-\| I\|-`  | Normally Open Immediate              | `XNOI(bit)`   |       |
| `-\|/I\|-`  | Normally Closed Immediate            | `XNCI(bit)`   |       |
| `-\|==B\|-` | Equal Byte                           | `EQB(byte)`   |       |
| `-\|<>B\|-` | Not Equal Byte                       | `NEB(byte)`   |       |
| `-\|<=B\|-` | Less Than or Equal Byte              | `LEB(byte)`   |       |
| `-\|>=B\|-` | Greater Than or Equal Byte           | `GEB(byte)`   |       |
| `-\|<B\|-`  | Less Than Byte                       | `LTB(byte)`   |       |
| `-\|>B\|-`  | Greater Than Byte                    | `GTB(byte)`   |       |
| `-\|==I\|-` | Equal Integer                        | `EQI(int)`    |       |
| `-\|<>I\|-` | Not Equal Integer                    | `NEI(int)`    |       |
| `-\|<=I\|-` | Less Than or Equal Integer           | `LEI(int)`    |       |
| `-\|>=I\|-` | Greater Than or Equal Integer        | `GEI(int)`    |       |
| `-\|<I\|-`  | Less Than Integer                    | `LTI(int)`    |       |
| `-\|>I\|-`  | Greater Than Integer                 | `GTI(int)`    |       |
| `-\|==D\|-` | Equal Double Integer                 | `EQD(dint)`   |       |
| `-\|<>D\|-` | Not Equal Double Integer             | `NED(dint)`   |       |
| `-\|<=D\|-` | Less Than or Equal Double Integer    | `LED(dint)`   |       |
| `-\|>=D\|-` | Greater Than or Equal Double Integer | `GED(dint)`   |       |
| `-\|<D\|-`  | Less Than Double Integer             | `LTD(dint)`   |       |
| `-\|>D\|-`  | Greater Than Double Integer          | `GTD(dint)`   |       |
| `-\|==R\|-` | Equal Real                           | `EQR(real)`   |       |
| `-\|<>R\|-` | Not Equal Real                       | `NER(real)`   |       |
| `-\|<=R\|-` | Less Than or Equal Real              | `LER(real)`   |       |
| `-\|>=R\|-` | Greater Than or Equal Real           | `GER(real)`   |       |
| `-\|<R\|-`  | Less Than Real                       | `LTR(real)`   |       |
| `-\|>R\|-`  | Greater Than Real                    | `GTR(real)`   |       |
| `-\|==S\|-` | Equal String                         | `EQS(string)` |       |
| `-\|<>S\|-` | Not Equal String                     | `NES(string)` |       |
| `-\|NOT\|-` | Not                                  | `NOT()`       |       |
|  `-\|P\|-`  | Positive Transition                  | `XP()`        |       |
|  `-\|N\|-`  | Negative Transition                  | `XN()`        |       |

## 4.2 Coils

|   Coil    | Name                               | LadderText  | Notes   |
| :-------: | ---------------------------------- | ----------- | ------- |
|  `-( )`   | Output                             | `OUT(bit)`  | Note[1] |
|  `-(I)`   | Output Immediate                   | `OUTI(bit)` |         |
| `-(ALT)`  | Alternating Output                 | `ALT(bit)`  |         |
| `-(ALTP)` | Alternating Output on Pulse        | `ALTP(bit)` |         |
| `-(DISI)` | Disable Interrupts                 | `DISI()`    |         |
| `-(ENI)`  | Enable Interrupts                  | `ENI()`     |         |
| `-(NEXT)` | Next                               | `NEXT()`    |         |
| `-(JMP)`  | Jump to Label                      | `JMP(word)` | Note[2] |
| `-(END)`  | Conditional End of Program (OB1)   | `END()`     |         |
| `-(RET)`  | Conditional Return from Subroutine | `RET()`     |         |
| `-(RETI)` | Conditional Return from Interrupt  | `RETI()`    |         |
|  `-(S)`   | Set                                | `SET(bit)`  |         |
|  `-(R)`   | Reset                              | `RST(bit)`  |         |
|  `-(SI)`  | Set Immediate                      | `SETI(bit)` |         |
|  `-(RI)`  | Reset Immediate                    | `RSTI(bit)` |         |
| `-(SCRE)` | End SCR                            | `SCRE(bit)` |         |
| `-(SCRT)` | Transition SCR                     | `SCRT(bit)` |         |
| `-(STOP)` | Stop                               | `STOP()`    |         |
| `-(WDR)`  | Watchdog Reset                     | `WDR()`     |         |

Notes:

1. Output coil is not `=()`, unlike its STL symbol of `=`.
2. `JMP` takes a `WORD` operand as the label number to jump to, but its value is restricted to 0 through 255.

## 4.3 Instruction Boxes

|      Box      | Name                    | LadderText                  | Notes                     |
| :-----------: | ----------------------- | --------------------------- | ------------------------- |
|   `ADD_DI`    | Add Double Integer      | `ADD_DI(dint,dint,dint)`    | Note[1]                   |
| `ADD_DI (V2)` | Add Double Integer      | `ADD_DI_V2(dint,dint,dint)` | Note[2], Note[3], Note[4] |
|   `MUL_DI`    | Multiply Double Integer | `MUL_DI(dint,dint,dint)`    | Note[1]                   |
| `MUL_DI (V2)` | Multiply Double Integer | `MUL_DI_V2(dint,dint,dint)` | Note[2], Note[3], Note[4] |
|     `LBL`     | Label                   | `LBL(word)`                 | Note[5]                   |

Notes:

1. In S7-200 SMART V3.0 and G2, this is translated into one STL statement -- previously this needs special handling using internal-use temp variables.
2. Instruction labels with `(V2)` are legacy and translated as `xxx_V2` -- V2 is referring to the platform version of 2.8, before V3.0 and G2.
3. Only available in S7-200 SMART V3.0 and G2.
4. LT syntax is the same as the non-V2 version, translates into the same LAD program, but translates into different STL code.
5. `LBL` takes a `WORD` operand as the label number, but its value is restricted to 0 through 255.

## 4.4 Subroutines and Function Blocks

|   Box   | Name             | LadderText                  | Notes                     |
| :-----: | ---------------- | --------------------------- | ------------------------- |
| `SBR_0` | Subroutine_0     | `!SBR_0(arg1,arg2,...)`     | Note[1]                   |
| `FB_0`  | Function_Block_0 | `@FB_0(inst,arg1,arg2,...)` | Note[2], Note[3], Note[4] |

Notes:

1. A subroutine call is identified by the preceding `!` symbol.
2. A function block call is identified by the preceding `@` symbol.
3. The first parameter to a function block call is its instance ID. Internally, this is assigned a value of 0~127.
4. Function Blocks are only available in S7-200 SMART V3.0 and G2.

---

# 6. Operands

## 6.1 Direct operands

PLC addresses may be used directly:

```text
XNO(I0.0)
OUT(Q0.0)
MOV_W(VW100, VW200)
```

The valid address syntax is target-dependent.

---

## 6.2 Symbolic operands

Symbol names may be used wherever the corresponding instruction accepts that operand type.

Example:

```text
XNO(Motor_Run)
OUT(Motor_Enable)
```

Symbol resolution belongs to the target environment rather than the LadderText topology grammar.

---

## 6.3 Local operands

A local or temporary symbol is prefixed with `#`.

Example:

```text
#Temp
```

Usage:

```text
XNO(#Temp)
```

---

## 6.4 Indirect operands

An indirect dereference is prefixed with `*`.

Example:

```text
*DataPtr
```

The precise validity and interpretation of indirect addressing depends on the target instruction and target PLC.

---

# 7. Literals

LadderText supports decimal literals.

Examples:

```text
0
1
100
-123
32767
16#ABCD
2#11001010
```

---

# 8. Series Connections

Sequential ladder elements represent a series path.

Conceptually:

```text
XNO(Start)
        XNC(Stop)
                OUT(Motor)
```

corresponds to a ladder path containing:

```text
Start --| |-- Stop --|/|-- ( Motor )
```

The logical result produced by one element becomes the input power-flow state of the following element.

Thus:

```text
XNO(A)
        XNO(B)
                OUT(C)
```

is logically equivalent to:

```text
C := A AND B
```

subject to normal PLC LAD execution semantics.

The Boolean expression above is explanatory only; LadderText remains a ladder representation rather than an expression language.

---

# 9. Parallel Branches

Parallel ladder branches are represented by indentation together with the branch keywords:

```text
|
END
```

## 9.1 Basic branch

Conceptually, a parallel structure consists of:

```text
| branch-A
| branch-B
END downstream-element
```

The two `|` paths are parallel ladder paths.

Their logical power-flow results are ORed at `END`.

The resulting power flow then enters the downstream element.

---

## 9.2 Minimum number of branches

A parallel structure shall contain at least two branches.

Therefore a structure conceptually equivalent to:

```text
| A
END C
```

is invalid.

There must be at least:

```text
| A
| B
END C
```

---

## 9.3 Convergence

`END` represents the point at which the parallel paths converge.

It does **not** represent another parallel branch.

Given:

```text
| A
| B
= C
```

the topology is:

```text
       +-- A --+
-------+       +-- C --
       +-- B --+
```

and not:

```text
       +-- A --
-------+-- B --
       +-- C --
```

This distinction is fundamental to the LadderText branch grammar.

A convergence may be represented separately from the instruction following it.

Conceptually:

```text
| A
| B
=
    C
```

means the same topology as:

```text
| A
| B
= C
```

The first non-comment, non-blank instruction following a standalone `=` must occur exactly one indentation level deeper than `=`.

For example:

```text
| XNO(A)
| XNO(B)
=
    OUT(C)
```

is valid.

Blank lines and comments may occur between `=` and its downstream instruction without affecting this relationship.

For example:

```text
| XNO(A)
| XNO(B)
=

    // comment syntax TBD

    OUT(C)
```

has the same structural interpretation, assuming the illustrated comment syntax is ultimately selected.

---

# 10. Indentation

Indentation is syntactically significant.

Like Python, LadderText uses indentation to represent structural nesting. In LadderText, however, indentation primarily represents **ladder topology** rather than lexical block scope.

One indentation level is canonically four columns.

Tabs may be accepted for indentation provided that a tab represents at least four columns and its interpretation is unambiguous.

Canonical LadderText should use one consistent indentation style throughout a source file.

Mixed indentation that produces ambiguous topology is invalid.

---

# 12. Nested Topology

Because indentation represents topology, branch structures may themselves contain ladder structures.

A parser shall determine the relationship between elements from:

- their indentation level;
- branch keywords;
- convergence keywords;
- textual ordering.

The resulting topology must be unambiguous.

The complete nested-branch grammar will be formalized after the final branch keyword spelling is selected.

---

# 13. Branch Execution Semantics

Consider two parallel branches:

```text
| BranchA
| BranchB
= Next
```

Their logical topology is parallel, but their execution is sequential.

The execution order is:

```text
BranchA
BranchB
Next
```

while preserving the LAD power-flow state associated with each branch.

Therefore, if `BranchA` performs an operation that modifies PLC memory, `BranchB` may observe that modified value.

The parser, compiler, or translator must not treat parallel LadderText branches as independent or concurrently evaluated Boolean expressions.

---

# 14. Convergence Semantics

For branches having logical results:

```text
R1
R2
...
Rn
```

the convergence produces:

```text
R = R1 | R2 | ... | Rn
```

The common downstream path receives `R` as its incoming power-flow state.

Any instructions executed within the individual branches retain normal PLC scan-order side effects.

---

# 15. Invalid Structures

A LadderText parser shall reject structurally incomplete or ambiguous ladder topology.

Invalid cases include:

### Branch with only one path

```text
| XNO(A)
= OUT(B)
```

Invalid because a parallel structure requires at least two branches.

### Convergence without branches

```text
= OUT(B)
```

Invalid because there is nothing to converge.

### Branch without convergence

```text
| XNO(A)
| XNO(B)
```

Invalid because the parallel topology is incomplete.

### Invalid indentation following standalone convergence

```text
| XNO(A)
| XNO(B)
=
    OUT(C)
```

Invalid if `OUT(C)` is two indentation levels deeper rather than exactly one.

---

# 16. Blank Lines and Comments

Blank lines do not alter ladder topology.

Comments likewise do not alter topology and are ignored when determining structural relationships such as the instruction following a standalone convergence.

For example, given:

```text
END

<comment>

    OUT(C)
```

the parser searches for the next non-blank, non-comment line when determining the downstream element.

> **TBD:** Define the canonical LadderText comment syntax.

---

# 17. Networks

A LadderText program is divided into ladder networks.

Each network represents an independently evaluated LAD network.

Networks execute in program order.

> **TBD:** Define the textual syntax for network declarations, titles, and comments.

The network syntax should remain textual and Python-like rather than reproducing graphical LAD notation.

---

# 18. Control-Flow Instructions

Target PLCs may support constructs such as:

```text
FOR
NEXT
```

These may be represented directly only where they correspond to native LAD constructs supported by the target.

LadderText shall not introduce STL-only stack manipulation instructions merely because the target compiler internally uses them.

For example:

```text
LPS
LRD
LPP
```

must instead be reconstructed as LadderText ladder topology.

---

# 19. Relationship to STL

LadderText is **not textual STL with different mnemonics**.

Consider an STL implementation that requires operations analogous to:

```text
LPS
...
LRD
...
LPP
```

to implement parallel LAD branches.

Those operations describe how a stack-based execution engine realizes the topology.

LadderText instead stores the topology itself.

Therefore:

```text
LAD topology
     ↓
LadderText
```

should be structurally direct, while:

```text
LadderText
     ↓
STL
```

may require generation of stack-management instructions.

The reverse transformation:

```text
STL
     ↓
LadderText
```

requires reconstructing topology from those stack operations rather than preserving them literally.

---

# 20. Relationship to LAD

LadderText should preserve enough information to reconstruct:

- series paths;
- parallel paths;
- branch nesting;
- convergence points;
- contacts;
- coils;
- instruction boxes;
- instruction ordering.

Graphical properties that do not affect program semantics—such as pixel positions, line lengths, or graphical spacing—need not be represented.

Thus LadderText is intended as a **semantic textual serialization of LAD**, not a serialization of the LAD editor canvas.

---

# 21. Canonical Form

A canonical LadderText formatter should produce a deterministic representation of a given ladder program.

Canonicalization should include:

- consistent indentation;
- consistent mnemonic capitalization;
- consistent argument spacing;
- consistent literal formatting;
- consistent branch formatting;
- removal of syntactically irrelevant whitespace.

This allows LadderText to work effectively with:

- Git;
- textual diffs;
- automated code generation;
- automated transformations;
- static analysis.

Semantically identical source should, where practical, normalize to identical canonical LadderText.

---

# 22. Parser Requirements

A conforming parser shall distinguish between:

1. lexical validity;
2. syntactic validity;
3. ladder-topology validity;
4. instruction validity;
5. operand/type validity.

For example:

```text
MOV_W(A, B)
```

may be structurally valid LadderText even if `A` is subsequently found to be an invalid operand for `MOV_W`.

Likewise:

```text
OR XNO(A)
OR XNO(B)
```

contains individually valid instructions but is structurally invalid because its parallel branch never converges.

This separation permits the structural LadderText parser to remain largely independent of the target PLC instruction catalogue.

---

# 23. Translation Model

A LadderText implementation should conceptually process source as:

```text
LadderText source
        ↓
lexical parsing
        ↓
topology parsing
        ↓
Ladder intermediate representation
        ↓
instruction / operand validation
        ↓
target representation
```

Possible targets include:

```text
LadderText → LAD
LadderText → STL
LadderText → PLC project representation
```

When converting STL into LadderText, the process is conceptually:

```text
STL
 ↓
execution / stack analysis
 ↓
reconstructed ladder topology
 ↓
Ladder intermediate representation
 ↓
LadderText
```

This distinction is important because STL stack-management instructions do not have one-to-one LadderText equivalents.

---

# 24. Current Lexical Vocabulary

The following constructs are currently defined or proposed:

| Construct       | Meaning                 | Status               |
| --------------- | ----------------------- | -------------------- |
| `XNO(...)`      | Normally-open contact   | Defined              |
| `XNC(...)`      | Normally-closed contact | Defined              |
| `OUT(...)`      | Output coil             | Defined              |
| `MNEMONIC(...)` | Instruction box         | Defined              |
| `#name`         | Local/temporary symbol  | Defined              |
| `*operand`      | Indirect dereference    | Defined              |
| `OR`            | Parallel branch         | Provisional spelling |
| `END`           | Branch convergence      | Provisional spelling |

The structural vocabulary should preferentially use short alphabetic names analogous to Python keywords and function names rather than punctuation operators.

---

# 25. Items Requiring Final Definition

The following parts remain to be specified before this document becomes a complete normative grammar:

1. final branch keyword names;
2. comment syntax;
3. network declaration syntax;
4. hexadecimal literal syntax;
5. exact identifier grammar;
6. exact direct-address grammar;
7. string and other literal types, if required;
8. instruction argument syntax;
9. nested branch grammar;
10. representation of special coils such as Set/Reset, if supported;
11. representation of LAD control-flow constructs;
12. error-handling and diagnostic requirements;
13. file encoding and line-ending requirements.

These items should be resolved explicitly rather than inferred from Siemens STL syntax.

---

# 26. Example

A simple motor-start network might eventually resemble:

```text
XNC(Stop)
| XNO(Start)
| XNO(Motor)
+
    OUT(Motor)
```

Its topology is:

```text
             +-- Start --+
-- Stop NC --+           +-- Motor coil
             +-- Motor --+
```

The example illustrates the intended LadderText model:

- `XNC` and `XNO` are ladder contacts;
- `OUT` is a ladder coil;
- instruction syntax is function-like;
- words identify structural constructs;
- indentation describes topology;
- the text represents LAD directly rather than exposing STL stack operations.

---

# 27. Specification Status

This document currently defines the **design model and core structural semantics** of LadderText.

It should be considered a **draft language specification**, not yet a complete parser grammar.

The next specification step should be to freeze the lexical and structural grammar—particularly branch syntax, network syntax, comments, identifiers, and indentation—after which the language can be expressed formally in EBNF and accompanied by parser conformance tests.
