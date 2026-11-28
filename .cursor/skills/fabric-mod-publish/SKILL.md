---
name: fabric-mod-publish
description: >-
  Publishes a spicato Fabric mod: Lane A stands up Modrinth + MODRINTH_ID for
  newly created mods; Lane B ships a release after UAT (classify bump, changelog,
  GitHub Release, verify Modrinth upload). Use when wiring first-time publish
  infra, the user confirms UAT passed, asks to publish or ship a mod, cut a
  release, or upload to Modrinth. Requires a completed version port or feature
  branch for releases — use fabric-mod-version-update for MC ports through UAT
  first.
---

# Fabric Mod Publish

Two **lanes**. Pick the right one before doing anything else.

| Lane | When | Outcome |
|------|------|---------|
| **A — New mod infrastructure** | Mod has `publish.yml` but no Modrinth project or `MODRINTH_ID` yet | Modrinth project created; `MODRINTH_ID` set on the GitHub repo |
| **B — Release** | `MODRINTH_ID` configured; UAT passed (or explicit skip) | GitHub Release → CI uploads version to Modrinth |

**Lane A must finish before the first Lane B release** for that mod. Lane B is unchanged from the original publish flow below.

Handoff from [fabric-mod-setup](../fabric-mod-setup/SKILL.md): after setup gates pass, run **Lane A** here instead of leaving Modrinth as a manual follow-up.

---

## Step 0 — Gather distribution context (Notion)

**Run before Lane A or Lane B.** Do not skip when the user linked a Notion task or when the release involves a rename, first publish, or breaking change.

1. **Fetch** the [Modrinth Distribution Guide](https://www.notion.com/p/3c116e8d4da381238411f1d4b71a1a67) in Notion.
2. **Search Notion** for distribution guidance tied to this publish:
   - `{mod_id}` in Mod Catalog — Value Statement, Required UAT, sub-pages
   - `{mod_id}` + `Modrinth` / `publish` / `release` — active epics or tasks
   - If the user linked a task URL, **fetch that page** and read any **Distribution notes** section
   - Version-port Tasks from [fabric-mod-version-update](../fabric-mod-version-update/notion-tasks.md): **Tags** `Mechanical update` (MC-only, typically no `mod_version` bump) vs `Content consideration` (check body Incorporation — Include now may be a feature/AC bump)
3. **Apply** gathered guidance to:
   - Modrinth metadata (Lane A): slug, title, description, body, categories
   - Changelog copy (Lane B): player-facing bullets, migration steps, breaking-change callouts
   - Semver classification: major / minor / subminor / none
   - Post-publish catalog updates called out on the task

When a task page documents a mod rename, slug change, or breaking migration, follow its **Distribution notes** before creating or updating the Modrinth project. If task guidance conflicts with repo README defaults, prefer the task page unless the user says otherwise.

---

## Lane A — New mod infrastructure

Stand up Modrinth publish wiring for a mod created via `fabric-mod-setup` (or equivalent). This lane does **not** cut a release or upload a JAR — CI still handles the first version upload on Lane B.

> **WIP note:** Modrinth has no official CLI for *creating* projects. Use the REST API with `curl` (see [reference.md](reference.md)). Community CLIs (`modrinth-manager`, etc.) manage mod *installs*, not project creation. If the API rejects a payload, inspect the error, adjust fields, and retry — do not guess silently.

### Prerequisites

- [ ] `publish.yml`, `releases/TEMPLATE.md`, and GitHub repo exist (from setup or copied manually)
- [ ] `./gradlew build` passes on the version branch
- [ ] `MODRINTH_AGENT_TOKEN` is available — **do not read** `minecraft-mods/local.env`; trust the variable is set there and source it at runtime:

```bash
set -a && source /path/to/minecraft-mods/local.env && set +a
# Uses $MODRINTH_AGENT_TOKEN — local agent token with read/write (no delete)
```

- [ ] GitHub org secret `MODRINTH_TOKEN` already exists for CI (org-level; Lane A does not set this)

### Step A1 — Check whether infra is already wired

From the mod repo (or with `-R spicato-minecraft/<mod_id>`):

```bash
gh variable get MODRINTH_ID --repo spicato-minecraft/<mod_id> 2>/dev/null || echo "not set"
```

If `MODRINTH_ID` is set, confirm the Modrinth project resolves:

```bash
curl -sf "https://api.modrinth.com/v2/project/$(gh variable get MODRINTH_ID -R spicato-minecraft/<mod_id>)" \
  -H "Authorization: Bearer $MODRINTH_AGENT_TOKEN" | jq -r '.slug // empty'
```

Skip Lane A when both checks pass. Proceed to Lane B.

### Step A2 — Gather project metadata

Complete **Step 0** first. Merge any **Distribution notes** from Notion with repo sources below (task-specific guidance wins for slug/title/description when documented).

Read from the mod repo (prefer human-facing copy over raw IDs):

| Field | Primary source | Fallback |
|-------|----------------|----------|
| `slug` | `fabric.mod.json` → `id` | directory name |
| `title` | README H1 or humanized `id` | `fabric.mod.json` → `name` |
| `description` | README overview (1–2 sentences) | `fabric.mod.json` → `description` |
| `body` | README overview section (markdown) | `description` |
| `license_id` | `fabric.mod.json` → `license` | ask user |
| `source_url` | `https://github.com/spicato-minecraft/<mod_id>` | — |
| `categories` | `["fabric"]` plus gameplay tags if obvious | `["fabric"]` |
| `client_side` / `server_side` | `fabric.mod.json` → `environment` (`*` → both `required`) | both `required` |

Do **not** upload an initial version in Lane A. The first JAR upload happens via `publish.yml` on Lane B.

### Step A3 — Create Modrinth project (API)

Create as a **draft** so metadata can be refined before the first public version. Full `curl` template: [reference.md](reference.md#create-modrinth-project-lane-a).

On success, capture `slug` (preferred for `MODRINTH_ID`) or `id` from the JSON response.

If the slug is taken (`slug_in_use`), ask the user for an alternate slug before retrying.

### Step A4 — Set `MODRINTH_ID` on GitHub

```bash
gh variable set MODRINTH_ID \
  --body "<slug-or-id-from-step-A3>" \
  --repo spicato-minecraft/<mod_id>
```

Use the Modrinth **slug** when possible (matches existing wired mods). Either slug or project ID works with `mc-publish`.

### Step A5 — Verify infrastructure

```bash
gh variable get MODRINTH_ID -R spicato-minecraft/<mod_id>
curl -sf "https://api.modrinth.com/v2/project/<slug>" \
  -H "Authorization: Bearer $MODRINTH_AGENT_TOKEN" | jq '{slug, title, status}'
```

Return:

- Modrinth project URL: `https://modrinth.com/mod/<slug>`
- GitHub repo variable confirmation
- Reminder: first version upload requires **Lane B** (GitHub Release after UAT)

### Lane A checklist

```
- [ ] MODRINTH_ID was not already set (or existing project verified)
- [ ] Metadata gathered from fabric.mod.json + README
- [ ] Modrinth draft project created via API
- [ ] MODRINTH_ID set on spicato-minecraft/<mod_id>
- [ ] Project resolves via API
```

---

## Lane B — Release

Ship a mod release **after** manual UAT (or explicit skip). Do **not** classify versions or publish during an in-progress MC port — finish [fabric-mod-version-update](../fabric-mod-version-update/SKILL.md) first.

### Lane B prerequisites

- [ ] Lane A complete (or `MODRINTH_ID` already set and project exists)
- [ ] UAT confirmed (`UAT passed`, per-item pass, or explicit `skip UAT`) — from version-update skill or user
- [ ] `./gradlew test` / `runGameTest` / `build` pass on the release commit
- [ ] On the correct **version branch** (`{minecraft_version}` in `gradle.properties`)
- [ ] `gradle.properties` `minecraft_version` matches branch name

## Tag format

```
{minecraft_version}-{mod_version}
```

Example: `26.1-1.0.0` — read both parts from `gradle.properties`.

| Field | Source | Meaning |
|-------|--------|---------|
| `minecraft_version` | `gradle.properties` | Target Minecraft release for this version branch |
| `mod_version` | `gradle.properties` | Mod semver `MAJOR.MINOR.SUBMINOR` (see below) |

Release tag, changelog path, and Modrinth upload all use `{minecraft_version}-{mod_version}`.

## Mod semver (`mod_version`)

Three-part semver: `MAJOR.MINOR.SUBMINOR` (e.g. `1.0.0`).

| Segment | Bump when | Examples |
|---------|-----------|----------|
| **MAJOR** (`1`.x.x) | Functionality changes, user experience changes, new AC added to the mod | New feature, new Required Manual Test in Mod Catalog, breaking player-visible behavior |
| **MINOR** (x.`1`.x) | Functionality tweaks, minor UX changes, **no new AC**, but values may differ from other minor versions | Balance/config default changes, UI layout tweak, profession cap tweak |
| **SUBMINOR** (x.x.`1`) | Bug fixes, code cleanup, **no functionality changes or AC additions of any kind** | Fix trade lock regression, mixin fix with identical behavior, CI/docs-only (no release unless shipping) |

### Minecraft-only version port (no mod behavior change)

A port to a new stable Minecraft release with **identical player-visible behavior** and **no new AC**:

- **Do not** bump major, minor, or sub-minor solely because the MC version changed.
- **Do not** auto-increment patch on every port (e.g. `1.0.4` → `1.0.5` is wrong if nothing mod-side changed).
- Keep `mod_version` at the **current logical release** for that feature generation (e.g. still `1.0.4` when porting `1.0.4` behavior to 26.1).
- Changelog delta: `- Minecraft 26.1 support` (or target version) only.
- Tag example: `26.1-1.0.4` — **not** `26.1-1.0.5`.

First public release on a new MC branch with no prior Modrinth listing for that MC: use the mod's current semver; do not invent a patch bump.

### Classify before bumping

Complete **Step 0** first. Task **Distribution notes** may pre-classify semver (e.g. breaking rename → major).

1. List **player-visible** changes since the last **released** tag on this version branch (or last Modrinth version for this MC line).
2. Check Mod Catalog for new Required Manual Tests → implies **major** if shipping new AC-covered behavior.
3. If only fixes with unchanged behavior → **subminor**.
4. If tweaks/config/UX without new AC → **minor**.
5. If new features or new AC → **major** (reset minor and subminor to `0`).

When uncertain, **ask the user** before bumping major or minor.

### Step B1 — Classify and bump `mod_version`

Edit `gradle.properties` only when classification requires a bump. MC-only port → **no bump**.

### Step B2 — Changelog

Create `releases/{minecraft_version}-{mod_version}.md` — **delta only**, player-facing bullets.

See `minecraft-mods/docs/README.md` and each mod's `releases/TEMPLATE.md`.

MC-only port template:

```markdown
- Minecraft {target} support
```

### Step B3 — Commit and push

```bash
git add gradle.properties releases/
git commit -m "chore: release {minecraft_version}-{mod_version}"
git push origin {minecraft_version}
```

### Step B4 — GitHub Release

```bash
gh release create {minecraft_version}-{mod_version} \
  --target {minecraft_version} \
  --title "{minecraft_version}-{mod_version}" \
  --notes-file releases/{minecraft_version}-{mod_version}.md
```

Release must target the version branch tip that includes the changelog and any CI fixes.

### Step B5 — Verify publish

```bash
gh run list --workflow=publish.yml --limit 1
gh run watch <run-id> --exit-status
```

CI must use Java version from `build.gradle` (`release = N`). If publish fails, fix and recreate release on the fixed commit (see [reference.md](reference.md)).

Return release URL and Modrinth confirmation.

## Handoff from version-update

When [fabric-mod-version-update](../fabric-mod-version-update/SKILL.md) completes Gate 2 (UAT confirmed), invoke **Lane B** of this skill — do not run `gh release create` from the port skill. If `MODRINTH_ID` is missing, run **Lane A** first.

## Checklists

### Lane A

```
- [ ] Step 0: Modrinth Distribution Guide + task Distribution notes read
- [ ] MODRINTH_ID unset or verified
- [ ] Modrinth draft project created
- [ ] MODRINTH_ID set on GitHub repo
- [ ] Project resolves via Modrinth API
```

### Lane B

```
- [ ] Step 0: Modrinth Distribution Guide + task Distribution notes read
- [ ] Lane A complete (MODRINTH_ID + project exist)
- [ ] Change classified (major / minor / subminor / none for MC port)
- [ ] mod_version bumped only if classification requires it
- [ ] releases/{tag}.md written
- [ ] Pushed to version branch
- [ ] GitHub Release created with matching tag
- [ ] publish workflow passed
```

## Additional resources

- CI and Modrinth wiring: [reference.md](reference.md)
- Worked examples: [examples.md](examples.md)
