# Notion Mod Catalog

The **Mod Catalog** is a separate Notion database from **Tasks**. It defines each mod's feature set and the manual UAT tests required for version ports.

## Location

| Item | Value |
|------|-------|
| Parent page | [Minecraft Mods](https://app.notion.com/p/3b716e8d4da380c89d3df339bbb6fb2a) |
| Database | [Mod Catalog](https://app.notion.com/p/2b79078269554cb58161bf8e85a654e8) |
| Data source | `collection://64cf7123-6cc6-42e1-9ceb-44ca0690260f` |

**Tasks** tracks epics, mods-as-work-items, GameTest tasks, and **version-port Tasks** (see [notion-tasks.md](notion-tasks.md)). **Mod Catalog** is the source of truth for mod metadata, feature sets, and manual UAT — do not duplicate manual tests in Tasks.

## Hierarchy

Manual UAT tests are **sub-items** of their mod row (same pattern as Tasks epic → mod → task):

```
Mod row (Type = Mod)
├── Manual Test sub-item
├── Manual Test sub-item
└── …
```

| Relation | Direction | Set on |
|----------|-----------|--------|
| **Sub-item** | Mod → children | Mod rows (auto-synced when children set Parent item) |
| **Parent item** | Child → mod | Manual Test rows (set this when creating a test) |

Use **Parent item** / **Sub-item** — not the legacy `Parent Mod` / `Manual Tests` relation columns (hide those in views if still present).

## Schema

### Mod rows (`Type = Mod`)

| Property | Type | Purpose |
|----------|------|---------|
| Name | title | Mod ID (matches repo folder) |
| Mod ID | select | Same values as Tasks `Mod` select |
| Type | select | `Mod` |
| Repo Path | url | Local workspace path |
| GitHub Repo | url | GitHub remote |
| Version Update Risk | select | Low / Medium / High / Very High |
| Sub-item | relation | Manual Test sub-items (auto-synced) |

**Page content sections:**
- Value Statement — **mod goals** for vanilla changelog review on version ports
- Core Functionality (feature set) — what the mod already covers; used to detect holes when vanilla adds mobs/structures/items
- Automated Test Coverage

`fabric-mod-version-update` **must** `notion-fetch` this page (full body, not properties only) during intake. Changelog suggestions (after `runClient`) are grounded here, not in folder-name guesses.

### Manual Test rows (`Type = Manual Test`)

| Property | Type | Purpose |
|----------|------|---------|
| Name | title | Short test name |
| Mod ID | select | Parent mod ID (for filtering) |
| Type | select | `Manual Test` |
| Parent item | relation | **Required** — points to the Mod row |
| Test Category | select | UI / Persistence / Gameplay / Networking / Config / Anvil / Loot |
| Required | checkbox | Include in UAT when checked |

**Page content sections:**
- Steps (numbered setup/actions)
- Expected outcome

## Lookup by mod

Use `notion-query-data-sources` after fetching the database schema:

```json
{
  "data": {
    "data_source_urls": ["collection://64cf7123-6cc6-42e1-9ceb-44ca0690260f"],
    "query": "SELECT url, \"Name\", \"Mod ID\", \"Repo Path\", \"GitHub Repo\", \"Version Update Risk\", \"Sub-item\" FROM \"collection://64cf7123-6cc6-42e1-9ceb-44ca0690260f\" WHERE \"Type\" = 'Mod' AND \"Mod ID\" = ?",
    "params": ["locked_villager_trades"]
  }
}
```

## Fetch manual tests for UAT

Preferred — query sub-items by mod catalog URL (from lookup above):

```json
{
  "data": {
    "data_source_urls": ["collection://64cf7123-6cc6-42e1-9ceb-44ca0690260f"],
    "query": "SELECT url, \"Name\", \"Test Category\", \"Required\" FROM \"collection://64cf7123-6cc6-42e1-9ceb-44ca0690260f\" WHERE \"Type\" = 'Manual Test' AND \"Parent item\" = ? AND \"Required\" = ? ORDER BY \"Test Category\", \"Name\"",
    "params": ["https://app.notion.com/p/3b816e8d4da381bdbb99f12c850de9e7", "__YES__"]
  }
}
```

Alternate — filter by Mod ID if Parent item is unset:

```json
{
  "data": {
    "data_source_urls": ["collection://64cf7123-6cc6-42e1-9ceb-44ca0690260f"],
    "query": "SELECT url, \"Name\", \"Test Category\", \"Required\" FROM \"collection://64cf7123-6cc6-42e1-9ceb-44ca0690260f\" WHERE \"Type\" = 'Manual Test' AND \"Mod ID\" = ? AND \"Required\" = ? ORDER BY \"Test Category\", \"Name\"",
    "params": ["locked_villager_trades", "__YES__"]
  }
}
```

Then `notion-fetch` each manual test page to read **Steps** and **Expected outcome** from content.

## UAT gate workflow (for fabric-mod-version-update)

The Mod Catalog is the **PR gate** for version ports. After automated tests pass:

```
Mod Catalog lookup (Mod ID)
    → query Required Manual Test sub-items (Parent item = mod url)
    → notion-fetch each sub-item (Steps + Expected outcome)
    → launch runClient (confirm it is starting)
    → present vanilla changelog vs catalog (Include / Defer / Out of scope)
    → present UAT checklist to updater
    → WAIT for UAT confirmation and incorporation choices
    → implement accepted Include now items (re-run Gate 1, relaunch client)
    → only then: publish skill / gh pr create
```

Agent obligations:

1. **Always** `notion-fetch` the mod row body (Value Statement + Core Functionality) during version-port intake — required for vanilla changelog vs catalog review after the client runs.
2. **Always** query catalog sub-items — never skip because GameTests exist.
3. **Always** present full Steps + Expected for each Required test.
4. **Never** present changelog Include/Defer until `runClient` is confirmed starting — the updater explores the new version first.
5. **Never** open a PR until the updater confirms UAT (or explicitly skips) **and** incorporation is settled (or nothing was relevant).
6. If catalog row is missing, stop and ask. If Required sub-items are missing, still launch the client and still present changelog review; do not improvise UAT and do not publish until tests exist or they skip.

Optional tests (`Required = false`): include in checklist under "Optional tests" but they do not block PR.

## Fallback when catalog is incomplete

If a mod has a catalog row but no Required sub-items:

1. Still complete Gate 1, launch `runClient`, and present changelog vs catalog.
2. Tell the user Required UAT is missing. Offer to add sub-items.
3. Do **not** improvise UAT text. Do **not** hand off to publish until at least one Required manual test exists or they explicitly skip UAT.

If the mod has no Mod Catalog row:

1. Stop and tell the user the catalog entry is missing.
2. Offer to create a Mod row from the Tasks mod page (if one exists) plus inferred manual tests from README/feature list.
3. Do **not** proceed with the port until a Mod row exists (goals are required). Then follow the missing-Required-tests fallback if UAT sub-items are still empty.

If a Manual Test row has no **Parent item**, warn and treat as orphaned — link it to the mod before the next version port.

If manual tests exist but a test has empty Steps/Expected outcome, include it in the UAT list with a warning — do not skip Required tests silently.

## Maintaining the catalog

When adding a new mod or player-visible feature:

1. Add or update the **Mod** row with Value Statement and Core Functionality.
2. Add **Manual Test** sub-items under that mod (`Type = Manual Test`, set **Parent item** to the mod row).
3. Mark version-port-critical tests as **Required**.

When a GameTest from Tasks fully covers a manual scenario, mark the manual test **Required = false** or remove it — avoid duplicate verification burden.
