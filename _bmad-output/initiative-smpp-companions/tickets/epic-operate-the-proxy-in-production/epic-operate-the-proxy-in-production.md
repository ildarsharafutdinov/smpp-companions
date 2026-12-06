---
id: 4
type: epic
title: "Operate the proxy in production \u2014 structured logs and read-only loopback /metrics"
parent: initiative-smpp-companions
covers: ["R18", "R19"]
sources: []
companions: []
after: [epic-transit-smpp-end-to-end, epic-secure-the-transit]
status: done
refined: true
risk: low
---

# Operate the proxy in production — structured logs and read-only loopback /metrics

## Description

The operator scrapes a read-only Prometheus /metrics endpoint (loopback IPv4 only, cardinality bounded by the routing table), reads structured JSON-lines logs (startup/config-resolved, bind accept/reject with system_id, errors; full PDU/body TRACE-only and off by default), and triggers a clean graceful shutdown validated end-to-end. There is no management API (no query/drain/reload/rotate at runtime).

## Outcome

Operators run the proxy in production with standard scraping and log tooling and no management surface to defend.

## Requirements

1. **R1** (parent R18) — Structured JSON-lines operational logging; full PDU-body logging TRACE-only, off by default.
2. **R2** (parent R19) — Read-only Prometheus /metrics endpoint, loopback-only IPv4, bounded cardinality, never on the SMPP transit legs.

## Constraints

- Loopback-only metrics, bounded cardinality (parent R19 / AD-19). No management API. Relay untouched behind the unchanged AD-27 observer contract.

## Done when

- /metrics scrapeable loopback-only; JSON-lines logs for startup/bind/error events; AD-22 graceful shutdown validated end-to-end (deny, drain, timeout round).

## Boundaries

- No runtime query/drain/reload/rotate; no new labels..

- v6 key: epic 4 (epics.md, archive-v6/). Migrated 2026-12-06.
