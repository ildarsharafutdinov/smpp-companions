---
id: 2
type: story
title: "Runbook human walkthrough"
parent: epic-the-whole-codebase-meaty-review
covers: ["R4", "R2"]
okrs: []
invariants: []
context: ["sandbox/README.md", "docs/runbooks.md"]
after: [1]
refined: true
hitl: true
risk: low
---

# Runbook human walkthrough

## Description

The owner walks the operator surface end-to-end on the OWASP-cleaned build: the sandbox §5 host-run recipe once, then all three use-case runbooks (reverse-mode-b, forward-reverse-mode-a, forward-reverse-mode-c), exercising journeys §6.1–6.4 along the way. A person executes every runbook step — that is the deliverable; the session preps each run's rig state, watches outputs, and writes ledger rows live. Creates the single Epic 9 findings ledger. Advances R4 and R2.

## Requirements

- **R4 — host run:** WHEN the owner follows the sandbox §5 host-run recipe, every step shall execute as written or ledger a finding.
- **R4 — runbooks:** WHEN the owner walks each of the three use-case runbooks end-to-end, every journey shall behave as documented or ledger a finding.
- **R4 — status flip:** WHEN the story starts, the README shall read `meaty review` — intro line plus the proxy and sandbox Modules-table cells.
- **R4 — IDE arm:** WHEN the IDE debugger attaches to the host-run JVM, a product-code breakpoint shall hit during a journey.
- **R2 — verdicts:** WHEN a finding lands, its ledger row shall name surface, observation, verdict, and evidence.
- **R2 — single ledger:** WHEN any Epic 9 story records a finding, it shall land in the one epic findings ledger.

## Invariants & Boundaries

- Binding invariants: epic Constraints — the review never patches what it reviews; fixes here are walkthrough-scoped only (English docs/runbook/config text), owner-approved in session.
- Must not change: Russian twins (`docs/ru/`, `README.ru.md`, `.ru.md` runbooks) — untouched; no code/test review passes here (stories 3–5); no CI/publish or performance work.
- Working mode: the owner executes; the session preps, observes, records, and fixes.

## Verification

| Case / ID | Input / Condition | Expected Observable Output | Check Method |
| --- | --- | --- | --- |
| R4 — rig bring-up | `docker compose up -d` (sandbox §4) | all services healthy, §3 port plan holds | compose ps / §8 table on failure |
| R4 — host run | §5.1 secret bootstrap, bootJar + `java -jar` §5.2 | binds couple, §5.3 observations match, logs = documented JSON events | live observation vs `docs/runbooks.md` |
| R4 — journeys §6.1–6.3 | send SMS / MO / enquire_link per runbook | expected wire + log + metric movement | live observation |
| R4 — deny journeys §6.4 | wrong credentials / routing miss | bind_reject on wire + log + counter, per the deny-surface table | live observation |
| R4 — metrics | scrape 127.0.0.1:9090/metrics; Prometheus 9095 | documented series present and moving; target UP | curl / UI |
| R4 — two-instance | second instance (mode A/C runbooks) | second metrics target UP, both instances' series visible | UI |
| R4 — IDE arm | debugger attach on the host-run JVM | a product-code breakpoint hits; state inspects cleanly | IDE session |
| R4 — SIGTERM | `kill <pid>` on host-run proxy | exit 143, shutdown walk order per docs/runbooks.md | process exit + logs |
| R2 — ledger | story close | every finding carries fixed/deferred/declined/needs-research with evidence | ledger read |
| RU untouched | `git diff --stat` over ru surfaces | empty | git |

Verify: the owner completes all four walks with every step either executing as written or carrying a ledgered verdict, and the README reads `meaty review`.

## References

- parent — `_bmad-output/initiative-smpp-companions/tickets/epic-the-whole-codebase-meaty-review/epic-the-whole-codebase-meaty-review.md`, section Requirements
- run surface — `sandbox/README.md` (§3–§9), `sandbox/runbooks/reverse-mode-b.md`, `sandbox/runbooks/forward-reverse-mode-a.md`, `sandbox/runbooks/forward-reverse-mode-c.md`
- oracle — `docs/runbooks.md` (deny-surface table, JSON log-event reference, /metrics reference, shutdown semantics)
- status surface — `README.md`

## Notes

- Decision: owner scope 2026-09-30 carried frozen — §5 host-run recipe once + the three use-case runbooks; §5.5 bridge variant, TRACE PDU dump, and JFR arms are optional per-point decisions, not obligations.
- Decision: README placement 2026-09-30 — a `**Status:** meaty review` line under the intro AND the proxy + sandbox Modules-table cells flip from `**WIP**`.
- The v6 Story 9.1 spec (git show 0a9b064) is the source of record for the frozen scope and the I/O matrix above.
- The two pending 8.2 two-instance observations (second target UP; the N-row scrape formula) settle opportunistically in the mode A/C sessions — per-point decisions, not ACs.
- No written IDE-attach recipe exists in the docs; its absence is itself a candidate ledger finding.
