---
id: 6
type: story
title: "English docs review and the Russian-copy drop"
parent: epic-the-whole-codebase-meaty-review
covers: ["R9", "R10"]
okrs: []
invariants: []
context: []
after: [5]
refined: true
hitl: true
risk: low
---

# English docs review and the Russian-copy drop

## Description

Reworks README, the sandbox runbooks, and docs/ into plain human prose — short sentences an operator follows without reading any spec — and strips every internal spec reference (AD-n / FR-n / NFR-n / SM-n / CODEC-n style ids). Then deletes the Russian copy outright: docs/ru/, README.ru.md, sandbox/README.ru.md, and the .ru.md runbook twins, with cross-links cleaned. The owner reads the reworked pages to judge the prose bar — that step needs a person. Advances R9 and R10.

## Requirements

- **R9 — plain prose:** The README, runbooks, and docs shall use short plain sentences an operator follows without the specs.
- **R9 — no internal refs:** The README, runbooks, and docs shall carry zero internal spec references.
- **R10 — drop:** The Russian copy shall be deleted — docs/ru/, README.ru.md, sandbox/README.ru.md, and the .ru.md runbook twins.
- **R10 — links:** WHEN the Russian files are gone, no dangling cross-link shall remain anywhere.

## Invariants & Boundaries

- Binding invariants: epic Constraints — English-only edits apply until this story, which deletes the Russian copy outright.
- Must not change: values stay verbatim — config keys, commands, ports, version literals, cipher names; only the prose around them moves. No behavior changes.

## Verification

| Case / ID | Input / Condition | Expected Observable Output | Check Method |
| --- | --- | --- | --- |
| R9 — no internal refs | spec-ref sweep over README, docs/, sandbox/ (exact command in Notes) | zero hits | CLI |
| R9 — plain prose | owner reads README, one runbook, one docs page | follows without opening a spec | human read |
| R10 — drop | Russian-file sweep (exact command in Notes) | empty | CLI |
| R10 — links | grep for ru-surface mentions across the repo | no dangling cross-links | CLI |
| values verbatim | diff review | config keys, commands, ports, versions unchanged | diff read |

Verify: the spec-ref grep over README, docs/, and sandbox/ returns nothing, and no Russian doc path remains in the tree or any link.

## References

- parent — `_bmad-output/initiative-smpp-companions/tickets/epic-the-whole-codebase-meaty-review/epic-the-whole-codebase-meaty-review.md`, section Requirements
- surfaces — `README.md`, `docs/`, `sandbox/README.md`, `sandbox/runbooks/`

## Notes

- Exact checks (copy-clean, outside the table):
  - `grep -rnE '\b(AD|FR|NFR|SM|CODEC|REQ)-?[0-9]' README.md docs/ sandbox/` — expected: zero hits.
  - `git ls-files | grep -E '\.ru\.md|README\.ru\.md|^docs/ru/'` — expected: empty.
- Decision: 2026-12-06 — the Russian copy is dropped, not re-synced (owner); this supersedes the v6 RU-sync-last deferral entry.
- Decision: 2026-09-19 (carried) — docs/, sandbox/, root README are short human-friendly prose; citation chains become references; values verbatim. This story is where that pass completes.
