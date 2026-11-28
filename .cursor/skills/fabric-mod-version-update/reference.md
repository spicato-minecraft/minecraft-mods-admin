# Version Update Reference

## Notion Mod Catalog

Manual UAT definitions and mod feature sets live in the **Mod Catalog** database — separate from Tasks. Full schema, queries, and maintenance rules: [notion-catalog.md](notion-catalog.md).

Quick reference:
- Database URL: `https://app.notion.com/p/2b79078269554cb58161bf8e85a654e8`
- Data source: `collection://64cf7123-6cc6-42e1-9ceb-44ca0690260f`
- UAT = Required **Manual Test** sub-items (`Parent item` → mod row URL)
- Query after automated tests pass; launch `runClient`; then present UAT **and** vanilla changelog suggestions; tag the Tasks port item **Mechanical update** or **Content consideration**; **PR blocked until UAT confirmed and incorporation settled**

---

## Vanilla changelog vs catalog

Mandatory in **Phase 7c**, after Gate 1 and after `runClient` is confirmed starting. Goal: catch **new or changed vanilla content** that the mod should cover, not only API breakage. The updater should be able to load the target Minecraft version and inspect that content in-game **before** choosing Include / Defer / Out of scope.

Do **not** present or wait on these suggestions during the mechanical port (Phases 2–6).

### 1. Fetch the Mod Catalog page

`notion-fetch` the mod row after the Mod ID query. Extract:

| Section | Use |
|---------|-----|
| **Value Statement** | Why the mod exists — grounds Include vs Out of scope |
| **Core Functionality** | What entities/systems it already covers |
| Version Update Risk | Extra caution on High / Very High |

README and in-repo coverage lists (entity IDs, structure IDs, loot table paths, profession keys) are **secondary**. Catalog goals win when they conflict with a drive-by README line.

If the catalog page is missing or those sections are empty, stop — same as incomplete-catalog rules in [notion-catalog.md](notion-catalog.md). Do not invent goals from the folder name.

### 2. Fetch Minecraft Java release notes

Collect notes for **every stable Java Edition version strictly after `minecraft_version` through the target** (a jump `1.21.10` → `1.21.11` is one version; `1.21.10` → `26.1` includes `1.21.11` and any later stables in between).

For each version `V` (dots → hyphens in URLs):

1. Official article: `https://www.minecraft.net/en-us/article/minecraft-java-edition-{V-with-hyphens}`  
   Example: `1.21.11` → `…/minecraft-java-edition-1-21-11`. `WebFetch` it. If 404, `WebSearch` `"Minecraft Java Edition {V}" changelog` and take the minecraft.net article.
2. Wiki (additions lists are usually more complete): `https://minecraft.wiki/w/Java_Edition_{V}`  
   Read **Additions** and **Changes** (mobs, structures, items, worldgen, loot, combat, villager). Ignore launcher-only / Realms / marketplace noise.
3. If both fail, search the wiki version-history index and stop if still empty — do not guess vanilla content.

Prefer wiki **Additions/Changes** for coverage inventory; use the official article for intent and naming.

### 3. Relevance filter

A changelog line is **relevant** if it could affect the mod **or** should be considered for inclusion, given catalog goals + existing coverage:

| Vanilla signal | Typical mods that must review it |
|----------------|----------------------------------|
| New/changed **structure** or structure loot | `structure_loot_rebalance`, ruined-portal / dungeon loot mods |
| New/changed **hostile or peaceful mob** | `mob_size_diversity`, `mob_loot_rebalance`, `mob_spawn_rebalance`, `mob_combat_rebalance` |
| Spawn rule / biome / cap changes | spawn-rebalance, cave, worldgen mods |
| Villager / trade / workstation changes | `locked_villager_trades`, `villager_trade_rebalance`, `villager_self_defense` |
| Recipe, item, block, TNT, bundle, bed | recipe/item mods (`cheaper_tnt`, `better_bundles`, `day_night_bed`, …) |
| Enchant / gear / anvil / durability | gear maintenance mods |
| Worldgen, cave, tree, plant | `connected_caves`, `living_trees`, `functional_torchflowers`, … |

The table is a **hint**, not an allowlist. Always reason from **this** mod's Value Statement and whether the new ID would be an inconsistent hole in an existing table (e.g. every hostile mob has a size band except the new one).

**Not relevant** unless the catalog says otherwise: UI polish, accessibility, Realms, marketplace, telemetry, bugfixes with no gameplay delta, client renderer-only changes that the mod does not touch.

**Changed existing content** counts as much as **new** content (nerfed loot, new spawn biome, renamed structure piece).

### 4. Suggestion rules

For each relevant item, recommend **one** of:

| Choice | When |
|--------|------|
| **Include now** | The mod's goal is complete coverage of that vanilla class (all structures, all hostiles, all trades). Leaving the new ID out would be a hole. |
| **Defer** | In scope eventually, but needs design (new mechanic, balance pass) that should not block the mechanical port. |
| **Out of scope** | Catalog goals do not cover this class (e.g. a trade-lock mod vs a new cave biome). |

Write the suggestion **first** from goals, then a concrete incorporation (add loot table X using the same rarity curve as similar structure Y; add mob Z to the size table in the same band as a similar vanilla mob). Do not implement until the updater confirms **after** exploring in the running client (Phase 7e).

If any item is Include now or Defer, tag the port **Content consideration**. Otherwise tag **Mechanical update**. See [notion-tasks.md](notion-tasks.md).

---

## Version lookup

Resolve dependency versions for a **stable** target MC release before editing files.

### 1. Validate the game release

| Pattern | Verdict |
|---------|---------|
| `1.21.11`, `26.1`, `1.21.10` | ✅ Stable |
| `26.1-snapshot-6`, `1.21.11-pre1` | ❌ Reject |
| `26.3-snapshot-7` (Fabric API tag, not game) | ❌ Do not use as MC target |

### 2. Fabric API

GitHub releases: https://github.com/FabricMC/fabric-api/releases

Pick the **latest stable** release whose tag matches `[target]` (e.g. `[1.21.11] Fabric API 0.141.6+1.21.11` → `fabric_api_version=0.141.6+1.21.11`).

### 3. Fabric Loader

Check https://fabricmc.net/develop/ or https://github.com/FabricMC/fabric-loader/releases for the recommended stable loader for the target MC version. Use the same or newer loader already in the mod if compatible.

### 4. Loom

Prefer **stable** Loom over `-SNAPSHOT`. Check:
- https://github.com/FabricMC/fabric-loom/releases
- Fabric blog posts for the target version (e.g. [1.21.11 blog](https://fabricmc.net/2025/12/05/12111.html) recommends Loom 1.14+)

Current spicato mods use `net.fabricmc.fabric-loom-remap` plugin id in `build.gradle`.

### 5. Java version

Minecraft 1.21.x requires Java 21 (`sourceCompatibility` / `targetCompatibility` / `release = 21`). Re-check Fabric docs when crossing to 26.x.

---

## Breaking-change checklist

Scan the mod for these areas after bumping. Fix mechanically when the migration path is unambiguous.

### Build / Gradle

- [ ] `minecraft_version`, `fabric_api_version`, `loader_version`, `loom_version` aligned
- [ ] Loom plugin id (`fabric-loom` vs `fabric-loom-remap`) still valid for target
- [ ] `mappings loom.officialMojangMappings()` — mods should use Mojang mappings (Yarn ends after 1.21.11)
- [ ] `fabric.mod.json` `depends.minecraft` range (`~X.Y.Z`)

### Mixins

- [ ] Mixin target class/method signatures still valid (compile errors often indicate renames)
- [ ] `@Inject` / `@Redirect` / `@Accessor` / `@Invoker` targets updated
- [ ] Client mixins still in `*.client.mixins.json`, not common config
- [ ] Run `./gradlew compileJava` and fix each mixin error before moving on

### Entity persistence (1.21+)

- [ ] `addAdditionalSaveData` / `readAdditionalSaveData` use `ValueOutput` / `ValueInput` (not NBT compound directly)
- [ ] Codecs registered correctly; legacy migration paths still compile
- [ ] Save/load GameTests still pass after port

### Networking

- [ ] `PayloadTypeRegistry` registration unchanged or updated to new API
- [ ] Custom payload `CODEC` / `ID` types still valid
- [ ] New in 1.21.11+: `registerLarge` available for oversized packets (opt-in, not required)

### Recipes

- [ ] Recipe serializers / types registered correctly
- [ ] 1.21.11+: `RecipeSynchronization.synchronizeRecipeSerializer()` if mod syncs custom recipes to client

### Game rules (1.21.11+)

- [ ] Custom game rules use `GameRuleBuilder` + `buildAndRegister`, not old direct registration

### Rendering / client

- [ ] World render events: Fabric API 1.21.10+ reintroduced world render events with new shape
- [ ] Client-only code stays in `src/client/`

### Registry / data APIs

- [ ] `ResourceKey` vs direct registry references (e.g. villager professions)
- [ ] `BuiltInRegistries.*.getValueOrThrow(...)` pattern for keyed entries
- [ ] `registryAccess()` passed where required

### Tests

- [ ] Unit tests: `./gradlew test`
- [ ] GameTests: `./gradlew runGameTest` — update helpers for API drift
- [ ] `fabric-loader-junit` version matches loader

---

## Mod complexity tiers

Use to estimate effort and risk areas:

| Tier | Signals | Typical fixes |
|------|---------|---------------|
| **Low** | No mixins, no networking, no persistence | Gradle bump only |
| **Medium** | Mixins, config, simple registration | Mixin target updates |
| **High** | Client split, networking, entity NBT/Codecs, GameTests | Persistence, payloads, test helper updates |

---

## Escalation triggers

Stop auto-fixing and ask the user when:

- Multiple equally valid API migration paths exist
- Vanilla behavior change makes existing mod logic incorrect (not just renamed)
- Changelog review produced Include/Defer choices the updater has not confirmed (after the client is running — do not block the port on this)
- Test failure indicates player-visible regression, not stale test code
- Persistent data migration would affect existing worlds
- Compile succeeds but GameTest failures need design decisions

---

## Post-1.21.11 notes (26.x transition)

When targeting **26.1+** stable releases (future):

- Game will be unobfuscated; Yarn/Intermediary not updated past 1.21.11
- All mods must recompile; expect mixin and mapping cleanup
- Remove `method_` / `field_` synthetic references
- Migrate to non-remap Loom variant per Fabric guidance (check docs at port time)

Do **not** port to 26.x snapshots using this skill — wait for stable `26.x` release.
