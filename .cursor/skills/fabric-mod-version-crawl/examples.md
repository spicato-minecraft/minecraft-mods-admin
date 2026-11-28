# Version crawl examples

## Child agent prompt

Pass the full path to `fabric-mod-version-update/SKILL.md`. Example:

```
You are porting exactly one Fabric mod. Read and follow ~/.cursor/skills/fabric-mod-version-update/SKILL.md.

Mod ID: structure_loot_rebalance
Repo: /Users/colton/Cursor/minecraft-mods/structure_loot_rebalance
Target Minecraft: 26.1
Execute now (skip the Phase 2 wait).

Batch mode (orchestrated by fabric-mod-version-crawl):
- Create/reuse the version-port Notion Task. Parent = Tasks Mod page.
- Mention this epic in the task body: <epic url>
- Complete mechanical bump + Gate 1 automated tests.
- After Gate 1, do changelog vs catalog classification from release notes (no runClient, no runServer).
- Tag Mechanical update or Content consideration. Status In Review.
- Do not present Manual UAT or wait for Include/Defer.
- Do not publish. Do not edit any dev-pack or dev-pack_* folder.

Return only:

mod_id:
repo_path:
source_mc:
target_mc:
branch:
gate1: pass | fail
classification: Mechanical update | Content consideration | unclassified
task_url:
notes:
```

## Chat after all agents return

```markdown
## Crawl results — dev-pack_26.1

**Epic:** <url>
**Pack:** `minecraft-mods/dev-pack_26.1` (creating next)

**Mechanical → packing now**
- day_night_bed — <task> — branch `26.1`
- stackables — <task>

**Content consideration — not packing (need Gate 2 + your approval per mod)**
- structure_loot_rebalance — <task> — new structure loot flagged
- mob_size_diversity — <task> — new mob flagged

**Blocked**
- connected_caves — Gate 1 fail — <task or none>
```

## Explicit pack approval (content consideration)

**Not approval:** “UAT passed”, “Include now”, “looks good”, finishing Gate 2.

**Approval:** “add structure_loot_rebalance to the pack”, “pack it”, “include that mod in dev-pack_26.1”.

Until that sentence (or equivalent naming the mod), leave it on the queue.

## Sequential content loop (shape)

```markdown
## Next: structure_loot_rebalance (1 of 2 content-consideration)

**Port task:** <url>
**Dev environment:** runClient from `dev-pack_26.1` (mechanical mods only so far) — or this mod’s runClient if you prefer.

[version-update 7c + 7d checklist]

After UAT + Include/Defer: say whether to **add this mod to `dev-pack_26.1`**. I will not wire it until you do.
```
