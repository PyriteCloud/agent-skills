# Incident response

## Priorities

1. Confirm impact/scope.
2. Stabilize or restore user-facing service.
3. Prevent additional destructive changes.
4. Preserve evidence/timeline.
5. Establish root cause and corrective action.
6. Verify recovery over a meaningful observation window.

## Reversible mitigations

Depending on live support/evidence: rollback to a known-good deployment, restore a previous configuration, adjust replicas/resources, isolate a bad region, repair route/domain config, restore a missing dependency, or revert a recent automation change.

Never recommend a rollback merely because an incident followed a deploy; prove that the new deployment/config differs in a way consistent with the symptom when possible.

## Incident timeline

Record exact timestamps for deploy/build/status activity, error-rate/latency changes, replica/resource changes, configuration operations, mitigation, and recovery.

## Recovery verification

A 'deployed' status alone is insufficient. Verify backend health, expected route/domain behavior, error recovery, representative application requests, and relevant database/storage connectivity.
