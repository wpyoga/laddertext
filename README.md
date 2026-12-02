# LadderText

LadderText (LT) is a textual language for representing PLC ladder logic.

The main goal is to make ladder programs diffable in git and easy to review. A side benefit is that LLMs can read and write them easily. The first target is the Siemens S7-200 SMART family; other PLC families may follow.

This repository defines the LadderText language. It is intended to contain the ==normative==%%what is normative?%% language specification, design rationale, examples, and ==language-conformance fixtures==%%what is this?%%.

Implementations of LadderText—parsers, writers, validators, formatters, PLC project converters, and related tooling—belong in separate projects such as `plctextconv`.

## Status

LadderText is under active design. Syntax and semantics are not yet stable, and the ==normative== specification under `spec/` is still a set of placeholders.

The current state of the design is in [`design/record.md`](design/record.md). It tags every point as confirmed, proposed, observed, or open, and it lists the open items that must be decided before a formal grammar.

## History

The language idea has been mulled over since mid-2026 and the design has been discussed since September 2026:

- **September 2026** — the idea and the first two specification drafts (`design/drafts/`), then contact and coil mnemonics, branch notation, and target-specific placement rules.
- **October 2026** — several rounds on branch syntax, invalid LAD and Grid LT, symbols and the project layer, calls and compiler directives, compound instructions, and the data model.
- **November 2026** — instruction compatibility across the S7-200 family, the repository layout, and a consolidated design record that resolves the contradictions between the earlier discussions.

Each discussion is summarized in [`design/discussions/`](design/discussions/). The summaries are kept as a history of how the design got here, including the ideas that were rejected and why.

## Use of AI

The design discussions were held with AI assistants, initially (and mainly) ChatGPT, and later Claude. The AI assistants proposed alternatives, analyzed them, and wrote much of the text in this repository, including the discussion summaries and the design record.

All design decisions were made by me. Points that I did not explicitly confirm are tagged as proposed or open in the design record. I have manually reviewed the AI output, but it can still contain errors; please report any problem as an issue.

## Repository structure

- `spec/` — normative LadderText language specification.
- `design/` — non-normative design notes, rationale, alternatives, and rejected ideas.
  - `record.md` — the consolidated design record.
  - `discussions/` — summaries of the individual design discussions.
  - `drafts/` — the early specification drafts.
- `examples/` — example LadderText documents. Examples illustrate the specification but do not override it.
- `tests/` — implementation-independent conformance fixtures, to be added as the specification stabilizes.

## Specification authority

The documents under `spec/` are normative unless a section explicitly states otherwise. Material under `design/`, `examples/`, and `tests/` is non-normative unless incorporated by reference from the specification.
