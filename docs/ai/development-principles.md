# Development Principles

## Order of priorities

Optimize in this order: delivery speed, simplicity, low infrastructure/operations cost, Rails Way, and then future extensibility. Extensibility means keeping boundaries replaceable, not prebuilding unused systems.

## Decision ladder

For each implementation or technology choice, proceed in order:

1. Confirm the current product requirement and repository facts.
2. Use a direct Rails convention if it satisfies the requirement.
3. Reuse an existing project abstraction only if it already fits.
4. Add the smallest local abstraction when concrete repetition or complexity justifies it.
5. Add a dependency or external service only when its present value exceeds its lifecycle cost.
6. Add distributed infrastructure only with measured load, reliability, or organizational evidence.

Stop at the first adequate option.

## Prefer boring and reversible choices

- Prefer well-understood Rails defaults and common operational patterns.
- Keep the application deployable as an OCI image with environment-driven configuration.
- Avoid coupling domain code to Kamal, a VPS provider, AppSignal, or object storage vendor APIs.
- Prefer a migration path and a clear revisit trigger over speculative flexibility.
- Remove obsolete paths instead of maintaining two abstractions indefinitely.

## Evidence required for complexity

Do not add a cache tier, second datastore, message broker, service boundary, SPA, orchestrator, or IaC tool solely because it may be useful later. Record the concrete constraint: measured latency, queue delay, failure mode, SLO, operational repetition, independent release need, or UI state complexity.

Server count by itself does not justify replacing Kamal. A future possibility by itself does not justify Kubernetes, Redis, React, Terraform/OpenTofu, or a microservice.

## Abstraction policy

An abstraction should name a stable project concept or isolate a real source of complexity. It should not merely move Rails code into another file.

Avoid:

- Service Objects for trivial CRUD
- Repository Pattern wrappers over Active Record
- wrappers that restate Rails APIs
- generic base classes with only one implementation
- speculative extension points
- separate services without independent scaling, reliability, ownership, or release needs

## Current, decision, and future

Use these meanings consistently in documentation:

- **Current**: verified in checked-in code/configuration or an observed environment.
- **Decision**: accepted direction for the next implementation; it may not yet exist.
- **Revisit when**: evidence that should trigger a new comparison, not an automatic migration.

Do not turn a Decision into a Current statement until implementation is present and verified.

## Dependency checklist

Before proposing a dependency, answer:

- Which current requirement is not adequately served by Rails or the existing stack?
- What operational and security work does this add?
- How is it tested, upgraded, observed, and removed?
- Does it create a data or vendor migration concern?
- Is the choice consequential enough for an ADR?

If the answers are missing, keep the simpler design.
