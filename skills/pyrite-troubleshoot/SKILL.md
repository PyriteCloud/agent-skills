---
name: pyrite-troubleshoot
description: Diagnose failed or degraded Pyrite services and remediate them when authorized. Use for broken builds or deploys, crashes, unhealthy or unreachable services, errors, unexpected latency, resource pressure, routing or connectivity failures, database or storage failures, scaling problems, regional failures, and regressions after a change.
metadata:
  author: Pyrite Cloud
  version: "0.0.0"
---

# Pyrite Troubleshoot

Diagnose from evidence before selecting a remediation.

## Diagnostic loop

1. **Scope** the symptom, affected Service Environment, deployment, region, impact, start time, and last known-good state.
2. **Trace** Service, Environment, and active Deployment state to the first abnormal lifecycle transition or observable deviation.
3. **Collect** logs, metrics, health, replica, route, and dependency evidence around that point, using only signals that discriminate among plausible failure domains.
4. **Classify** the failing layer: build, image, runtime, health, resources, routing/network, data/storage, scaling, external dependency, or platform configuration.
5. **Test** the smallest safe hypothesis that can falsify competing causes. Keep observed evidence separate from inference.
6. **Diagnose** the cause as confirmed, likely, or unknown, and name the missing evidence for any uncertainty.
7. **Remediate** only within the user's requested scope. Prefer the smallest reversible change supported by the evidence.
8. **Verify** lifecycle state, backend health, representative traffic, error recovery, and affected dependencies over a meaningful window.
9. **Report** symptom, scope, evidence, cause confidence, action taken or recommended, recovery evidence, and remaining risk.

Complete diagnosis only when competing causes have been narrowed with evidence. Complete remediation only when recovery is verified beyond a successful mutation or deployed status.

## Incident behavior

For a production incident, establish impact and stabilize user-facing service before pursuing a complete root-cause narrative. Prefer a reversible mitigation when evidence supports it, and preserve the timeline and evidence needed for later analysis.

## References

- Read [references/diagnostic-tree.md](references/diagnostic-tree.md) to trace lifecycle, build, runtime, health, resources, network, data, or regression failures.
- Read [references/common-failures.md](references/common-failures.md) when matching evidence to image, startup, memory, health-check, HTTP, latency, DNS/TLS, or regional failure patterns.
- Read [references/incident-response.md](references/incident-response.md) for production impact, stabilization, timeline preservation, and recovery verification.
