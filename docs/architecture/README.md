# Architecture

This directory is the single source of truth for **what the system currently is**. Because the repository has not yet been bootstrapped, each document also records the accepted initial direction under a separate **Decision** heading.

## Status vocabulary

- **Current**: verified in repository code/configuration or an observed environment.
- **Decision**: accepted direction that must guide implementation but is not necessarily implemented.
- **Unknown / TODO**: needs product, security, or operational input; do not infer it.
- **Revisit when**: evidence that triggers evaluation of a different decision.

## Documents

- [Application architecture](application-architecture.md)
- [Infrastructure](infrastructure.md)
- [Deployment](deployment.md)
- [Observability](observability.md)
- [Security](security.md)

Reasons and alternatives belong in [ADRs](../adr/README.md), not in these current-state documents. Agent behavior belongs in [docs/ai](../ai/README.md). Product/domain facts belong in [docs/product](../product/README.md).
