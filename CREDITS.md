# Credits and license notices

## Original project

PC component parametric builders and the MCP server architecture originate from the author’s Web3D / Three.js connector work. This skill package documents how agents should use those capabilities.

Copyright (c) 2026 the original author — set legal name in LICENSE before release.

## Runtime dependencies (not vendored in this skill folder)

When you install and run the MCP server, npm will pull:

| Package | Role | License (verify on npm) |
|---------|------|-------------------------|
| three | 3D engine (also loaded via CDN in previews) | MIT |
| @modelcontextprotocol/sdk | MCP protocol | Check package |
| express | HTTP server | MIT |
| zod | Schema validation | MIT |
| acorn | JS syntax check on write_file | MIT |
| playwright (optional) | Headless screenshots | Apache-2.0 |

Three.js copyright holders and the MIT license text must be preserved when redistributing builds that include Three.js source or binaries.

## Not included

- No third-party commercial 3D model libraries.
- No manufacturer logo artwork.
- No HASHPOOL / Bitcoin-Clicker game assets.

## Fonts and UI

Studio UI relies on system UI fonts (`system-ui`, sans-serif). No webfont files are shipped in this package.
