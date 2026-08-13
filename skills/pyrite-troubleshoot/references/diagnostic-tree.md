# Diagnostic tree

## 1. Lifecycle/status

Start from current Service and Deployment statuses and interpret the exact
labels using the current interface.

- Build in progress or failed → inspect source, dependencies, build context, and Dockerfile.
- Deployment in progress or failed → inspect runtime, resources, image, storage, and networking configuration.
- Network configuration in progress or failed → inspect service exposure, ports, domains, and routes.
- Pending unusually long → determine which stage is waiting.
- Paused, stopped, or canceled → confirm whether intentional before treating it as failure.

## 2. Build

Check source type, Git SHA/branch, builder, context, Dockerfile path, dependency install, build output, and image production. Distinguish build failure from successful build followed by deployment failure.

## 3. Runtime/startup

Check image, registry access, runtime, command/args, required environment, filesystem paths, operating-system permissions, listening address/port, and startup logs.

## 4. Health

Check health-check port/protocol/path and timing fields against actual application behavior. Determine whether the process is alive but the health check is wrong, or the application truly is not ready.

## 5. Resources

Compare CPU/memory usage with allocation/plan and look for restart/OOM evidence. Check replica changes before attributing aggregate usage to per-instance pressure.

## 6. Network/domain

Follow: DNS → TLS → route → backend service → target port → application listener. For private connectivity, verify the documented private address, access settings, and regional reachability. Test direct origin separately from a proxy/CDN when useful.

## 7. Database/storage

For DB connection errors separate DNS/connectivity, TLS, authentication, database availability, pool exhaustion, and application configuration. For volumes separate attachment/mount failure, permissions, capacity, and application path assumptions.

## 8. Regression

Compare with the previous known-good deployment: image/Git SHA, env/config, plan, regions/replicas, ports/health checks, domains/networking, volumes, and database changes.
