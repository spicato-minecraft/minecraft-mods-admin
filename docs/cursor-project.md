# Cursor Project workspace

Attach these remotes in the project workspace. The folders below are the one local checkout under `/Users/colton/Cursor/minecraft-mods`. Do not clone them again on the Mac.

For the 26.3 pack, use branch `26.3` on each mod. GitHub's default branch is often an older Minecraft version. Feature work branches from the version branch as `{version}/feature-name`.

Orgs: `spicato-minecraft` and `spicato-spicato`.

## Remotes

| Local folder | GitHub | 26.3 pack |
|---|---|---|
| `admin` | [spicato-minecraft/minecraft-mods-admin](https://github.com/spicato-minecraft/minecraft-mods-admin) | Briefing. Branch `main` |
| `dev-pack-26.3` | [spicato-minecraft/dev-pack-26.3](https://github.com/spicato-minecraft/dev-pack-26.3) | Spicato's Vanilla client. Branch `26.3` |
| `better_bundles` | spicato-minecraft/better_bundles | Active |
| `busy_bees` | spicato-minecraft/busy_bees | Active |
| `cheaper_tnt` | spicato-spicato/cheaper_tnt | Active. Gradle project is `cheaper_tnt/useful_tnt` |
| `crafting_recipe_updates` | spicato-minecraft/crafting_recipe_updates | Active |
| `day_night_bed` | spicato-minecraft/day_night_bed | Active |
| `functional_spyglass` | spicato-minecraft/functional_spyglass | Active |
| `functional_torchflowers` | spicato-minecraft/functional_torchflowers | Active |
| `gear_maintinence_and_modification/gear_maintinence_and_modification` | spicato-minecraft/power_and_cost | Active. Same mod as Power and Cost |
| `locked_villager_trades` | spicato-minecraft/locked_villager_trades | Active |
| `mob_loot_rebalance` | spicato-minecraft/mob_loot_rebalance | Active |
| `mob_size_diversity` | spicato-minecraft/mob_size_diversity | Active |
| `mob_spawn_rebalance` | spicato-minecraft/mob_spawn_rebalance | Active |
| `ruined_portal_rebalance` | spicato-minecraft/ruined_portal_rebalance | Active |
| `spicato_admin_26.3` | spicato-minecraft/spicato_admin | Active. This folder is a worktree, not a second remote |
| `stackables` | spicato-minecraft/stackables | Active |
| `structure_loot_rebalance` | spicato-spicato/structure_loot_rebalance | Active |
| `villager_self_defense` | spicato-minecraft/villager_self_defense | Active |
| `villager_trade_rebalance` | spicato-minecraft/villager_trade_rebalance | Active. Remote has `26.3`. Local checkout may sit on another branch |

Skip extra `spicato_admin_*` folders as extra remotes. `spicato_admin` on branch `26.1-loot-roll-builder` is the dirty loot-builder checkout. `spicato_admin_26.2` stays on `26.2` for the older pack.

## How the dev pack finds mods

`dev-pack-26.3/settings.gradle` includes sibling folders with paths like `../day_night_bed`. That works when every repo is checked out next to the pack, under `minecraft-mods/`. The Active table in the pack README is the list of what `runClient` builds.

## How to split work

- Plan, pull requests, CI, and cross-mod edits: cloud workers on the remotes above.
- GameTests, `runClient`, and pack installs that need the local tree: a local agent against `/Users/colton/Cursor/minecraft-mods`. Do not create a second clone for that.
- Publishing rules: [operating.md](operating.md).
