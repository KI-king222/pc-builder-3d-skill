# Example — first mid-tower build

User prompt: “Build a mid-tower ATX PC in stealth theme with a standard GPU.”

Agent steps:

1. `list_parts`
2. `scaffold_game` → `project: mid-tower-demo`, `template: showcase`
3. `add_pc_component`:

```json
{
  "project": "mid-tower-demo",
  "kind": "system",
  "variant": "stealth",
  "position": [0, 0, 0],
  "options": {
    "case": "mid",
    "form": "atx",
    "ram": 4,
    "gpu": { "preset": "standard" },
    "cooler": { "preset": "tower" }
  }
}
```

4. Tell the user to open `/preview/mid-tower-demo/`
5. Optional: `screenshot` with `views: ["iso", "front"]`

To add a second GPU on the table for comparison:

```json
{
  "project": "mid-tower-demo",
  "kind": "gpu",
  "variant": "rgb",
  "position": [3.5, 0, 0],
  "options": { "preset": "flagship" }
}
```
