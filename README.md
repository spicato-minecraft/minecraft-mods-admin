# Minecraft mods admin

Canonical briefing for the Spicato Fabric mods. Read this repo before creating mods, porting Minecraft versions, cutting releases, or editing Modrinth.

Local workspace (not a git repo): `/Users/colton/Cursor/minecraft-mods`. Each mod, the 26.3 dev pack, and this folder are separate git repositories. Do not turn the parent folder into a monorepo, and do not clone a second copy of a mod that is already checked out there.

## Start here

| Question | File |
|---|---|
| Which remotes belong in the Cursor Project, and which local folder maps to each | [docs/cursor-project.md](docs/cursor-project.md) |
| Tags, major / minor / subminor, branches, GitHub Release, Modrinth upload | [docs/operating.md](docs/operating.md) |
| Notion catalog, tasks, and the Modrinth distribution guide | [docs/notion.md](docs/notion.md) |
| Pack voice, release-video scripts, and the modpack listing | [intent/README.md](intent/README.md) |
| How to create a mod, port versions, or publish | [.cursor/skills/](.cursor/skills/) |

## Skills in this repo

These copies live in `.cursor/skills/` so a project agent that has this repo in its workspace can follow them. They match the copies under `~/.cursor/skills/` on the maintainer's Mac as of 2026-11-28.

| Skill | Use |
|---|---|
| `fabric-mod-setup` | New Fabric mod: scaffold, tests, CI, GitHub repo, Notion catalog |
| `fabric-mod-publish` | Lane A creates the Modrinth project and `MODRINTH_ID`. Lane B cuts the GitHub Release that uploads the jar |
| `fabric-mod-version-update` | Port one mod to a new stable Minecraft version. Stops before publish |
| `fabric-mod-version-crawl` | Port several mods, then build a new `dev-pack_<version>` folder |
| `fabric-mod-gametest-coverage` | Plan GameTests for one mod |
| `minecraft-mod-gametest` | Implement one GameTest from a Notion task |
| `fabric-loot-catalog-apply` | Seed Structure Loot Rebalance defaults from the loot-builder export |
| `feature-proposal-writer` | Write a proposal into Notion Tasks |

Skill text that mentions `minecraft-mods/docs/README.md` means [docs/operating.md](docs/operating.md) in this repo.

## Still local only

A cloud project cannot see these until they are their own remotes:

- `spicatos-balanced-vanilla` — Modrinth modpack project (`1mkuhb14`). A snapshot of its README is in [intent/spicatos-balanced-vanilla-README.md](intent/spicatos-balanced-vanilla-README.md).
- Older packs: `dev-pack`, `dev-pack-26.1`, `dev-pack-26.2`
- `loot-builder`, `archive`, `data`, `resourcepacks`, `_vanilla-extract`
