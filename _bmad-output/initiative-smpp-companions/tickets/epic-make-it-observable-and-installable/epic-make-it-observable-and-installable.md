---
id: 8
type: epic
title: "Make it observable and installable \u2014 measurability close-out, sandbox Prometheus, Docker Hub publishing via CI"
parent: initiative-smpp-companions
covers: []
sources: []
companions: []
after: [epic-ship-both-deploy-shapes, epic-correct-and-document-the-proxy]
status: done
refined: true
risk: low
---

# Make it observable and installable — measurability close-out, sandbox Prometheus, Docker Hub publishing via CI

## Description

The observability surface is audited against operator needs and closed where measurable gaps remain (candidate: latency/timer histograms under AD-19's cardinality rules, no new labels); the docker-compose sandbox gains a Prometheus service that actually scrapes the packaged proxy's loopback-only /metrics via a sandbox-only, AD-19-preserving access pattern; and the distroless image is published to Docker Hub automatically by a GitHub Actions workflow (build + test gate + push), so docker compose up works from a pull instead of a local build. Reverses the 2026-09-11 no-CI stance (owner direction 2026-09-19).

## Outcome

Anyone can pull the published image and watch real metrics in the sandbox with one command.

## Requirements

1. **R1** (NFR OBS-1/OBS-2) Observability audit with measurable gaps closed.
2. **R2** (NFR DEP-1/SEC-5/OPS-1) Sandbox Prometheus scrape, CI-pinned toolchain, and automated Docker Hub publishing.

## Constraints

- Product's loopback-only binding and fail-closed posture untouched by the sandbox scrape pattern (AD-19). CI pins the toolchain the CVE policy points at (SEC-5).

## Done when

- Audit ternary dispositions recorded; Prometheus scrapes in-sandbox; CI green with the image pullable from Docker Hub; docs updated (+ ru mirror).

## Boundaries

- No product change to metrics binding or labels..

- v6 key: epic 8 (epics.md, archive-v6/). Migrated 2026-12-06.
