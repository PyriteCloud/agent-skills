---
name: pyrite-optimize-resources
description: Optimize Pyrite service cost, performance, scaling, and availability from workload evidence. Use for rightsizing, capacity, replica bounds, autoscaling, region placement, cold starts, resource bottlenecks, waste, resilience, or cost analysis when the user wants a service to be cheaper, faster, more efficient, scalable, or available.
metadata:
  author: Pyrite Cloud
  version: "0.0.0"
---

# Pyrite Optimize Resources

Base optimization on a representative workload and a measurable target.

## Workflow

1. Define the primary objective and its success metric: cost, latency, throughput, availability, recovery, or a weighted combination.
2. Record constraints and required headroom, including workload cycles, peak behavior, reliability target, data placement, and acceptable cold starts.
3. Inspect the current plan, regions, replica bounds, health, deployment configuration, and current catalog/pricing relevant to the decision.
4. Analyze at least one representative workload cycle. Normalize aggregate metrics for replica and region changes before inferring per-instance demand.
5. Identify the constrained or wasted resource and test whether it explains the target metric.
6. Recommend the smallest measurable change, its expected effect, tradeoffs, rollback signal, and observation window.
7. Apply the change only when the user requested execution and the mutation follows `pyrite-service-management` safety requirements.
8. Compare equivalent before/after windows for health, target metric, resource behavior, and cost impact.

Complete a recommendation only when evidence supports the bottleneck or waste, current prices/capabilities are verified where used, and success plus rollback criteria are measurable.

## References

- Read [references/rightsizing-and-cost.md](references/rightsizing-and-cost.md) for plan selection, over/under-provisioning, pricing, and cost dimensions.
- Read [references/scaling-and-availability.md](references/scaling-and-availability.md) before changing replica bounds, scale-to-zero behavior, or regional placement.
- Read [references/performance.md](references/performance.md) when diagnosing CPU, memory, startup, network, storage, or database bottlenecks.
