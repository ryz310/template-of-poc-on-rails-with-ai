# Product Documentation

This directory is the single source of truth for verified product purpose, domain concepts, invariants, relationships, and canonical terminology.

## Current knowledge

No product, user, problem, workflow, domain entity, or canonical term has been specified, and there is no application code from which to derive them. Do not infer a generic SaaS domain from the selected Rails stack.

For that reason, `vision.md`, `domain-model.md`, and `terminology.md` have intentionally not been created yet. Empty templates would look authoritative without adding knowledge.

## Create documents when evidence exists

- Create `vision.md` when the target user, problem, intended outcome, and product boundary are agreed.
- Create `domain-model.md` when concepts, relationships, lifecycle, and invariants are known from requirements or implemented behavior.
- Create `terminology.md` when canonical terms are chosen; record disallowed/legacy synonyms when that prevents ambiguity.

Each statement should cite its source in plain language when useful, such as an approved product decision, issue, or verified implementation. Mark unresolved questions explicitly rather than choosing an answer.

## Decisions needed from humans

- Who is the primary user?
- What problem and outcome define the first product slice?
- What is explicitly outside the product boundary?
- What are the first critical user journeys?
- Which entities exist, who owns them, and what invariants must always hold?
- Are accounts individual or organizational, and is tenancy required?
- What privacy, retention, deletion, export, audit, and availability expectations apply?
