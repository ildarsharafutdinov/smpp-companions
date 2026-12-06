---
id: 5
type: epic
title: "Ship both deploy shapes \u2014 runnable JAR and distroless Docker"
parent: initiative-smpp-companions
covers: ["R14", "R17"]
sources: []
companions: []
after: [epic-operate-the-proxy-in-production]
status: done
refined: true
risk: low
---

# Ship both deploy shapes — runnable JAR and distroless Docker

## Description

The operator deploys either the standalone runnable JAR or the distroless Docker image (feature-equivalent — same config surface, modes, auth paths; the image packages the same JAR via jlink, ~45–66 MB), provisions certificates at deploy time via the Docker-secrets / bind-mount contract (no runtime ACME/SPIFFE), and the Docker secrets contract (DEP-1) is validated end-to-end in the Docker shape.

## Outcome

Both first-class deploy shapes ship from one converged codebase.

## Requirements

1. **R1** (parent R14) — Ship two first-class, feature-equivalent shapes - runnable JAR and Docker image (packaging the same JAR).
2. **R2** (parent R17) — Provision certificates at deploy time; no runtime ACME/SPIFFE enrollment required to function.

## Constraints

- Feature-equivalence of both shapes (parent R14). Secrets as files at deploy time only (parent R17 / AD-18).

## Done when

- JAR boots every role×mode cell; distroless image runs feature-equivalent with the secrets contract proven end-to-end.

## Boundaries

- No native-image target in v1 (AD-23)..

- v6 key: epic 5 (epics.md, archive-v6/). Migrated 2026-12-06.
