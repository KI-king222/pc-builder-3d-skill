# MCP tools reference

Only tools observed on the source server are listed. Parameters follow the server’s Zod schemas.

## Project lifecycle

### scaffold_game

Creates `index.html`, `style.css`, `main.js`, `components.js`, `entities.json` under `workspace/<project>/`.

| Arg | Type | Notes |
|-----|------|--------|
| project | string `^[\\w-]+$` | Required |
| title | string | Optional |
| template | `showcase` \| `game` | Default `showcase` |

### delete_project

Removes the project directory; if `STATE_REPO` is configured, also removes the backup folder.

| Arg | Type |
|-----|------|
| project | string `^[\\w-]+$` |

## Catalog and scene

### list_parts

No arguments. Returns conventions, kinds, options, themes, assembly notes.

### add_pc_component

| Arg | Type | Notes |
|-----|------|--------|
| project | string | Required |
| kind | enum | system, case, motherboard, cpu, cooler, aio, ram, gpu, ssd_sata, ssd_m2, hdd, psu, fan |
| variant | enum | stealth, white, rgb, retro (default stealth) |
| position | [x,y,z] | Default [0,0,0] |
| accent | string | Optional hex |
| rotationY | number | Optional |
| name | string | Optional |
| options | object | Kind-specific |

Appends `{ type: "pc", ... }` to `entities.json`.

### add_entity

Primitives: `box`, `sphere`, `cylinder`, `cone` with position, optional scale/color/name.

### remove_entity

| Arg | Type |
|-----|------|
| project | string |
| index | int ≥ 0 |

## Files

### list_files

| Arg | project |

### read_file

| Arg | path | Workspace-relative path |

### write_file

| Arg | path, content | `.js` parsed with acorn before write |

### validate_project

Parses every `.js` file in the project root listing.

## Capture

### screenshot

| Arg | project, views[] | views subset of front, side, top, iso |

Requires Playwright on the server image.

## GitHub (needs GITHUB_TOKEN on server)

### github_list

| Arg | repo (`owner/name`), branch, under, mode (`projects`\|`all`) |

### github_pull

| Arg | project, repo, branch, subdir |

### github_push

| Arg | project, repo, branch, message, subdir, only? |

**Always set `subdir` when the target repo already has a website root.**

### import_repo

Pulls an entire repo (or subdir) into a workspace project name.

## Suggested call order

1. `list_parts`  
2. `scaffold_game`  
3. `add_pc_component` (repeat)  
4. `list_files` / `read_file` as needed  
5. `screenshot` or tell user the preview URL  
6. `github_push` only if user requested persistence to GitHub  
