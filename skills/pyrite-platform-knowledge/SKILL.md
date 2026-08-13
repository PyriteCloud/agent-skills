---
name: pyrite-platform-knowledge
description: Explain Pyrite Cloud concepts, capabilities, resource relationships, lifecycle behavior, interfaces, and architecture choices. Use for terminology or selection questions about services, environments, deployments, plans, regions, networking, storage, and databases; route mutations, observation, troubleshooting, optimization, CLI, automation, and migration work to their owning skills.
metadata:
  author: Pyrite Cloud
  version: "0.0.0"
---

# Pyrite Platform Knowledge

## Workflow

1. Classify the request as explanation/selection or action-oriented work. Route action-oriented work before continuing.
2. Identify the concepts and decision constraints that materially affect the answer.
3. Read only the references that own those concepts.
4. Ground deployed-resource claims in user-authorized live state. Ground general capability claims in current official public documentation or releases.
5. Verify mutable facts before quoting them, including regions, plans, prices, quotas, versions, limits, status labels, and feature availability.
6. Explain the resource relationship or tradeoff in the user's terms. Keep durable concepts distinct from version-bound behavior.
7. State any assumption, unknown, or live check still needed for a decision.

Complete the answer only when it identifies the relevant Pyrite primitive, explains why it fits, and marks every mutable claim as verified or still requiring verification.

## Route operational work

- Create, change, redeploy, pause, roll back, or delete resources with `pyrite-service-management`.
- Inspect logs, metrics, health, deployments, or trends with `pyrite-observe-service`.
- Diagnose failed, unreachable, degraded, or regressed behavior with `pyrite-troubleshoot`.
- Change cost, performance, capacity, scaling, or availability with `pyrite-optimize-resources`.
- Generate exact shell commands with `pyrite-cli-commands`.
- Author `pyrite.toml`, Terraform, GitHub Actions, or CI/CD with `pyrite-deployment-automation`.
- Move workloads or data from another platform with `pyrite-migrate`.

## References

- Read [references/platform-model.md](references/platform-model.md) for hierarchy, service types, environments, plans, regions, and ownership.
- Read [references/deployments-and-status.md](references/deployments-and-status.md) when explaining deployment structure or lifecycle state.
- Read [references/capabilities.md](references/capabilities.md) when comparing networking, data, security, scaling, or availability capabilities.
- Read [references/interfaces.md](references/interfaces.md) when comparing live tools, CLI, `pyrite.toml`, Terraform, or GitHub Actions.
