# AGENTS.md

This repo is a game project for **Poly / Polytorian** (Poly 2.0.29). There is no source build, test, lint, or CI setup — the project is edited and run in the Poly editor. Do not invent `npm`/`cargo`/`make` commands.

## Project layout

- `HUB/2.0/hub/` — current project (Poly 2.0.29).
  - `project.ptproj` — project metadata; `MainWorld` points to `main.poly`.
  - `main.poly` — **Zstandard-compressed JSON** scene (not plain text). Inspect with `zstd -dc`; do not hand-edit it as text or with an XML/JSON parser directly. Prefer changing the scene via the Poly editor.
  - `scripts/client/`, `scripts/server/`, `scripts/modules/` — empty placeholders for Luau scripts (client/server modules and shared `require()` modules).
  - `input.json` — custom input actions (`Horizontal`, `Vertical`) mapped to keyboard/gamepad keycodes.
  - `.poly/luau/def.d.luau` and `.poly/luau/def.json` — **generated** Poly 2.0.29 API definitions. Read `def.d.luau` (or `def.json`) for globals, classes, properties, and methods instead of guessing the Poly API; do not edit these files.
  - `.luaurc` — sets `"languageMode": "nocheck"`; Luau type checking is intentionally off.
  - `.poly/version` — editor/version marker (`2.0.29`); leave in sync with the definitions.
- `HUB/hub.poly` — legacy 1.4.154 world scene, plain UTF-8 XML with BOM (Environment, spawn `Part`, UI, sound). It is separate from the 2.0 project; don't confuse it with `HUB/2.0/hub/main.poly`.

## Scripting notes

- Scripts use Luau with Poly-provided globals: services like `world`, `Environment`, `Input`, `Tween`, `Datastore`, `Http`, and helpers `require`, `wait`, `spawn`, `tick`, `warn`. `require(moduleScript)` takes a `ModuleScript` object, not a string path.
- Consult `HUB/2.0/hub/.poly/luau/def.d.luau` for exact signatures and enum/property names before writing against the API.

## Other

- `README.md` is only a title stub; it contains no setup instructions.
- `LICENSE` is PolyForm Strict 1.0.0 (proprietary, no reuse/redistribution).
