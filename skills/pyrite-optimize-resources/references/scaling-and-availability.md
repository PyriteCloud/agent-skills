# Scaling and availability

Use the minimum and maximum replica controls exposed by the live interface. See
the current public
[scaling documentation](https://www.pyrite.cloud/docs/getting-started/scaling)
for supported autoscaling behavior.

## Min replicas

Higher minimums can reduce cold-start exposure and provide baseline redundancy but increase cost. Choose based on traffic continuity and recovery expectations, not a generic default.

## Max replicas

Max replicas must accommodate credible peak demand. If the service repeatedly reaches max while latency/errors grow, either raise scaling headroom or remove the per-replica bottleneck.

## Scale to zero

Use only when workload semantics and latency tolerance permit it. For user-facing latency-sensitive services, evaluate cold-start impact before aggressive scale-to-zero settings.

## Multi-region

Additional regions improve resilience/latency only when data dependencies, routing, state, and database placement support it. Duplicating stateless compute across regions does not automatically make a single-region database dependency highly available.

## Verification

After changing scaling/placement, compare equivalent load windows and verify health, latency, error rate, replica behavior, and cost impact.
