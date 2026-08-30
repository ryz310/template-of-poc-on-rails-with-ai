# ADR-0003: Use Kamal with a Portable Container Boundary

## Status

Accepted; implementation pending.

## Context

The initial product needs low-cost, understandable deployment without adopting a workload orchestrator. It should still preserve a path from a VPS to managed container capacity.

## Decision

Build the Rails application as an OCI image and initially deploy it with Kamal through `kamal-proxy`, Thruster, and Puma. Keep application runtime configuration environment-driven and free of Kamal-specific domain behavior.

Continue using Kamal for statically provisioned multiple web servers, web/worker role separation, load balancing, rolling deployment, zero-downtime deployment, and rollback. If dynamic scheduling becomes necessary, prefer evaluating ECS/Fargate before Kubernetes.

## Rationale

Kamal provides a small operational model for container deployment to known servers. The OCI image is a replaceable boundary: the same application artifact can later run under ECS/Fargate without an application rewrite.

## Consequences

- The team owns server capacity, host recovery, networking, and database operations not delegated to a provider.
- Static capacity is simpler but does not automatically reschedule workloads after host loss.
- Deployment and rollback runbooks must be created and tested with the real environment.
- Migration should be based on scheduler requirements, not merely server count.

## Revisit when

Evaluate ECS/Fargate when at least two of these become clear requirements, or one is independently decisive:

- automatic scale-out/scale-in
- SLO-driven scheduler self-healing or rescheduling after node failure
- advanced canary, linear, or blue-green traffic control
- continual compute-capacity changes
- many independently deployed/scaled services
- custom orchestration makes Kamal hooks materially complex

Evaluate Kubernetes/EKS only when many services/teams, heterogeneous scaling, special scheduling or GPU workloads, a platform-engineering function, or a requirement ECS cannot meet justifies its cost.
