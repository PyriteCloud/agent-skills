# Pipeline design

## Environment mapping

Make branch/ref → Pyrite environment mapping explicit. Avoid accidental production deployment from untrusted pull-request contexts.

Common conceptual pattern:

- pull request → preview/dev
- integration/default branch → staging
- protected release/tag/manual approval → production

Adapt to the user's actual process; this is not a Pyrite-enforced convention.

## Gates

Before production deploy: validate config, build/test application, verify required secrets, confirm target Team/Project/Service/Environment, and require approval where appropriate.

After deploy: wait/read lifecycle status, test route/health, and surface logs when deployment fails.

## Rollback

Record image digest or Git SHA deployed to each environment. A rollback workflow should identify a known-good artifact/config rather than simply rerun the latest pipeline.

## Monorepos

Scope deployments to changed applications and explicit working directories. Keep each service's Docker context/Dockerfile/TOML configuration unambiguous.

## IaC ownership

Avoid having Terraform, `pyrite deploy`, UI automation, and manual edits all manage the same field without a clear source-of-truth policy. Otherwise normal operations become drift.
