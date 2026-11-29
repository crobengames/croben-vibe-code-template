# Stack Presets

Optional stack add-ons you can append to your root [`AGENTS.md`](../AGENTS.md) and [`.gitignore`](../.gitignore) when starting a new project from this template.

## Available Presets

| Stack | Agent Rules | Gitignore Snippet |
| :--- | :--- | :--- |
| **Web / Node / JS / TS** | [`web/AGENTS.md`](./web/AGENTS.md) | [`web/gitignore`](./web/gitignore) |
| **Godot 4 / GDScript / C#** | [`godot/AGENTS.md`](./godot/AGENTS.md) | [`godot/gitignore`](./godot/gitignore) |

*(Note: `gitignore` files intentionally omit the leading dot so Git does not treat them as active subdirectory ignore rules.)*

## How to Apply a Preset

Replace `<stack>` with `web` or `godot`:

### Windows (PowerShell)
```powershell
Add-Content -Path AGENTS.md -Value "`n$(Get-Content presets/<stack>/AGENTS.md -Raw)"
Add-Content -Path .gitignore -Value "`n$(Get-Content presets/<stack>/gitignore -Raw)"
Remove-Item -Recurse -Force presets
```

### macOS / Linux (Bash)
```bash
printf '\n' >> AGENTS.md && cat presets/<stack>/AGENTS.md >> AGENTS.md
printf '\n' >> .gitignore && cat presets/<stack>/gitignore >> .gitignore
rm -rf presets
```

After applying a preset, remove the placeholder note under Section 10 of [`AGENTS.md`](../AGENTS.md) and customize [`PROJECT_CONTEXT.md`](../PROJECT_CONTEXT.md) for your project.
