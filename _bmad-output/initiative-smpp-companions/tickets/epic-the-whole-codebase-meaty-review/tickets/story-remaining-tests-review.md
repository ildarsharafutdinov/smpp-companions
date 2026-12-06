---
id: 5
type: story
title: "Remaining-test review"
parent: epic-the-whole-codebase-meaty-review
covers: ["R8"]
okrs: []
invariants: []
context: []
after: [4]
refined: true
hitl: true
risk: low
---

# Remaining-test review

## Description

The tests outside the minimal test set split into two groups — simple and complex — and each group is read: every test understood, simplified where possible, or dropped with a verdict. A person performs the read; the session preps and records. Advances R8.

## Requirements

- **R8 — grouping:** Tests outside the minimal test set shall split into simple and complex groups before review.
- **R8 — group reads:** WHEN each group is reviewed, every test shall end understood, simplified, or dropped with a ledgered verdict.

## Invariants & Boundaries

- Binding invariants: epic Constraints — the review never patches what it reviews; test changes bounce to fix rounds in owning packages.
- Must not change: "outside the minimal set" is defined by story 4's record; no re-cutting it here.

## Verification

| Case / ID | Input / Condition | Expected Observable Output | Check Method |
| --- | --- | --- | --- |
| R8 — grouping | pass start | the two-group split is recorded against story 4's minimal set | file read |
| R8 — group reads | group checklists | every test in both groups carries a verdict; none skipped | ledger read |

Verify: both groups carry complete read verdicts in the ledger.

## References

- parent — `_bmad-output/initiative-smpp-companions/tickets/epic-the-whole-codebase-meaty-review/epic-the-whole-codebase-meaty-review.md`, section Requirements

## Notes

- Decision: 2026-09-30 (carried) — sequenced after the code+tests pass, which defines what "outside the minimal set" means.
