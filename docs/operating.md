# Operating rules

Shared rules for Fabric mods under `minecraft-mods/`. Each mod is its own Git repository. This file is the copy that lives in `minecraft-mods-admin`.

## Repositories in the 26.3 pack

| Mod | Local folder | GitHub |
|---|---|---|
| Useful TNT | `cheaper_tnt` (Gradle project in `cheaper_tnt/useful_tnt`) | [spicato-spicato/cheaper_tnt](https://github.com/spicato-spicato/cheaper_tnt) |
| Day Night Bed | `day_night_bed` | [spicato-minecraft/day_night_bed](https://github.com/spicato-minecraft/day_night_bed) |
| Structure Loot Rebalance | `structure_loot_rebalance` | [spicato-spicato/structure_loot_rebalance](https://github.com/spicato-spicato/structure_loot_rebalance) |
| Functional Spyglass | `functional_spyglass` | [spicato-minecraft/functional_spyglass](https://github.com/spicato-minecraft/functional_spyglass) |
| Ruined Portal Rebalance | `ruined_portal_rebalance` | [spicato-minecraft/ruined_portal_rebalance](https://github.com/spicato-minecraft/ruined_portal_rebalance) |
| Spicato Admin | `spicato_admin_26.3` (worktree of `spicato_admin`) | [spicato-minecraft/spicato_admin](https://github.com/spicato-minecraft/spicato_admin) |
| Mob Spawn Rebalance | `mob_spawn_rebalance` | [spicato-minecraft/mob_spawn_rebalance](https://github.com/spicato-minecraft/mob_spawn_rebalance) |
| Busy Bees | `busy_bees` | [spicato-minecraft/busy_bees](https://github.com/spicato-minecraft/busy_bees) |
| Mob Size Diversity | `mob_size_diversity` | [spicato-minecraft/mob_size_diversity](https://github.com/spicato-minecraft/mob_size_diversity) |
| Stackables | `stackables` | [spicato-minecraft/stackables](https://github.com/spicato-minecraft/stackables) |
| Functional Torchflowers | `functional_torchflowers` | [spicato-minecraft/functional_torchflowers](https://github.com/spicato-minecraft/functional_torchflowers) |
| Mob Loot Rebalance | `mob_loot_rebalance` | [spicato-minecraft/mob_loot_rebalance](https://github.com/spicato-minecraft/mob_loot_rebalance) |
| Better Bundles | `better_bundles` | [spicato-minecraft/better_bundles](https://github.com/spicato-minecraft/better_bundles) |
| Villager Self Defense | `villager_self_defense` | [spicato-minecraft/villager_self_defense](https://github.com/spicato-minecraft/villager_self_defense) |
| Power and Cost | `gear_maintinence_and_modification/gear_maintinence_and_modification` | [spicato-minecraft/power_and_cost](https://github.com/spicato-minecraft/power_and_cost) |
| Locked Villager Trades | `locked_villager_trades` | [spicato-minecraft/locked_villager_trades](https://github.com/spicato-minecraft/locked_villager_trades) |
| Villager Trade Rebalance | `villager_trade_rebalance` | [spicato-minecraft/villager_trade_rebalance](https://github.com/spicato-minecraft/villager_trade_rebalance) |
| Crafting Recipe Updates | `crafting_recipe_updates` | [spicato-minecraft/crafting_recipe_updates](https://github.com/spicato-minecraft/crafting_recipe_updates) |
| Spicato's Vanilla (dev pack) | `dev-pack-26.3` | [spicato-minecraft/dev-pack-26.3](https://github.com/spicato-minecraft/dev-pack-26.3) |

Whether a mod can publish is the GitHub repo variable `MODRINTH_ID`, not a column in this file. The player modpack listing is a separate local folder, `spicatos-balanced-vanilla` (Modrinth `1mkuhb14`).

## CI/CD

Fabric mods use GitHub Actions for validation and Modrinth distribution. **Merging code does not publish.** Publishing happens only when a maintainer explicitly creates a GitHub Release.

### Design principles

- **Merge validates, release distributes.** Pushes and pull requests run tests via `build.yml`. Modrinth upload runs only on `release: published`.
- **Modrinth only.** CurseForge is out of scope.
- **Explicit releases.** Infra-only changes (tests, CI, docs) do not need a release unless a new mod version should ship to players.
- **Player-facing changelogs.** Release notes live in committed markdown files, not PR titles or commit messages.

### Workflows

Each mod repo has up to two workflows under `.github/workflows/`:

#### `build.yml`

Runs on every push and pull request.

- Checkout, Java 21 (Temurin), `./gradlew build`
- Validates compilation and tests on Ubuntu 24.04
- Uploads build artifacts for inspection

#### `publish.yml`

Runs only when a GitHub Release is **published** (not drafted).

1. Validate the release tag matches `{minecraft_version}-{mod_version}` from `gradle.properties`
2. Require a changelog file at `releases/{tag}.md`
3. Rebuild from the tagged commit (`./gradlew build`)
4. Upload the remapped JAR and sources JAR to Modrinth via [Kir-Antipov/mc-publish](https://github.com/Kir-Antipov/mc-publish)

If the tag or changelog file is missing, the workflow fails before any upload.

### Version naming

Release tags follow:

```
{minecraft_version}-{mod_version}
```

Examples: `1.21.11-1.0.4`, `26.3-1.0.0`

`gradle.properties` keeps `minecraft_version` and `mod_version` as separate fields. The publish workflow composes the expected tag from both.

**Mod semver** (`mod_version` = `MAJOR.MINOR.SUBMINOR`, for example `1.0.0`):

| Segment | Bump when |
|---|---|
| **MAJOR** | Functionality or UX changes, or a new Required Manual Test in the Mod Catalog |
| **MINOR** | Tweaks or minor UX. No new acceptance criteria. Config or balance values may differ |
| **SUBMINOR** | Bug fixes or cleanup only. No behavior or acceptance-criteria changes |

**Minecraft-only port** with identical player-visible behavior: do not bump `mod_version` just because the game version changed. Porting `1.0.4` to 26.1 is tag `26.1-1.0.4`, not `26.1-1.0.5`.

Use the `fabric-mod-publish` skill to classify the bump and ship after UAT.

### Secrets and variables

| Name | Scope | Purpose |
|---|---|---|
| `MODRINTH_TOKEN` | GitHub org secret | Modrinth personal access token with version-create permission. Used by CI |
| `MODRINTH_ID` | Per-repo variable | Modrinth project slug or id for that mod |
| `MODRINTH_AGENT_TOKEN` | Local `minecraft-mods/local.env` only | Agent token for creating projects. Source it at runtime. Do not read the file into chat, and do not commit it |

Each mod needs a Modrinth project before its first release.

### Changelog convention

Each mod repo includes a `releases/` directory:

```
releases/
  TEMPLATE.md
  26.3-1.0.0.md
```

Changelog content is player-facing and delta-only. List what changed since the previous released mod version.

- Plain language ("villagers keep their trades", not a mixin class name)
- One bullet per visible change new in this release
- A pure Minecraft version port with no behavior changes gets a single compatibility line, such as `- Minecraft 26.3 support`
- The mod's first Modrinth release uses `- Initial release for Minecraft X.Y.Z`. Do not summarize existing features
- Do not describe standing functionality
- Omit refactors, test additions, and CI changes unless players notice them
- Do not copy PR titles or commit messages

### How to publish a release

1. Finish UAT on the version branch (`fabric-mod-version-update`).
2. Classify the change and bump `mod_version` in `gradle.properties` only when shipping new player-facing changes. A Minecraft-only port does not bump.
3. Add `releases/{tag}.md`.
4. Commit and push the version bump and changelog to the version branch.
5. Create a GitHub Release with tag `{minecraft_version}-{mod_version}` targeting that version branch.

```bash
gh release create 26.3-1.0.0 \
  --target 26.3 \
  --title "26.3-1.0.0" \
  --notes-file releases/26.3-1.0.0.md
```

6. Confirm the `publish` workflow passes and the version appears on Modrinth with the correct game version, Fabric loader, and changelog.

Infra-only merges skip steps 2 through 6.

### Branch policy

Each supported Minecraft version has a long-lived branch named after the exact `minecraft_version` in `gradle.properties` (for example `26.3`, `1.21.11`). Version branches are the source of truth. `main` is not used for mods.

- **Default branch:** latest supported Minecraft version
- **Feature or fix work:** branch from the target version as `{version}/feature-name`, then merge back into the version branch
- **New Minecraft version:** create `{version}` from the prior version branch, bump `gradle.properties`, push to origin
- **Retiring a version:** tag the final release, then archive the branch. Do not delete it

GitHub Releases must target the version branch that contains the matching `gradle.properties` and changelog file.

### Toolchain

- **Java 21** in both `build.yml` and `publish.yml` for 1.21.x-era settings. Minecraft 26.3 local play uses JDK 25 in the dev pack. Confirm the mod's own Gradle toolchain before changing CI.
- **Runner:** `ubuntu-24.04`
- **Loader:** Fabric, declared in publish metadata

### Nested layout

`cheaper_tnt` nests the Gradle project under `useful_tnt/`. Its workflows set `working-directory` and use repo-root paths for artifact upload. The changelog still lives at `useful_tnt/releases/{tag}.md` relative to the repo root.

Power and Cost is developed in `gear_maintinence_and_modification/gear_maintinence_and_modification` and pushed to `spicato-minecraft/power_and_cost`. That GitHub repo is a flat Gradle project.

### End-to-end flow

```
Merge → build.yml (tests pass)
      → [optional: bump mod_version + write releases/{tag}.md]
      → Create GitHub Release
      → publish.yml (validate → build → upload to Modrinth)
```

### Adding publish support to a new mod

1. Copy `publish.yml` from a wired mod (use the nested variant if the repo has a nested layout).
2. Ensure `build.yml` uses the Java version that mod builds with.
3. Add `releases/TEMPLATE.md` and a Releases section to the mod README.
4. Set the `MODRINTH_ID` repo variable on GitHub.
5. Create the Modrinth project (`fabric-mod-publish` lane A).
6. Cut a release only after UAT (`fabric-mod-publish` lane B).
