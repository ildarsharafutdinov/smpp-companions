---
id: 4
type: story
title: "Minimal test set and the code+tests read"
parent: epic-the-whole-codebase-meaty-review
covers: ["R7"]
okrs: []
invariants: []
context: ["docs/a-1-carrier-test-plan.md"]
after: [3]
refined: true
hitl: true
risk: low
---

# Minimal test set and the code+tests read

## Description

Determines the minimal test set first, then re-reads each slice of the app together with its tests — the second pass over the same slices story 3 produced. A person performs the read; the session preps and records. Advances R7.

## Requirements

- **R7 — minimal set first:** The minimal test set shall be recorded before the second pass begins.
- **R7 — together:** WHEN each slice is re-read, its code and tests shall be reviewed together with ledgered verdicts.
- **R7 — test-strategy probes:** The test read shall cover the mock/conformance SMSC rigs, TLS/OIDC test vectors, and codec fuzzing of both parsed surfaces.

## Invariants & Boundaries

- Binding invariants: epic Constraints — the review never patches what it reviews; test changes bounce to fix rounds in owning packages.
- Must not change: consumes story 3's slicing verbatim; per-point verdicts rest with the owner.

## Verification

| Case / ID | Input / Condition | Expected Observable Output | Check Method |
| --- | --- | --- | --- |
| R7 — minimal set first | pass start | a recorded minimal-test-set definition exists | file read |
| R7 — together | slice checklist | every slice carries a code+tests verdict; none skipped | ledger read |
| R7 — probes | probe pass | verdict rows for mock/conformance SMSC, TLS/OIDC vectors, codec fuzzing (bind-family parser AND framing decoder) | ledger read + test spot-check |

Verify: the minimal test set is recorded before the pass starts and every slice from story 3 carries a code+tests verdict.

## References

- parent — `_bmad-output/initiative-smpp-companions/tickets/epic-the-whole-codebase-meaty-review/epic-the-whole-codebase-meaty-review.md`, section Requirements
- test plan — `docs/a-1-carrier-test-plan.md`

## Notes

- Decision: 2026-09-30 (carried) — the owner explicitly separated the two passes: code-only first (story 3), code+tests after the minimal set is determined here.
