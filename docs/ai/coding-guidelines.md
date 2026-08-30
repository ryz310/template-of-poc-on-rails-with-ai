# Coding Guidelines

## Status and scope

No Rails application exists yet. These are implementation rules for the intended Rails application, not a description of current code. Once code exists, update this guide only for project-wide conventions; document current structure under [Application architecture](../architecture/application-architecture.md).

## Rails conventions first

- Model resources with conventional REST routes and standard controller actions.
- Prefer Active Record associations, validations, scopes, callbacks used with restraint, and database constraints.
- Use Rails-provided helpers and framework APIs directly unless a real boundary needs isolation.
- Keep names aligned with product terminology; do not invent synonyms such as Account, Organization, Workspace, and Tenant interchangeably.
- Prefer conventional Rails directories. Add a new architectural layer only with a defined responsibility and multiple credible consumers.

## Controllers and models

Controllers translate HTTP input into an application operation, select the response, and enforce request-level concerns. Keep business rules out of controllers.

Models own persistence behavior, relationships, invariants, and cohesive domain behavior. Avoid both extremes: controllers containing domain logic and models becoming unrelated utility collections.

Use database constraints for invariants that must remain true under concurrency. Application validation improves feedback but is not a substitute for appropriate unique, foreign-key, and null constraints.

## Service Objects

Do not create a Service Object for ordinary CRUD, a single model method, or to make a controller visually shorter.

A Service Object is justified when one named business operation coordinates several models or side effects, has meaningful transaction/error behavior, and cannot remain cohesive on one model. Give it a domain operation name, one clear public entry point, explicit inputs, and explicit outcomes. Do not create generic `BaseService` frameworks.

## Query Objects

Start with an Active Record relation or named scope. Extract a Query Object when a query is reused, has several optional dimensions, contains substantial SQL, or needs focused behavior tests. It must return a composable relation where practical; do not use it to hide all database access.

## Form Objects

Use a regular model-backed form for one-record CRUD. A Form Object is appropriate for a genuinely non-persistent form or a form that coordinates multiple records with cross-record validation. Do not introduce one merely to rename permitted parameters.

## Views, Hotwire, and JavaScript

- Render HTML with ERB by default.
- Use Turbo Frames and Turbo Streams for server-driven interaction.
- Keep Stimulus controllers small, DOM-oriented, and reusable only where reuse is real.
- Use Importmap unless a concrete package/build requirement demands a bundler.
- Do not mirror server state in JavaScript without a clear interaction need.
- Introduce React only as an isolated island for a state-heavy UI such as a workflow builder, diagram editor, or spreadsheet-like surface after documenting why Hotwire is inadequate.
- Do not turn the whole Rails application into an SPA to support one exceptional screen.

## Background jobs

Use Active Job, initially backed by Solid Queue, for slow, retryable, scheduled, or request-independent work. Pass stable record identifiers rather than large mutable payloads. Jobs must tolerate retries, handle missing/stale records intentionally, and expose failures rather than swallowing them.

Keep jobs thin when domain behavior belongs on a model or operation object. Do not make external side effects transactionally ambiguous; enqueue after committed state when the job depends on that state.

## Transactions and locking

Put one business operation that requires atomicity inside a database transaction. Do not hold a database transaction open during external network calls. Use constraints, atomic updates, optimistic/pessimistic locking, or idempotency keys based on a demonstrated concurrency risk.

## Exceptions and outcomes

- Raise for exceptional failures; use validation errors or explicit result data for expected user-correctable outcomes.
- Rescue at the boundary that can add context, translate the failure, retry safely, or render a response.
- Never use a broad rescue that hides programmer errors or reports success after failure.
- Preserve exception context and make operational failures observable.

## External services

Keep vendor-specific clients at a narrow integration boundary and translate their failures once. Set timeouts, define retry/idempotency behavior, and avoid calling external APIs from model callbacks. Do not build a generic provider framework before a second real provider or replacement requirement exists.

## Security and data handling

Use strong parameters, output escaping, CSRF protection, secure cookie defaults, and framework authentication conventions. Authorization must be explicit at request boundaries once its model is chosen. Never log secrets or unnecessarily sensitive data. See [Security](../architecture/security.md).
