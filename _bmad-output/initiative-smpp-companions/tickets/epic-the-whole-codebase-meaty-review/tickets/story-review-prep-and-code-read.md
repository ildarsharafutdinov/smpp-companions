---
id: 3
type: story
title: "Review-prep package and the code read"
parent: epic-the-whole-codebase-meaty-review
covers: ["R1", "R3", "R5", "R6"]
okrs: []
invariants: []
context: ["_bmad-output/initiative-smpp-companions/architecture-smpp-companions-2026-07-19/architecture-smpp-companions-2026-07-19.md", "_bmad-output/initiative-smpp-companions/deferred-work.md"]
after: [2]
refined: true
hitl: true
risk: low
---

# Review-prep package and the code read

## Description

Builds the review-prep package — change inventory, hot-spot map, risk annotations, recommended reading order — then the owner reads every sliced part's code against it, deliberately without test review at this stage. The trust-model and security-posture probes run inside the read. A person performs the read; the session slices, preps, and records. Advances R1, R3, R5, and R6.

## Requirements

- **R1 — package ready:** WHEN the code read starts, the prep package shall exist — change inventory, hot-spot map, risk annotations, recommended reading order.
- **R3 — corpus:** The review corpus shall span every epic's code and tests, Epic 8's output included.
- **R5 — every part:** WHEN the app is sliced, every part's code shall be read — none skipped.
- **R5 — verdicts:** WHEN a part is read, simplification, library-replacement, and low-value-drop candidates shall be ledgered with verdicts.
- **R6 — probes:** WHEN the probes run, each named discipline shall receive a pass/fail verdict with evidence — credential-free invariant, fail-closed default, accepted-risk register, parser robustness, mature-crypto discipline.

## Invariants & Boundaries

- Binding invariants: epic Constraints — the review never patches what it reviews; code changes bounce to fix rounds in owning packages.
- Must not change: the standing target is understand / simplify / prefer libraries / drop low-value complexity — per-point improve/defer/research decisions rest with the owner inside the read.
- Working mode: the owner reads; the session slices, preps, records.

## Verification

| Case / ID | Input / Condition | Expected Observable Output | Check Method |
| --- | --- | --- | --- |
| R1 — package | story start | four prep artifacts exist with the epic's output | file read |
| R3 — corpus | corpus definition | every epic's packages listed, Epic 8's output included | checklist vs git history |
| R5 — every part | slice map + ledger | each part has a read verdict row; none skipped | ledger read |
| R5 — verdicts | per-part close | simplification / library-replacement / drop candidates carry verdicts with evidence | ledger read |
| R6 — probes | probe pass | five verdict rows: credential-free, fail-closed, accepted-risk register, parser robustness, mature crypto | ledger read + code spot-check |

Verify: the prep package exists and the ledger shows a completed read verdict for every sliced part, the five probes included.

## References

- parent — `_bmad-output/initiative-smpp-companions/tickets/epic-the-whole-codebase-meaty-review/epic-the-whole-codebase-meaty-review.md`, section Requirements
- architecture — `_bmad-output/initiative-smpp-companions/architecture-smpp-companions-2026-07-19/architecture-smpp-companions-2026-07-19.md` (invariants, accepted-risk register)
- ledger — `_bmad-output/initiative-smpp-companions/deferred-work.md` (probe backlog)
- policy — `docs/cipher-allowlist-policy.md` (mature-crypto discipline reference)

## Notes

- Decision: 2026-12-06 — the prep package folds into this story (its consumer); the package alone is not a verifiable outcome.
- Decision: 2026-09-30 (carried) — code-only here; tests are deliberately out until story 4 defines the minimal set.
