## Web / Node Stack Rules

> *(Append this section to Section 10 of your root `AGENTS.md` and adapt to your project's framework.)*

- **Windows Shell Compatibility:** On Windows PowerShell where script execution policies block `npm.ps1` / `npx.ps1`, run `npm.cmd` and `npx.cmd` instead (use standard `npm` / `npx` on macOS/Linux).
- **Static-First & `$0` Hosting Default:** Favor static generation, static JSON, or free-tier hosting (such as Cloudflare Pages, GitHub Pages, or Netlify) over paid servers or managed databases unless explicitly approved.
- **Dependencies & Lockfiles:** Confirm before installing new dependencies or changing build tooling, and never hand-edit lockfiles (`package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`).
- **Client-Side Secrets Boundary:** Never expose API keys, private tokens, or credentials in frontend source code, public environment variables (`VITE_*`, `PUBLIC_*`, `NEXT_PUBLIC_*`), or static JSON outputs. Keep secrets strictly in local `.env` (gitignored) or CI/CD secret settings.
- **Resilient Embeds & Optimized Assets:** Third-party embeds and iframes frequently break or get blocked; render graceful fallback cards (thumbnail or placeholder plus a direct outbound link). Optimize media assets (e.g., WebP/AVIF) rather than shipping oversized raw files.
- **Verification Before Handoff:** Run the project's typecheck/check, lint, test, and production build commands (and inspect generated output or local preview for layout or routing changes) before reporting a task as done.
