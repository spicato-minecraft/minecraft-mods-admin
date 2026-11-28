# Fabric Mod Publish — Reference

## Notion distribution context (Step 0)

Before Lane A or Lane B, gather task-specific publish guidance from Notion.

### Canonical doc

[Modrinth Distribution Guide](https://www.notion.com/p/3c116e8d4da381238411f1d4b71a1a67) (child of Minecraft Mods). It covers metadata fields, semver, changelog rules, mod-rename checklists, and the **Distribution notes** template for task pages.

### Search queries

Run via Notion MCP `notion-search`:

```
{mod_id}
{mod_id} Modrinth publish
{mod_id} Mod Catalog
```

If the user linked a task, `notion-fetch` that URL and read **Distribution notes**.

### What to extract

| Source | Use for |
|--------|---------|
| Mod Catalog entry | Value statement, Required UAT, GitHub repo URL |
| Task **Distribution notes** | Slug override, semver pre-classification, migration changelog bullets, catalog post-publish steps |
| Modrinth Distribution Guide | Default metadata mapping, rename checklist, post-publish verification |

Task-specific **Distribution notes** override README defaults for slug, title, description, and changelog extras when the release is documented there (e.g. `cheaper_tnt` → `useful_tnt` rename).

## Tokens and secrets

| Name | Where | Used by |
|------|-------|---------|
| `MODRINTH_AGENT_TOKEN` | `minecraft-mods/local.env` | **Lane A** — local agent creates Modrinth project via API. Do not read the file; `source` it at runtime. |
| `MODRINTH_TOKEN` | GitHub org secret | **Lane B** — CI `publish.yml` uploads versions via `mc-publish` |
| `MODRINTH_ID` | Per-repo GitHub variable | **Lane B** — `mc-publish` target project (slug or ID) |

Agent token has read/write but **no delete** — prefer draft projects and verify metadata before Lane B.

## Create Modrinth project (Lane A)

Modrinth has no official CLI for project creation. Use `POST https://api.modrinth.com/v2/project` with multipart form field `data` (JSON).

```bash
set -a && source /path/to/minecraft-mods/local.env && set +a

MOD_ID="locked_villager_trades"
SLUG="$MOD_ID"   # must match ^[\w!@$()`.+,"\-']{3,64}$
TITLE="Locked Villager Trades"
SUMMARY="Locks villager trades to the first trade that appears for each profession."
BODY="## Locked Villager Trades\n\nLocks villager trades to the first trade that appears for each profession."
LICENSE="CC0-1.0"
SOURCE_URL="https://github.com/spicato-minecraft/${MOD_ID}"
ICON_PATH="src/main/resources/assets/${MOD_ID}/icon.png"   # optional

DATA=$(jq -n \
  --arg slug "$SLUG" \
  --arg title "$TITLE" \
  --arg description "$SUMMARY" \
  --arg body "$BODY" \
  --arg license_id "$LICENSE" \
  --arg source_url "$SOURCE_URL" \
  '{
    slug: $slug,
    title: $title,
    description: $description,
    body: $body,
    project_type: "mod",
    categories: ["fabric"],
    license_id: $license_id,
    client_side: "required",
    server_side: "required",
    source_url: $source_url,
    is_draft: true
  }')

# Without icon:
curl -sf -X POST "https://api.modrinth.com/v2/project" \
  -H "Authorization: Bearer $MODRINTH_AGENT_TOKEN" \
  -F "data=${DATA}" \
  | tee /tmp/modrinth-create.json | jq '{id, slug, title, status}'

# With icon (PNG/JPEG, ≤256KB):
# curl -sf -X POST "https://api.modrinth.com/v2/project" \
#   -H "Authorization: Bearer $MODRINTH_AGENT_TOKEN" \
#   -F "data=${DATA}" \
#   -F "icon=@${ICON_PATH}" \
#   | jq '{id, slug, title, status}'
```

Then set the repo variable:

```bash
CREATED_SLUG=$(jq -r .slug /tmp/modrinth-create.json)
gh variable set MODRINTH_ID --body "$CREATED_SLUG" --repo "spicato-minecraft/${MOD_ID}"
```

### Lane A troubleshooting

| Error | Likely cause | Action |
|-------|--------------|--------|
| `401 unauthorized` | Token missing/wrong scope | Re-source `local.env`; confirm `MODRINTH_AGENT_TOKEN` has project-create permission |
| `slug_in_use` | Slug taken on Modrinth | Ask user for alternate slug; retry with new slug |
| `invalid_input` | Bad field (license, slug regex, body) | Read `description` in JSON error; fix payload |
| Project exists but no `MODRINTH_ID` | Manual Modrinth create | Skip API create; set variable to existing slug/ID |

### Verify project

```bash
curl -sf "https://api.modrinth.com/v2/project/${SLUG}" \
  -H "Authorization: Bearer $MODRINTH_AGENT_TOKEN" \
  | jq '{id, slug, title, status, url: ("https://modrinth.com/mod/" + .slug)}'
```

Draft projects accept version uploads from CI the same as public projects; visibility/moderation is separate from Lane B upload.

## CI Java version

Minecraft 26.1+ requires Java 25. Workflows should resolve JDK from `build.gradle`:

```bash
JAVA=$(sed -n 's/.*release = \([0-9]*\).*/\1/p' build.gradle | head -1)
```

Use `java-version: ${{ env.JAVA_VERSION }}` in `actions/setup-java`.

## Publish workflow contract

From `minecraft-mods/docs/README.md`:

1. Tag must equal `{minecraft_version}-{mod_version}` from `gradle.properties`
2. Changelog must exist at `releases/{tag}.md`
3. `./gradlew build` runs on release publish event
4. JAR uploaded to Modrinth via `mc-publish`

## Failed publish recovery

If release tag points at an old commit (missing CI fix):

```bash
gh release delete {tag} --yes
git push origin :refs/tags/{tag}
gh release create {tag} --target {minecraft_version} --notes-file releases/{tag}.md
```

Only with user approval when rewriting an existing release.

## Modrinth secrets (Lane B / CI)

- `MODRINTH_TOKEN` — org secret (CI uploads)
- `MODRINTH_ID` — per-repo variable (set in Lane A)
