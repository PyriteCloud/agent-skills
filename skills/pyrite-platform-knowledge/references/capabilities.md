# Capability guide

## Networking and domains

Pyrite publicly documents public and private service exposure, service-to-service
networking, port/protocol configuration, domains, TLS, regional placement, load
balancing, and failover. Check the current
[networking documentation](https://www.pyrite.cloud/docs/getting-started/networking)
and live service configuration before recommending a protocol or exposure mode.

Domain work can involve ownership/attachment, DNS records, TLS issuance/attachment, route health, and optional external proxy/CDN providers. Separate DNS propagation problems from certificate problems and origin routing problems.

## Data and storage

- Pyrite publicly documents persistent volumes for stateful workloads.
- Pyrite supports a managed Postgres deployment model.
- Application-to-database configuration should use platform-provided connection information/secrets rather than embedding credentials.
- Persistent data requires explicit migration/backup thinking before destructive service changes.

## Security and access

Pyrite has Team/Project ownership and role/access concepts. Apply least
privilege, validate resource ownership, warn before production or destructive
changes, and never reveal credentials or raw secret values.

## Availability and scaling

Pyrite publicly documents autoscaling, self-healing, health-aware routing, and
multi-region resilience. Use the current
[scaling documentation](https://www.pyrite.cloud/docs/getting-started/scaling)
and live controls for exact behavior and supported limits.
