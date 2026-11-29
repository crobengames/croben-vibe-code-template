# croben-vibe-code-template

A reusable GitHub template providing a universal `.gitignore` and safety-first AI coding agent rules for vibe-coded and AI-assisted projects. Built around a practical human-in-the-loop workflow and kept clean and public-friendly so anyone can fork, use, or adapt it.

---

## Core Principles

- **Human-in-the-loop Git safety:** AI agents never commit, push, tag, rewrite history, or delete files/branches without explicit permission. Changes are left uncommitted for manual diff review in a Git GUI (such as Fork).
- **Multi-agent compatibility:** `AGENTS.md` acts as the single source of truth, paired with lightweight pointer files for GitHub Copilot and Claude Code.
- **Token-efficient project state tracking:** Lightweight context and handoff docs (`PROJECT_CONTEXT.md`, `docs/STATE.md`, `docs/logs/CHANGELOG.md`, `docs/logs/YYYY-MM.md`) keep sessions fast and focused without storing raw prompt logs.
- **Secrets & local AI state protection:** `.env*`, keys, certificates, OS junk, editor noise, and local agent caches/worktrees are ignored by default.

---

## Repository Status & Roadmap

- [x] **Base repository foundation:** `LICENSE`, `README.md`, and universal `.gitignore`
- [x] **Universal AI agent rules & starter templates:** `AGENTS.md`, `.github/copilot-instructions.md`, `CLAUDE.md`, `PROJECT_CONTEXT.md`, and `docs/` state/changelog starters
- [ ] **Stack presets & quick-start guide:** Drop-in add-ons under `presets/web/` and `presets/godot/`, plus full setup instructions

---

## How It Will Be Used

Once all layers are in place, clicking **"Use this template"** on GitHub will give you the universal base files at the repository root. From there, you append the `presets/<stack>/` rules and `.gitignore` entries that match your project and remove `presets/`.

---

## License

Released under the [MIT License](./LICENSE).
