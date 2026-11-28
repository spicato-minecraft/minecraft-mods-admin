# Worked Example

**Notion task:** [Test: First profession generates N trade sets](https://app.notion.com/p/3b716e8d4da381069a00ddf6fc294b22)

**AC (task content):**
> GameTest: Assign profession to uninitialized villager with config `trade_set_count=4`. Verify 4 structurally distinct trade sets generated (Librarian capped at profession max).

## Phase 2 analysis

| Item | Answer |
|------|--------|
| Player value | Players must see 4 genuinely different trade roll options before choosing — duplicates would defeat the "pick your roll" feature |
| Test type | Server GameTest |
| Setup | Config=4, spawn NONE villager, assign Librarian, trigger updateTrades |
| Assertions | 4 sets; pairwise structurally distinct; not locked yet |
| Expected N | `min(4, librarian_max=20) = 4` |

## Phase 3 review (example)

**What this protects for players:** When a villager first gets a job, the mod promises four different trade bundles to choose from — not four copies of the same bundle.

**Acceptance criteria I will verify:**
1. With config set to 4, exactly 4 trade sets are generated
2. No two sets are structurally identical
3. Trades are not locked before the player completes a trade

**How the test will prove it:** Spawn an jobless villager, make them a librarian, let the mod generate trades, then check there are 4 distinct option sets waiting.

## Phase 4–6 outcome

- Branch: `1.21.10-test-first-profession-trade-sets`
- Test: `FirstProfessionTradeSetGenerationGameTest.java`
- `./gradlew runGameTest` → `All 2 required tests passed`
- PR targets `1.21.10`

## Review gate example — when to stop

**Scenario:** Plan was to only assert `tradeSets.size() == 4` without distinctness check.

**Message to user:**

> The test would confirm that four sets exist, but not that they're actually different. A bug that gave players the same trades four times would slip through — they'd still see "4 options" in the UI but no real choice. We should also verify each set has different items/counts before calling this done.

This frames the gap in **player impact**, not assertion API details.
