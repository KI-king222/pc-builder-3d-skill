# PC Builder 3D – Three.js MCP

**Product name:** PC Builder 3D – Three.js MCP  
**Skill id:** `pc-builder-3d`  
**Version:** 1.0.0

AI agents use this skill together with a **Model Context Protocol (MCP)** server to design **parametric 3D PC components** and complete PC layouts in the browser (Three.js).

This folder is a **standalone skill and publication package**. It does **not** replace or modify your private original Web3D connector repository.

## What you get

| Path | Purpose |
|------|---------|
| `SKILL.md` | Agent instructions (Claude Code, Cursor, Copilot-compatible skill format) |
| `INSTALL.md` | Server + agent setup |
| `LEGAL.md` | Copyright / license review of the source stack |
| `CREDITS.md` | Third-party notices |
| `LICENSE` | MIT for this package’s original docs (fill in copyright name) |
| `CHANGELOG.md` | Package history |
| `PRODUCT.md` | Marketplace title and description |
| `FINAL-REPORT.md` | Delivery summary and open items |
| `references/` | Tool and catalog detail for progressive disclosure |
| `examples/` | Sample `entities.json` and walkthrough |

## Capabilities (MCP tools documented — not invented)

- `scaffold_game` — new Three.js project  
- `list_parts` — catalog and conventions  
- `add_pc_component` / `remove_entity` / `add_entity`  
- `list_files` / `read_file` / `write_file` / `validate_project`  
- `screenshot` (optional Playwright)  
- `github_list` / `github_pull` / `github_push` / `import_repo` / `delete_project` (optional GitHub token)

## Themes

`stealth` · `white` · `rgb` · `retro`

## Component kinds

`system`, `case`, `motherboard`, `cpu`, `cooler`, `aio`, `ram`, `gpu`, `ssd_sata`, `ssd_m2`, `hdd`, `psu`, `fan`

## Quick start

1. Read `INSTALL.md` and run or connect your MCP server.  
2. Install `SKILL.md` into your agent.  
3. Ask the agent: “Create a mid-tower PC in stealth theme and show the preview path.”

## Commercial / marketplace

See `PRODUCT.md` and `LEGAL.md`. No upload to Agensi was performed as part of this package creation.

## License

MIT for original skill documentation — see `LICENSE`. Runtime libraries (Three.js, Express, …) keep their own licenses — see `CREDITS.md`.
