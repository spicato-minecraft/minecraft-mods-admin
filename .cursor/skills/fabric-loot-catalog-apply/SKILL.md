---
name: fabric-loot-catalog-apply
description: >-
  Seeds Structure Loot Rebalance pack defaults from the loot-builder export file
  without destroying SLR behavior the catalog does not own. Use when the user
  asks to apply loot-builder output, seed SLR defaults from loot_catalog.json,
  or ship catalog JSON as the live mod pack defaults.
---

# Apply loot-builder catalog to pack defaults

Input file (canonical): `minecraft-mods/loot-builder/export/loot_catalog.json`.

Regenerate the seed (items, enchants, vanilla flatten, SLR overlays) with:

```bash
cd loot-builder && python3 scripts/seed-minecraft.py
```

UI Export downloads the **active in-app version**. Before applying, copy that download over `loot-builder/export/loot_catalog.json` if the user tuned in the UI.

## Do apply

From the export JSON, only **`source: slr`** layers (primary book mixes, independent Mending, themed weights, copies).

Map those layers onto SLR shipped defaults (`StructureTierRegistry` / `loot-modifications` / catalog overlay — whichever the current `26.1` branch uses for book pools). Preserve nested OR inside a roll and grouped AND across layers (`bundleKey`).

Respect `minecraft_version` on the export. Do not write a 26.2 catalog onto a 26.1 branch without an explicit version port.

## Do not apply

Leave these SLR behaviors alone unless the user names them:

- Silk Touch strip from structure tables
- Enchanted player armor/tool 50% rate limiter
- Mineshaft chest density / worldgen
- End loot and ominous vault exclusions
- Vanilla chest contents (locked rows in the catalog)

Never flatten AND groups into a single weighted pick.

## Verify

- Ancient City still has independent Mending plus primary books (grouped layers)
- Published per-clear targets on `26.1` are not rewritten unless the export’s SLR rows differ by designer intent
- `./gradlew test` in `structure_loot_rebalance` on the version branch matching `minecraft_version`
