---
name: pyrite-observe-service
description: Observe Pyrite logs, metrics, health, replicas, deployment history, regional behavior, anomalies, and performance changes without mutating the service. Use when the user asks what is happening, whether a service is healthy, how it performs, what changed, or wants evidence-based analysis rather than failure remediation.
metadata:
  author: Pyrite Cloud
  version: "0.0.0"
---

# Pyrite Observe Service

Keep this workflow read-only unless the user separately authorizes a mutation.

## Workflow

1. Resolve the exact Service Environment, deployment, regions, and time window. State any ambiguity that prevents a reliable query.
2. Establish current Service and Deployment status plus the change events relevant to that window.
3. Select the smallest signal set that can answer the question: logs, metrics, replica state, health, deployment history, or region data.
4. Normalize timestamps, time zones, aggregation, and replica/region dimensions before comparing signals.
5. Choose an equivalent baseline such as an earlier window, previous deployment, another region, plan capacity, or normal workload cycle.
6. Correlate events and signals without treating coincidence as causation.
7. Report **observed**, **inferred**, and **unknown** findings separately, including scope and time range.
8. Route confirmed or suspected failure remediation to `pyrite-troubleshoot` when the user wants a fix.

Complete the analysis only when the user's question is answered for a named scope and time window, the baseline is explicit, and every conclusion is traceable to evidence or labeled unknown.

## References

- Read [references/signals.md](references/signals.md) before selecting logs, metrics, health, replica, or deployment signals.
- Read [references/query-and-correlation.md](references/query-and-correlation.md) when the question needs time-window selection, a baseline, or cross-signal correlation.
- Read [references/interpretation.md](references/interpretation.md) when interpreting CPU, memory, replicas, network, disk, or confidence level.
