---
name: fabric-mod-version-crawl
description: >-
  Orchestrates a Minecraft version crawl across multiple Fabric mods: one
  parallel agent per mod running fabric-mod-version-update, waits for every
  agent, then builds a new empty minecraft-mods/dev-pack_<update-name> folder.
  Mechanical update ports are wired into that pack immediately. Content
  consideration ports are handled one by one with Notion tracking and are never
  added to the pack without explicit per-mod approval. Use when the user asks
  to version-crawl, batch-port, orchestrate fabric-mod-version-update, update
  all/several mods to a new Minecraft version, or create a version-named
  dev-pack.
---

# Fabric Mod Version Crawl

Layer **on top of** [fabric-mod-version-update](../fabric-mod-version-update/SKILL.md). This skill does not replace a single-mod port. It fans out one child agent per selected mod, **waits until every child has finished**, then runs the **dev-pack** pipeline.

Do **not** invoke [fabric-mod-publish](../fabric-mod-publish/SKILL.md) from this skill.

## Inputs

| Input | Source | Required |
|-------|--------|----------|
| Target MC version | User | Yes — stable official release only (same rules as version-update) |
| Mod list | **Always ask** — no default set | Yes — user names mods (or “these N”) |
| Update name | User, else `target` with dots kept (e.g. `26.1`) | Yes — folder `minecraft-mods/dev-pack_<update-name>` |
| Workspace root | `minecraft-mods/` | Yes |
| Source MC version | Each mod’s `gradle.properties` | Per mod (children) |

If target is a snapshot, pre-release, or unofficial string: stop (unless the user overrides).

## Hard rules

1. **One child agent per selected mod.** Launch them in a **single** message so they run in parallel. **Await every agent** before creating or filling the pack.
2. Each child **must** follow version-update **batch mode** (below). They create/update a Notion **Task**, then tag **Mechanical update** or **Content consideration**.
3. **Never mutate** the existing `minecraft-mods/dev-pack/` folder. Always create a **new** sibling `dev-pack_<update-name>`.
4. **Mechanical update** → wire into that folder as soon as the crawl wait is done (pipeline).
5. **Content consideration** → sequential queue. Progress in Notion. **Do not** `includeBuild` / README / `runtimeJars` that mod unless the user **explicitly** names it and approves pack inclusion (e.g. “add locked_villager_trades to the pack”). Incorporation/UAT is not approval to pack.
6. Failed or unclassified ports **never** go in the pack.

## Phase 1: Intake

1. Confirm **target** MC version (stable).
2. Confirm **update-name** (folder slug). Reject path separators and spaces; use hyphens if needed.
3. **Ask which mods to port.** List local repo folder names under `minecraft-mods/` (exclude `dev-pack`, `dev-pack_*`, `docs`) so they can pick. Do not assume Catalog, Tasks, or the current pack Active table.
4. Resolve each chosen name to an absolute repo path (handle nested Gradle projects such as `cheaper_tnt/useful_tnt` — see [reference.md](reference.md)).
5. Present a short plan; wait for go-ahead unless they already said execute / crawl now.

```markdown
## Version crawl — [update-name]

**Target:** [mc version]
**Pack folder:** `minecraft-mods/dev-pack_[update-name]` (new, empty Active list)
**Mods (one agent each):**
- [mod_id] — [repo path]

**After all agents return:** mechanical ports → pack immediately; content-consideration → one-by-one, pack only on explicit approval.

**Proceed?**
```

## Phase 2: Notion epic (before launching children)

Create or reuse **Tasks** epic ([notion-tasks.md](../fabric-mod-version-update/notion-tasks.md)):

- Name: `Epic: Version crawl <update-name> (<source-summary> → <target>)`
- Type **Epic**, Status **In Progress**, Tags: `Version port`
- Body: target version, pack path, mod list, empty result table

Put the epic URL in chat. Children **parent port tasks to the Tasks Mod page** (version-update rule) and **mention this epic URL** in the port task body.

Also create a pack tracker task (Type **Task**, Parent item → epic):

- Name: `Dev pack: <update-name>`
- Status **In Progress**
- Body: see [reference.md](reference.md) pack-task template

If Tasks is unreachable, say so and continue; retry later.

## Phase 3: Parallel children — then wait

Read [fabric-mod-version-update](../fabric-mod-version-update/SKILL.md) so the child prompt is accurate.

Launch **one** `Task` tool call per mod **in the same assistant message**. `run_in_background: false` so this agent **blocks until all complete**. `subagent_type`: `generalPurpose`. `environment`: `local`. Do not poll with AwaitShell.

**Child prompt must include (verbatim intent):**

- Execute [fabric-mod-version-update](../fabric-mod-version-update/SKILL.md) for this one mod, target `<mc>`, path `<abs>`, **execute now** (skip Phase 2 wait).
- **Batch mode:** Gate 1 (compile + automated tests) + changelog-vs-catalog classification + Notion task with tags. **Do not** launch `runClient` / `runServer`. **Do not** present Manual UAT or wait for Include/Defer. **Do not** publish. **Do not** touch any `dev-pack*` folder.
- Changelog review still runs (from official notes + catalog), then tag **Mechanical update** or **Content consideration** per version-update rules. Port task Status **In Review**. Mention epic URL `<epic>`.
- Return **only** this YAML (no pack wiring):

```yaml
mod_id: 
repo_path: 
source_mc: 
target_mc: 
branch: 
gate1: pass | fail
classification: Mechanical update | Content consideration | unclassified
task_url: 
notes: 
```

If a child is still blocked on a judgment-call compile: `gate1: fail`, `classification: unclassified`.

## Phase 4: Collect results

When every child has returned, fill the epic body table. Split:

| Bucket | Criteria | Next |
|--------|----------|------|
| **Mechanical** | `gate1: pass` and tag **Mechanical update** | Wire into pack now |
| **Content consideration** | `gate1: pass` and tag **Content consideration** | Sequential queue — not packed |
| **Blocked** | fail / unclassified | Retry or drop — not packed |

Chat summary: counts + Notion links. Set epic Status **In Review**.

## Phase 5: Create `dev-pack_<update-name>`

Only after Phase 4.

Scaffold from existing `minecraft-mods/dev-pack` **host files only** (wrapper, Gradle, `src/main`, `.gitignore`). **Do not** copy `run/`, `build/`, `.gradle/`, `worktrees/`, or Active-mod lists. Strip `includeBuild` and `runtimeJars` to empty, then bump host `minecraft_version` / Fabric / Loom / `fabric.mod.json` `depends.minecraft` using version-update [reference.md](../fabric-mod-version-update/reference.md). Keep play-profile extra **coordinates as comments or omit until a later pin** — do not copy stale Sodium/Iris/DH versions blindly; look up target-MC-compatible pins or leave extras out until the user asks.

README Active table starts **empty**. Details: [reference.md](reference.md).

Then **immediately** wire every **Mechanical** mod (Phase 6). Content-consideration mods stay out.

## Phase 6: Wire a mod into the pack

Used for mechanical (batch) and for content mods **only after explicit approval**.

1. Confirm the mod’s `minecraft_version` equals the pack target.
2. Add `includeBuild` (or pack-local worktree if the live checkout is on another version) — [reference.md](reference.md).
3. Add `runtimeJars` entry (`archives_base_name` + `mod_version` JAR under that project’s `build/libs`).
4. Add README Active row.
5. Update pack task + epic: `In pack`.
6. Nested layouts (`cheaper_tnt/useful_tnt`, `gear_maintinence_and_modification/...`) use the Gradle project dir, not always the git root.

Do not run `runClient` unless the user asks. Do not `gh release` / publish.

## Phase 7: Content consideration — one by one

Hard stop after Phase 6 until the user is ready, then **exactly one** mod at a time.

1. Pick the next queued mod (Notion: still Content consideration, not In pack, not Deferred from pack).
2. Follow version-update **Gate 2** for that mod only: catalog UAT, **one** `runClient` (prefer the **new pack** if it already has mechanical mods; otherwise that mod’s `runClient`), changelog Include/Defer, wait for the updater.
3. On Include now: implement in the **mod repo**, re-run Gate 1, do not pack yet.
4. When UAT + incorporation are settled: update the port task body. **Still wait** for an explicit “add \<mod\> to the pack” (or equivalent). Only then Phase 6.
5. If they defer packing: mark pack task section `Deferred from pack`; leave the mod out.
6. Next queued mod only after this one is packed, deferred, or failed.

Never add a content-consideration mod because Gate 1 passed or because mechanical siblings were packed.

## Handoff

When the user stops the crawl or every selected mod is In pack / Deferred / Blocked:

- Epic + pack task: final table, Status **Done** (or **In Progress** if they will continue later).
- Remaining content-consideration mods stay queued in Notion.
- Publishing each mod remains [fabric-mod-publish](../fabric-mod-publish/SKILL.md) after that mod’s own UAT — not this skill.

## Checklist

```
- [ ] Target + update-name confirmed; user picked the mod list
- [ ] Epic + Dev pack task created
- [ ] One child agent per mod launched in one message; all awaited
- [ ] Each child: Notion port task + Mechanical or Content consideration (or fail)
- [ ] New empty dev-pack_<update-name> created (not the old dev-pack/)
- [ ] Mechanical mods wired into the pack
- [ ] Content consideration: sequential Gate 2; pack only on explicit approval
- [ ] No publish from this skill
```

## Additional resources

- Pack scaffolding and Gradle wiring: [reference.md](reference.md)
- Child prompt + Notion templates: [examples.md](examples.md)
- Single-mod port: [fabric-mod-version-update](../fabric-mod-version-update/SKILL.md)
- Tasks / tags: [../fabric-mod-version-update/notion-tasks.md](../fabric-mod-version-update/notion-tasks.md)
