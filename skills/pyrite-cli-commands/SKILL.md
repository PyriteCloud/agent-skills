---
name: pyrite-cli-commands
description: Generate, explain, and validate exact commands supported by a specified public Pyrite CLI release. Use for installation, upgrade, authentication, Dockerfile initialization, Team/Project/Service/Environment lookup, deployment from pyrite.toml, shell syntax, command output, flags, interactive behavior, side effects, or CLI errors.
metadata:
  author: Pyrite Cloud
  version: "0.0.0"
---

# Pyrite CLI Commands

## Workflow

1. Determine the installed or requested CLI version from user context or `pyrite --version`. Treat “latest” as a request to check the [official releases](https://github.com/PyriteCloud/cli/releases).
2. Match that version to public release documentation before selecting commands, flags, configuration fields, or behavior.
3. Read the reference that owns the requested command family.
4. Generate the smallest complete command using explicit placeholders such as `<TEAM_ID>` and a code-fence language matching the shell.
5. Explain prerequisites, working directory, interactive prompts, output, file writes, credential handling, and version-specific limitations that affect execution.
6. If the requested operation is absent from the verified command surface, state that directly and route to a currently supported interface without inventing syntax.

Complete the answer only when every command and flag is verified for the named release and every material prompt, side effect, and unsupported assumption is explicit.

## References

- Read [references/installation-and-auth.md](references/installation-and-auth.md) before giving install, upgrade, container invocation, login, logout, or CI-authentication guidance.
- Read [references/commands.md](references/commands.md) before giving Team, Project, Service, Environment, or deploy syntax for the referenced snapshot.
- Read [references/deploy-and-docker.md](references/deploy-and-docker.md) before running or explaining `docker init`, `deploy`, Dockerfile writes, or multi-service behavior.
