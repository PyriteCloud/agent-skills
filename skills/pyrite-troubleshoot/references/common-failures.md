# Common failure reasoning

## Image pull / registry

Evidence: pull/auth/not-found errors, deployment never starts. Check image
reference, registry accessibility/configuration, credentials, tag/digest
existence, and policy restrictions.

## Crash/start command

Evidence: container starts then exits/restarts. Check startup logs, command/args, working assumptions, missing env/files, permissions, and runtime compatibility.

## OOM / memory pressure

Evidence: restart/termination plus memory at/near allocation. Fix can involve application memory behavior, concurrency, plan sizing, or replica strategy. Do not simply increase memory without identifying whether usage is expected or leaking.

## Health-check mismatch

Evidence: process logs show serving but platform reports unhealthy. Compare configured probe port/protocol/path/timing with actual listener.

## 4xx/5xx

4xx often indicates request, authentication, routing, or application semantics; 5xx can be an application, routing, or backend-health failure. Identify which layer generated the response before changing configuration.

## Timeout / latency

Locate the slow boundary: client→edge, edge→service route, application→dependency, or database/storage. Compare CPU/memory, connection pools, request volume and regional behavior.

## DNS/TLS/domain

DNS success does not prove TLS or routing. TLS success does not prove backend health. Inspect each layer independently.

## Multi-region partial failure

Filter health/logs/metrics by region. Compare deployment status, replica count and network reachability rather than treating aggregate global health as sufficient.
