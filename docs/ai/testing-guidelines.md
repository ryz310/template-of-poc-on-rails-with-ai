# Testing Guidelines

## Current status

No application or test framework is currently configured, so no test command exists. The initial preference is Rails' standard Minitest stack, fixtures, Capybara, and system tests. If the repository adopts another framework such as RSpec before these guidelines are implemented, do not replace it solely to match this preference.

## Test behavior, not implementation shape

- Assert public behavior, persisted state, rendered responses, emitted jobs/events, and externally visible side effects.
- Avoid tests that require a particular private method, callback arrangement, or file decomposition.
- Keep tests deterministic and independent of execution order.
- Reproduce a bug with a failing test where practical before fixing it.
- Test consequential failure paths and boundary conditions, not only the happy path.

## Test levels

- **Model/domain tests**: validations with meaningful behavior, invariants, state changes, calculations, and complex domain logic.
- **Request/integration tests**: routing, authentication/authorization, parameters, responses, and complete server-side operations.
- **Job tests**: enqueue behavior, idempotency/retry-sensitive behavior, stale records, and side effects.
- **System tests**: only critical user journeys and interaction that genuinely crosses browser boundaries.

Do not duplicate the same assertion at every level. Choose the lowest-cost level that proves the behavior, then add a system test only when browser integration is the risk.

## Fixtures and test data

Prefer small, readable fixtures with meaningful stable names. Create data inside a test when the setup is unique to that behavior. Avoid large global fixture graphs and factories that obscure which attributes matter.

## Mocks and external boundaries

Use real application objects and the test database by default. Mock at external process/network boundaries or to force a difficult failure mode. Avoid long mock chains and expectations on private collaborator calls; they make harmless refactors expensive.

Contract-test important vendor adapters with sanitized fixtures or a controlled test endpoint where useful, while keeping routine CI deterministic and independent of live services.

## Production design

Do not add a production abstraction solely to make a test easy. Introduce seams where the production design has a real boundary, such as time, random identifiers, or an external client.

## Verification workflow

Once repository commands exist:

1. Run the narrowest relevant test while iterating.
2. Run the affected suite.
3. Run the repository's full `bin/ci` before handoff when proportionate to the change.
4. Report any check that was skipped or unavailable.

Performance, concurrency, or security regressions require the corresponding focused check; ordinary unit tests alone may not cover them.
