# `pyrite.toml`

## Current CLI model

Top level:

```toml
project_id = "<PROJECT_ID>"

[[services]]
name = "example"
environment = "prod"
type = "web"
image = "<IMAGE>"
plan = "<PLAN>"
runtime = "docker"
```

CLI v0.1.3 requires these service fields:

- `name`
- `environment`
- `type`
- `image`
- `plan`
- `runtime`

Optional fields:

- `command`
- `args` (array of strings)
- `regions`
- `ports`
- `health_checks`
- `volumes`
- `files`
- `env`
- `with_project_env`
- `registry_id`
- `is_private`

Nested region/port/health/volume/file shapes should be checked against the
current public documentation or live tool schema when generating non-trivial
TOML. Do not add advanced or sensitive fields unless the current interface
documents them and the user's request requires them.

## Critical current behavior

CLI v0.1.3 deploys only the first entry in the `services` array per invocation.
Treat multi-service deployment in one invocation as unsupported unless a newer
public release documents it.

## Safe generation

- Never put secrets in committed TOML if an environment/secret mechanism is available.
- Use stable image tags/digests for production when appropriate.
- Keep environment-specific values explicit.
- Validate ports/health checks against actual application listeners.
