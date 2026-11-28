# GameTest Reference

## Fabric Loom test mod layout

```
src/gametest/
├── java/{mod_package}/gametest/
│   └── {Behavior}GameTest.java
└── resources/
    └── fabric.mod.json
```

### gametest fabric.mod.json template

```json
{
  "schemaVersion": 1,
  "id": "{mod_id}_test",
  "version": "${version}",
  "name": "{Mod Name} Game Tests",
  "environment": "*",
  "entrypoints": {
    "fabric-gametest": [
      "{mod_package}.gametest.{Behavior}GameTest"
    ]
  },
  "depends": {
    "{mod_id}": "*",
    "fabric-api": "*",
    "minecraft": "~{minecraft_version}"
  }
}
```

## Test class skeleton (1.21.x)

```java
package {mod_package}.gametest;

import net.fabricmc.fabric.api.gametest.v1.GameTest;
import net.minecraft.gametest.framework.GameTestAssertException;
import net.minecraft.gametest.framework.GameTestHelper;
import net.minecraft.network.chat.Component;

public class ExampleGameTest {

    @GameTest(maxTicks = 600)
    public void exampleBehavior(GameTestHelper context) {
        // setup (blocks, entities, config)

        context.succeedWhen(() -> {
            // assertions — throw GameTestAssertException on failure
            if (!condition) {
                throw new GameTestAssertException(Component.literal("message"), 0);
            }
        });
    }
}
```

## API notes (Minecraft 1.21.10)

| Topic | Pattern |
|-------|---------|
| `@GameTest` | Fabric annotation: `maxTicks`, `structure` (default empty 8×8) |
| Villager profession keys | `VillagerProfession.LIBRARIAN` is a `ResourceKey`; resolve with `BuiltInRegistries.VILLAGER_PROFESSION.getValueOrThrow(...)` |
| Set profession on villager | `villager.getVillagerData().withProfession(villager.registryAccess(), VillagerProfession.LIBRARIAN)` |
| Trigger trades | Cast villager to mod's `@Invoker("updateTrades")` accessor mixin |
| Async completion | `context.succeedWhen(() -> { ... })` polls until no exception |
| Config in tests | Set mod config singleton before triggering behavior |

## Notion Tasks database

Data source: `collection://3b716e8d-4da3-8061-888f-000b1f837697`

| Property | Type | Notes |
|----------|------|-------|
| Name | title | Task name |
| Mod | select | Mod ID slug |
| Repo Path | url | `file:///...` local path |
| Parent item | relation | Mod parent page |
| Status | select | Not Started, In Progress, Done, Blocked (+ In Review if added) |
| Type | select | Task, Mod, Epic |
| Tags | multi-select | Version-port skill: `Version port`, `Mechanical update`, `Content consideration` |

Update status via `notion-update-page`:

```json
{
  "page_id": "{task-page-id}",
  "command": "update_properties",
  "properties": {
    "Status": "In Review"
  }
}
```

## Branch & PR conventions

- **Base branch:** `{minecraft_version}` from `gradle.properties` (e.g. `1.21.10`)
- **Feature branch:** `{version}-test-{slug}`
- **PR title prefix:** `test:`
- **Never target `main`** unless repo explicitly uses it

## Gradle commands

```bash
export JAVA_HOME=/Library/Java/JavaVirtualMachines/temurin-21.jdk/Contents/Home  # macOS example
./gradlew runGameTest    # run gametests only
./gradlew build          # build + gametests (Loom default)
```

## When to use unit tests instead

Use Fabric Loader JUnit (`src/test/java`) when AC covers:
- Serialization / codec round-trips
- Pure logic with no world/entity dependency
- Structural equality helpers

Use GameTest when AC covers:
- Entity behavior in a running server
- Block placement / profession assignment / trade generation
- Persistence across save/load (future tasks)
