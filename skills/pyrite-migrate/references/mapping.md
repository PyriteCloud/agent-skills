# Workload mapping

## Start from behavior, not vendor resource names

For every source component record:

- process/start command and image/build source
- exposed/internal ports and protocols
- stateless versus persistent state
- filesystem writes and required volumes
- environment variables/secrets
- CPU/memory and scaling behavior
- inbound domains/routes
- outbound/private dependencies
- database/cache/queue dependencies
- scheduled/background processes
- availability/region requirements

## Pyrite target mapping

Typical conceptual mapping:

- stateless HTTP/API/frontend → Web service
- background/queue consumer → Worker service
- stateful/general/TCP/UDP workload → Pod service
- managed PostgreSQL requirement → Postgres service

These are intent mappings, not a substitute for current capability validation.

## Source examples

- Vercel/Netlify: identify serverless/edge-only assumptions, build output, environment variables, domains and functions that need conversion to a long-running service or suitable Pyrite workload.
- Railway/Render/Fly/Heroku: map each service/process, health check, port, env, volume, database and domain.
- Cloud Run/ECS/container platforms: preserve container contract while translating scaling/networking/secrets/health settings.
- Kubernetes: map Deployments/StatefulSets/Services/Ingress/Gateway, ConfigMaps/Secrets, PVCs, Jobs/CronJobs and autoscaling semantics to Pyrite primitives rather than copying manifests literally.
- Docker Compose: treat each Compose service separately; classify network links, volumes, ports, depends_on and data services.
- VMs: first identify all processes/data/network assumptions; containerization may be a prerequisite.
