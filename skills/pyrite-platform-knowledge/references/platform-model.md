# Platform model

## Resource hierarchy

Use the conceptual hierarchy:

**Team → Project → Service → Service Environment → Deployment**

- **Team** is the top-level collaboration and ownership boundary.
- **Project** groups related services within a Team.
- **Service** is the logical workload identity within a Project.
- **Service Environment** holds environment-specific configuration and active deployment state for a Service.
- **Deployment** represents deployable/runtime configuration and lifecycle state. Application and managed Postgres workloads use different configuration paths.

Do not confuse a Service's status with its active Deployment's status.

## Service types

Use these four workload intents:

- **Web**: stateless/public or private HTTP-oriented services and APIs; can cover HTTP, gRPC, and WebSocket-style application traffic where supported by the selected port/protocol configuration.
- **Pod**: long-running/stateful/general container workloads, including workloads requiring persistent storage or TCP/UDP-style exposure.
- **Worker**: background/batch/event-processing workloads that do not need an exposed application port.
- **Postgres**: managed PostgreSQL workload with database-specific deployment configuration.

Confirm currently supported types and capabilities before changing a resource.

## Environments

Pyrite workflows commonly distinguish Preview/Dev/Staging/Prod-style
environments. Treat environment names as user/project configuration unless the
current public interface defines a fixed set.

Environment-level configuration may differ by image/source, variables, plan, regions, replica bounds, networking, volumes, health checks, and deployment state.

## Plans and regions

Plans and prices can change. Use the live catalog or current public
[pricing page](https://www.pyrite.cloud/pricing) before quoting CPU, memory,
disk, price, or availability.

Regions are deployment-placement targets. Always query the current region
catalog before asserting that a region is available or recommending a placement.

## Ownership and relationships

When acting on resource IDs, validate the full relationship chain rather than trusting IDs in isolation. A Service must belong to the expected Project; a Project to the expected Team; and environment, deployment, volume, and domain references must belong to the intended resource. Avoid cross-Team or cross-Project mutations caused by stale context.
