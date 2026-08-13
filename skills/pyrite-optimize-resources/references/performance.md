# Performance optimization

## CPU-bound

Look for sustained CPU saturation with throughput/latency impact. Options can include larger plan, more replicas, application concurrency changes, or code optimization.

## Memory-bound

Determine whether memory tracks workload, caches intentionally, or grows without stabilizing. Larger plans can prevent OOM but should not hide an unbounded leak.

## Startup/cold-start

Optimize image size, initialization work, dependency connection setup, and readiness behavior. Keep health-check timing aligned with real startup characteristics.

## Network/data-bound

Place compute near critical data/dependencies when possible. Distinguish public edge latency from service-to-service/database latency. Extra regions can increase cross-region data traffic if dependencies are not colocated.

## Storage/database

Size persistent data and Postgres for capacity plus performance/headroom. Query live capabilities before assuming read replicas, HA topology, pooling modes, or resize semantics.
