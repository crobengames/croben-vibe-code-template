# croben-vibe-code-template

A reusable GitHub template providing a universal `.gitignore`, safety-first AI coding agent rules, and token-efficient project context starters for vibe-coded and AI-assisted projects. Built around a practical human-in-the-loop workflow and kept clean and public-friendly so anyone can fork, use, or adapt it.

---

## Core Principles

- **Human-in-the-loop Git safety:** AI agents never commit, push, tag, rewrite history, or delete files/branches without explicit permission. Changes stay uncommitted for manual diff review in a Git GUI (such as Fork).
- **Answer first, build second:** Agents answer unanswered user questions and confirm destructive or structural changes before modifying files.
- **Multi-agent compatibility:** `AGENTS.md` acts as the single source of truth, paired with lightweight pointer files for GitHub Copilot and Claude Code.
- **Token-efficient project state tracking:** Lightweight context and handoff docs (`PROJECT_CONTEXT.md`, `docs/STATE.md`, `docs/logs/CHANGELOG.md`) keep sessions fast without storing raw prompt logs.
- **Secrets & local AI state protection:** `.env*`, keys, certificates, OS junk, editor noise, and local agent caches/worktrees are ignored by default.

---

## What's Included

| File / Folder | Purpose |
| :--- | :--- |
| [`AGENTS.md`](./AGENTS.md) | Authoritative universal ruleset for all AI coding agents |
| [`.gitignore`](./.gitignore) | Universal ignores (secrets, OS/temp files, shared-safe IDE rules, local AI state) |
| [`.github/copilot-instructions.md`](./.github/copilot-instructions.md) | Pointer telling GitHub Copilot to follow `AGENTS.md` |
| [`CLAUDE.md`](./CLAUDE.md) | Pointer telling Claude Code to follow `AGENTS.md` |
| [`PROJECT_CONTEXT.md`](./PROJECT_CONTEXT.md) | Fill-in-the-blanks architecture, stack, and verification guide |
| [`docs/STATE.md`](./docs/STATE.md) | Current-state snapshot (`<= 40` lines, overwritten each session) |
| [`docs/logs/CHANGELOG.md`](./docs/logs/CHANGELOG.md) | Append-only milestone table (1 row per handoff) |
| [`docs/logs/README.md`](./docs/logs/README.md) | Guide to the 3-tier token-optimized logging structure |
| [`presets/README.md`](./presets/README.md) | Drop-in [`web/`](./presets/web/AGENTS.md) and [`godot/`](./presets/godot/AGENTS.md) stack add-ons |
| [`LICENSE`](./LICENSE) | MIT License |

---

## Quick Start

1. **Create your repository:** Click **"Use this template"** on GitHub (or clone this repository) to start with the universal base files at root.
2. **Apply a stack preset *(optional)*:** Append the rules and ignores from [`presets/web/`](./presets/README.md) or [`presets/godot/`](./presets/README.md), then delete `presets/` from your new project.

   **Windows (PowerShell)** — replace `<stack>` with `web` or `godot`:
   ```powershell
   Add-Content -Path AGENTS.md -Value "`n$(Get-Content presets/<stack>/AGENTS.md -Raw)"
   Add-Content -Path .gitignore -Value "`n$(Get-Content presets/<stack>/gitignore -Raw)"
   Remove-Item -Recurse -Force presets
   ```

   **macOS / Linux (Bash)** — replace `<stack>` with `web` or `godot`:
   ```bash
   printf '\n' >> AGENTS.md && cat presets/<stack>/AGENTS.md >> AGENTS.md
   printf '\n' >> .gitignore && cat presets/<stack>/gitignore >> .gitignore
   rm -rf presets
   ```

3. **Customize project context:** Fill in [`PROJECT_CONTEXT.md`](./PROJECT_CONTEXT.md) with your stack, directory map, and verification commands, and update [`LICENSE`](./LICENSE) if needed.
4. **Review & commit manually:** Open the new project in your Git GUI (such as Fork) or terminal, review the diffs, and make your initial commit.

---

## Multi-Agent Compatibility

- **Antigravity, Zed, Codex, and OpenAI-compatible agents:** Read [`AGENTS.md`](./AGENTS.md) automatically.
- **GitHub Copilot:** Reads [`.github/copilot-instructions.md`](./.github/copilot-instructions.md), which delegates to [`AGENTS.md`](./AGENTS.md).
- **Claude Code:** Reads [`CLAUDE.md`](./CLAUDE.md), which delegates to [`AGENTS.md`](./AGENTS.md).

---

## License

Released under the [MIT License](./LICENSE).
