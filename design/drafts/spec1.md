# LadderText (LT) Language Specification

**Version:** 1.0.0
**Target File Extension:** `.lt`
**Target Domain:** Textual representation, code-review format, and compilation mapping for IEC 61131-3 / Siemens Micro/WIN Ladder Diagrams (LAD).

---

## 1. Executive Overview & Design Goals

**LadderText (LT)** is a formal textual representation of graphical Ladder Diagrams (LD) so that it becomes git-diffable. An extra benefit is that LLM-assisted code generation becomes easy.

LT is initially designed for the Siemens S7-200 SMART PLC platform. S7-200 is naturally supported, and S7-200 SMART G2 is also supported. It seems trivial to support other Ladder flavors like IEC 61131-3 LD, Siemens S7-1200/1500 and AB or Beckhoff styles.

The S7-200 SMART PLC platform is based on the S7-200 platform, which had been end-of-life since 2019. It is only offered in emerging markets, such as China and India. It is very similar to the S7-200, but it is not a dead-end product -- in fact, in 2026, Siemens launched the S7-200 SMART G2 in China. The G2 programming environment is still very similar to the original S7-200 SMART.

### Key Design Principles:

- **Indentation-based Grammar:** Similar to how Python does it.
- **Disambiguated Namespace:** Employs strict sigil prefixes for variable scoping (`#`) and callable invocation (`!` for subroutines, `@` for function blocks).
- **Clean Merge Logic:** Features explicit branch entry (`|`) and reconvergence (`+`) tokens to resolve parallel logic ambiguity without graphical routing engines.
- **Compatible with valid Ladder Diagram:** If the program can compile cleanly in the original program editor, then the program can be losslessly converted to and from LT.

---

## 6. Complete POU Reference Example

```lt
#SymbolTable
    VAR_INPUT
        Execute     BOOL
        Port        BYTE
    VAR_OUTPUT
        Done        BOOL
        Error       BYTE
    VAR_TEMP
        Status      WORD

* Network 1: System Initialization & Safety Check
XIC(#Execute)
    LDB>(#Port, 0)
        !ValidatePort(#Port, #Status)
        LDEQ(#Status, 0)
            @ModbusDriver(#Port, #Done, #Error)
    |  XIC(mOverrideBit)
    +
OTE(mSystemReady)

```

---

## 2. POU Structure & Local Symbol Table Syntax

A LadderText file (`.lt`) represents a Program Organization Unit (POU). It consists of two main sections: a **Local Symbol Table Block** at the top, followed by one or more sequential **Network Blocks**.

```lt
#SymbolTable
    [Local Symbol Declarations]

* [Network Title or Identifier]
    [Network Logic Lines]

```

### 2.1 Local Symbol Table Grammar

The local symbol table resides strictly at the top of a POU. It uses 4-space indentations for scope demarcation and whitespace-separated columns (Symbol Name and Data Type). No colons, semicolons, or block-closing tokens are required.

* **Scope Keywords:** `VAR_INPUT`, `VAR_OUTPUT`, `VAR_IN_OUT`, `VAR_TEMP`.
* **Parsing Rule:**
1. Trim whitespace and discard empty or comment lines (`//`).
2. Split the remaining string by contiguous runs of whitespace.
3. Token 1 is the **Symbol Name**; Token 2 is the **Data Type**.


* **Arrays & Ranges:** Declared using bracket notation supporting flexible indexing (e.g., `INT[0..9]`, `BYTE[-2..4]`).
* **No Local Initialization:** Per legacy PLC architectures (e.g., Siemens S7 `VAR_TEMP` memory stacks), local variables inherit stack noise and are initialized explicitly via operational logic (e.g., `MOV_B 0, #AC0save`).

### Example Local Symbol Table:

```lt
#SymbolTable
    VAR_INPUT
        Mode        BOOL
        Baud        DWORD
        Port        BYTE
    VAR_OUTPUT
        Done        BOOL
        Error       BYTE
    VAR_TEMP
        AC0save     DWORD
        Buffer      BYTE[0..15]

```

---

## 3. Network Structure & Logic Execution Rules

Networks follow the local symbol table. Each network represents an independent logic rung or evaluation execution unit.

### 3.1 Network Header Anchor

Networks begin with an asterisk prefix:

```lt
* Network 1: Motor Latch with Overload Trip

```

In platforms allowing custom network titles (e.g., Rockwell / TIA Portal), the text maps directly to the network title. In fixed-number platforms (e.g., Siemens Micro/WIN), the compiler treats the string as a Network Comment.

### 3.2 Line-Oriented Execution & Indentation Depth

LT operates as a multiline, indentation-scoped grammar where **every single contact, coil, instruction, or comparison box resides on its own line**.

* **Series Steps (AND):** Indentation increments by exactly 4 spaces (`4n` spaces, where $n \ge 0$). An indented child line executes if and only if its parent condition evaluates to TRUE (governed by top-of-stack / `EN` state).
* **Parallel Branches (OR):** Denoted by a pipe prefix followed by two spaces (`|  `) at the branch baseline indentation level. Consecutive pipe lines form parallel alternative paths.
* **Branch Reconvergence (Merge):** Marked by a standalone `+` token or an instruction prefixed with `+` at the branch depth baseline. This collapses open parallel legs back into series execution.

### Example Network Logic:

```lt
* Network 1: Motor Latch with Overload Trip
XIC(#Start)
    |  XIC(#MotorLatch)
    +
XIO(#Stop)
XIO(#Overload)
OTE(#MotorCoil)

```

---

## 4. Formal Grammar & Boolean Algebra Mapping

LT maps 1:1 to standard Boolean algebra and PLC stack operations (such as Siemens `ALD` / `OLD` accumulator manipulations).

| LT Structural Element | Logical Role | Boolean Algebra Equivalent | PLC STL Stack Equivalent |
| --- | --- | --- | --- |
| `4-Space Indentation` | Series / Cascade Sequence | Multiplication ($\cdot$) / **AND** | `ALD` / Inline Stack AND |
| `|  ` (Pipe Prefix) | Parallel Branch Path | Addition ($+$) / **OR** | `OLD` / Parallel Stack OR |
| `+` (Plus Token) | Reconvergence Junction | Closing Parenthesis ($)$) | Branch Stack Pop/Collapse |
| `#` Prefix | Local Variable Reference | Symbol Lookup | Local Stack Reference (`L0.0`) |
| `!` Prefix | Subroutine Call | Stateless Execution Jump | `CALL Subroutine` |
| `@` Prefix | Function Block Call | Stateful Instance Jump | `CALL FB, DB` |

### 4.1 Complex Branching Example

```lt
* Network 2: Port Validation & Direct Execution
LDB>(#Port, 1)
    MOVB(mPortError, #Error)
    JMP(255)
NOT
    MOVB(#Port, mModbusPort)

```

**Boolean Evaluation Equivalence:**


$$\text{Output}_1 = (\text{Port} > 1) \cdot \text{MOVB}(\text{mPortError}, \text{Error}) \cdot \text{JMP}(255)$$

$$\text{Output}_2 = \overline{(\text{Port} > 1)} \cdot \text{MOVB}(\text{Port}, \text{mModbusPort})$$

---

## 5. Sigil Rules & Identifier Scoping

To eliminate ambiguity, prevent namespace collisions, and accelerate deterministic lexing, LT enforces explicit sigil conventions:

1. **Local Variables (`#`):**
Local symbols declared in `#SymbolTable` are accessed using `#SymbolName` (e.g., `#Port`, `#Error`). Unprefixed identifiers represent global tags or physical memory addresses (e.g., `mModbusPort`, `I0.0`).
2. **Built-In System Instructions:**
Native Ladder instruction blocks use standard Ladder symbols (e.g., `MOV_B`, `ADD_I`, `XIC`, `TON`, `JMP`) without sigils.
3. **Subroutines (`!`):**
Subroutine calls are invoked with `!SubroutineName(arg1, arg2)`. The `!` sigil signifies a stateless execution jump (Run *now*).
4. **Function Blocks (`@`):**
Function block calls are invoked with `@FunctionBlockName(arg1, arg2)`. The `@` sigil signifies execution bound to stateful instance memory (Run *at* instance block).

---

