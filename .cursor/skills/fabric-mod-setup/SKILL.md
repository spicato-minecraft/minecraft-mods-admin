---
name: fabric-mod-setup
description: >-
  Sets up a new Minecraft Fabric mod from scratch: Fabric CLI scaffold, automated
  test infrastructure (unit + GameTest), CI/publish workflows, GitHub repo,
  Notion Mod Catalog entry, and Tasks tracking. Enforces release gates (tests,
  publish artifacts, catalog documentation) before a mod can ship. Use when
  creating a new Fabric mod, initializing mod development, or onboarding a mod
  into the spicato minecraft-mods workspace.
---

# Fabric Mod Environment Setup

End-to-end workflow for **new mods**: scaffold → test infra → CI/publish → GitHub → Notion catalog + Tasks → README → verify.

Complements [fabric-mod-version-update](../fabric-mod-version-update/SKILL.md) (version ports) and [minecraft-mod-gametest](../minecraft-mod-gametest/SKILL.md) (adding behavior tests from Tasks).

## First-release gates (must exist before shipping)

Setup must deliver everything needed for these gates. **Do not create a GitHub Release or Modrinth version until all are satisfied** (first release may happen later via version-update skill or manual `gh release create`).

| Gate | Deliverable | Verified by |
|------|-------------|-------------|
| **1 — Automated tests** | Unit + GameTest infra; `./gradlew build` passes | Local + `build.yml` |
| **2 — Publish artifacts** | `publish.yml`, `releases/TEMPLATE.md`, branch policy | Files in repo |
| **3 — Notion documentation** | Mod Catalog row + Required Manual Test sub-items | Notion MCP |
| **4 — Work tracking** | Tasks Mod page + sub-tasks for test/publish follow-ups | Notion MCP |
| **5 — Remote repo** | GitHub repo under `spicato-minecraft`, version branch default | `gh repo view` |

Gate 3 is also the **UAT source** for future version ports ([notion-catalog.md](../fabric-mod-version-update/notion-catalog.md)).

## Prerequisites

**Deno** (for Fabric CLI). Check with `deno --version`:

```bash
brew install deno   # macOS
# or: curl -fsSL https://deno.land/install.sh | sh
```

**Fabric CLI** (one-time):

```bash
deno install -A -g -n fabric https://fabricmc.net/cli
```

**Java 21** for Gradle builds.

## Inputs

| Input | Source | Required |
|-------|--------|----------|
| Mod ID / namespace | User or directory name | Yes |
| Minecraft version | User (default: latest stable in workspace, e.g. `1.21.11`) | Yes |
| Value statement + core features | User | Yes (for Notion + README) |
| Local repo path | User or `minecraft-mods/<mod_id>` | Yes |
| Version update risk | Infer from complexity (default: Low) | No |
| Publish to Modrinth | User (default: yes, wire pipeline) | No |

## Phase 1: Intake

1. Confirm mod ID (lowercase snake_case, matches package/mod ID).
2. Confirm target `minecraft_version` is a **stable** release (same rules as version-update skill).
3. Look up `fabric_api_version`, `loader_version`, `loom_version` — [reference.md](reference.md) + [version-update reference](../fabric-mod-version-update/reference.md).
4. Check Mod Catalog and Tasks for existing entry — **do not duplicate** if mod already registered.
5. Record value statement and feature list for Notion/README.

## Phase 2: Setup plan (present before editing)

```markdown
## New mod setup — [mod_id]

**Minecraft version:** [target]
**Local path:** [path]
**GitHub:** spicato-minecraft/[mod_id]

**Will create:**
- [ ] Fabric project (`fabric init`)
- [ ] Unit test scaffold + GameTest scaffold (smoke tests)
- [ ] `build.yml` + `publish.yml` + `releases/TEMPLATE.md`
- [ ] Version branch `[target]` as default
- [ ] GitHub repo
- [ ] Mod Catalog row + Manual Test sub-items
- [ ] Tasks Mod page + setup sub-tasks
- [ ] README (build, test, branch policy, releases)

**Manual UAT sub-items (initial):** [list from user or inferred from features]

**Proceed?** (Skip if user said "execute" or "just set it up.")
```

## Phase 3: Generate Fabric project

```bash
cd <parent_directory>
fabric init <mod_id> -y
cd <mod_id>
```

Edit `gradle.properties` with looked-up versions. Set Java 21 in `build.gradle`. Use Mojang mappings (`loom.officialMojangMappings()` — default in current Fabric templates).

If workspace layout nests Gradle project (like `cheaper_tnt`), document nested path in Repo Path and adjust CI paths — prefer **flat layout** for new mods unless user requests otherwise.

## Phase 4: Automated testing infrastructure

**Always set up both layers** (even if only smoke tests initially):

1. **GameTest** — `fabricApi { configureTests { ... } }`, gametest `fabric.mod.json`, `ModLoadsGameTest` smoke test. See [reference.md](reference.md).
2. **Unit tests** — `fabric-loader-junit`, `MinecraftTestBootstrap`, `ModLoadsUnitTest` smoke test.
3. Run `./gradlew test`, `./gradlew runGameTest`, `./gradlew build` — fix until green.

Future behavior tests are added via **Tasks** + [minecraft-mod-gametest](../minecraft-mod-gametest/SKILL.md), not ad hoc during setup.

## Phase 5: CI and publish artifacts

Copy and adapt from `locked_villager_trades`:
- `.github/workflows/build.yml`
- `.github/workflows/publish.yml`
- `releases/TEMPLATE.md`

README must document explicit-release policy (merge ≠ publish). See `minecraft-mods/docs/README.md`.

**Maintainer follow-up** (create Tasks sub-item, do not block setup completion):
- Create Modrinth project
- Set GitHub repo variable `MODRINTH_ID`

## Phase 6: Git and GitHub

```bash
git init
git checkout -b <minecraft_version>
git add .
git commit -m "chore: initial Fabric mod scaffold with test and CI infrastructure"
gh repo create spicato-minecraft/<mod_id> --private --source=. --remote=origin --push
gh repo edit spicato-minecraft/<mod_id> --default-branch <minecraft_version>
```

## Phase 7: Notion Mod Catalog

1. Add `<mod_id>` to **Mod ID** select if new ([reference.md](reference.md)).
2. Create **Mod** row: Value Statement, Core Functionality, Automated Test Coverage, Repo Path, GitHub Repo, Version Update Risk.
3. Create **Manual Test** sub-items (`Type = Manual Test`, **Parent item** → mod row, **Required** checked) for behaviors that need in-game UAT on version ports — at least one per mod, more for UI/client-heavy mods.

Catalog is the PR gate for version ports; seed it during setup, not at first release.

## Phase 8: Notion Tasks

1. Add `<mod_id>` to Tasks **Mod** select if new.
2. Create **Mod** page (`Type = Mod`) under the testing/version epic — link Repo Path, parent epic.
3. Create **sub-tasks** (`Type = Task`, Parent item → mod page):

| Task | Purpose |
|------|---------|
| `Setup: expand GameTest coverage` | Backlog pointer — tests added via gametest skill |
| `Setup: Modrinth project + MODRINTH_ID` | If publishing |
| `[feature/test tasks]` | From user scope |

Set Status `In Progress` on mod page during setup; `Done` when setup checklist complete (or `In Review` if team uses it).

All ongoing mod work (features, tests, version ports) **must be tracked in Tasks** — do not rely on chat-only tracking. Version ports are created and tagged by [fabric-mod-version-update](../fabric-mod-version-update/notion-tasks.md) (`Version port` + Mechanical update or Content consideration).

## Phase 9: README

**Always** create/update `README.md`. Required sections — [reference.md](reference.md):

- Overview + compatibility
- Branch policy (version branch, not `main`)
- Build & test commands
- Releases and Modrinth (tag format, `releases/`, explicit release)
- Test strategy (unit vs GameTest)
- Architecture notes (expand as needed)

## Phase 10: Verify and handoff

Run full gate locally:

```bash
./gradlew test && ./gradlew runGameTest && ./gradlew build
```

Present completion summary:

```markdown
## Setup complete — [mod_id]

**Repo:** [GitHub URL]
**Branch:** `[minecraft_version]`
**Mod Catalog:** [Notion URL]
**Tasks:** [Mod page URL]

### First-release gates status
- [x] Gate 1: `./gradlew build` passes; CI wired
- [x] Gate 2: publish.yml + releases/TEMPLATE.md
- [x] Gate 3: Mod Catalog + [N] Required Manual Test sub-items
- [x] Gate 4: Tasks Mod page + sub-tasks
- [x] Gate 5: GitHub repo pushed

### Before first Modrinth release
- [ ] Expand GameTests (Tasks backlog)
- [ ] Create Modrinth project + set MODRINTH_ID
- [ ] Run manual UAT from catalog on a playable build
- [ ] `gh release create {mc}-{mod}` with `releases/{tag}.md`
```

## What setup does NOT do

- Ship a Modrinth release (maintainer action after gates + UAT)
- Implement full GameTest coverage (tracked as Tasks; use gametest skill)
- Version-port to future MC releases (use fabric-mod-version-update)

## Checklist

```
- [ ] Phase 1: Inputs confirmed; no duplicate catalog entry
- [ ] Phase 2: Plan presented (or user said execute)
- [ ] Phase 3: fabric init + gradle.properties
- [ ] Phase 4: Unit + GameTest infra; build green
- [ ] Phase 5: build.yml, publish.yml, releases/TEMPLATE.md
- [ ] Phase 6: GitHub repo + version branch default
- [ ] Phase 7: Mod Catalog row + Manual Test sub-items
- [ ] Phase 8: Tasks Mod page + sub-tasks
- [ ] Phase 9: README complete
- [ ] Phase 10: Verify + handoff summary
```

## Additional resources

- Templates and Notion IDs: [reference.md](reference.md)
- Mod Catalog / UAT: [../fabric-mod-version-update/notion-catalog.md](../fabric-mod-version-update/notion-catalog.md)
- CI/CD conventions: `minecraft-mods/docs/README.md`
- Adding behavior tests: [../minecraft-mod-gametest/SKILL.md](../minecraft-mod-gametest/SKILL.md)

## Quick Reference

```bash
brew install deno
deno install -A -g -n fabric https://fabricmc.net/cli
cd /path/to/minecraft-mods
fabric init my_mod -y
# → Phase 4–10: test infra, CI, GitHub, Notion, README, ./gradlew build
```
