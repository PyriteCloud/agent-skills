# Deployments and status model

## User-facing deployment model

A Service Environment carries the active configuration and lifecycle state for
an application workload or managed Postgres deployment. For application
workloads, reason about the selected source, runtime command, environment,
compute plan, placement/scaling, networking, health checks, and persistent data.
For Postgres, reason about the selected plan/version, placement, connection
details, readiness, and data safety.

Read exact fields and allowed values from the current user-facing interface or
live tool when the user's request depends on them.

## Lifecycle states

Treat service state and deployment state as separate signals. Distinguish
in-progress work, readiness, intentional pauses/stops/cancellations, and
failures using the labels and context returned by the current interface.

Do not treat an in-progress state as success. Present unfamiliar states as
unknown until the current interface or documentation explains them.
