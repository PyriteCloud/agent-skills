# Databases and storage

## Managed Postgres

Treat managed Postgres as a database-specific deployment rather than a normal
application container.

When creating/configuring Postgres:

- choose the database region based on application placement and data requirements;
- select plan/size from the current live catalog;
- use platform-provided connection details securely;
- consider connection pooling and replica capabilities only when current platform support confirms them;
- verify readiness before switching application traffic.

## Application database connections

Treat credentials as secrets. Prefer injected environment/secrets over code or committed config. After changing connection details, verify DNS/connectivity/TLS/authentication separately.

## Persistent volumes

Before volume attach/detach/delete/resize/migrate operations:

- identify which environment consumes the volume;
- identify expected filesystem/mount path;
- consider data consistency and backup requirements;
- avoid mounting one writable dataset in unsupported concurrent patterns;
- verify the application sees the expected data after the change.

Treat injected files and persistent volumes as different configuration types
when the current interface exposes both. Never use an injected file to bypass
the platform's secret-management mechanism.
