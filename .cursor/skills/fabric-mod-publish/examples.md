# Publish Examples

## Lane A — first-time Modrinth wiring (new mod)

Mod finished `fabric-mod-setup`; `publish.yml` exists; `MODRINTH_ID` not set.

1. Source agent token: `set -a && source ../../local.env && set +a`
2. Create draft project via API (slug = `fabric.mod.json` id)
3. `gh variable set MODRINTH_ID --body locked_villager_trades -R spicato-minecraft/locked_villager_trades`
4. Hand off to Lane B after UAT — do **not** upload a JAR manually

## MC-only port (locked_villager_trades 1.21.11 → 26.1)

**Wrong:** `mod_version` `1.0.4` → `1.0.5`, tag `26.1-1.0.5` — patch bump with no mod-side change.

**Right:** keep `mod_version=1.0.4`, tag `26.1-1.0.4`, changelog:

```markdown
- Minecraft 26.1 support
```

## Subminor — bug fix

Player-visible lock regression fixed, no new AC:

- `1.0.4` → `1.0.5`
- Tag on 1.21.11 branch: `1.21.11-1.0.5`

## Minor — config default tweak

`trade_set_count` default 4 → 6, no new Mod Catalog Required tests:

- `1.0.4` → `1.1.0`
- Changelog describes the default change

## Major — new feature + AC

Trade set selector added, new Required Manual Test in Mod Catalog:

- `1.0.4` → `2.0.0`
- Changelog describes new player-facing behavior
