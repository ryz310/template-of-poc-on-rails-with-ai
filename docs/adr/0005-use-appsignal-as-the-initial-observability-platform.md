# ADR-0005: Use AppSignal as the Initial Observability Platform

## Status

Accepted; implementation pending.

## Context

The application will need transaction tracing, error tracking, slow SQL and external-call visibility, logs, metrics, host visibility, and uptime checks. Rails events and health endpoints are useful signals but do not provide a complete APM capability.

## Decision

Use AppSignal as the first observability platform when the application is instrumented. Complement it with meaningful Rails structured events (`Rails.event`), Mission Control Jobs, and Rails `/up`. Observe Solid Queue depth, latency, duration, failures, and retries in addition to request and host signals.

Keep initial alerting small and actionable.

## Rationale

A unified service reduces integration and operational work while providing the minimum cross-layer visibility expected for a small production Rails system. It avoids building an incomplete custom APM from Rails primitives.

## Consequences

- AppSignal becomes an external dependency with cost, data-handling, retention, and vendor considerations.
- Instrumentation must avoid secrets and unnecessary personal data.
- Service levels, alert thresholds, ownership, and log retention still require explicit decisions.
- Application domain behavior must not depend on the monitoring vendor.

## Revisit when

- cost or retention no longer fits usage and operational needs
- data residency, privacy, compliance, or access-control requirements cannot be met
- required traces, logs, metrics, uptime, or Solid Queue signals cannot be captured adequately
- alerting/on-call integrations fail operational requirements
- organization-wide observability standardization makes another platform materially simpler
