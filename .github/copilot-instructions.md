# GitHub Copilot Instructions

Treat [`AGENTS.md`](../AGENTS.md) as the authoritative repository-wide agent guideline, and read [`PROJECT_CONTEXT.md`](../PROJECT_CONTEXT.md) and [`docs/STATE.md`](../docs/STATE.md) before making changes.

In particular, always enforce these guardrails:

- **Git & deletion safety:** Never run `git commit`, `git push`, `git tag`, history rewrites, or delete files, directories, or branches without explicit user permission. Leave edits uncommitted and end handoffs with a ready-to-copy Conventional Commit message.
- **Questions first:** Never edit files or run modifying commands when the user's message contains an unanswered question; answer first and wait for confirmation.
- **Secrets hygiene:** Never hardcode, expose, or commit `.env*`, `*.pem`, `*.key`, `*.p12`, `*.pfx`, or credentials.
- **Verification:** Run the project's verification checks before handoff and flag anything not verified locally.
- **Session logging:** Follow the 3-tier `docs/STATE.md` and `docs/logs/CHANGELOG.md` rules in [`AGENTS.md`](../AGENTS.md) without storing raw user prompts.
