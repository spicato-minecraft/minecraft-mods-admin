# Spicato's Balanced Vanilla

Publishable Modrinth modpack for Minecraft **26.3**. This is the player install. [Spicato's Vanilla](../dev-pack-26.3/README.md) (`dev-pack-26.3`) stays the place to launch and test.

`pack.json` is the pin list. Versions match the jars in Spicato's Vanilla, including third-party mods from the `spicatos_balanced_vanilla` profile. Fabric Loader `0.19.5` is a pack dependency. Fabric API is a file in the index.

```bash
python3 build_mrpack.py
```

The script reads the public Modrinth API. When every pin resolves, it writes `build/spicatos-balanced-vanilla-26.3-1.0.0.mrpack`. While any pin is missing it writes `build/resolution.json` only and exits 2. Do not upload a partial index.

## Still blocked

These Active mods in Spicato's Vanilla do not have a public Minecraft 26.3 file yet. Most have a Modrinth project id on the GitHub repo (`MODRINTH_ID`) that the public API still returns as missing, which is what a draft looks like.

| Mod | Pin | Project |
|-----|-----|---------|
| Structure Loot Rebalance | `26.3-1.1.0` | `structure_loot_rebalance` |
| Functional Spyglass | `26.3-1.0.0` | `weCZGqZJ` |
| Ruined Portal Rebalance | `26.3-1.0.0` | `j4rfUkUS` |
| Spicato Admin | `26.3-1.0.0` | `l2d6sWdn` |
| Mob Spawn Rebalance | `26.3-1.0.0` | `lfvXBVjV` |
| Busy Bees | `26.3-1.0.0` | `UjOIeu5F` |
| Mob Size Diversity | `26.3-1.0.0` | `HvZPlLck` |
| Stackables | `26.3-1.0.0` | `Z89VQFDC` |
| Functional Torchflowers | `26.3-1.0.0` | `f8eX7Akm` |
| Mob Loot Rebalance | `26.3-2.1.0` | `vrOdUlPq` |
| Villager Trade Rebalance | `26.3-0.1.0` | `Xp2h6TfH` |
| Crafting Recipe Updates | `26.3-1.0.0` | no project yet |

The public project at `modrinth.com/mod/stackables` is someone else's 1.20 mod. This pack uses the project id above.

Villager Trade Rebalance is still `0.1.0-SNAPSHOT` in Spicato's Vanilla. Crafting Recipe Updates is [spicato-minecraft/crafting_recipe_updates](https://github.com/spicato-minecraft/crafting_recipe_updates) and has no `MODRINTH_ID` yet.

Villager Self Defense is pinned to `26.3-1.3.0`, the Spicato's Vanilla jar. `26.3-1.4.0` is already public.

## Not in the pack file

- Replay Mod. No 26.3 release.
- Re-covered resource pack. It lives in Spicato's Vanilla only. It is not on Modrinth, and this folder does not redistribute the zip.
- Archived mods (`living_trees`, `connected_caves`, `mob_combat_rebalance`).

## Modrinth project

Draft listing: [spicatos-balanced-vanilla](https://modrinth.com/project/spicatos-balanced-vanilla) (`1mkuhb14`).

It has no version yet, so Modrinth still reports the type as a generic project. The first uploaded file must be an `.mrpack`; that loader is what marks the project as a modpack. Upload only after `build_mrpack.py` exits 0.

Listing copy is the `name` and `summary` in `pack.json`. Categories: `lightweight`, `optimization`. Side support is set on the version: client required, server optional.
