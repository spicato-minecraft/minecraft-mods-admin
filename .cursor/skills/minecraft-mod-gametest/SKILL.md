---
name: minecraft-mod-gametest
description: >-
  Implements Minecraft Fabric GameTests from Notion task pages for mod repos.
  Use when the user links a Notion test task, asks to implement a GameTest from
  Notion, execute a mod test workstream item, or add automated gameplay tests
  for a Fabric mod tracked in Notion.
---

# Minecraft Mod GameTest from Notion

End-to-end workflow: Notion task → analysis & review gate → branch → GameTest → verify AC → PR → Notion update.

## Inputs

The worker needs a **Notion task page URL** (Type = Task, usually under a Mod parent). If only a mod epic is linked, ask for the specific test task.

## Phase 1: Intake

1. Fetch the task page with Notion `notion-fetch`.
2. Fetch the **Parent item** mod page (relation on the task).
3. Read task properties:
   - **Name** — test title
   - **Mod** — mod ID
   - **Repo Path** — local repo (fallback: parent mod page `Repo Path`)
   - **Status** — must be actionable (`Not Started` or `In Progress`)
4. Read task **content** — this is the acceptance criteria (AC).
5. Read the mod README in the repo — architecture, test strategy, branch policy, extension points.

Record a short **value statement**: what player-facing behavior this test protects and why it matters.

## Phase 2: Analyze the workstream item

Produce an analysis before writing code:

| Field | What to capture |
|-------|-----------------|
| **Behavior under test** | What gameplay outcome must hold? |
| **AC (from Notion content)** | Numbered, testable checks |
| **Test type** | GameTest (in-world) vs unit test — pick the one that actually proves the AC |
| **Setup needed** | Entities, blocks, config, persistence, ticks |
| **Assertions** | What must be true at the end — tied to player value |
| **Risks / ambiguities** | Unclear AC, missing repo path, gametest infra not set up yet |

If AC is vague, infer from the parent mod's value statement and README, then **state assumptions explicitly** in the review.

## Phase 3: Review gate (mandatory — do not skip)

Present the analysis to the user **before implementing**. Use this template:

```markdown
## Test plan review — [Task Name]

**What this protects for players:** [one sentence — the value, not the code]

**Acceptance criteria I will verify:**
1. ...
2. ...

**How the test will prove it:** [plain language — e.g. "spawn villager, assign profession, confirm 4 different trade options appear"]

**Assumptions:** [any inferred AC or setup choices]

**Ready to implement?** Waiting for your go-ahead unless you said "execute" or "just do it."
```

### If the plan has problems — stop and ask

Do **not** start coding until the user confirms or the issue is resolved. Explain problems in **plain language focused on value delivery**:

- ✅ Good: "This test would still pass if duplicate trade sets appeared, so players could end up with identical 'choices' and we'd never know — the test wouldn't protect the feature we're shipping."
- ❌ Bad: "You're not calling `areTradeSetsStructurallyEqual` in the assertion loop."

Cover **why the wrong approach fails the user**, what outcome would be missed, and **what to do instead** — still in plain terms.

Common reasons to stop:
- Test checks implementation detail, not player-visible behavior
- AC can't be verified with the chosen test type (need unit test instead)
- Task requires client/UI test but only server GameTest is feasible
- Repo or version branch can't be determined
- Gametest infrastructure missing and scope exceeds "add one test"

## Phase 4: Implement (after review approval)

### Branch

1. In the mod repo, identify the **version branch** from `gradle.properties` → `minecraft_version` (e.g. `1.21.10`). This is the merge target — **not** `main`.
2. Checkout the version branch and pull latest.
3. Create a feature branch:

```
{version}-test-{short-slug}
```

Example: `1.21.10-test-first-profession-trade-sets`

### GameTest infrastructure (if missing)

Add to `build.gradle`:

```gradle
fabricApi {
    configureTests {
        createSourceSet = true
        modId = "{mod_id}_test"
        enableGameTests = true
        enableClientGameTests = false
        eula = true
    }
}

processGametestResources {
    inputs.property "version", project.version
    filesMatching("fabric.mod.json") {
        expand "version": inputs.properties.version
    }
}
```

Create `src/gametest/resources/fabric.mod.json` with `fabric-gametest` entrypoint listing test classes. Depends on the main mod ID.

See [reference.md](reference.md) for file templates and API notes.

### Write the test

- One test class per Notion task (unless task explicitly covers multiple scenarios).
- Class name reflects behavior: `{Behavior}GameTest.java`
- Method name reflects AC: camelCase, descriptive
- Reuse mod utilities (`LockedTradesStorage`, accessors, config helpers) — don't reimplement mod logic in the test
- Use `@GameTest(maxTicks = …)` with enough ticks for async generation
- Use `context.succeedWhen()` when behavior completes over ticks
- Assert **outcomes** from AC, not internal flags unless AC requires them

## Phase 5: Verify

Run (with `JAVA_HOME` set if needed):

```bash
./gradlew runGameTest
# or full build (runs gametests):
./gradlew build
```

Confirm:
- [ ] GameTest compiles
- [ ] GameTest passes (`All N required tests passed`)
- [ ] Each numbered AC item is explicitly checked in code or verification notes
- [ ] Test fails if AC were violated (sanity-check — would removing an assertion break the guarantee?)

If the test fails, fix before opening a PR. Do not mark Notion done on a failing test.

## Phase 6: Pull request

Follow the repo's version branch policy. Target the **version branch** (e.g. `1.21.10`).

```bash
git push -u origin HEAD
gh pr create --base {version} --title "test: {short description}" --body "$(cat <<'EOF'
## Summary
- Adds GameTest for: {Notion task name}
- Notion: {task URL}

## Acceptance criteria verified
- [ ] AC 1: ...
- [ ] AC 2: ...

## Test plan
- [x] `./gradlew runGameTest` passes locally

EOF
)"
```

Return the PR URL to the user.

## Phase 7: Update Notion

After PR is created and tests pass:

1. Fetch the Tasks database schema to confirm **Status** options.
2. Set Status to **In Review** if that option exists.
3. If **In Review** is not in the schema, set **In Progress** and append to the task page:

```markdown
## Implementation note
GameTest PR ready for review: {PR URL}
```

Use `notion-update-page` with `command: update_properties` and property `"Status"`.

Optionally set Status to **In Progress** when starting Phase 4.

## Checklist (copy and track)

```
- [ ] Phase 1: Fetched task + parent mod + README
- [ ] Phase 2: AC and test plan written
- [ ] Phase 3: Review presented; user approved (or issues resolved)
- [ ] Phase 4: Branch created; test implemented
- [ ] Phase 5: runGameTest / build passes; AC verified
- [ ] Phase 6: PR opened against version branch
- [ ] Phase 7: Notion status updated
```

## Additional resources

- GameTest setup, templates, and 1.21 API notes: [reference.md](reference.md)
- Worked example (locked_villager_trades): [examples.md](examples.md)
