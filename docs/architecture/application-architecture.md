# Application Architecture

## Current

No Rails application or application code exists. Ruby and Rails versions are not pinned. There are no models, controllers, routes, views, JavaScript, assets, authentication, storage configuration, jobs, or tests.

## Decision: initial application shape

Build a Rails monolith using:

- Ruby 4.x and Rails 8.1.x, pinning exact compatible versions at bootstrap
- Active Record
- ERB and Hotwire (Turbo and Stimulus)
- Importmap and Propshaft
- Tailwind CSS
- Rails Authentication generator
- Active Storage

Use conventional Rails resource routing and framework directories. Keep domain behavior near the Active Record models and data constraints that protect it. Add Service, Query, or Form Objects only under the criteria in [Coding guidelines](../ai/coding-guidelines.md).

## Frontend boundary

The default is server-rendered HTML with Hotwire, not a frontend SPA. A state-heavy screen such as a workflow builder, diagram editor, or spreadsheet-like UI may use a React island only after concrete interaction requirements show Hotwire is unsuitable. The exception remains local to that surface; it does not justify converting the Rails application into an SPA.

## Internal boundaries

- HTTP behavior: routes, controllers, and views
- Persistence and cohesive domain rules: Active Record models and database constraints
- Asynchronous execution: Active Job
- File attachment API: Active Storage
- Vendor integrations: small adapter/client boundaries with explicit timeouts and errors

These are intended responsibilities, not a requirement to pre-create empty layers.

## Unknown / TODO

- Product behavior, domain entities, invariants, and canonical terms
- Exact Ruby/Rails patch versions and generated Rails options
- Authentication flows and authorization model
- Tenancy/data isolation requirements
- Active Storage attachment types and retention rules
- Any screen that meets the React-island threshold

See [ADR-0001](../adr/0001-use-a-rails-monolith-and-hotwire.md).
