# ADR-0001: Use a Rails Monolith and Hotwire

## Status

Accepted; implementation pending.

## Context

The project needs to move from zero to a validated product quickly with a small operational surface. A split backend/frontend or early service decomposition would add interfaces, deployment units, duplicated validation, and coordination before the product domain is known.

## Decision

Use Ruby 4.x and Rails 8.1.x as a Rails monolith with Active Record, ERB, Hotwire, Importmap, Propshaft, and Tailwind CSS. Start authentication with the Rails Authentication generator and attachments with Active Storage.

Use React only as an isolated island for a screen with demonstrably heavy client-side state that Hotwire cannot reasonably support. Do not turn the full application into an SPA for that exception.

## Rationale

Rails conventions provide an integrated path for HTML delivery, persistence, background jobs, security defaults, and testing. A monolith minimizes cross-system coordination and keeps change inexpensive while the domain is evolving. Hotwire preserves server-owned state and enables rich interaction without adopting a separate frontend application by default.

## Consequences

- The team must learn and follow Rails conventions rather than recreating patterns from other ecosystems.
- Application and deployment boundaries remain coarser than in a service architecture.
- Highly stateful client interaction may need a deliberately isolated JavaScript architecture.
- Exact compatible Ruby/Rails versions must be pinned when bootstrapping the app.

## Revisit when

- A measured UI requirement cannot be met maintainably with Turbo and Stimulus.
- A bounded component needs independent scaling, reliability, ownership, or deployment and the cost is justified.
- Rails/Ruby support or compatibility prevents meeting a concrete requirement.
- Multiple teams experience demonstrated coordination bottlenecks that a clearer service boundary would solve.
