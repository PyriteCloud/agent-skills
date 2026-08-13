---
name: pyrite-migrate
description: Plan, validate, and execute staged migrations from hosting, serverless, container, orchestration, or VM platforms to Pyrite Cloud. Use for discovery, workload mapping, containerization, service selection, secrets, databases, volumes, networking, domains, parallel runs, acceptance testing, cutover, rollback, and source cleanup.
metadata:
  author: Pyrite Cloud
  version: "0.0.0"
---

# Pyrite Migrate

Treat migration as gated risk reduction with a recoverable cutover.

## Workflow

1. **Inventory** every source workload, process, build/artifact, port/protocol, domain, data store, volume, queue, scheduled/background job, secret, dependency, traffic pattern, scaling rule, and availability requirement. Account for each component before mapping.
2. **Map** every inventoried component to a Pyrite primitive, retained external dependency, replacement, or explicit unsupported gap. Verify current Pyrite capabilities used by the mapping.
3. **Register incompatibilities** such as local disk, host/OS assumptions, unsupported protocols, fixed addresses, source-only services, build/runtime differences, and stateful coupling. Give each gap an owner and disposition.
4. **Design** the target Team, Project, Services, Environments, regions, plans, networking, data/storage, domains, secrets, and automation, including ownership and cost/availability constraints.
5. **Plan data movement** with measurable consistency, downtime, validation, backup, and rollback requirements before changing production writes.
6. **Rehearse** deployment and migration in parallel where possible. Validate the target against agreed functional, performance, observability, scaling, and failure criteria.
7. **Gate cutover** on target readiness, an exact decision point, traffic/DNS procedure, write-consistency plan, rollback trigger, rollback procedure, and accountable operator.
8. **Observe** business-critical behavior and platform signals through the agreed acceptance window after cutover.
9. **Decommission** source infrastructure only after target acceptance, data-recovery requirements, automation updates, and explicit cleanup authorization are satisfied.

Complete the migration plan only when every inventory item and incompatibility has a disposition, acceptance and rollback criteria are testable, and source cleanup is separated from cutover by an agreed recovery window.

## References

- Read [references/mapping.md](references/mapping.md) during inventory, workload classification, and source-platform translation.
- Read [references/data-and-network-migration.md](references/data-and-network-migration.md) before moving databases, persistent files, secrets, private dependencies, domains, DNS, or TLS.
- Read [references/cutover-and-validation.md](references/cutover-and-validation.md) before defining acceptance, traffic cutover, rollback, observation, or source cleanup.
