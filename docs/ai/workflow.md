# AI Change Workflow

## 1. Inspect before designing

- Read repository status, relevant code, configuration, and existing tests.
- Read `AGENTS.md`, the relevant architecture document, product document, and active ADRs.
- Distinguish verified Current facts from accepted but unimplemented Decisions.
- Check the worktree and preserve unrelated user changes.

## 2. Define the smallest valid change

- Restate the observed requirement and constraints.
- Prefer the direct Rails path and existing conventions.
- Identify data migrations, backward compatibility, security, and operational impact.
- If the request conflicts with an accepted ADR or requires an unmade product decision, surface that before implementing the conflicting architecture.

## 3. Implement in a focused diff

- Change only files needed for the requirement.
- Do not mix broad cleanup, new dependencies, or speculative abstractions into feature work.
- Keep schema, code, tests, and directly affected documentation consistent.
- Never overwrite unrelated uncommitted changes.

## 4. Verify with repository-owned commands

Commands do not exist yet. After they are added, discover them from checked-in `bin/*`, README, CI configuration, and tool configuration. Never invent a command in a report.

Run, as applicable:

1. Focused tests
2. Full relevant tests
3. Lint/format checks
4. Security/dependency checks
5. `bin/ci` as the preferred final entry point

If a command cannot run, record the exact limitation and do not claim success.

## 5. Self-review the diff

Review for:

- correctness and behavior at failure boundaries
- unnecessary layers or dependencies
- security, authorization, sensitive data, and concurrency risks
- missing or overly coupled tests
- Current/Decision wording errors in documentation
- duplicated guidance and broken links
- accidental changes outside the requested scope

## 6. Update documentation deliberately

Update an architecture document when current code/configuration makes it inaccurate. Update product docs when a verified behavior, domain invariant, or canonical term changes. Create or supersede an ADR only for a consequential decision, rejected alternative, or changed revisit condition.

Do not create an ADR for routine implementation detail, and do not edit an old Accepted ADR to pretend a later decision was always true.

## 7. Handoff

Summarize the outcome, changed files, verification actually performed, limitations, migrations/operations required, and genuine follow-up decisions. Do not bury an unverified assumption in a confident completion statement.
