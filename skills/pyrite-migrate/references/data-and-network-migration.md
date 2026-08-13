# Data and network migration

## Databases

Before moving a database define acceptable downtime and consistency model. Choose among logical export/import, replication/CDC, or application-level migration based on source/target capabilities. Test target connectivity and schema/application behavior before cutover.

Never delete the source database immediately after traffic switch. Keep a rollback/data-recovery window consistent with the user's requirements.

## Persistent files

Inventory volume contents, ownership/permissions, write rate and consistency requirements. Copy/verify data before attaching target services. If the application writes during migration, plan synchronization/freeze semantics.

## Secrets

Transfer secret values through secure platform/CI mechanisms; do not commit them to Git/TOML or paste them into migration reports.

## Networking

Map public routes, internal dependencies, required outbound destinations and protocols. Replace source-platform private hostnames with Pyrite's documented private service addresses. Avoid preserving fixed internal IP assumptions.

## Domains/DNS/TLS

Prepare target domain/route and TLS readiness before lowering DNS TTL/cutting traffic where possible. Distinguish authoritative DNS changes from proxy/CDN configuration. Keep rollback records for previous DNS/origin settings.
