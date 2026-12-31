# Legal and license review — PC Builder 3D (Skill package)

**Scope:** Review of the *source* Web3D / Three.js MCP project as present in the private working copy used to derive this skill package.  
**Date of review:** 2026-12-31  
**Method:** Static inspection of `package.json`, `server.js`, `templates/*`, README, Docker/render configs, and sample projects. No formal legal opinion.

This document does **not** claim the project is free of all intellectual-property risk. Where origin or license could not be verified, items are listed under “unclear” or “must clarify”.

---

## 1. Unproblematic / low risk (with conditions)

| Component | Origin | Notes |
|-----------|--------|--------|
| Parametric mesh builders (`bx`, `rb`, `cy`, `fan`, `cable`, object `B` in `components.js`) | Project author | Pure procedural geometry (boxes, cylinders, tubes). No imported GLB/OBJ meshes found in the templates reviewed. |
| Theme palette (`stealth`, `white`, `rgb`, `retro`) | Project author | Abstract color schemes, not manufacturer product lines. |
| Skill docs (`SKILL.md`, INSTALL, examples) | Written for this package | Original documentation. |
| Example `entities.json` in this package | Written for this package | Neutral demo scene. |

---

## 2. Requires attribution / compliance with upstream license

| Component | License (typical / as published) | Obligation |
|-----------|----------------------------------|------------|
| **Three.js** (CDN `three@0.160.0` + `three/addons`) | MIT | Keep copyright notice; freely usable commercially. |
| **@modelcontextprotocol/sdk** | Check npm package LICENSE at install time (commonly MIT-style) | Verify current license on publish; keep notices. |
| **express** | MIT | Attribution in CREDITS. |
| **zod** | MIT | Attribution in CREDITS. |
| **acorn** | MIT | Attribution in CREDITS. |
| **playwright** (optional) | Apache-2.0 | Required notices if shipped; optional dependency. |
| **Node.js / npm ecosystem** | Various | Runtime only; not redistributed as source here. |

Always re-check license files of pinned dependency versions before a marketplace release.

---

## 3. Unclear origin / incomplete documentation

| Item | Issue | Recommendation |
|------|--------|----------------|
| **No root LICENSE in original repo snapshot** | The inspected source tree had no project-level LICENSE file. | Author must explicitly choose and publish a license for the *server* and *components.js* before third parties redistribute. This skill package proposes MIT *for the skill docs and for code the author chooses to re-license*. |
| **Authorship of all lines of `server.js` / `ui.html`** | Multi-session collaboration; full provenance not reconstructed. | Treat as author-owned unless a contributor agreement says otherwise; keep personal history private. |
| **`logo: true` flags on CPU tiers in components** | Geometric “logo plate” flags, not brand artwork. | Safe if no manufacturer logos or trademarks are drawn; do not add real brand marks. |
| **Showcase / project JSON in private workspace** | May contain experimental scenes. | Not included in this commercial skill package. |

---

## 4. Not for commercial use without permission (or must be excluded)

| Item | Why | Action in commercial skill |
|------|-----|----------------------------|
| Hardcoded **HASHPOOL** / **Bitcoin-Clicker** repo paths | Product-specific integration, not generic skill surface | Removed from skill defaults and examples. |
| **Personal GitHub owner strings** in UI defaults | Identifies private infrastructure | Stripped from commercial docs. |
| **MCP_TOKEN / GITHUB_TOKEN values** | Secrets | Never ship tokens; only env var *names*. |
| **Manufacturer trademarks** (NVIDIA, AMD, Intel, Corsair, …) as product names in UI | Trademark risk if used as brand identifiers | Catalog uses generic kind names (`gpu`, `cpu`, presets like `flagship`) only. |
| **Any third-party 3D model packs** | None found in templates; if added later, need commercial licenses | Do not add without written rights. |
| **Screenshots of third-party games or branded UIs** | Copyright | Use only self-made previews of this viewer. |

---

## 5. Must replace or not ship

| Item | Action |
|------|--------|
| Default `BRIDGE_REPO` / `MIRROR_REPO` pointing at a private game repo | Commercial server config must use empty/neutral defaults. |
| UI strings “Nach HASHPOOL”, fixed `HP_REPO` | Exclude from commercial UI or generalize to “Export to repo”. |
| Any real API keys in `render.yaml` history | Rotate keys; ship only placeholder env keys. |
| Fonts / icons if later added from non-free sources | Prefer system UI fonts; open-license icons only. |

---

## 6. Trade dress / look-and-feel

Abstract PC shapes (PCB rectangle, cooler tower, dual-slot GPU block) are common in the industry. Closely copying a *specific* commercial cooler or GPU shroud design could still raise trade-dress concerns. Current code uses simplified generic forms; keep it that way for marketplace builds.

---

## 7. Conclusion for commercial publication

| Question | Answer |
|----------|--------|
| Can the *skill documentation* be published under MIT? | Yes, subject to author copyright line being filled in. |
| Can the *runtime server* be sold/redistributed? | Only if the author licenses that code; original tree had no LICENSE. Author should add LICENSE to the server repo first. |
| Residual risk? | Dependency license drift; future addition of branded assets; trademark use in marketing copy. |
| Ready to publish on Agensi *today* without further steps? | **No.** Complete author name on LICENSE, decide server license, strip product-specific defaults from any code you ship, verify npm licenses for pinned versions. |

This review is informational only and is not legal advice.
