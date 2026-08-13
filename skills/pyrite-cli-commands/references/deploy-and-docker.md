# Deploy and Docker helpers

## `pyrite docker init`

The command asks interactive questions and writes `Dockerfile` in the current
project. Inspect and preserve an existing Dockerfile before running it because
the current release writes that path rather than merging configurations. Treat
the available templates as a live catalog.

## `pyrite deploy`

CLI v0.1.3 reads the selected/default TOML file and deploys only its first
service entry. Do not tell the user that one invocation deploys every entry in
a multi-service file. Do not claim that this version deploys Postgres from TOML
unless a newer public release documents that behavior.

See `pyrite-deployment-automation` for the TOML schema and CI/IaC workflows.
