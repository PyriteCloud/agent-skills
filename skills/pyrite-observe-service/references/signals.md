# Observability signals

## Metrics

Use the metrics exposed by the current Pyrite interface, commonly including:

- CPU usage
- memory usage
- disk usage
- replica count
- network usage

Select the requested time range and use only supported aggregation or filters.
Compare per-replica and regional data when the interface provides those
dimensions.

## Logs

Analyze logs with timestamp-aware filtering and make sure the selected window
covers the incident.

Useful log dimensions include deployment, region, replica/instance, severity when available, and free-text/error patterns.

## Deployment/activity data

Correlate user-visible deployment/activity timestamps with metric and log
changes to determine whether behavior began near a deploy, build, pause/resume,
restart, or configuration change.

## Health and replicas

Use service status, active deployment status, region status, replica count, and health-check behavior together. A single aggregate 'healthy' state may hide a regional or partial-replica problem.
