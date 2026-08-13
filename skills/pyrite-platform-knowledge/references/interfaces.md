# Pyrite interfaces

## Live Pyrite tools

Use user-authorized Pyrite tools as the preferred runtime source for current
resource state and available operations. Tool names can evolve, so reason from
the provided descriptions and schemas rather than hardcoding names. Report only
the fields needed for the user's request.

## CLI

The latest verified public CLI release as of 2026-08-12 is
[v0.1.3](https://github.com/PyriteCloud/cli/releases/tag/v0.1.3). It can
authenticate interactively, generate Dockerfiles, inspect
Teams/Projects/Services/Environments, and deploy from `pyrite.toml`. See
`pyrite-cli-commands` for exact commands and recheck the releases page for newer
versions.

## `pyrite.toml`

CLI v0.1.3 accepts a top-level `project_id` and `services` array but deploys only
the first service entry per invocation. Treat this as a version-specific CLI
limitation, not a platform-wide limitation.

## Terraform

As of 2026-08-12, the public
[Terraform provider repository](https://github.com/PyriteCloud/terraform-provider-pyrite)
has no published release and remains scaffolding-oriented. Its current source
registers `pyrite_project` as its only Pyrite resource. Do not present provider
configuration as production-ready or invent other resources without verifying
a published/installed provider version.

## GitHub Actions

As of 2026-08-12, the official action repository documents
[`setup-pyrite-cli`](https://github.com/PyriteCloud/actions/tree/main/setup-pyrite-cli)
using `@main`. It installs a requested CLI version and verifies the binary. No
stable action tag is currently published, so verify the ref and pin an immutable
commit for production. Do not invent action names from a desired workflow.
