---
id: 1
type: epic
title: "Foundation \u2014 build substrate, pure SMPP 3.4 codec, and fail-fast configuration"
parent: initiative-smpp-companions
covers: ["R4", "R15", "R16"]
sources: []
companions: []
after: []
status: done
refined: true
risk: low
---

# Foundation — build substrate, pure SMPP 3.4 codec, and fail-fast configuration

## Description

The operator clones the repo, builds on a two-module Gradle seam (JDK 25 + --enable-preview process-wide), and exercises a pure, extractable, conformance-proven and fuzz-hardened SMPP 3.4 codec (length framing, bind-family parser, command_id source of truth; SMPP 5.x rejected). In the same codebase the operator authors and validates a companion.* configuration (role × mode matrix, 1:1 routing table, secret FILE PATHS) that fails fast on any ambiguous/insecure/missing cell — including the Mode B reverse-only loud-warning+ack — and runs a Spring Boot process whose phase-ordered graceful-shutdown orchestrator drains cleanly on SIGTERM.

## Outcome

The codec is usable as a standalone library today; the substrate mounts every later epic.

## Requirements

1. **R1** (parent R4) — The bind/unbind handling implements SMPP 3.4; SMPP 5.x is not implemented.
2. **R2** (parent R15) — One codebase plays both roles; role and mode are deployment-time configuration, not forks.
3. **R3** (parent R16) — Validate configuration at startup and fail-fast on ambiguous, insecure, or missing configuration.

## Constraints

- Fail-fast on ambiguous/insecure/missing config (parent R16 / AD-17 matrix). Codec conformance + fuzz hardening (NFR MAINT/COMP families).

## Done when

- Green pinned-JDK-25 build with --enable-preview; codec conformance + fuzz suites pass; config matrix fails fast on every invalid cell; SIGTERM drains cleanly.

## Boundaries

- SMPP 5.x rejected; no relay or security logic beyond the seeded contracts..

## Notes

- Retrospective: epic-1-retro (done 2026-08-08) — see epic-foundation-retrospective.md.

- v6 key: epic 1 (epics.md, archive-v6/). Migrated 2026-12-06.
