# AGENTS.md

このファイルは、このリポジトリで作業するAI Coding Agent向けのcanonical entry pointです。ツール固有の指示より先に、ここから関連文書へ進んでください。

## Project overview

このリポジトリは、Ruby on Railsで新規プロダクトを0→1開発するための土台です。優先順位は次のとおりです。

1. 開発速度
2. システムの単純さ
3. インフラ・運用コストの低さ
4. Rails標準・Rails Wayとの整合性
5. 必要性が明らかになった時点で拡張できること

## Repository status

- 現在はドキュメント基盤のみで、Railsアプリケーションは存在しない。
- Gemfile、Gemfile.lock、package設定、database.yml、Solid Stack設定は存在しない。
- Dockerfile、Kamal設定、CI、テスト、認証、production infrastructureは存在しない。
- 決定済みの技術方針を「導入済み」「稼働中」と表現しない。
- 実装が追加されたら、コードと設定をsource of truthとしてarchitecture文書のCurrent節を更新する。

## Read before changing anything

1. [docs/ai/development-principles.md](docs/ai/development-principles.md)
2. [docs/ai/workflow.md](docs/ai/workflow.md)
3. 変更内容に対応する以下の文書

| Change | Read first |
| --- | --- |
| Rails application code | [coding guidelines](docs/ai/coding-guidelines.md), [application architecture](docs/architecture/application-architecture.md) |
| Tests or behavior | [testing guidelines](docs/ai/testing-guidelines.md), relevant product docs |
| Database, queue, cache, cable, storage | [infrastructure](docs/architecture/infrastructure.md), relevant [ADRs](docs/adr/README.md) |
| Container or deployment | [deployment](docs/architecture/deployment.md), [ADR-0003](docs/adr/0003-use-kamal-with-a-portable-container-boundary.md) |
| Monitoring or logging | [observability](docs/architecture/observability.md), [ADR-0005](docs/adr/0005-use-appsignal-as-the-initial-observability-platform.md) |
| Authentication, authorization, secrets, dependency security | [security](docs/architecture/security.md) |
| Product behavior or terminology | [product docs](docs/product/README.md) |
| Architecture decision | Current architecture doc and [ADR guide](docs/adr/README.md) |

## Non-negotiable development principles

- Prefer boring technology.
- Prefer Rails built-ins before adding dependencies.
- Do not introduce distributed systems without concrete evidence.
- Do not optimize for hypothetical scale.
- Prefer deleting infrastructure over adding infrastructure.
- Keep infrastructure replaceable.
- Do not create custom abstractions for trivial CRUD.
- Do not introduce an architecture pattern merely because it is fashionable or familiar.
- Do not infer product requirements, domain models, infrastructure resources, or scale requirements.
- Choose the smallest change that satisfies the observed requirement.

See [development principles](docs/ai/development-principles.md) for the decision process.

## Initial technical decisions, not current implementation

Unless a later accepted ADR or existing implementation says otherwise, new application work should start from:

- Ruby 4.x and Rails 8.1.x, with exact supported versions pinned when the app is created
- Rails monolith, Active Record, ERB, Hotwire, Importmap, Propshaft, Tailwind CSS
- Rails Authentication generator and Active Storage
- PostgreSQL by default; SQLite only for a deliberately bounded, very small PoC
- Active Job with Solid Queue, Rails.cache with Solid Cache, Action Cable with Solid Cable
- Kamal with an OCI image as the deployment boundary
- AppSignal as the initial observability platform when observability is configured

Read the [ADR index](docs/adr/README.md) for rationale, trade-offs, and mandatory revisit conditions.

## Coding guardrails

- Follow Rails REST conventions and conventional file placement.
- Keep controllers focused on HTTP concerns; put domain invariants close to the model/data they protect.
- Do not wrap Active Record in a Repository Pattern.
- Do not create Service Objects for simple CRUD or one-line model calls.
- Introduce Service, Query, or Form Objects only when their documented criteria are met.
- Prefer Turbo and small Stimulus controllers. React is allowed only as an isolated screen/component with substantial client-side state that Hotwire cannot reasonably handle.
- Use background jobs for work that is slow, retryable, or outside the request lifecycle; make retries safe.
- Define transaction boundaries around one business operation, not around remote network calls.

Full rules: [coding guidelines](docs/ai/coding-guidelines.md).

## Commands and verification

There are currently no repository-specific setup, development, test, lint, security, or deploy commands. Do not document or claim to run commands that do not exist.

After the Rails app is created:

- Prefer repository-owned `bin/*` scripts.
- Prefer `bin/ci` as the single CI entry point.
- Derive commands from checked-in scripts and configuration, never from assumptions.
- Run the narrowest relevant test during iteration and the complete applicable verification before handoff.
- Report commands that were run, failures, and checks that could not be run.
- Keep CI provider workflows thin and call `bin/ci` from them where practical.

Expected verification categories, once configured, are tests, RuboCop, Brakeman, bundler-audit, and relevant frontend/importmap audits. Their mention here is not evidence that they are installed.

## Dependency policy

Before adding a gem, JavaScript package, external service, datastore, or infrastructure component:

1. Show why Rails or the existing stack cannot reasonably meet the requirement.
2. Tie the addition to a current requirement, not hypothetical scale.
3. Evaluate maintenance, security, operational, migration, and removal costs.
4. Prefer a small, mature dependency with a narrow role.
5. Update affected architecture docs; create an ADR only for a consequential or difficult-to-reverse choice.

Never add dependencies as part of documentation-only work.

## Documentation rules

- `AGENTS.md`: concise AI entry point and routing.
- `docs/ai/`: how agents should work.
- `docs/architecture/`: what exists now, plus clearly labelled initial decisions.
- `docs/adr/`: why consequential choices were made and when to revisit them.
- `docs/product/`: verified product and domain knowledge.
- `README.md`: human entry point, setup, development, test, and deploy links when those workflows exist.

Avoid copying the same explanation across layers; link to its source of truth. Never present a target state as current. Update docs in the same change when code makes a Current statement false. Do not create speculative product documents to make the tree look complete.

## Standard workflow

Follow [docs/ai/workflow.md](docs/ai/workflow.md): inspect, read relevant docs and ADRs, choose the smallest design, implement, verify, self-review, then update documentation only where facts or decisions changed.

If a requested implementation conflicts with an accepted ADR, do not silently work around it. Explain the conflict and either keep the existing decision or propose a superseding ADR with explicit human approval.
