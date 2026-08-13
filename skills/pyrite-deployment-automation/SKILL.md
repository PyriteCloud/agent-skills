---
name: pyrite-deployment-automation
description: Design, author, and review repeatable Pyrite delivery workflows using pyrite.toml, the public CLI setup action, CLI-driven pipelines, and Terraform where currently supported. Use for CI/CD, environment promotion, secrets, approvals, drift ownership, rollback, monorepos, declarative configuration, or Infrastructure as Code targeting Pyrite.
metadata:
  author: Pyrite Cloud
  version: "0.0.0"
---

# Pyrite Deployment Automation

Generate automation only from a verified tool, action, and provider surface.

## Workflow

1. Define the deployment unit, target environments, trigger, promotion path, rollback objective, and production approval boundary.
2. Assign one source of truth to each managed field across `pyrite.toml`, Terraform, live tools/UI, and manual operations.
3. Verify the exact CLI release, action revision, provider release/schema, and authentication method before generating configuration.
4. Read the reference for every selected interface and model its current limitations explicitly.
5. Keep secrets in the platform or CI secret mechanism and pass only the minimum required permissions.
6. Build a repeatable workflow with explicit working directories, immutable artifact identity, environment mapping, validation, and production gates.
7. Validate syntax and target identity before deployment. Pin mutable dependencies to reviewed immutable versions for production.
8. Verify the Pyrite deployment, route, health, and representative application behavior after the automation reports success.
9. Document ownership, rollback inputs, and any unsupported step that still requires a different interface or manual action.

Complete the workflow only when every generated field/action is supported by a verified version, secret and environment boundaries are explicit, and deployment plus rollback have checkable verification criteria.

## References

- Read [references/pyrite-toml.md](references/pyrite-toml.md) before generating or reviewing deployment configuration.
- Read [references/github-actions.md](references/github-actions.md) before generating a GitHub Actions setup or deployment workflow.
- Read [references/terraform.md](references/terraform.md) before proposing or generating Terraform, including provider installation, resources, arguments, or import.
- Read [references/pipeline-design.md](references/pipeline-design.md) when designing promotion, gates, rollback, monorepo scope, or source-of-truth ownership.
