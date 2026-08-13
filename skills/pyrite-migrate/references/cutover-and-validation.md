# Cutover and validation

## Pre-cutover acceptance

Validate:

- application startup and health checks
- representative HTTP/gRPC/WebSocket/TCP/UDP behavior as applicable
- background jobs/workers
- database reads/writes and migrations
- persistent files
- service-to-service/private connectivity
- domains and TLS
- logs/metrics visibility
- scaling under representative load
- region/failure expectations

## Cutover

Define an exact decision point and rollback point. For stateful systems, ensure source/target data consistency strategy is compatible with switching writes.

Where possible shift traffic gradually or use a short, controlled maintenance/freeze window rather than an ambiguous long transition.

## Post-cutover

Observe errors, latency, CPU/memory, replicas, database connections and business-critical operations. Compare against source baseline.

## Rollback

Rollback needs more than DNS reversal if writes occurred on the target. Define how data created after cutover will be handled before declaring rollback safe.

## Source cleanup

Only decommission source compute, databases, volumes, domains/routes, credentials and automation after the target has passed the agreed observation/acceptance period and backups/recovery requirements are satisfied.
