# LadderText

LadderText (LT) is a textual representation of PLC Ladder Diagram (LAD) programs.

The main goal is to make ladder programs diffable in git. A side benefit is that LLMs can read and write them easily.

The first target is the Siemens S7-200 SMART (Micro/WIN SMART V2.8). Other ladder dialects may follow later.

This is an early idea. Nothing here is stable yet.

## Files

- `spec1.md`, `spec_n.md` — the first two specification drafts. They are already out of date in places (mnemonics, branch syntax).
- `notes/` — summaries of the design discussions, one file per discussion. A later discussion can override an earlier one.
