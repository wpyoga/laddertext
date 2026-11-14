# LadderText

LadderText (LT) is a textual language for representing PLC ladder logic.

This repository defines the LadderText language. It is intended to contain the normative language specification, design rationale, examples, and language-conformance fixtures.

Implementations of LadderText—parsers, writers, validators, formatters, PLC project converters, and related tooling—belong in separate projects such as `plctextconv`.

## Repository structure

- `spec/` — normative LadderText language specification.
- `design/` — non-normative design notes, rationale, alternatives, and rejected ideas.
- `examples/` — example LadderText documents. Examples illustrate the specification but do not override it.
- `tests/` — implementation-independent conformance fixtures, to be added as the specification stabilizes.

## Status

LadderText is under active design. Syntax and semantics are not yet stable.

## Specification authority

The documents under `spec/` are normative unless a section explicitly states otherwise. Material under `design/`, `examples/`, and `tests/` is non-normative unless incorporated by reference from the specification.
