---
name: fabric-mod-gametest-coverage
description: >-
  Plans near-complete GameTest coverage for one Fabric mod. Assesses which
  server and client GameTests the mod needs, checks the git branch matches
  that mod's minecraft_version, then antagonizes and revises the plan until
  every GameTest-worthy behavior is covered. Use when the user asks to plan
  gametests, GameTest coverage, client gametests, or which tests a mod still
  needs. Planning only — do not implement tests in this skill.
---

# Fabric mod GameTest coverage

Plan the GameTest set for **one mod**. The deliverable is a plan that survives an antagonist pass. Do not write tests, edit Gradle, or commit.

Implementation of an accepted plan is a separate request. A single Notion-backed test uses [minecraft-mod-gametest](../minecraft-mod-gametest/SKILL.md).

## Order

1. Identify the mod repo.
2. **Branch gate** — stop if the checkout is wrong.
3. Inventory behaviors and existing tests.
4. Draft the GameTest set.
5. Antagonize the draft. Revise. Repeat until the plan is solid.
6. Present the surviving plan and wait.

## 1. Identify the mod

The workspace is a folder of separate git repos. Run git inside the mod directory, not the workspace root.

Read `gradle.properties` (`minecraft_version`), `README.md` (branch policy and what the mod promises), `fabric.mod.json`, and every `*.mixins.json`.

## 2. Branch gate

Appropriate checkout:

- Current branch **equals** `minecraft_version` (the version branch), or
- Current branch **starts with** `{minecraft_version}/` (feature work off that version).

`main` is not a version branch. Another version's branch is not appropriate. Detached HEAD is not appropriate.

If the user named a version, `minecraft_version` must equal it too.

On failure, stop. Say which branch is checked out, which branch is appropriate, and do not inventory or plan. A plan written from the wrong tree is not coverage for this mod.

Commands and the row format are in [reference.md](reference.md).

## 3. Inventory

Build one row per **behavior**. Sources, all of them:

- Player-facing promises in the README
- Each mixin (common and client): the outcome it exists to change, not the annotation
- Config flags that change play
- Public entrypoints that change play

Mark tests that already exist (`src/test`, `src/gametest`, client gametest source set) only when that test **fails if this behavior breaks**. A smoke test that boots registries does not cover a screen mixin.

Assign each behavior one prover. Use the cheapest prover that would actually go red:

| Behavior | Prover |
|----------|--------|
| Pure function (numbers, filters, layout math) | Unit test. Not a GameTest. |
| World or server outcome | Server GameTest (`@GameTest`) |
| Mixin target still exists | One **mixin-apply sweep** per environment (client sweep, and a server sweep when common mixins exist) |
| Injected code that runs only when a screen, render, or input path runs | Client GameTest that performs the player action and asserts the outcome |

A class-load sweep catches a renamed mixin target. It does not catch an injector that applies and then throws when the method runs. Opening the screen catches that throw. A crash-only client test does not lock a numeric rule; the unit test does. Both rows stay in the plan when both failures are possible.

Details and a calibration example: [reference.md](reference.md).

## 4. Draft

Each planned test names:

- The behavior row it locks
- Server GameTest, client GameTest, or mixin-apply sweep
- The player action (client) or world setup (server)
- The assertion that fails when the behavior breaks
- What it will not catch (so the antagonist can see the hole)

Do not schedule a GameTest for a pure function. Do not schedule a server GameTest for a client screen. Do not add a screenshot comparison when a number or screen field can be asserted.

When the plan needs a client GameTest, include the infra note from [reference.md](reference.md) (these mods ship with `enableClientGameTests = false`; `runClientGameTest` is not part of `build`).

## 5. Antagonist loop

Attack the draft in writing. Do not show this scratch work to the user. Answer each question with a behavior name or "none":

1. Which mixin target, if renamed, leaves every planned test green?
2. Which injected method, if it throws on first call, leaves every planned test green?
3. Which player-visible outcome has no assertion beyond "did not crash"?
4. Which planned GameTest is really a unit test?
5. Which planned server GameTest needs a client class?
6. Which existing test was counted as coverage but stays green when the behavior breaks?
7. Which README promise is missing from the inventory?

Any answer other than "none" is a hole. Revise the inventory and the draft, then attack again.

Stop when every answer is "none", or a remaining hole is an accepted gap. An accepted gap states the player-visible risk and why no GameTest can reach it. A gap the antagonist invented to avoid a hard test is not accepted — revise instead.

If the same hole is still open after two revisions and only the user can resolve it, stop the loop and present it as a blocker. Do not call that plan solid.

Cap the loop at five revisions. On the fifth, present whatever is solid and list unfinished holes as blockers.

## 6. Present

Use this template. Wait for the user. Do not implement.

```markdown
## GameTest plan — [mod id] ([minecraft_version])

**Branch:** [current branch] — appropriate for [minecraft_version]

**Coverage:** [N] behaviors. [covered by existing tests]. [new tests]. [accepted gaps].

### New tests
1. **[name]** — [server GameTest | client GameTest | mixin-apply sweep]
   - Does: [action]
   - Fails when: [specific break]
   - Assertion: [outcome]

### Already covered
- [behavior] — [existing test]

### Unit tests (not GameTests)
- [behavior] — [existing or planned unit test]

### Accepted gaps
- [behavior] — [risk, and why a GameTest cannot prove it]

### Infra
- [client GameTest source set / CI display / none]

### Antagonist revisions
- [what each pass added or cut, one line each]
```

Solid means the template has no silent holes: every inventory row appears under new tests, already covered, unit tests, or accepted gaps, and the last antagonist pass answered "none" except for those accepted gaps.
