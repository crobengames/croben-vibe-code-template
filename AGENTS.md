# AGENTS.md — Universal AI Agent Rules

These rules apply to all AI coding agents (Antigravity, Zed, GitHub Copilot, Claude Code, Codex, etc.) working in this repository.

## 1. Read Project Context First
- Before planning or editing, read [`PROJECT_CONTEXT.md`](./PROJECT_CONTEXT.md) and [`docs/STATE.md`](./docs/STATE.md).
- Skip monthly logs under `docs/logs/YYYY-MM.md` unless explicitly asked or investigating historical details.

## 2. Strict Git & Deletion Guardrails
- **NEVER** run `git commit`, `git push`, `git tag`, `git reset --hard`, rebase, or rewrite Git history unless the user explicitly instructs you to do so in that conversation.
- **NEVER** delete files, directories, branches, or repositories without explicit user permission.
- Leave all edits uncommitted so the maintainer can review diffs and commit manually in a Git GUI (such as Fork).
- At the end of every code, documentation, or config handoff, provide a **ready-to-copy Conventional Commit message** (subject line + brief bullet summary).

## 3. Answer Questions Before Building or Modifying
- **NEVER** start editing files, running modifying commands, or implementing changes when the user's message includes an unanswered question (even if the message also includes links, ideas, or partial instructions).
- Answer the user's question(s) first and wait for explicit confirmation before modifying the project.

## 4. Communication, Decisions & Scope Discipline
- **Plain English:** Explain technical decisions, trade-offs, file changes, and manual setup steps clearly without unnecessary jargon.
- **Pros & Cons on choices:** Whenever presenting options, approaches, or trade-offs, clearly list the **Pros** and **Cons** of each option alongside a recommendation.
- **Ask before structural or destructive changes:** Confirm before modifying routes/URLs, data schemas, dependencies, build pipelines, or shared layouts/architectures affecting multiple parts of the project.
- **No unasked scope creep:** Stick strictly to the requested change. Briefly note unrelated bugs or improvement ideas at the end instead of editing them silently.
- **Exact tweak reporting:** When making small visual, CSS, typography, spacing, color, copy, or config adjustments, report the exact file path, line/selector/key, and `old -> new` value so the maintainer can manually tweak and test if needed.

## 5. Engineering, Formatting & Architecture Standards
- **Simplicity & `$0` / Free-Tier Default:** Keep solutions simple, maintainable, and free-tier / zero-cost friendly by default. Do not introduce paid services, hosted databases, or complex infrastructure without explicit approval.
- **Native-First & Version Verification:** Before building custom utilities, UI controls, or engine workarounds, check the official docs for the project's current framework or engine version to verify whether a built-in API already exists.
- **Single Responsibility & YAGNI:** Keep modules focused on one clear job, favor composition over deep inheritance, and avoid speculative abstractions or dead code.
- **Universal Style & Config Consistency:** Match the existing indentation, bracing, and formatting style of surrounding files — especially in configuration files (JSON, YAML, TOML). Do not blindly reformat untouched code or rely on default IDE auto-formatting.

## 6. Security & Secrets Hygiene
- **NEVER** hardcode, log, or expose API keys, tokens, passwords, certificates, or credentials in source code, static outputs, or tracked configuration files.
- Keep secrets strictly in local `.env` files (ignored by `.gitignore`, documented via `.env.example`) or CI/CD secrets.
- Never expose or commit `.env*`, `*.pem`, `*.key`, `*.p12`, `*.pfx`, or `*.local`.

## 7. Verification & Honesty Before Completion
- After your final edit, always run the project's available verification commands (typecheck, lint, build, tests, or validation scripts listed in [`PROJECT_CONTEXT.md`](./PROJECT_CONTEXT.md)) and confirm they pass before reporting the task as done.
- **Honest verification notes:** Never invent steps, shortcuts, prices, specs, or benchmarks. Explicitly flag anything that could not be verified locally.

## 8. Multi-Agent Coordination
- Keep changes small, atomic, and easily mergeable when multiple tools or agents work on the same repository.
- Keep all local agent artifacts, logs, caches, and worktrees ignored via `.gitignore` (while keeping `AGENTS.md`, `CLAUDE.md`, `.agents/`, and `.github/copilot-instructions.md` tracked).

## 9. Token-Optimized Session Logging Protocol
- **Session start:** Read only [`docs/STATE.md`](./docs/STATE.md) (and [`PROJECT_CONTEXT.md`](./PROJECT_CONTEXT.md) when architectural context is needed). Skip `docs/logs/YYYY-MM.md` unless requested.
- **Session end (when project files are changed):**
  1. Overwrite [`docs/STATE.md`](./docs/STATE.md) (**<= 40 lines**) with current phase, recent changes, and immediate next step.
  2. Append **1 milestone row** to [`docs/logs/CHANGELOG.md`](./docs/logs/CHANGELOG.md).
  3. Append detailed technical notes (only when needed) to `docs/logs/YYYY-MM.md`.
- **Privacy rule:** Record concise technical summaries and decisions only — **never** store raw user prompts or sensitive data in repository logs.

## 10. Project-Specific Rules & Stack Preset
- *(When starting a new project from this template, append the matching stack preset from `presets/<stack>/AGENTS.md` below and add project-specific architecture, brand, and domain guardrails here.)*
