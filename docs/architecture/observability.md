# Observability

## Current

No APM, error tracking, structured event integration, logs pipeline, metrics, uptime monitor, job dashboard, or alert is configured. Rails `/up` is not available because the application does not yet exist.

## Decision: initial observability

Use AppSignal as the first observability platform when the application is instrumented. Do not attempt to recreate APM using Rails primitives alone. Expected platform coverage is:

- transaction tracing and APM
- error tracking
- slow SQL and external HTTP tracing
- logs and custom metrics
- host CPU, memory, disk, disk I/O, and load average
- uptime monitoring

Use Rails structured events (`Rails.event`) for meaningful application events, Mission Control Jobs for operational inspection of jobs, and Rails `/up` for a basic application health endpoint. These complement rather than replace end-to-end observability.

## Service indicators

Start with:

- request rate and error rate
- p50, p95, and p99 latency
- slow/time-consuming endpoints, slow SQL, and N+1 queries
- external API latency and failures
- CPU, memory, disk capacity, disk I/O, and load
- job failures and retries
- Solid Queue depth, queue latency, and job duration

Add alerts sparingly. Each alert needs an actionable condition, an owner, a response, and a review path. Dashboard presence alone does not justify paging.

## Unknown / TODO

- AppSignal account, environments, retention, data handling, and cost threshold
- Log destination, format, redaction policy, and retention
- Initial SLOs and alert thresholds
- Uptime check locations and ownership
- On-call/escalation process
- Custom product metrics, which depend on product requirements

See [ADR-0005](../adr/0005-use-appsignal-as-the-initial-observability-platform.md).
