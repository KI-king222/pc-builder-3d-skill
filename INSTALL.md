# Installation — PC Builder 3D – Three.js MCP

Goal: run the MCP server, connect your AI agent, build the first 3D PC scene.

## Requirements

| Requirement | Notes |
|-------------|--------|
| Node.js 20+ | Or Docker |
| npm | For dependencies |
| HTTPS host (optional) | Render, Fly, Railway, VPS for remote agents |
| GitHub token (optional) | Only for `github_*` tools |

Agent side: Claude Code, Cursor, GitHub Copilot (MCP), or any client that can call MCP tools over HTTP.

## Option A — Run from your existing private server

If you already operate the Web3D connector:

1. Keep using your private deployment.
2. Point the agent MCP config at your `/mcp` endpoint with the same auth you already use.
3. Install only this **skill package** (SKILL.md) into the agent’s skill directory so the model follows the workflows above.

Do not commit production tokens into the skill folder.

## Option B — Fresh Node server (author’s codebase)

Use a **copy** of your server sources (not the live HASHPOOL-integrated tree if you want a clean commercial host):

```bash
# In a new empty folder with server.js, package.json, templates/, Dockerfile
npm install
export MCP_TOKEN="generate-a-long-random-secret"
export PORT=3000
# optional:
# export GITHUB_TOKEN=...
# export STATE_REPO=owner/backup-repo
node server.js
```

Check:

- `http://localhost:3000/` — Studio UI (if shipped)
- MCP: `POST http://localhost:3000/mcp` with header `Authorization: Bearer <MCP_TOKEN>`

Some clients prefer the token in the URL path (`/mcp/<token>`). Prefer header auth when the client supports it.

## Option C — Docker

```bash
docker build -t pc-builder-3d-mcp .
docker run -e MCP_TOKEN=... -e PORT=3000 -p 3000:3000 pc-builder-3d-mcp
```

Use the slim Dockerfile without Playwright on small free-tier hosts. Use the screenshots Dockerfile only if you need server-side `screenshot` and have enough RAM.

## Connect the agent

### Generic MCP HTTP

Register a remote MCP server:

- URL: `https://<your-host>/mcp`
- Auth: Bearer `MCP_TOKEN`

### Claude Code / Cursor

Add an MCP server entry in the client’s MCP settings (JSON varies by version). Example shape:

```json
{
  "mcpServers": {
    "pc-builder-3d": {
      "url": "https://<your-host>/mcp",
      "headers": {
        "Authorization": "Bearer <MCP_TOKEN>"
      }
    }
  }
}
```

If the client only supports command-based MCP, run a local stdio bridge or host the server locally.

### Install this skill

Copy the folder `pc-builder-3d-skill` (or at least `SKILL.md` + `references/`) into the agent’s skills path, e.g.:

- Project skills directory recognized by your agent
- Or user-level skills directory

Ensure `name: pc-builder-3d` in frontmatter matches the folder name if the agent enforces that rule.

## First PC configuration (smoke test)

1. Agent calls `list_parts`.
2. Agent calls `scaffold_game` with `project: demo-pc`, `template: showcase`.
3. Agent calls `add_pc_component` with `kind: system`, `variant: stealth`, `options: { "case": "mid", "form": "atx", "ram": 2 }`.
4. Open `https://<host>/preview/demo-pc/` (or local equivalent).
5. Optional: `screenshot` with `views: ["iso"]` if Playwright is available.

## Environment variables (server)

| Variable | Required | Purpose |
|----------|----------|---------|
| `MCP_TOKEN` | Yes | Protects `/mcp` and API |
| `PORT` | No | Default 3000 |
| `GITHUB_TOKEN` | No | GitHub tools |
| `STATE_REPO` | No | Persist projects on ephemeral hosts |
| `BRIDGE` / `MIRROR_*` | No | Product-specific; leave unset for a neutral commercial host |

## Troubleshooting

| Problem | Fix |
|---------|-----|
| 401 on MCP | Wrong or missing token |
| Empty workspace after sleep (free host) | Set `STATE_REPO` + `GITHUB_TOKEN` |
| `screenshot` fails | Install Playwright image or use browser photo in UI |
| CORS / mixed content | Serve UI and MCP on same HTTPS origin |

## Security checklist

- [ ] `MCP_TOKEN` is long and random
- [ ] Token not committed to git
- [ ] GitHub token scoped to needed repos only
- [ ] Public demo hosts do not expose write tools without auth
