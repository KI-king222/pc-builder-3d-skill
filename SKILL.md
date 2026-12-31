---
name: pc-builder-3d
description: Build and edit 3D PC parts and full PC layouts via a Three.js MCP server. Use when the user wants PC components, GPU/CPU/cooler/RAM/case meshes, themes stealth/white/rgb/retro, MCP tools add_pc_component list_parts scaffold_game, or a 3D PC configuration viewer.
license: MIT
compatibility: Requires a running PC Builder 3D MCP server (Node.js) reachable by the agent. Works with agents that support MCP tools (Claude Code, Cursor, Copilot Chat with MCP, Grok remote MCP).
metadata:
  version: "1.0.0"
  product: PC Builder 3D – Three.js MCP
  marketplace: agensi-ready
---

# PC Builder 3D – Three.js MCP

Help the user design **parametric 3D PC components** and **full PC layouts** through an MCP server. Do not invent tools. Use only tools the server actually exposes.

## When this skill applies

- User asks to build or change a 3D PC, GPU, cooler, motherboard, case, PSU, RAM, SSD, fan, or full system.
- User mentions themes `stealth`, `white`, `rgb`, `retro`.
- User has an MCP endpoint for this server connected.

## Prerequisites

1. MCP server running (local Docker/Node or hosted). See `INSTALL.md`.
2. Agent configured with the server’s MCP URL and auth (Bearer token or URL path token — follow the user’s setup).
3. Optional GitHub token on the server only if the user wants `github_push` / `github_pull`.

## Core workflow

### 1) Read the part catalog first

Call **`list_parts`** before the first `add_pc_component`. It returns:

- Units — internal **mm**; scene scale 1 unit = 10 cm after `buildPC`.
- Axes — part local `x` length, `y` up/thickness, `z` width; origin bottom center (case centered).
- Valid **kinds**, **options**, **themes**.

### 2) Create a project

```
scaffold_game
  project: <name>          # [\w-]+ only
  template: showcase       # default; use "game" only if user wants the simple walker demo
```

Preview URL pattern (host-specific): `/preview/<project>/`

### 3) Add PC components

```
add_pc_component
  project: <name>
  kind: system | case | motherboard | cpu | cooler | aio | ram | gpu | ssd_sata | ssd_m2 | hdd | psu | fan
  variant: stealth | white | rgb | retro   # default stealth
  position: [x, y, z]                      # scene units; default [0,0,0]
  accent: "#ff8800"                        # optional hex
  options: { ... }                         # kind-specific; see list_parts
```

Examples of `options`:

- `case`: `{ "size": "mid" }`
- `motherboard`: `{ "form": "atx" }`
- `gpu`: `{ "preset": "flagship" }` or `{ "length": 320, "slots": 3, "fans": 3 }`
- `cooler`: `{ "preset": "tower" }` or `{ "height": 160, "fans": 1 }`
- `ram`: `{ "sticks": 4 }`
- `system`: `{ "case": "mid", "form": "atx", "ram": 4, "gpu": { "preset": "standard" } }`

Each call **appends** one entry to `entities.json` with `type: "pc"`.

### 4) Simple primitives (non-PC)

```
add_entity
  project, type: box|sphere|cylinder|cone
  position: [x,y,z]
  scale?: [sx,sy,sz]
  color?: "#rrggbb"
  name?: string
```

### 5) Remove objects

```
remove_entity
  project: <name>
  index: 0                 # 0-based index in entities.json
```

List order with `read_file` on `<project>/entities.json` before removing.

### 6) Files and validation

| Tool | Use |
|------|-----|
| `list_files` | Paths under a project |
| `read_file` | Path relative to workspace root, e.g. `my-pc/entities.json` |
| `write_file` | Overwrite; JS is syntax-checked with acorn |
| `validate_project` | Parse all `.js` in the project |

To change mesh design code, edit `components.js` via `write_file`, then validate and re-preview.

### 7) Screenshots (if Playwright is installed on the server)

```
screenshot
  project: <name>
  views: ["front","side","top","iso"]   # subset allowed
```

If the server returns an error about Playwright, tell the user to use the Studio UI camera button instead.

### 8) GitHub (optional)

| Tool | Notes |
|------|--------|
| `github_list` | Find folders with `index.html`; `mode`: `projects` or `all` |
| `github_pull` | Load repo/subdir into a workspace project |
| `github_push` | **Always set `subdir`** when pushing into an existing app repo so you do not overwrite root `index.html` |
| `import_repo` | Full-repo pull into a workspace project name |
| `delete_project` | Deletes workspace project (and state-repo copy if configured) |

Do not push secrets. Do not set `subdir` empty against a repo that already hosts a full website unless the user explicitly wants a full replace.

## Arrangement rules (agent)

1. Prefer **`system`** once when the user wants a complete built PC.
2. For part grids, place components on a row with ~2–4 units spacing on X.
3. After several adds, open or mention `/preview/<project>/`.
4. Themes are visual only; switch with `variant` on new components or by editing entities and reloading.
5. If `write_file` returns a syntax error, fix the JS before continuing.

## Error handling

| Symptom | Agent action |
|---------|----------------|
| Auth / 401 | Ask user to check MCP token and server URL |
| `Pfad nicht erlaubt` | Path escaped workspace; use project-relative paths only |
| `GITHUB_TOKEN fehlt` | User must set token on server for GitHub tools |
| Playwright missing | Skip `screenshot`; use UI or describe scene from entities |
| Invalid `kind` / schema | Re-read `list_parts`; fix arguments |
| Empty preview | Ensure `scaffold_game` ran and `entities.json` is valid JSON array |

## What not to do

- Do not invent MCP tool names.
- Do not use manufacturer brand names as official product titles in entities unless the user asks for fictional labeling.
- Do not commit API tokens into `write_file` content.
- Do not overwrite a production game repo root without explicit user approval and a safe `subdir`.

## Progressive detail

- Part dimensions and conventions — see `references/parts-catalog.md`
- Full tool parameter notes — see `references/mcp-tools.md`
- Install and agent wiring — see `INSTALL.md`
