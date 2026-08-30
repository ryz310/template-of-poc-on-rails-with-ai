# ADR-0002: Use PostgreSQL and the Solid Stack

## Status

Accepted; implementation pending.

## Context

The expected product may grow into a SaaS, but the initial system should avoid a separate Redis/Sidekiq operational dependency. Rails 8 provides database-backed queue, cache, and cable components that fit a low-complexity Rails deployment.

## Decision

Prefer PostgreSQL as the application database. A deliberately bounded, very small PoC may choose SQLite after recording the constraint and migration expectation.

Use Active Job with Solid Queue, `Rails.cache` with Solid Cache, and Action Cable with Solid Cable. Do not introduce Redis and Sidekiq initially. Use Active Storage and move production objects to S3-compatible durable storage, such as Cloudflare R2, when production attachments exist.

## Rationale

PostgreSQL offers a durable growth path for a SaaS without requiring an early database migration. The Solid Stack keeps the initial data infrastructure within Rails and the relational database, reducing services to provision, secure, back up, observe, and recover.

## Consequences

- Queue, cache, cable, and application workload can contend for database resources and must be observed.
- A shared single-VPS database is a permitted low-cost start but has a larger failure domain.
- Solid Queue workers may share a process/container initially, then separate without changing the job API.
- Object storage credentials, lifecycle, backups, and access policy remain operational work.

## Revisit when

- Measured queue/cache/cable load harms database or request performance.
- Queue latency, throughput, scheduling, or operational features cannot meet explicit requirements.
- Availability, recovery, or maintenance requirements justify managed PostgreSQL.
- SQLite was selected and concurrency, extensions, data size, or production growth exceeds its bounded purpose.
- An attachment workload requires a different storage capability, region, or compliance property.
