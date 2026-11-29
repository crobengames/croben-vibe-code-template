# Project Context

> *(Template file: replace the placeholders below when starting a new project.)*

## Overview
- **Project Name:** `<project-name>`
- **Purpose:** `<1-2 sentence summary of what this project does and who it is for>`
- **Target Platforms:** `<e.g., Web (desktop + mobile), Windows/Linux, Godot 4.x>`

## Goals & Non-Goals
- **Goals (In Scope):**
  - `<Primary goal 1>`
  - `<Primary goal 2>`
- **Non-Goals (Out of Scope):**
  - `<Explicit boundary or feature we are intentionally avoiding>`

## Tech Stack & Tooling
- **Language / Framework / Engine:** `<e.g., TypeScript + Astro / React, or Godot 4.x + GDScript>`
- **Package Manager / Build Tool:** `<e.g., npm.cmd / Vite, or Godot CLI>`
- **Hosting / Deployment:** `<e.g., Cloudflare Pages / GitHub Pages / itch.io>`
- **Cost Target:** `$0` / Free-tier friendly unless explicitly approved

## Architecture & Directory Map
- `src/` *(or `scripts/`, `scenes/`)* — `<Core application code>`
- `docs/` — Session state (`docs/STATE.md`), milestone changelog (`docs/logs/CHANGELOG.md`), and technical docs

## Verification Commands
Run these checks before handing off changes:

```text
# Replace with project-specific commands, e.g.:
# Typecheck / Lint: ...
# Tests: ...
# Build: ...
```

## Environment Variables & Secrets
- Document required variable names in `.env.example` only.
- Store real secrets exclusively in local `.env` (gitignored) or CI/CD secret settings — never commit real keys or credentials.

## Roadmap / Milestones
- [ ] **Phase 1:** `<Initial foundation>`
- [ ] **Phase 2:** `<Core functionality>`
- [ ] **Phase 3:** `<Polish, verification, and release>`
