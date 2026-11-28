# Example: mod feature proposal

## User request

> "Propose a feature where villagers remember if a player attacked them and refuse to trade for a while."

## Draft review (Phase 3)

```markdown
## Feature proposal review — Villager trade boycott after player aggression

**One-line pitch:** Villagers temporarily refuse trades with players who recently hurt them.

**Problem:** Players can punch villagers to reset trades with no consequence, which undermines locked-trade mods and feels exploitable.

**Proposed approach:** Track per-player aggression per villager (or profession cluster); apply a configurable trade cooldown with visual feedback (angry particles / "grumbling" status).

**Non-goals:** Permanent hostility, cross-dimension sync, client-only UI overhaul.

**Open questions:**
1. Cooldown duration — fixed config vs scaled by damage?
2. Does one angry villager affect the whole village?

**Suggested Notion fields:**
- Type: Epic
- Status: Proposal
- Mod: locked_villager_trades
- Priority: P2

**Ready to file in Notion?**
```

## Notion create payload (Phase 4)

```json
{
  "parent": { "data_source_id": "3b716e8d-4da3-8061-888f-000b1f837697" },
  "pages": [{
    "properties": {
      "Name": "Villager trade boycott after player aggression",
      "Type": "Epic",
      "Status": "Proposal",
      "Mod": "locked_villager_trades",
      "Priority": "P2",
      "Repo Path": "https://github.com/spicato-minecraft/locked_villager_trades"
    },
    "icon": "💡",
    "content": "## Core idea\n\nWhen a player damages a villager, that villager (or village) temporarily refuses trades with that player, closing the \"punch to reroll\" exploit.\n\n## Problem\n\n..."
  }]
}
```

## Lifecycle after filing

1. User approves scope → Status **Requirements**, AC section filled in.
2. Break out GameTests as child Tasks (Type **Task**, Status **Not Started**) under this epic via **Parent item**.
3. Epic moves to **In Progress** when first child task starts.
