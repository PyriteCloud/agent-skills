# Deployment configuration

## Docker/application configuration

Inspect these user-facing configuration families when the current interface
supports them:

- identity: service name, type, target project, environment
- source: image/registry or Git/build metadata where supported
- execution: runtime, command, arguments
- environment: variables and inherited project values
- exposure: public or private access
- compute: plan
- placement/scaling: regions with min/max replicas
- networking: ports/protocols/path
- health: port/protocol/path, initial delay, interval, timeout, max failures
- storage: injected files and persistent volume mounts

When editing an existing deployment, inspect the current complete configuration first so omitted fields are not accidentally reset.

## Git/build deployments

For Git/build deployments, verify the repository/ref, build method, build
context, Dockerfile location, and resulting image. Read supported source and
builder values from the current public interface or live tool.

## Service-type reasoning

- Web: choose for application traffic/API-style workloads.
- Worker: choose when no exposed application port is needed.
- Pod: choose for general/stateful workloads or non-HTTP networking patterns.
- Postgres: use the managed database deployment path rather than treating it as a normal Docker service when the user wants managed Postgres.

Verify exact service-type constraints before creation.

## Health checks

Match the health check protocol/port/path to the application actually listening inside the container. A check pointed to the wrong port/path can make a healthy process look unavailable. Keep initial delay large enough for realistic startup and use failure thresholds that avoid transient flapping.
