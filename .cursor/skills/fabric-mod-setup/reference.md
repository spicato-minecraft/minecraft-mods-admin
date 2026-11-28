# Fabric Mod Setup Reference

Templates and IDs for new mod scaffolding. Mod Catalog details: [../fabric-mod-version-update/notion-catalog.md](../fabric-mod-version-update/notion-catalog.md).

## Notion databases

| Database | URL | Data source |
|----------|-----|-------------|
| **Mod Catalog** | `https://app.notion.com/p/2b79078269554cb58161bf8e85a654e8` | `collection://64cf7123-6cc6-42e1-9ceb-44ca0690260f` |
| **Tasks** | `https://app.notion.com/p/3b716e8d4da380adbd93cf0a73b39d5c` | `collection://3b716e8d-4da3-8061-888f-000b1f837697` |
| **Parent page** | [Minecraft Mods](https://app.notion.com/p/3b716e8d4da380c89d3df339bbb6fb2a) | — |

### Add new Mod ID to Tasks `Mod` select

When the mod ID is new, extend the Tasks schema before creating pages:

```json
{
  "data_source_id": "3b716e8d-4da3-8061-888f-000b1f837697",
  "statements": "ALTER COLUMN \"Mod\" SET SELECT('cheaper_tnt':brown, 'gear_maintinence_and_modification':purple, 'locked_villager_trades':blue, 'structure_loot_rebalance':green, 'villager_self_defense':orange, '<new_mod_id>':default)"
}
```

Repeat for Mod Catalog `Mod ID` select on `64cf7123-6cc6-42e1-9ceb-44ca0690260f`. Fetch schema first to preserve existing options.

### Mod Catalog — create mod row

```json
{
  "parent": {"data_source_id": "64cf7123-6cc6-42e1-9ceb-44ca0690260f"},
  "pages": [{
    "properties": {
      "Name": "<mod_id>",
      "Mod ID": "<mod_id>",
      "Type": "Mod",
      "Repo Path": "file://<absolute_local_path>",
      "GitHub Repo": "https://github.com/spicato-minecraft/<mod_id>",
      "Version Update Risk": "Low"
    },
    "content": "## Value Statement\n...\n## Core Functionality\n- ...\n## Automated Test Coverage\n- **Unit tests:** ...\n- **GameTest:** ..."
  }]
}
```

### Mod Catalog — create Manual Test sub-item

Set **Parent item** to the mod row URL. Mark **Required** for version-port UAT.

### Tasks — create Mod page + setup tasks

Under epic `Epic: Automated Testing Infrastructure` (or a mod-specific epic):

**Mod page** (`Type = Mod`):
- Name: `Mod: <mod_id>`
- Mod, Repo Path, GitHub Repo
- Parent item → epic URL
- Content: value statement, test strategy (link to catalog)

**Sub-tasks** (`Type = Task`, Parent item → mod page):
- `Setup: GameTest — <behavior>` (Status: Not Started)
- `Setup: Modrinth project + MODRINTH_ID` (Status: Not Started) — if publishing
- Additional feature/test tasks as needed

---

## Testing infrastructure (`build.gradle`)

Add after `loom { ... }`:

```gradle
fabricApi {
    configureTests {
        createSourceSet = true
        modId = "<mod_id>_test"
        enableGameTests = true
        enableClientGameTests = false
        eula = true
    }
}

dependencies {
    // ... existing deps ...
    testImplementation "net.fabricmc:fabric-loader-junit:${project.loader_version}"
}

test {
    useJUnitPlatform()
}

processGametestResources {
    inputs.property "version", project.version
    filesMatching("fabric.mod.json") {
        expand "version": inputs.properties.version
    }
}
```

---

## GameTest scaffold

`src/gametest/resources/fabric.mod.json`:

```json
{
  "schemaVersion": 1,
  "id": "<mod_id>_test",
  "version": "${version}",
  "name": "<Display Name> Game Tests",
  "environment": "*",
  "entrypoints": {
    "fabric-gametest": [
      "<package>.gametest.ModLoadsGameTest"
    ]
  },
  "depends": {
    "<mod_id>": "*",
    "fabric-api": "*",
    "minecraft": "~<minecraft_version>"
  }
}
```

`src/gametest/java/<package>/gametest/ModLoadsGameTest.java`:

```java
package <package>.gametest;

import net.fabricmc.fabric.api.gametest.v1.GameTest;
import net.minecraft.gametest.framework.GameTestHelper;

public class ModLoadsGameTest {

    @GameTest(maxTicks = 100)
    public void modLoadsInGameTestWorld(GameTestHelper context) {
        context.succeed();
    }
}
```

Replace with real behavior tests via [minecraft-mod-gametest](../minecraft-mod-gametest/SKILL.md) tasks.

---

## Unit test scaffold

`src/test/java/<package>/MinecraftTestBootstrap.java` — copy from `locked_villager_trades` (bootstraps registries).

`src/test/java/<package>/ModLoadsUnitTest.java`:

```java
package <package>;

import org.junit.jupiter.api.BeforeAll;
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.assertNotNull;

class ModLoadsUnitTest {

    @BeforeAll
    static void bootstrapMinecraft() {
        MinecraftTestBootstrap.init();
    }

    @Test
    void modMainClassLoads() {
        assertNotNull(<MainClass>.MOD_ID);
    }
}
```

Use `<ModId>.MOD_ID` or equivalent constant from the generated main class.

---

## CI workflows

Copy from `locked_villager_trades` (flat layout):
- `.github/workflows/build.yml` — Java 21, `./gradlew build` on push/PR
- `.github/workflows/publish.yml` — Modrinth on `release: published`

**Nested layout** (repo root ≠ Gradle root, like `cheaper_tnt`): set `working-directory` in workflow steps and adjust artifact/changelog paths per `minecraft-mods/docs/README.md`.

---

## Release artifacts

```
releases/
  TEMPLATE.md
```

Do **not** create a release changelog until shipping. `TEMPLATE.md` is required before first release.

Tag format: `{minecraft_version}-{mod_version}` from `gradle.properties`.

---

## GitHub repo

```bash
cd <repo_root>
git init
git checkout -b <minecraft_version>    # e.g. 1.21.11 — version branch is default
git add .
git commit -m "chore: initial Fabric mod scaffold"
gh repo create spicato-minecraft/<mod_id> --private --source=. --remote=origin --push
gh repo edit --default-branch <minecraft_version>
```

Set repo variable `MODRINTH_ID` after creating the Modrinth project (maintainer step — track in Tasks).

Org secret `MODRINTH_TOKEN` is org-level; no per-repo setup.

---

## README sections (required)

1. **Overview** — player-facing description + MC/Fabric version
2. **Branch policy** — version branch named after `minecraft_version`; no `main`
3. **Build & test** — `./gradlew build`, `./gradlew test`, `./gradlew runGameTest`
4. **Releases and Modrinth** — tag format, changelog location, explicit-release policy (link or summarize `minecraft-mods/docs/README.md`)
5. **Architecture / extension** — brief; expand as mod grows
6. **Test strategy** — unit vs GameTest split; pointer to Notion Tasks for backlog

---

## gradle.properties defaults (spicato mods)

Use latest stable MC version supported by Fabric CLI or user request. Look up deps from [../fabric-mod-version-update/reference.md](../fabric-mod-version-update/reference.md) → Version lookup.

```properties
minecraft_version=<target>
fabric_api_version=<from lookup>
loader_version=<from lookup>
loom_version=<stable preferred>
mod_version=1.0.0
```

Java 21 in `build.gradle` (`release = 21`).

---

## Verify gate

```bash
./gradlew test
./gradlew runGameTest    # if gametest enabled
./gradlew build          # full CI gate
```

All must pass before declaring setup complete.
