# Parts catalog and conventions

Source of truth at runtime is the MCP tool **`list_parts`**. This file summarizes the catalog for agents when offline context is needed.

## Units and axes

- Authoring units: **millimeters**
- After `buildPC`, scale factor **0.01** → 1 scene unit = 10 cm
- Part local axes (lying on table): **x** = length, **y** = height/thickness, **z** = width
- Origin: center of the bottom face (case is center-centered)

## Case frame

- **x** = width (+x glass side)
- **y** = up
- **z** = depth (+z front)

## Themes (`variant`)

| Id | Character |
|----|-----------|
| stealth | Dark body, cyan accent |
| white | Light body, pink accent |
| rgb | Dark body, magenta accent |
| retro | Beige/PCB green, blue accent |

Optional `accent` hex overrides the theme accent on a component.

## Kinds and options

| kind | Main options |
|------|----------------|
| system | case mini\|mid\|full, form atx\|matx\|itx, ram 2\|4, gpu false or preset object, cooler preset/object |
| case | size mini\|mid\|full (approx 200×380×380 / 230×480×460 / 250×560×520 mm) |
| motherboard | form atx 305×244, matx 244×244, itx 170×170 |
| cpu | fixed ~40×40 mm package with heatspreader |
| cooler | preset lowprofile\|tower\|dual or height, fins, fans 1\|2 |
| aio | radiator 120\|240\|360 |
| ram | sticks, pitch; stick ~133×31 mm |
| gpu | preset compact\|standard\|flagship or length, width, slots, fans |
| ssd_sata | 2.5" footprint |
| ssd_m2 | 80×22, optional heatsink |
| hdd | 3.5" footprint |
| psu | form atx\|sfx, fan up\|down |
| fan | size 120\|140, blades |

## Assembly notes

- Motherboard frame uses a rotation mapping into the case (see `system()` in components)
- GPU typically `rotation.x = -π/2` when mounted
- RAM sticks often `rotation.y = π/2`
- Prefer one `system` entity for a complete build; use individual kinds for exploded catalogs

## Extending meshes

New kinds: add a function on object `B` in project `components.js`, reuse primitives `bx`, `rb`, `cy`, `fan`, `cable`, then `validate_project` and visual check.
