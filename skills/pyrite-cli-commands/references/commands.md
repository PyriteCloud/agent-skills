# Current CLI command reference

## Teams

```bash
pyrite teams list
pyrite teams get --team-id <TEAM_ID>
```

## Projects

```bash
pyrite projects list
pyrite projects list --team-id <TEAM_ID>
pyrite projects get --project-id <PROJECT_ID>
```

Without a Team ID, project listing can prompt for a Team interactively.

## Services

```bash
pyrite services list
pyrite services list --team-id <TEAM_ID>
pyrite services list --project-id <PROJECT_ID>
pyrite services get --service-id <SERVICE_ID>
```

If filters are omitted, the CLI can guide Team/Project selection interactively.

## Service Environments

```bash
pyrite environments list --service-id <SERVICE_ID>
pyrite environments get --environment-id <ENVIRONMENT_ID>
```

## Deployment

```bash
pyrite deploy
pyrite deploy -f path/to/pyrite.toml
```

CLI v0.1.3 supports `-f` for the TOML path and defaults to `pyrite.toml`.
