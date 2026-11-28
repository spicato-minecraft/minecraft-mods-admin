# Version Update Examples

## Changelog vs catalog (required on every port)

Mechanical port first (branch, bump, compile, Gate 1). Launch `runClient`. Then fetch official + wiki notes for the version delta, reuse the `notion-fetch`ed mod page from intake, and present suggestions **in chat** so the updater can explore the new version before choosing Include / Defer / Out of scope. Examples below are illustrative of the *shape* of the review — always use live release notes.

### structure_loot_rebalance — new structure

**Catalog goals (example):** rebalance chest loot in vanilla structures so exploration rewards stay consistent with the pack's rarity curve; coverage is "every structure that has loot tables."

**Vanilla (example):** Java Edition adds a new overworld structure with chest loot.

Present after `runClient` is running (same message as Manual UAT):

```markdown
1. **New structure (and chest loot)** — [target] — structure / loot
   - **Vanilla:** [structure name] generates in [biome]; loot table `minecraft:chests/…`
   - **Why it matters:** Core Functionality lists per-structure chest rebalance. Leaving this table vanilla would be a coverage hole next to trial chambers / ancient cities / etc.
   - **Suggestion: Include now** — add a datapack override using the same rarity curve as the closest existing analog (e.g. another mid-game exploration structure). Do not invent a one-off economy.
   - [ ] Include  [ ] Defer  [ ] Out of scope
```

Wait for Include/Defer **after** they have had a chance to see the structure in-game. Tag the Tasks port item and Mod page **Content consideration**. On Include, implement the loot override, re-run Gate 1, and relaunch the client.

### mob_size_diversity / mob_loot_rebalance / mob_spawn_rebalance — new hostile mob

**Catalog goals (example):** every naturally spawning mob is in the size/loot/spawn tables so the overworld feels consistent.

**Vanilla (example):** a new hostile mob with its own spawn rules and drops.

```markdown
1. **New hostile mob** — [target] — mob / spawn / loot
   - **Vanilla:** [mob] spawns in [biome/structure]; drops [items]
   - **Why it matters:** size, loot, and spawn mods each maintain exhaustive mob lists. An unlisted mob is vanilla-only in a rebalanced pack.
   - **Suggestion: Include now** for each of those mods:
     - **size:** place it in the same scale band as the closest vanilla analog (similar hitbox / threat).
     - **loot:** follow the existing analog's drop value (not raw vanilla).
     - **spawn:** apply the pack's density curve for that biome/structure; do not leave vanilla rates if neighbors were rebalanced.
   - [ ] Include  [ ] Defer  [ ] Out of scope
```

If the mob needs a new mechanic the catalog never described (boss, vehicle, unique AI), prefer **Defer** with a short design note rather than guessing.

### locked_villager_trades — same delta, usually out of scope

A new cave biome or hostile mob is **Out of scope** unless it changes villager workplaces or trade offers. A new villager profession or trade pool change is **Include now** (lock UI / persistence must still apply).

---

## locked_villager_trades: 1.21.10 → 1.21.11

Pilot mod with full test suite (unit + GameTests). Highest-value validation of this skill.

### Changelog review (after runClient)

Fetch `minecraft-java-edition-1-21-11` + wiki `Java_Edition_1.21.11` when presenting Gate 2. Intake already `notion-fetch`ed the locked_villager_trades catalog page. Most 1.21.11 content is Out of scope unless villager/trade/UI changed → tag **Mechanical update**. If a trade/UI change appears, tag **Content consideration**. Present in chat next to UAT — do not wait on it before branching.

### Starting state

```
Repo: /Users/colton/Cursor/minecraft-mods/locked_villager_trades
Branch: 1.21.10
minecraft_version=1.21.10
fabric_api_version=0.138.4+1.21.10
loader_version=0.18.4
loom_version=1.15-SNAPSHOT
mod_version=1.0.3
```

### Target deps (stable 1.21.11)

Look up at execution time; expected starting point:

```
minecraft_version=1.21.11
fabric_api_version=0.141.6+1.21.11   # verify on GitHub releases
loader_version=0.18.x                 # latest stable for 1.21.11
loom_version=1.14+                    # stable; avoid SNAPSHOT if possible
mod_version=1.0.4                     # unchanged — MC-only port; publish skill decides bumps
```

### Risk areas for this mod

| Area | Files / patterns |
|------|------------------|
| Mixins (7+) | `VillagerTradesMixin`, `VillagerPersistMixin`, `MerchantMenuMixin`, client screen mixins |
| Persistence | `ValueOutput`/`ValueInput` in `VillagerPersistMixin`, `LockedTradesStorage` Codec |
| Networking | `SelectTradeSetPayload`, `PayloadTypeRegistry.playC2S()` |
| Client split | `src/client/`, `splitEnvironmentSourceSets()` |
| GameTests | 8 test classes under `src/gametest/` |
| Unit tests | 4 test classes under `src/test/` |

### Branch commands

```bash
cd /Users/colton/Cursor/minecraft-mods/locked_villager_trades
git fetch origin
git checkout 1.21.10 && git pull origin 1.21.10
git checkout -b 1.21.11
git push -u origin 1.21.11
```

### Tasks (before or with branch)

Create or reuse `Version port: locked_villager_trades 1.21.10 → 1.21.11` under `Mod: locked_villager_trades`. Tags start as `Version port` only. After Gate 2 changelog review, add `Mechanical update` or `Content consideration`. Status In Progress → In Review at UAT → Done at publish handoff. See [notion-tasks.md](notion-tasks.md).

### Test gate

```bash
./gradlew test
./gradlew runGameTest
./gradlew build
```

All three must pass. GameTests protect player-visible behavior (trade locking, profession persistence, UI selection).

### Likely mechanical fixes

- Mixin injection point signature changes on `Villager`, `MerchantMenu`, `MerchantScreen`
- Registry access on villager profession assignment in GameTest helpers
- README version strings and clone/checkout examples

### Judgment-call examples (ask before changing logic)

- If vanilla changes `updateTrades()` flow affecting lock timing
- If trade offer serialization format changes requiring world migration
- If merchant UI layout changes break selector positioning assumptions

### Manual UAT — Gate 2 (Mod Catalog sub-items)

After Gate 1 passes, query Mod Catalog:

```json
{
  "data": {
    "data_source_urls": ["collection://64cf7123-6cc6-42e1-9ceb-44ca0690260f"],
    "query": "SELECT url, \"Name\" FROM \"collection://64cf7123-6cc6-42e1-9ceb-44ca0690260f\" WHERE \"Type\" = 'Manual Test' AND \"Parent item\" = ? AND \"Required\" = ?",
    "params": ["https://app.notion.com/p/3b816e8d4da381bdbb99f12c850de9e7", "__YES__"]
  }
}
```

Returns two Required sub-items for `locked_villager_trades`:

1. **Trade set selector UI cycles before lock** (UI)
2. **Locked trades persist across break and reload** (Persistence)

Fetch each page for Steps/Expected. Launch `./gradlew runClient` in background (set `JAVA_HOME` if target requires Java 25+). Confirm the client is starting. Present changelog-vs-catalog **and** the UAT checklist, noting the game is already running so they can inspect 1.21.11 content before deciding coverage. Tag the Notion task. **Stop — wait for UAT confirmation and incorporation choices, set the task Done, then invoke fabric-mod-publish.**

Example confirmation: `UAT passed` → [fabric-mod-publish](../fabric-mod-publish/SKILL.md) → tag e.g. `1.21.11-1.0.4` (no mod_version bump for MC-only port).

### Publish (after UAT — separate skill)

See [fabric-mod-publish/SKILL.md](../fabric-mod-publish/SKILL.md). Do **not** run from the version-update skill.

---

## cheaper_tnt: low-complexity pilot (alternative)

Use when validating skill steps before a high-complexity mod.

- Few or no mixins
- No GameTests (compile + `./gradlew build` only)
- Same branch policy and gradle bump pattern

Good for checklist gap-finding; locked_villager_trades is the authoritative test-gated pilot.

Manual UAT for cheaper_tnt: one Required test — **TNT recipe swap and config toggle** (Config). Present with changelog review after `runClient` is running; wait for UAT and incorporation before release.
