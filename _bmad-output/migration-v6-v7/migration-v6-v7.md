---
type: migration
title: "v6 → v7 — smpp-companions planning and implementation artifacts into the initiative layout"
status: done
created: 2026-12-06
---

# Migration plan: v6 → v7 ticket tree

Backup: `.v6-v7-migration-backup-20261206-1025/` (full copies of `_bmad/` and `_bmad-output/`, 73/73 files verified; self-ignoring `.gitignore`; never committed).

## Answers

| Question | Answer |
|---|---|
| Sources right? Any elsewhere? | Yes; none elsewhere. `brainstorming/brainstorm-smpp-security-proxy-2026-07-18/` is initiative-owned and moves in. |
| Workspace (own git history / other repos) | **No** — store stays inside this repo; every move is a `git mv`, history follows. |
| `observability-audit-2026-09-19.md` (unrecognized) | Move unchanged to the initiative root, beside `deferred-work.md`. |
| Fold unstarted stories' files into entries? | Yes (default). Applies to **7-1 only** — the one non-`done` story (`ready-for-dev`). |
| Stories in progress / in review — finish in v6 first? | None exist. 7-1 is `ready-for-dev` (folds); epic 9 is `backlog` with no stories in-tree. |
| Epic slugs | Pre-em-dash title head, kebab-case (e.g. `epic-foundation`); full titles kept in the epic envelopes. |

**Flags:** `epics.md` defines no `### Story N.M:` sections (only the `{{N}}.{{M}}` template stub) — every entry below is written from its build record + tracker key, per the no-matching-heading rule. Epic 9's reverted Story 9.1 spec (runbook human walkthrough) lives in git history (`git show 0a9b064:...`); epic 9 enters empty and is re-planned with Sofia when opened.

## Target tree

```
_bmad-output/
  initiative-smpp-companions/
    initiative-smpp-companions.md          # envelope; R1–R19 from the 19 FRs
    prd-smpp-companions-2026-07-18/        # moved whole, name kept
    brief-smpp-companions-2026-07-18/
    architecture-smpp-companions-2026-07-19/
    brainstorm-smpp-security-proxy-2026-07-18/
    implementation-readiness-report-2026-07-23.md
    sprint-change-proposal-2026-09-19.md
    deferred-work.md
    observability-audit-2026-09-19.md
    tickets/
      tickets.toml                          # 9 [[epic]] entries, build order 1–9, after-chain
      epic-foundation/ … epic-the-whole-codebase-meaty-review/
        epic-<slug>.md
        epic-foundation-retrospective.md    # from epic-1-retro-2026-08-08.md
        tickets/tickets.toml                # [[entry]] per story
        tickets/story-<slug>-plan.md        # done stories' build records
    archive-v6/                             # epics.md, sprint-status.yaml, 6× epic-N-context.md, 7-1 file
  backlog/           (.gitkeep)
  archive/           (.gitkeep)
  party-mode/        # stays
  test-artifacts/    # stays (TEA-owned; modules.tea.test_artifacts unaffected — outside renamed folder)
  migration-v6-v7/   # this plan
```

## Initiative envelope and epic covers

Requirements `R1`–`R19`, one per FR in inventory order, each line `R<n> (FR-<code>): <epics.md inventory line>`. Epic `covers` from the coverage map: E1 {R4, R15, R16} (FR-TRANSIT-4, FR-DEPLOY-2, FR-DEPLOY-3), E2 {R1–R3}, E3 {R5–R12}, E4 {R18, R19}, E5 {R13, R15}, E6/E7/E9 {} (NFR/process-driven — noted in their envelopes). `after` chain from the stated dependency graph: E2←E1, E3←E2, E4←E3, E5←E4, E6←E5, E7←E5, E8←E5+E6, E9←E8; execution-priority note (E6→E8→E9→E7) recorded in the initiative Notes.

## Story mapping (all 22)

| Epic | id | slug | v6 status | v7 status | Record fate |
|---|---|---|---|---|---|
| 1 done | 1 | gradle-two-module-substrate-and-ci-scaffold | done | done | plan |
| 1 | 2 | smpp-3-4-codec | done | done | plan |
| 1 | 3 | config-matrix | done | done | plan |
| 1 | 4 | compile-time-null-safety-enforcement | done | done | plan |
| 2 done | 1 | security-port-contract-validation-slice | done | done | plan |
| 2 | 2 | stateless-relay-and-a1-session-affinity-smoke | done | done | plan |
| 3 done | 2 | oidc-ropc-bind-adjudicator | done | done | plan |
| 3 | 3 | tls-modes-and-forward-acceptor | done | done | plan |
| 3 | 4 | relay-refactoring-round | done | done | plan |
| 4 done | 1 | structured-logs-and-loopback-metrics | done | done | plan |
| 4 | 2 | graceful-shutdown-deny-on-live-loop | done | done | plan |
| 4 | 3 | graceful-shutdown-drain | done | done | plan |
| 4 | 4 | relay-timeout-round | done | done | plan |
| 5 done | 1 | runnable-jar | done | done | plan |
| 5 | 2 | distroless-docker | done | done | plan |
| 6 done | 1 | operator-docs-surface | done | done | plan |
| 6 | 2 | composed-packaged-conformance | done | done | plan |
| 6 | 3 | kannel-sandbox | done | done | plan |
| 7 in-progress | 1 | perf-validation-harness | ready-for-dev | ready-for-dev | **folded** — entry carries intent/criteria; file → archive-v6/ |
| 8 done | 1 | observability-audit-and-gap-close | done | done | plan |
| 8 | 2 | sandbox-prometheus | done | done | plan |
| 8 | 3 | github-ci-and-docker-hub-publish | done | done | plan |
| 9 backlog | — | — | — | — | no stories in-tree |

Each entry: `v6_key = "<N>-<M>-<slug>"`, `after = []` (no story-level dependencies stated in v6), `hitl = false`, `risk = "low"`. Plans keep `baseline_commit` as `baseline_revision` where recorded (missing ones disclosed in the report); build `type` taken from the record's frontmatter, else assigned from content (`3-4` → `refactor`; others `feature`), never `story`. The 7 open `action_items` become `Action item:` lines in the initiative Notes (owner + epic kept); the 2 `done` items are dropped. `epic-1-retrospective: done` becomes a Notes line on epic 1; the `optional` retro keys for 2–8 are noted, not actioned.

## Path rewrites

- Plans' frontmatter `context:` entries pointing at `epic-N-context.md` → rewritten to their `archive-v6/` locations.
- `inputDocuments:` / References / prose links among the moved PRD, brief, architecture, brainstorm, and readiness/proposal files → recomputed to initiative-relative paths.
- Search outside the store (`docs/`, `README.md`, code) for `planning-artifacts` / `implementation-artifacts` references: listed in the report for you to update; those files are never edited.

## Config and repository changes

- `_bmad/custom/config.user.toml`: `[core] active_initiative = "initiative-smpp-companions"` (file created).
- No workspace repository changes; no store config; `modules.tea.test_artifacts` untouched.
- Empty v6 folders removed; `backlog/`, `archive/` created with `.gitkeep`.
- Commits: one per guide step (Documents, ticket tree, loose files, stays, path rewrites, configuration, checklist+report), messages naming the step. Never staged: the backup. Never pushed.

## Checklist

| # | Item | Result |
|---|---|---|
| 1 | Every source file under initiative/backlog/archive or listed as left in place | pass |
| 2 | Document folders kept v6 names + all files; main file named after folder; `initiative-*/`, `backlog/`, `archive/` exist | pass |
| 3 | Dated versions all present under own names | pending (single versions only) |
| 4 | `tickets.py status` exits 0; story counts match archived tracking sources | pass |
| 5 | One entry per story, one plan per build record (or folded), no epic story files | pass |
| 6 | Every plan has build type + mapped status; done stays done; baselines kept or disclosed | pass |
| 7 | covers ids resolve to Requirements lines; coverage-map FRs have entries | pass |
| 8 | No pre-release spec folders remain (none existed) | pass |
| 9 | Live paths resolve from their new folders | pass |
| 10 | `active_initiative` set; `core.output_folder` resolves to the store | pass |
| 11 | Module config keys naming moved folders updated | pending (none apply) |
| 12 | Store under git as answered; no double tracking | pass |
| 13 | Backup complete; no commit includes it | pass |
| 14 | Plan records every answer and each item's result | pass |

## Execution record (2026-12-06)

- Covers completed from story content where the record cited no FR id: 1-2 [R4], 1-3 [R15,R16], 2-2 [R7], 3-3 [R6,R8,R11,R13], 4-1 [R18]; 3-4's grep-derived FR-TRANSIT-1 mention dropped (cross-epic; E3 does not own it). All 19 initiative requirements covered by at least one entry.
- Entry covers remapped to epic-local R ids (tickets.py resolves covers against the parent container's declared ids); epic covers cite initiative R ids as strings.
- Frontmatter values containing {project-root} quoted for v7's strict YAML parsing (10 files).
- Commit sequence: 36d487f (pre-migration state) → d6d95af (step 7) → d30cdec (step 8) → 0b888f3 (step 11) → e4994f6 (step 13) → 19eb396 (step 14) → this commit (steps 15-16).
- Outside-store references for the owner to update (never edited here): sandbox/README.md, sandbox/README.ru.md, .claude/settings.local.json (an allowed-command string, harmless).
- tickets.py status: exit 0; counts 22/21 done/1 planned; epic chain resolves (gated_by/blocks, no undeclared after, no order conflicts); unadopted run archive-v6/7-1-perf-validation-harness.md (the folded story, expected); ready entry 7.1.
- All 21 plans carry ticket/status/type/baseline_revision; no missing baselines.
