# Lifecycle and safety

## Status-aware operations

Read the active deployment status before initiating another lifecycle action. Current status families include build, deploy, pause, stop, cancel, and generic failure states.

Do not treat an in-progress state as success. After a mutation, poll/re-read via the available live tool until the operation reaches a meaningful terminal state or until the user only requested initiation.

## Rollback/redeploy

Before rollback or redeploy:

- identify the current deployment and the intended known-good version/config;
- compare image/Git SHA/config differences;
- preserve environment variables, volumes, domains, and routing unless intentionally changing them;
- verify health and traffic after the operation.

## Deletion

Before destructive deletion, inspect dependencies such as environments, active deployments, domains, persistent data, database consumers, project ownership, and automation/IaC that may recreate the resource. Explain data-loss implications when present.

## Cross-cutting mutation rule

Use **inspect → validate → mutate → verify**. If the tool only confirms request acceptance, explicitly report that the resource is still transitioning.
