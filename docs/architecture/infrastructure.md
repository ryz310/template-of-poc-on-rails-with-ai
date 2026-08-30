# Infrastructure

## Current

There is no application runtime or production infrastructure in this repository. No database, queue, cache, Action Cable adapter, object storage, server, network, backup, or environment configuration has been created.

## Decision: initial data services

- Prefer PostgreSQL for a product intended to grow as a SaaS.
- SQLite remains an explicit exception for a deliberately bounded, very small PoC.
- Use Active Job with Solid Queue, `Rails.cache` with Solid Cache, and Action Cable with Solid Cable.
- Do not introduce Redis or Sidekiq initially.
- Use Active Storage for attachments; use an S3-compatible production object store such as Cloudflare R2 when persistent object storage is needed.
- Do not make application-container local storage the durable home of production uploads.

For a low-scale initial production environment, PostgreSQL and Rails may share one VPS if availability, performance, and recovery requirements allow it. This is permission for a simple topology, not a claim that such a VPS exists.

## Process evolution

Solid Queue may initially run alongside Puma when workload and failure-isolation needs are small. Split workers into separate processes or containers when job load, latency, resource contention, deploy behavior, or reliability requires independent operation.

## Server bootstrap boundary

Kamal owns application deployment. If a server needs operating-system setup, keep a small idempotent bootstrap script for relevant items such as deploy user, SSH, firewall, timezone, security updates, swap, and backup agent/configuration. Do not duplicate Docker installation work that the selected Kamal workflow correctly owns. Ansible is not an initial requirement.

## Recovery over IaC percentage

Initial VPS, DNS, firewall, bucket, and similar resources may be created through provider consoles. Recovery must nevertheless be possible from versioned deployment configuration, bootstrap instructions/scripts, secrets held outside Git, and verified database backups. See [ADR-0004](../adr/0004-defer-infrastructure-as-code.md).

## Unknown / TODO

- PostgreSQL versus the bounded SQLite exception
- Hosting and object-storage providers and regions
- Environment topology: development, staging, production
- Server sizing, network/firewall rules, and ownership
- Database and object backup frequency, retention, encryption, restore testing, RPO, and RTO
- Whether database availability requires a managed service at launch
- Data residency and disaster-recovery requirements

See [ADR-0002](../adr/0002-use-postgresql-and-the-solid-stack.md).
