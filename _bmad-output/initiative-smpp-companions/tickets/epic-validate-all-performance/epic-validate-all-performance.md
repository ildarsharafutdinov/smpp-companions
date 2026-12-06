---
id: 7
type: epic
title: "Validate all performance \u2014 the measurement harness and the published evidence"
parent: initiative-smpp-companions
covers: []
sources: []
companions: []
after: [epic-ship-both-deploy-shapes]
status: in-progress
refined: true
risk: low
---

# Validate all performance — the measurement harness and the published evidence

## Description

Every locked performance bet is validated via a reproducible load-test harness — a no-crypto baseline (to attribute relay cost vs. crypto cost) and the final measured numbers: ≥10,000 submit_sm/sec (stretch ~25K) with a published p50/p90/p99/p99.9 percentile table, 10,000 idle socket pairs in <1 GB heap / <1 vCPU, sub-ms per-PDU relay latency, and codec JMH microbench bands — measured on the packaged shapes, published under the disclosure/report gates (PERF-070/071).

## Outcome

The portfolio's craft claim is proven with published, reproducible evidence.

## Requirements

1. **R1** (NFR PERF-1/2/3) The measured numbers on packaged shapes: throughput percentiles, idle-pair footprint, sub-ms latency — plus the no-crypto baseline.
2. **R2** (NFR PERF-4) Codec JMH microbench bands published.

## Constraints

- Load-gen decision gate mandatory at epic start (JMeter SMPP plugin vs. custom open-model harness — AD-24 amendment decided then). Allocator choice per AD-21; memory formula per AD-30.

## Done when

- Percentile table published; idle-pairs demo meets the envelope; JMH bands published; no-crypto baseline attributed.

## Boundaries

- Honest exception: a genuine hot-path defect returns to the owning epic (relay or codec), never patched here..

## Notes

- DEFERRED 2026-09-19 (owner direction, favour correctness proof over performance): runs after Epics 8–9. Note: PERF-1's mTLS anchor predates the [B] topology — the published mTLS number is the Mode-C cell; see archive-v6/epic-7-context.md.

- v6 key: epic 7 (epics.md, archive-v6/). Migrated 2026-12-06.
