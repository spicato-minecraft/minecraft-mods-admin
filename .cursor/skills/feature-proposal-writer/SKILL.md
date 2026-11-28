---
name: feature-proposal-writer
description: >-
  Writes product-manager-style feature proposals and creates entries in the
  Notion Tasks database. Use when the user asks to propose a feature, write a
  PRD, draft requirements, capture a product idea, or create a proposal task
  in Notion Tasks.
---

# Feature Proposal Writer

End-to-end workflow: gather context → draft PM proposal → review gate → create Notion task.

## Notion target

| Field | Value |
|-------|-------|
| **Database** | [Tasks](https://app.notion.com/p/3b716e8d4da380adbd93cf0a73b39d5c) |
| **Data source ID** | `3b716e8d-4da3-8061-888f-000b1f837697` |
| **Parent workspace path** | Project Development → Minecraft Mods |

Always `notion-fetch` the database before creating or updating pages to confirm current property names and enum options.

## Schema model (Type vs Status)

**Use Status for lifecycle. Keep Type for hierarchy.**

| Column | Purpose | Values |
|--------|---------|--------|
| **Type** | What the item *is* (granularity) | `Epic`, `Mod`, `Task` — proposals start as **Epic** unless scoped to a single mod |
| **Status** | Where the idea *is* in its lifecycle | See lifecycle below |

Do **not** put Proposal / Requirements / Work Stream in **Type**. Type answers "Epic vs Task"; Status answers "still an idea vs ready to build."

### Lifecycle mapping

| User-facing stage | Status | Meaning |
|-------------------|--------|---------|
| Proposal | **Proposal** | Problem, goals, and solution direction being shaped |
| Requirements | **Requirements** | Scope locked; acceptance criteria and success metrics written |
| Work Stream | **Not Started** → **In Progress** → **In Review** | Queued or active delivery |
| Done | **Done** | Shipped, accepted, or explicitly closed |
| (execution blocker) | **Blocked** | Cannot proceed; note why in page body |

**Work Stream** is not a single status — it is the execution bucket spanning Not Started through In Review.

### Schema setup (run once if options missing)

If `Proposal` or `Requirements` are not in the Status select, update the data source:

```sql
ALTER COLUMN "Status" SET SELECT(
  'Proposal':purple,
  'Requirements':blue,
  'Not Started':gray,
  'In Progress':yellow,
  'In Review':brown,
  'Done':green,
  'Blocked':red
)
```

Use `notion-update-data-source` with `data_source_id: 3b716e8d-4da3-8061-888f-000b1f837697`.

## Inputs

Collect from the user (ask only for gaps):

| Input | Required | Notes |
|-------|----------|-------|
| Feature idea / problem | Yes | Even a one-liner is enough to start |
| Product / mod context | If applicable | Sets **Mod** select and **Repo Path** |
| Target audience | Preferred | Players, server admins, developers, etc. |
| Constraints | Optional | MVP scope, compatibility, performance |
| Related tasks / epics | Optional | **Parent item** relation |

## Phase 1: Context gathering

1. If a mod is involved, read the mod README and any related docs in the repo.
2. Query Notion Tasks for duplicates: `notion-query-data-sources` filtered by Name keywords or Mod.
3. Note existing epics that might be a better **Parent item** than a new top-level entry.

## Phase 2: Draft the proposal

Write the proposal using [template.md](template.md). Adapt sections to fit scope — drop empty sections rather than padding.

Quality bar:

- **Problem** states user pain in plain language, not implementation detail.
- **Goals** are outcomes, not tasks ("players can …" not "add a mixin …").
- **Non-goals** prevent scope creep explicitly.
- **Open questions** capture decisions still needed — do not guess silently.

## Phase 3: Review gate (mandatory)

Present the draft to the user **before** creating the Notion page:

```markdown
## Feature proposal review — [Working title]

**One-line pitch:** …

**Problem:** …

**Proposed approach:** …

**Non-goals:** …

**Open questions:**
1. …

**Suggested Notion fields:**
- Type: Epic | Mod
- Status: Proposal
- Mod: …
- Priority: …

**Ready to file in Notion?** Waiting for your go-ahead unless you said "file it" or "create the task."
```

Revise from feedback. Do not create the Notion page until the user approves or explicitly skips review.

## Phase 4: Create Notion task

After approval:

1. Re-fetch the database schema (`notion-fetch`).
2. Read `notion://docs/enhanced-markdown-spec` before writing page content.
3. Create the page with `notion-create-pages`:

```json
{
  "parent": { "data_source_id": "3b716e8d-4da3-8061-888f-000b1f837697" },
  "pages": [{
    "properties": {
      "Name": "[Feature title]",
      "Type": "Epic",
      "Status": "Proposal",
      "Mod": "[mod_id if applicable]",
      "Priority": "P2",
      "Repo Path": "[https://github.com/... if known]"
    },
    "content": "[proposal body from template — Notion-flavored markdown]",
    "icon": "💡"
  }]
}
```

Property notes:

- **Name** is the title property (not "title").
- **Mod** must match an existing select option exactly.
- Set **Parent item** when this proposal extends an existing epic.
- Leave **Priority** unset or P3 if unknown.

4. Return the new page URL to the user.

## Phase 5: Lifecycle handoff notes

Document in the page (or tell the user) how the item progresses:

| When | Action |
|------|--------|
| Requirements finalized | Status → **Requirements**; add numbered AC section to page |
| Broken into tasks | Create child Tasks (Type = Task, Status = Not Started); link via **Parent item** |
| Implementation starts | Parent epic Status → **In Progress** |
| Shipped | Status → **Done** |

Other skills (e.g. [minecraft-mod-gametest](../minecraft-mod-gametest/SKILL.md)) consume child Tasks once Status leaves Proposal/Requirements.

## Checklist

```
- [ ] Phase 1: Context gathered; duplicates checked
- [ ] Phase 2: Proposal drafted from template
- [ ] Phase 3: Review presented; user approved
- [ ] Phase 4: Notion task created with Status = Proposal
- [ ] Phase 5: User has page URL and lifecycle guidance
```

## Additional resources

- Proposal page template: [template.md](template.md)
- Worked example: [examples.md](examples.md)
