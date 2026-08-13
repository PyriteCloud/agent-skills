# Networking and domains

## Networking workflow

1. Determine whether the workload should be public or private.
2. Identify required ports and application protocols.
3. Verify the container listens on the configured port and on an externally reachable interface such as `0.0.0.0`/`::` as appropriate.
4. Apply service networking/port configuration.
5. If using a domain, attach/map it to the correct service environment/route.
6. Verify DNS resolution separately from TLS and origin routing.
7. Test the actual protocol end to end.

## Domains and TLS

For a custom domain, reason through:

**domain attachment → DNS → certificate/TLS → route → backend health**

Do not collapse these into one error category. A valid DNS record can still route to an unhealthy origin; a healthy origin can still fail TLS; a certificate can be valid while the route targets the wrong environment.

If a proxy or CDN is in front, compare proxied behavior with direct-origin behavior when diagnostically appropriate.

## Private networking

For internal service-to-service connectivity, use Pyrite's documented private networking rather than exposing a service publicly solely to make another Pyrite service reach it. Verify the private address, access settings, and regional reachability.
