---
name: pyrite-service-management
description: Create and safely mutate Pyrite services, environments, deployments, runtime configuration, scaling, networking, domains, databases, storage, and lifecycle state. Use for deploy, update, redeploy, pause, resume, stop, cancel, roll back, detach, or delete requests involving a workload or attached resource.
metadata:
  author: Pyrite Cloud
  version: "0.0.0"
---

# Pyrite Service Management

## Mutation workflow

1. **Resolve** the target Team, Project, Service, and Service Environment from user intent, page context, or live lookup. Confirm the ownership chain before using an ID.
2. **Inspect** the current resource, active deployment, managed configuration, and dependencies that the requested change can affect.
3. **Define** the minimal change set. Preserve every unspecified field unless the interface requires full replacement.
4. **Validate** current lifecycle state, required fields, live plan/region/feature availability, conflicts, and downstream impact.
5. **Gate** production, deletion, data-loss, public-exposure, domain-cutover, and other hard-to-reverse effects with an explicit impact summary and the required user authorization.
6. **Execute** only operations and fields supported by the available Pyrite interface.
7. **Verify** the resulting resource, deployment, route, and data attachment until the requested outcome reaches a meaningful state or the user asked only to initiate it.
8. **Report** the exact resources changed, effective configuration, resulting status, and any transition or verification still outstanding.

Complete the operation only when every targeted resource is accounted for and the requested end state is verified or explicitly reported as still transitioning.

## Defaults and safety

- Reuse an existing matching Service or Environment when it represents the requested workload.
- Keep secret values out of output, logs, committed configuration, and tool arguments that do not require them.
- Identify dependencies and recovery consequences before deleting or detaching storage, databases, domains, or routes.
- Use current user-authorized state and tool schemas; verify mutable catalog values before applying them.

## References

- Read [references/deployment-configuration.md](references/deployment-configuration.md) before changing application source, build, execution, scaling, placement, or health checks.
- Read [references/networking-and-domains.md](references/networking-and-domains.md) before changing exposure, ports, protocols, domains, TLS, or private connectivity.
- Read [references/databases-and-storage.md](references/databases-and-storage.md) before changing Postgres, connection configuration, injected files, or persistent storage.
- Read [references/lifecycle-and-safety.md](references/lifecycle-and-safety.md) before redeploy, rollback, pause, stop, cancel, deletion, or another lifecycle-sensitive operation.
