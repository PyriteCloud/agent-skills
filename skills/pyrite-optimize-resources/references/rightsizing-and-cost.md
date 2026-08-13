# Rightsizing and cost

## Inputs

Use CPU, memory, disk/network usage, replica count, request/load patterns, active plan, region placement, and availability requirements. Prefer at least one representative workload cycle; short quiet windows are poor sizing evidence.

## Plan selection

Capacity, pricing, and availability can change. Query live plan data or the
current public [pricing page](https://www.pyrite.cloud/pricing) before giving
numeric recommendations or cost estimates.

## Over-provisioning

Potential signs: consistently low CPU/memory per replica, excess minimum replicas for the reliability target, or unnecessary regional duplication. Confirm that latency/startup/headroom requirements do not justify the spare capacity.

## Under-provisioning

Potential signs: sustained CPU saturation, memory near limit/OOMs, queueing/latency correlated with load, max replicas frequently reached, or insufficient regional capacity.

## Cost analysis

Do not invent prices. Use current billing/catalog data. Separate compute, persistent storage, database, network/egress and region-related cost dimensions when the platform exposes them.
