## Godot 4 Stack Rules

> *(Append this section to Section 10 of your root `AGENTS.md` and note your exact Godot 4.x version in `PROJECT_CONTEXT.md`.)*

### GDScript & Code Style
- **Strict Static Typing:** Always use explicit static types for variables, parameters, and return values (e.g., `var health: int = 100`, `func take_damage(amount: int) -> void`).
- **Naming Conventions:** Use `snake_case` for variables, functions, signals, and file names; `PascalCase` for `class_name` and node types; `UPPER_CASE` for constants; and a leading underscore (`_internal_state`, `_helper`) for private/internal members.
- **Node References:** Prefer `@onready` with scene-unique names (`%NodeName`) over fragile `get_node()` path strings.
- **Explicit `self.`:** Use `self.` when accessing class properties and fields to distinguish them from local variables; omit `self.` for method calls unless needed for disambiguation.
- **Spacing & Braces:** Use double line spacing (one blank line) between definitions, properties, and functions while keeping consecutive related properties (such as inside `@export_group`) grouped together. Use BSD (Allman) brace placement for C# and shader files when applicable.
- **Godot Script Declaration Order:**
  1. `@tool`, `@icon`, `@static_unload`
  2. `class_name`
  3. `extends`
  4. `##` doc comment
  5. signals
  6. enums
  7. constants
  8. static variables
  9. `@export` variables
  10. remaining regular variables
  11. `@onready` variables
  12. `_static_init()`
  13. remaining static methods
  14. overridden built-in virtual methods (`_init()`, `_enter_tree()`, `_ready()`, `_process()`, `_physics_process()`, others)
  15. overridden custom methods
  16. remaining methods
  17. inner classes

### Godot 4 Architecture & Engine Safety
- **Native-First & Version Verification:** Check the project's Godot 4.x version in `project.godot` and official docs before building custom UI controls, input systems, or engine primitives. Never declare a `class_name` that collides with or shadows a native Godot class.
- **Composition, Single Responsibility & YAGNI:** Favor modular scenes and components over deep inheritance. Keep one clear job per script (coordinators own flow without UI code; autoloads own global overlays; swappable strategy classes define lifecycle hooks such as `enable`, `disable`, `reset`, `update` on the base class).
- **Prefabs Over Code-Built UI:** Build reusable UI and overlays as small Inspector-editable `.tscn` prefabs rather than constructing layouts procedurally in GDScript.
- **Call Down, Signal Up (No Sibling Dependencies):** Never wire sibling nodes via `../` `NodePath` exports or `get_node("../...")`. Parents call down to children; children emit signals up. Connect signals explicitly in `_ready()` using modern method syntax (`state_changed.connect(_on_state_changed)`), never string-based connections.
- **Physics vs. Process & Safety:** Use `_physics_process(delta)` for movement and physics interactions, and `_process(delta)` strictly for non-physics visuals, UI, or timers. Validate dynamic node references or use safe casts (`as CharacterBody2D`).
- **Scene, Resource & UID Safety:** Never invent or hand-craft `uid://` strings in `.tscn`, `.tres`, or `.godot` files. Prefer the Godot editor or Godot MCP tools for creating or modifying scenes, adding nodes, and updating UIDs. Do not hand-edit `.godot/`, `.import/`, `.mono/`, build/export directories, `*.uid` files, or DVC/LFS-tracked assets unless explicitly required.
- **Export Credentials & Large Assets:** Never commit signing keys or passwords inside `export_presets.cfg`. Use DVC or Git LFS for large binary assets when configured.
