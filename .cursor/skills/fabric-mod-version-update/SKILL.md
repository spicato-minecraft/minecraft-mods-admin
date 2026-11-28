---
name: fabric-mod-version-update
description: >-
  Migrates an existing Fabric mod to a new stable Minecraft release. Updates
  gradle.properties, Loom, Fabric API, and mixin targets; runs automated tests;
  launches runClient (and runServer when needed) so the updater can play the
  new version; then reviews official Minecraft release notes against the Notion
  Mod Catalog and recommends vanilla content to include. Presents Required UAT
  from the catalog as a gated PR blocker; waits for manual confirmation and
  incorporation choices. Tracks the port as a Notion Tasks item; tags the mod
  Mechanical update or Content consideration after changelog review. Stops after
  UAT — use fabric-mod-publish to ship. Use when bumping MC version, porting a
  Fabric mod, or running a version migration on mods in minecraft-mods/. Targets
  stable game releases only — not snapshots, pre-releases, or uncommitted versions.
---

# Fabric Mod Version Update

End-to-end workflow: validate target → **open or create a Notion Tasks item** → version branch → bump deps → compile → automated tests → **launch dev client** → **vanilla changelog vs catalog review** (in chat, after the game runs) → **tag Mechanical update or Content consideration** → **UAT + incorporation gate** → hand off to [fabric-mod-publish](../fabric-mod-publish/SKILL.md).

Complements [fabric-mod-setup](../fabric-mod-setup/SKILL.md) (new mods) and relies on test suites from [minecraft-mod-gametest](../minecraft-mod-gametest/SKILL.md). Manual UAT lives in the Notion **Mod Catalog** ([notion-catalog.md](notion-catalog.md)). Port work is tracked in **Tasks** ([notion-tasks.md](notion-tasks.md)). Multi-mod crawls use [fabric-mod-version-crawl](../fabric-mod-version-crawl/SKILL.md) (parallel agents + `dev-pack_<update-name>`).

## Batch / crawl mode

When invoked by [fabric-mod-version-crawl](../fabric-mod-version-crawl/SKILL.md) (or the prompt says **batch mode**):

- Execute through Gate 1, changelog-vs-catalog, Notion task tags (**Mechanical update** or **Content consideration**), Status **In Review**.
- **Do not** launch `runClient` / `runServer`, present Manual UAT, wait for Include/Defer, publish, or edit `dev-pack*`.
- Mention the crawl epic URL in the port task body. Return the crawl YAML and stop.

Solo ports still follow the full Gate 2 client + UAT flow below.

## Release gates (strict order)

Every version port must pass **three gates** in sequence. Do not skip or reorder.

| Gate | Source | Blocks |
|------|--------|--------|
| **1 — Automated tests** | `./gradlew test` / `runGameTest` / `build` | Client launch, UAT, content review, publish |
| **2 — Manual UAT + content review** | Catalog Required tests **and** Include/Defer on changelog suggestions | **Publish** (separate skill) |
| **3 — Ship** | Maintainer confirms UAT **and** incorporation (or skip) | Nothing — invoke [fabric-mod-publish](../fabric-mod-publish/SKILL.md) |

**Gate 2 is the publish gate.** It starts only after the mechanical port compiles, automated tests pass, and the dev client is running. The updater can load the new Minecraft version, look at new vanilla content in-game, then decide what the mod should cover. Until they reply with UAT pass (or explicit skip) **and** incorporation choices when anything was relevant, the agent must **not** invoke `fabric-mod-publish`, run `gh release create`, or push solely for release.

Local commits on the version branch before UAT are fine. Publishing is a separate skill after UAT.

**Do not block the mechanical port on content inclusion.** Branch, bump, compile, and test first so a playable client exists. Changelog recommendations come **after** that client is confirmed running.

## Scope constraints

**Target Minecraft versions must be stable official releases** (e.g. `1.21.11`, `26.1`).

Reject without user override:
- Snapshots (`26.1-snapshot-*`, `*-snapshot-*`)
- Pre-releases / release candidates
- Uncommitted or unofficial version strings

Toolchain deps (Loom, loader) should use **stable releases** when available. Only use `-SNAPSHOT` Loom if no stable version supports the target MC release.

## Inputs

| Input | Source | Required |
|-------|--------|----------|
| Mod repo path | User, Notion Mod Catalog `Repo Path`, or Tasks `Repo Path` | Yes |
| Target MC version | User | Yes |
| Source MC version | `gradle.properties` → `minecraft_version` | Auto |
| Mod metadata + manual tests | Notion **Mod Catalog** page + Required Manual Test sub-items | Yes |
| Vanilla delta | Official MC Java release notes (+ wiki) for versions after source through target | Yes (presented after `runClient`) |
| Tasks port item | User URL, or create under Tasks **Mod** page | Yes — this skill creates/updates it |

If target ≤ source, stop and ask — this skill bumps forward only.

## Phase 1: Intake

1. Read `gradle.properties`, `build.gradle`, `README.md`, and mixin JSON files.
2. **Fetch the Mod Catalog page** — query by `Mod ID` (repo folder name), then `notion-fetch` the **full mod row** (not just properties). See [notion-catalog.md](notion-catalog.md). Record: Value Statement, Core Functionality, version update risk, repo path, GitHub repo. These two page sections are the source of **mod goals** for the later changelog review.
3. Record: current `minecraft_version`, branch policy, test commands, mod complexity (mixins, networking, persistence, client split). Inventory existing coverage lists in code/config (mobs, structures, loot tables, recipes, trades) so new vanilla IDs can be compared later.
4. **Validate target version** — must pass stable-release check above.
5. Look up compatible versions from [reference.md](reference.md) → "Version lookup":
   - `fabric_api_version`
   - `loader_version`
   - `loom_version` (stable preferred)
6. Inventory **automated** test gates:
   - `./gradlew test` (unit)
   - `./gradlew runGameTest` or `./gradlew build` (GameTests, if configured)
7. **Tasks intake** — follow [notion-tasks.md](notion-tasks.md). Query the Tasks **Mod** page (`Type = Mod`, `Mod` = folder name). Find an open version-port Task for this target, or note that one will be created after Phase 2 go-ahead. If the user linked a Tasks URL, fetch it and reuse.

Do **not** present Include / Defer / Out of scope in intake. Fetching release notes can wait until Phase 7 (after the client runs), or notes may be fetched in the background during compile/tests — **recommendations stay unpublished until `runClient` is up**. Do **not** tag Mechanical vs Content yet.

## Phase 2: Migration plan (present before editing)

Mechanical port only. **Do not** include vanilla content incorporation choices here and **do not** wait for Include/Defer before branching.

Use this template:

```markdown
## Version migration — [mod name]

**Source → target:** [current] → [target]
**Catalog:** [mod page url]
**Tasks:** [existing or to-create version-port task url]

**Dependency bumps:**
- minecraft_version: …
- fabric_api_version: …
- loader_version: …
- loom_version: …
- mod_version: unchanged for MC-only port (publish skill classifies bumps)

**Mod goals (from catalog):** [1–3 sentences from Value Statement + Core Functionality]

**Risk areas for this mod:** [from Mod Catalog + code review]

**Automated test gate:** [commands that must pass]

**After Gate 1:** launch `runClient`, then present vanilla changelog vs catalog (Include / Defer / Out of scope) so you can explore the new version in-game before deciding coverage. Required Manual UAT from the catalog is presented at the same time.

**Branch plan:** create `[target]` from `[source]` version branch → PR targets `[target]`

**Proceed?** Mechanical port only — content inclusion is decided after the client is running.
```

If the triggering message already said "execute" / "pilot now", skip waiting on this plan and start Phase 3. Otherwise present the plan and wait for a go-ahead on the **port**, not on vanilla coverage.

## Phase 2b: Open the Tasks item (before branching)

**Required.** Create or reuse the version-port Task per [notion-tasks.md](notion-tasks.md) as soon as the mechanical port is approved (or immediately when execute was already given).

- Type **Task**, Parent item → Tasks **Mod** page
- Name: `Version port: <mod_id> <source> → <target>`
- Status **In Progress**
- Tags: `Version port` only
- Put the task URL in chat

Do not start Phase 3 without this page (unless Tasks is unreachable — then say so and continue, retry later).

## Phase 3: Branch setup

Follow the mod README branch policy. Default (all spicato mods):

```bash
cd <repo>
git fetch origin
git checkout <source_version>          # e.g. 1.21.10
git pull origin <source_version>
git checkout -b <target_version>       # e.g. 1.21.11
git push -u origin <target_version>
```

Work on the new version branch directly, or use a short-lived bump branch merged into it — prefer working on `<target_version>` unless the repo policy says otherwise.

## Phase 4: Bump dependencies

Edit `gradle.properties`:

```properties
minecraft_version=<target>
fabric_api_version=<from lookup>
loader_version=<from lookup>
loom_version=<stable if available>
# mod_version: do NOT bump for MC-only ports — fabric-mod-publish decides semver
```

Update README MC version references (overview, compatibility section, clone/checkout examples).

Run initial compile:

```bash
./gradlew --refresh-dependencies compileJava compileClientJava 2>&1 | tee /tmp/migrate-compile.log
```

If the mod uses split source sets (`loom { splitEnvironmentSourceSets() }`), compile both main and client.

## Phase 5: Fix compile failures

Work through errors iteratively. See [reference.md](reference.md) → "Breaking-change checklist".

### Auto-fix (do without asking)

- Import / rename changes from Mojang mappings updates
- Mixin target signature changes when behavior is unchanged
- `gradle.properties` / plugin version mismatches
- Deprecated API replacements with direct equivalents
- Test helper API drift (registry access, profession keys, GameTest patterns)

### Stop and ask (judgment calls)

- Behavior changes in vanilla that affect **existing** mod semantics (API/behavior, not "should we cover a new structure")
- API redesigns with multiple valid approaches
- Persistent data format migrations affecting existing worlds
- Removing features that no longer have a vanilla equivalent
- Failures requiring client-side or manual in-game verification

After each fix pass, re-run compile until clean. Keep the Tasks port item **In Progress**. If you must stop and ask, set Status **Blocked** with a short body note.

Do **not** implement new vanilla coverage (loot tables, mob rows, structures, trades) in this phase. That waits for Phase 7 after the updater has a running client and has chosen Include / Defer / Out of scope.

## Phase 6: Run automated test suite

```bash
./gradlew test
./gradlew runGameTest    # if gametest source set exists
# or full gate:
./gradlew build
```

All automated tests must pass before launching the client or presenting UAT / changelog review. Do not present those or open a PR on failing automated tests.

Fix test failures using the same auto-fix / ask rules. Prefer updating tests only when vanilla behavior legitimately changed — not to mask mod regressions.

## Phase 7: Client, changelog review, UAT (PR gate)

**Prerequisite:** Gate 1 (automated tests) passed. Version bump complete on working branch.

Order is mandatory: load catalog UAT → **launch the game** → confirm it is running → **then** changelog recommendations + UAT checklist in one message → hard stop.

The updater should start the new version, look at new vanilla content, then decide incorporation. Do not ask them to choose Include/Defer before they can play.

### Step 7a — Load catalog data (Notion MCP)

1. `notion-fetch` the Mod Catalog database (`https://app.notion.com/p/2b79078269554cb58161bf8e85a654e8`) to confirm schema.
2. `notion-query-data-sources` — look up the mod row by `Mod ID` (repo folder name). Save the mod page `url`.
3. `notion-query-data-sources` — fetch Required manual test sub-items:

```json
{
  "data": {
    "data_source_urls": ["collection://64cf7123-6cc6-42e1-9ceb-44ca0690260f"],
    "query": "SELECT url, \"Name\", \"Test Category\", \"Required\" FROM \"collection://64cf7123-6cc6-42e1-9ceb-44ca0690260f\" WHERE \"Type\" = 'Manual Test' AND \"Parent item\" = ? AND \"Required\" = ? ORDER BY \"Test Category\", \"Name\"",
    "params": ["<mod_page_url>", "__YES__"]
  }
}
```

4. `notion-fetch` each returned test page — extract **Steps** and **Expected outcome** from page content.
5. If zero Required sub-items: still launch the client (7b) and still present changelog review (7c). Tell the user the Mod Catalog has no Required UAT. Offer to add sub-items. **Do not** hand off to publish until Required tests exist or they explicitly skip UAT.

Full query reference: [notion-catalog.md](notion-catalog.md).

### Step 7b — Launch dev environment (mandatory after Gate 1)

**Prerequisite:** Gate 1 passed; port committed or ready on the version branch.

Start the game so the updater can explore the new Minecraft version **and** begin Manual UAT as soon as the checklist is presented — do not ask them to run Gradle manually.

1. **Resolve Java version** — read `fabric.mod.json` `depends.java` and `build.gradle` `release`. If target MC requires Java 25+ (e.g. 26.1), ensure `JAVA_HOME` points at a JDK 25 install before launching. Install or locate one if the default JVM is too old.

2. **Choose run target** — read `fabric.mod.json`:
   - Has `entrypoints.client`, client mixins, or `src/client/` → **`./gradlew runClient`** (default for most mods; includes integrated server).
   - `environment: "server"` with no client code → **`./gradlew runServer`** only.
   - Required UAT text mentions dedicated server, multiplayer, or two clients → also launch **`./gradlew runServer`** in a **second** background terminal.

3. **Launch in background** — from the mod repo:

```bash
cd <repo>
export JAVA_HOME=<path-to-required-jdk>   # when needed
./gradlew runClient
```

Use `block_until_ms: 0` (or equivalent background shell) so the agent turn can finish while Minecraft loads. Monitor the terminal only for startup failures (Gradle error, missing JDK, mixin crash on launch) — fix and relaunch if the dev run dies before the main menu.

4. **Confirm the client will run** before presenting changelog suggestions: Gradle started without error, and the log is progressing toward the main menu (or already there). If launch fails, fix and relaunch — do **not** present incorporation recommendations against a dead client.

5. **Tell the updater** what is running:
   - Which command(s) were started
   - That the integrated test world loads with the **ported** mod on the **target** Minecraft version
   - That they can explore new vanilla content in this build **before** deciding what the mod should add
   - That they can start the UAT checklist as soon as the game reaches the main menu

**On UAT or inclusion-implementation fixes:** after re-running Gate 1, relaunch the dev environment before re-presenting the checklist or updated suggestions.

### Step 7c — Vanilla changelog vs catalog (after client is running)

Mandatory. Follow [reference.md](reference.md) → "Vanilla changelog vs catalog". Fetch release notes for **every stable Java Edition version after source through target** (not only the target). Cross-check new and changed vanilla content against the catalog page + coverage inventory from Phase 1.

Present recommendations **in chat** in the same turn as UAT (7d). Example: a new structure with chest loot → `structure_loot_rebalance` should flag that table as a coverage hole.

Do **not** skip this section even if the user said "execute" / "pilot now" / "port only" in the triggering message — they have not seen the new version yet. They may still Defer after exploring.

Use this block:

```markdown
## Vanilla content to consider — [mod name] [source] → [target]

Explore the new version in the running `runClient` first, then pick Include / Defer / Out of scope.

**Vanilla changelog sources:** [official article + wiki URLs per version in the delta]

1. **[Change]** — [version] — [category: mob / structure / loot / spawn / trade / item / …]
   - **Vanilla:** what was added or changed
   - **Why it matters:** how it intersects this mod's goals or existing tables
   - **Suggestion:** Include now | Defer | Out of scope — [one paragraph grounded in catalog goals, plus a concrete incorporation if Include]
   - [ ] Include  [ ] Defer  [ ] Out of scope

2. …

If none: **No catalog-relevant vanilla content in this delta.** (Still list a one-line summary of the patch so the updater can disagree after playing.)

**Tagged:** Mechanical update | Content consideration
```

**After presenting:** classify per [notion-tasks.md](notion-tasks.md).

- **Content consideration** — at least one item is Include now or Defer (example: new structure loot on `structure_loot_rebalance`)
- **Mechanical update** — nothing relevant, or every item is Out of scope

Set **Tags** on the port Task and the Tasks Mod page to `Version port` plus that classification. Status → **In Review**. Paste the suggestion list into the task **Changelog review** section.

### Step 7d — Present UAT to the updater

Present the checklist to the **person performing the update** (the user). Include a link to the Mod Catalog mod row. Note that **`runClient` is already running** (or `runServer` if applicable). Combine with 7c in one message:

```markdown
## Manual UAT — [mod name] [source] → [target]

**Branch:** `[target_version]` (version bump complete, automated tests passing)

**Dev environment:** `./gradlew runClient` is running in the background — use that instance for UAT and to inspect new vanilla content (integrated server included). [If runServer also launched: `./gradlew runServer` is running separately for dedicated-server checks.]

**Run these in-game:**

### Required tests

1. **[Test name]** — [Test Category]
   - **Steps:** …
   - **Expected:** …
   - [ ] Pass  [ ] Fail  [ ] Skip (explain)

2. …

### Optional tests (if any)

…

---

**Confirm UAT results** and **incorporation choices** (7c) before invoking [fabric-mod-publish](../fabric-mod-publish/SKILL.md) to ship.
**Tasks:** [port task url] — tagged **Mechanical update** or **Content consideration**.
Reply with pass/fail per UAT item (or "UAT passed" / "UAT failed: [details]") **and** Include / Defer / Out of scope per vanilla item (or "no relevant vanilla content").
```

### Step 7e — Review gate (mandatory — do not skip)

**Hard stop.** End the agent turn after presenting 7c + 7d and confirming the dev client (and server if needed) is running. Wait for the updater's reply.

| Allowed while waiting | Forbidden until UAT **and** incorporation are settled |
|-----------------------|--------------------------------------------------------|
| Local fixes on the version branch | `fabric-mod-publish` / `gh release create` |
| Re-run automated tests after fixes | Modrinth publish |
| Re-present updated UAT / changelog lists | Implementing Include now **before** they reply |
| Keep `runClient` / `runServer` running | |
| Re-launch dev environment after fixes | |

**Incorporation:** Mechanical API/compile work is already done. Accepted **Include now** items become part of this port **after** this gate (data tables, config, tests). **Defer** stays out of this PR; note it. **Out of scope** is recorded and not implemented.

Skip waiting on incorporation only when the 7c review found **zero** catalog-relevant items (the one-line patch summary is enough). Do **not** skip because the first message said "execute".

**Acceptable UAT confirmations:** `UAT passed`, per-item pass/fail with all required items passing, or explicit `skip UAT` in the triggering message.

**On Include now (after they reply):** implement using existing patterns (config tables, datapacks, mixins). Add or extend tests when the mod already tests that surface. Set task Status **In Progress**. Re-run Gate 1. Relaunch `runClient`. Ask them to verify the new coverage in-game, then continue to publish handoff.

**On UAT pass + incorporation settled** (all relevant items Include/Defer/Out of scope, or nothing relevant): write results on the Tasks page, set Status **Done**, then invoke [fabric-mod-publish](../fabric-mod-publish/SKILL.md) — do not classify semver or publish from this skill. Pass the task URL into publish.

**On UAT failure:** set Status **In Progress** (or **Blocked** if waiting on the updater). Fix regressions → re-run Gate 1 → relaunch client → re-present Gate 2 (re-query catalog if tests changed; keep the same changelog items unless vanilla notes were wrong).

## Handoff — publish (separate skill)

**Prerequisite:** Gate 2 — maintainer confirmed UAT (or explicitly skipped) **and** incorporation is settled.

Stop this skill. Read and follow [fabric-mod-publish](../fabric-mod-publish/SKILL.md):

- Classify change (MC-only **Mechanical update** → typically **no** mod_version bump; **Content consideration** with Include now may be a feature bump — publish skill classifies, using the Tasks tags and body)
- Write changelog, push version branch, create GitHub Release, verify Modrinth

Do **not** auto-bump `mod_version` during the port.

## Release changelog policy (reference only)

Publishing and semver rules live in [fabric-mod-publish/SKILL.md](../fabric-mod-publish/SKILL.md). MC-only port changelog delta:

```markdown
- Minecraft <target> support
```

See `minecraft-mods/docs/README.md` and each mod's `releases/TEMPLATE.md`.

## Checklist

```
- [ ] Phase 1: Target validated; Mod Catalog **page** fetched; Tasks Mod page found; deps looked up; coverage inventory recorded
- [ ] Phase 2: Mechanical migration plan presented (no Include/Defer wait)
- [ ] Phase 2b: Version-port Task created or reused (`Version port` tag, Status In Progress)
- [ ] Phase 3: Version branch created and pushed
- [ ] Phase 4: gradle.properties + README bumped; compile attempted
- [ ] Phase 5: Compile clean (mechanical fixes only; judgment calls escalated)
- [ ] Gate 1: Automated test suite passes (Phase 6)
- [ ] Gate 2: UAT checklist built from Mod Catalog Required sub-items (Phase 7a)
- [ ] Gate 2: Dev client launched and confirmed starting (`runClient`; `runServer` if needed) (Phase 7b)
- [ ] Gate 2: Vanilla changelog vs catalog recommendations presented in chat (Phase 7c)
- [ ] Gate 2: Task + Mod tagged **Mechanical update** or **Content consideration**; Status In Review
- [ ] Gate 2: UAT checklist presented; agent stopped (Phase 7d–7e)
- [ ] Gate 2: Updater confirmed UAT passed (or explicitly skipped)
- [ ] Gate 2: Updater confirmed Include / Defer / Out of scope (skipped only if no relevant vanilla content)
- [ ] Accepted "Include now" items implemented; Gate 1 re-run; client relaunched if needed
- [ ] Tasks Status **Done**; body has UAT + incorporation
- [ ] Hand off to fabric-mod-publish (do not publish from this skill)
```

## Additional resources

- Mod Catalog schema and queries: [notion-catalog.md](notion-catalog.md)
- Tasks tracking, Tags, status lifecycle: [notion-tasks.md](notion-tasks.md)
- Breaking-change checklist, version lookup, changelog review: [reference.md](reference.md)
- Worked examples: [examples.md](examples.md)
- Multi-mod orchestration + version-named pack: [fabric-mod-version-crawl](../fabric-mod-version-crawl/SKILL.md)
