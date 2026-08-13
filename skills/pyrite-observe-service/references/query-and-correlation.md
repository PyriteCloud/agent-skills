# Query and correlation patterns

## Start from the question

- "Is it healthy?" → current status + recent errors + resource usage + replica state.
- "What changed?" → deployment/activity timeline + before/after metrics/logs.
- "Why did memory increase?" → memory trend + deployment/config events + replica count + traffic indicators.
- "Which region is slower?" → region-filtered metrics/logs over the same interval.
- "Did the new deployment regress?" → compare previous/current deployment over equivalent workload windows.

## Time handling

Use explicit timestamps whenever possible. Normalize time zones before correlation. Avoid comparing unequal windows (for example a 5-minute peak to a 24-hour average) unless explaining the difference.

## Correlation order

A useful order is:

1. deployment/config activity;
2. traffic/request behavior;
3. replicas/scaling;
4. CPU/memory;
5. network/disk;
6. errors/log signatures.

Correlation is not causation. Use words like 'coincides with' until evidence supports a mechanism.
