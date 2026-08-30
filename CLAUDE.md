# CLAUDE.md

Claude Code must treat [AGENTS.md](AGENTS.md) as the canonical AI instructions for this repository and read it before making changes.

Do not duplicate project rules or architecture in this adapter. Use the routing table in `AGENTS.md` to load only the documentation relevant to the task, then follow [docs/ai/workflow.md](docs/ai/workflow.md).

Important current fact: this repository contains documentation only. Do not assume that a Rails app, project commands, dependencies, infrastructure, or product requirements exist until they are present in the repository or supplied by the user.

When Claude-specific behavior conflicts with repository guidance, preserve the repository's verified facts and accepted ADRs, and surface the conflict rather than silently changing architecture.
