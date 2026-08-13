# Pyrite Cloud Agent Skills

A public-safe, source-grounded starter bundle of eight Agent Skills for Pyrite
Cloud.

## Skills

| Skill                          | Purpose                                                                                     |
| ------------------------------ | ------------------------------------------------------------------------------------------- |
| `pyrite-platform-knowledge`    | Explain Pyrite Cloud concepts, capabilities, resource model, lifecycle, and best practices. |
| `pyrite-service-management`    | Deploy, configure, operate, and safely change Pyrite services and related resources.        |
| `pyrite-observe-service`       | Inspect logs, metrics, health, deployments, trends, and service behavior.                   |
| `pyrite-troubleshoot`          | Diagnose failures and degraded behavior, remediate safely, and verify recovery.             |
| `pyrite-optimize-resources`    | Right-size, scale, improve availability/performance, and optimize cost.                     |
| `pyrite-cli-commands`          | Generate and explain commands supported by the Pyrite CLI.                                  |
| `pyrite-deployment-automation` | Work with `pyrite.toml`, Terraform, GitHub Actions, and deployment automation.              |
| `pyrite-migrate`               | Plan and execute migrations from other platforms/infrastructure to Pyrite.                  |

## Knowledge policy

The bundle uses current public Pyrite information and generic operational
guidance. Because Pyrite evolves quickly, every skill follows this authority
order:

1. User-authorized live Pyrite state and tool schemas.
2. Current official public Pyrite documentation and released behavior.
3. Necessary user-facing behavior verified in public Pyrite repositories.
4. Generic cloud-native knowledge.

Never let a stale bundled value override live state. This especially applies to
regions, plans, quotas, prices, CLI versions, Terraform resources, feature
availability, and status semantics. Include only information required to help a
user operate the public product; public source availability alone does not
justify reproducing infrastructure, private topology, authentication internals,
non-public endpoints, or implementation-specific schemas.

## Safety model

For operational actions, use the pattern **understand → inspect → plan → validate → execute → verify**. Inspect existing resources before mutations, prefer updates over duplicates, protect secrets, warn before destructive or hard-to-reverse operations, and distinguish observed facts from inference.

## Snapshot

Public-source verification completed 2026-08-12 against the
[Pyrite documentation](https://www.pyrite.cloud/docs/getting-started/introduction),
[pricing](https://www.pyrite.cloud/pricing), the public
[CLI](https://github.com/PyriteCloud/cli),
[Actions](https://github.com/PyriteCloud/actions), and
[Terraform provider](https://github.com/PyriteCloud/terraform-provider-pyrite)
repositories.
