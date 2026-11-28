# Version crawl — pack wiring

Host template: `minecraft-mods/dev-pack`. New folder: `minecraft-mods/dev-pack_<update-name>`.

## Scaffold copy (host only)

Copy from template, then strip Active mods:

| Copy | Skip |
|------|------|
| `gradlew`, `gradlew.bat`, `gradle/wrapper/` | `run/` |
| `settings.gradle`, `build.gradle`, `gradle.properties` | `build/`, `.gradle/` |
| `src/main/` (pack dummy mod) | `worktrees/` |
| `.gitignore` if present | applied-config, saves, logs |

After copy:

1. Empty the `includeBuild` list in `settings.gradle` (keep `pluginManagement` + the `.each { includeBuild }` loop over an **empty** list).
2. Set `runtimeJars = []` in `build.gradle`.
3. Bump `gradle.properties` (`minecraft_version`, `fabric_api_version`, `loader_version`, `loom_version`) via version-update lookup. Leave `mod_version` / `archives_base_name` as the host pack ids.
4. Set `fabric.mod.json` `depends.minecraft` to the target (same family as template, e.g. `~26.1`).
5. Java `release` / `depends.java`: match target MC (21 vs 25+) like version-update.
6. **Play-profile extras** (Sodium, Iris, DH, Chunky, shaders): do not copy pins from the old pack if the MC version changed. Omit extras until the user asks, or look up target-MC-compatible Modrinth versions and document them in README.
7. Rewrite README: pack purpose, `./gradlew runClient`, **empty** Active table, empty “Not in this runtime” filled from crawl Blocked/Deferred.

Do not copy worlds or `run/mods`.

## Nested Gradle paths

Git root ≠ always the Loom project:

| Repo folder | Typical `includeBuild` path |
|-------------|-----------------------------|
| Most mods | `../<mod_id>` |
| `cheaper_tnt` | `../cheaper_tnt/useful_tnt` (JAR `useful_tnt`) |
| `gear_maintinence_and_modification` | `../gear_maintinence_and_modification/gear_maintinence_and_modification` (JAR often `power_and_cost-*.jar`) |

Read that project’s `settings.gradle` / `archives_base_name` / `mod_version` before wiring. `includeBuild` directory must contain `settings.gradle`.

## settings.gradle pattern

```gradle
[
		'../example_mod'
].each { rel ->
	def dir = file(rel)
	if (dir.directory && file("${dir}/settings.gradle").file) {
		includeBuild(dir)
	}
}
```

Keep README, `settings.gradle`, and `runtimeJars` in sync.

## runtimeJars pattern

`spec.build` must equal the **included build name** (usually the directory name of the Gradle project). JAR path is that project’s remap jar:

```gradle
[build: 'example_mod', jar: file("${rootDir}/../example_mod/build/libs/example_mod-1.0.0.jar")]
```

Read `archives_base_name` and `mod_version` from the mod’s `gradle.properties` at wire time — do not copy versions from the old pack.

If `includeBuild` is skipped because `settings.gradle` is missing, do not add a `runtimeJars` row.

## Worktree when checkout ≠ pack MC

Only if the live repo working tree is **not** on the target version branch (user still on another MC). Prefer the child agent leaving the repo on `<target>` so the pack can `includeBuild ../<mod_id>`.

Otherwise, pack-local detached worktree (gitignored), same idea as the old pack’s `worktrees/locked_villager_trades`:

```bash
git -C ../<mod_id> worktree add --detach worktrees/<mod_id> <target>
```

`includeBuild` that pack-relative `worktrees/<mod_id>` (or nested path inside it). Document the recreate command in README.

## Pack task body template

```markdown
## Pack
- **Folder:** `minecraft-mods/dev-pack_<update-name>`
- **Minecraft:** <target>
- **Epic:** <epic url>

## In pack (mechanical or explicitly approved)
- (none yet)

## Content consideration queue (not packed)
- [ ] <mod_id> — <port task url> — waiting Gate 2 + explicit pack approval

## Deferred from pack
- (none)

## Blocked
- (none)
```

Update named sections; do not replace the whole page blindly.

## Notion classification (children)

Same tags as version-update: `Version port` + exactly one of `Mechanical update` | `Content consideration`. Source of truth is the **port Task**, mirrored on the Tasks **Mod** page.

## Wiring checklist (per mod)

```
- [ ] gradle.properties minecraft_version == pack target
- [ ] includeBuild path has settings.gradle
- [ ] runtimeJars build name + JAR filename match remapJar output
- [ ] README Active row
- [ ] Pack task “In pack” line
- [ ] Content consideration: user named this mod and approved packing
```
