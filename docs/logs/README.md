# 3-Tier Session Logging Guide

This repository uses a token-optimized logging structure so AI agents can resume work quickly without loading long conversation histories.

## Files & Responsibilities

1. [`../STATE.md`](../STATE.md) *(Read at session start, overwritten at session end)*
   - Current working snapshot (**<= 40 lines**): current phase, recent changes, known blockers, and immediate next step.
2. [`./CHANGELOG.md`](./CHANGELOG.md) *(Append-only milestone table)*
   - One concise table row per milestone or session handoff (`Date`, `Area`, `Change`, `Commit`, `Verification`).
3. `YYYY-MM.md` *(Optional monthly technical notes, e.g. `2026-11.md`)*
   - Created only when detailed implementation notes, trade-offs, or debugging findings are worth preserving beyond `CHANGELOG.md`. Skipped at session start unless explicitly requested.

## Privacy & Hygiene Rule

- Record concise technical summaries and decisions only.
- **Never** store raw user prompts, API keys, tokens, credentials, or personal data in any log file.
