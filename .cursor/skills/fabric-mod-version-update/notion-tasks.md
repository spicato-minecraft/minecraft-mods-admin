# Notion Tasks — version ports

Every `fabric-mod-version-update` run is tracked as a **Task** in [Tasks](https://app.notion.com/p/3b716e8d4da380adbd93cf0a73b39d5c). Do not rely on chat-only tracking.

| Field | Value |
|-------|-------|
| **Database** | [Tasks](https://app.notion.com/p/3b716e8d4da380adbd93cf0a73b39d5c) |
| **Data source** | `collection://3b716e8d-4da3-8061-888f-000b1f837697` |

Always `notion-fetch` the database before creating or updating pages (confirm **Tags**, **Status**, **Type**).

## Tags (port classification)

**Tags** is a multi-select. Version-port work always includes `Version port`, plus **exactly one** of the two classification tags:

| Tag | When |
|-----|------|
| **Version port** | Any work owned by this skill |
| **Mechanical update** | Changelog review found nothing that needs an Include/Defer decision (no catalog-relevant items, or every listed item is Out of scope) |
| **Content consideration** | At least one changelog item is suggested Include now or Defer (player should inspect new vanilla content before deciding) |

Do **not** set Mechanical vs Content until Phase 7c (after `runClient` is running and release notes are reviewed). Until then the task has only `Version port`.

Apply the same classification tags to:

1. The **version-port Task** (source of truth for this run)
2. The parent **Mod** page — fetch current Tags, drop `Mechanical update` / `Content consideration` / `Version port`, then write the new set so the mod is filterable as mechanical vs content for this port

If **Tags** is missing from the schema, add it once:

```sql
ADD COLUMN "Tags" MULTI_SELECT('Version port':blue, 'Mechanical update':gray, 'Content consideration':orange)
```

## Hierarchy

```
Epic (optional — e.g. version crawl)
 └── Mod: <mod_id>          Type = Mod
      └── Version port task Type = Task, Parent item → Mod page
```

**Parent item** of the port task is the Tasks **Mod** page (`Type = Mod`, `Mod` select = repo folder), not the Mod Catalog row.

If a version-crawl epic exists for this delta (Name like `Epic: Version crawl …`), mention its URL in the task body. Do not re-parent the Mod page. [fabric-mod-version-crawl](../fabric-mod-version-crawl/SKILL.md) **creates** that epic (and a `Dev pack: <update-name>` task) before launching per-mod agents.

## Find or create

### 1. Tasks Mod page

```sql
SELECT url, "Name", "Repo Path", "Tags"
FROM "collection://3b716e8d-4da3-8061-888f-000b1f837697"
WHERE "Type" = 'Mod' AND "Mod" = ?
```

Params: `[mod_id]`. Stop if missing — offer to create `Mod: <mod_id>` (same as fabric-mod-setup). Do not invent a parent.

### 2. Existing port task

Reuse instead of duplicating when **any** of these match:

- User linked a Tasks URL
- Open task (`Status` not `Done`) for this `Mod` whose Name contains the **target** MC version (`1.21.11`, `26.1`, …) or `Version port`

```sql
SELECT url, "Name", "Status", "Tags", "Parent item"
FROM "collection://3b716e8d-4da3-8061-888f-000b1f837697"
WHERE "Type" = 'Task' AND "Mod" = ? AND "Status" != 'Done'
```

Prefer a Name like `Version port: <mod_id> <source> → <target>`. Rename a reused task to that pattern if it is clearly the same port (e.g. `Port mod to Minecraft 1.21.11`).

### 3. Create

After Phase 2 go-ahead (or immediately if the user said execute), before or at the start of Phase 3:

```json
{
  "parent": { "data_source_id": "3b716e8d-4da3-8061-888f-000b1f837697" },
  "pages": [{
    "properties": {
      "Name": "Version port: <mod_id> <source> → <target>",
      "Type": "Task",
      "Status": "In Progress",
      "Mod": "<mod_id>",
      "Repo Path": "file://<absolute_repo_path>",
      "Parent item": ["<tasks_mod_page_url>"],
      "Tags": ["Version port"],
      "Priority": "P2"
    },
    "content": "<body template below>",
    "icon": "🧱"
  }]
}
```

Use `allow_async: false` so the page URL is available immediately. Return the URL in chat.

## Page body template

```markdown
## Port
- **Source → target:** <source> → <target>
- **Branch:** `<target>`
- **Mod Catalog:** <catalog url>
- **Classification:** pending changelog review (after runClient)

## Progress
- [ ] Mechanical bump (gradle + compile)
- [ ] Gate 1 automated tests
- [ ] runClient launched
- [ ] Changelog vs catalog presented
- [ ] Manual UAT
- [ ] Incorporation decided
- [ ] Include-now implemented (if any)
- [ ] Hand off to fabric-mod-publish

## Changelog review
(filled in Phase 7c)

## UAT
(filled from catalog Required tests)

## Incorporation
(pending)
```

## Status lifecycle (this skill owns it)

| When | Status | Also |
|------|--------|------|
| Task created / port starts | **In Progress** | Tags: `Version port` only |
| Waiting on user (judgment-call compile, missing catalog UAT they must add) | **Blocked** | Note why in body |
| Gate 1 passed, client running, 7c+7d presented | **In Review** | Set classification Tags; fill Changelog review |
| Implementing Include now after they reply | **In Progress** | Keep Content consideration |
| UAT failed, fixing | **In Progress** | |
| UAT + incorporation settled; hand off to publish | **Done** | Body: final classification, UAT result, Include/Defer list. Tell publish skill the task URL. |

Do not mark **Done** until Gate 2 is settled. Publish may still be in flight; this skill’s work is complete at handoff.

## Body updates (do not replace blindly)

Prefer `update_content` on the named sections. After 7c, set **Classification** to `Mechanical update` or `Content consideration` and paste the suggestion list under **Changelog review**. After Gate 2, record UAT pass/fail and incorporation choices.

## Chat

Always include the task URL when presenting the Phase 2 plan, Gate 2 checklist, and publish handoff. State the classification in the Gate 2 message, e.g. **Tagged: Content consideration** — new structure loot for `structure_loot_rebalance`.
