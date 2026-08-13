# Signal interpretation

## CPU

Compare usage against requests/limits or plan capacity where available. Sustained saturation plus latency/error growth is stronger evidence of CPU pressure than a short isolated spike.

## Memory

Distinguish stable high utilization, workload-correlated growth, and monotonic growth. Check replica-count changes before assuming per-instance memory changed. OOM/restart evidence belongs in troubleshooting.

## Replica count

Replica changes can explain changes in aggregate CPU/memory/network. Use per-replica reasoning when possible before comparing two periods.

## Network

Separate transmit/receive and public/private traffic where the interface exposes them. A traffic increase can be healthy growth, not necessarily a problem.

## Disk

Distinguish capacity consumption from I/O performance when the available metric permits. Persistent disk growth needs storage planning; transient container filesystem behavior may have different semantics.

## Reporting

Use three buckets:

- **Observed**: directly returned state/metric/log facts.
- **Inferred**: explanation supported by multiple observations.
- **Unknown**: missing signal that would be required for confirmation.
