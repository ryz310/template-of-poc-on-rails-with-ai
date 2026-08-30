# Architecture Decision Records

ADRs explain why a consequential choice was made, alternatives/trade-offs, and the evidence that should trigger reevaluation. The current implemented state remains documented under [Architecture](../architecture/README.md).

An **Accepted** ADR can describe an approved direction that has not yet been implemented. It must not be cited as evidence that a component is currently installed or running.

## Index

| ADR | Status | Decision |
| --- | --- | --- |
| [ADR-0001](0001-use-a-rails-monolith-and-hotwire.md) | Accepted | Use a Rails monolith and Hotwire-first UI |
| [ADR-0002](0002-use-postgresql-and-the-solid-stack.md) | Accepted | Prefer PostgreSQL and use Solid Queue/Cache/Cable |
| [ADR-0003](0003-use-kamal-with-a-portable-container-boundary.md) | Accepted | Use Kamal initially with an OCI image boundary |
| [ADR-0004](0004-defer-infrastructure-as-code.md) | Accepted | Defer IaC until concrete reproducibility needs arise |
| [ADR-0005](0005-use-appsignal-as-the-initial-observability-platform.md) | Accepted | Use AppSignal as the initial observability platform |

## Creating an ADR

Use the next four-digit number and this structure:

```markdown
# ADR-XXXX: Title

## Status

Proposed / Accepted / Superseded by ADR-XXXX

## Context

## Decision

## Rationale

## Consequences

## Revisit when
```

`Revisit when` is mandatory and must contain observable conditions. Do not create ADRs for routine implementation details. To change an accepted decision, add a new ADR and mark the old one superseded rather than rewriting history.
