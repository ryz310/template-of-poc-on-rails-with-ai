# Deployment

## Current

No Dockerfile/Containerfile, OCI image, Kamal configuration, server, deployment command, CI/CD workflow, runbook, health-check deployment, or rollback procedure exists.

## Decision: initial deployment architecture

Use an OCI image deployed by Kamal to statically provisioned server capacity:

```text
Internet -> kamal-proxy -> Thruster -> Puma -> Rails
```

Application processes, including a worker when separated, use the same versioned image unless a concrete requirement says otherwise. Treat the image and its runtime contract as the deployment abstraction; do not call Kamal APIs from application code.

The application should require only explicit runtime configuration such as:

- `PORT`
- `DATABASE_URL`
- `RAILS_MASTER_KEY`
- object-storage credentials
- external-service credentials

This is a category-level contract. The definitive variable names will be the checked-in application and deployment configuration once created.

## Kamal scope

Continue using Kamal for multiple web servers, distinct web/worker roles, load-balanced statically provisioned hosts, rolling deployments, zero-downtime deployments, and rollback. Two servers or modest fleet growth alone is not a migration trigger.

## Revisit Kamal when

Evaluate ECS/Fargate when multiple signals become clear requirements; two or more are a strong migration signal:

- automatic workload scale-out/scale-in
- scheduler-driven self-healing required by an SLO
- automatic rescheduling onto other capacity after node failure
- canary, linear, or advanced blue-green traffic control
- continual compute-capacity changes
- many independently deployed/scaled services
- complex custom orchestration accumulating in Kamal hooks

Prefer ECS/Fargate over Kubernetes for the next step unless ECS lacks a required capability.

## Revisit for Kubernetes only when

Consider Kubernetes/EKS only for evidence such as many independent services and teams, substantially different service scaling profiles, special scheduling, GPU workloads, a real platform-engineering need, or orchestration requirements ECS cannot meet. Do not adopt it to run a few Rails containers.

## Runbook TODO

After deployment exists, add or link a runbook that contains the real commands and owners for initial deploy, routine deploy, migrations, health verification via Rails `/up`, worker verification, rollback, secret rotation, backup restore, and lost-server recovery.

See [ADR-0003](../adr/0003-use-kamal-with-a-portable-container-boundary.md).
