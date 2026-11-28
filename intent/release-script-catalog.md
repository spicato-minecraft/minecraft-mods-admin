# Release script catalog — Spicato's Balanced Vanilla (Minecraft 26.3)

Working notes for a release video. Fill in the wording. Each line is a mod that is actually in the pack, plus one sentence of what a player notices.

Libraries and the debug admin screen are left out. They do not change how the game plays.

---

## 1. Core mechanic changes

**Beat:** Enchantments are no longer a villager shop. The enchanting table is end-game (it needs an end rod). Mending is extremely rare. Players pick up enchantments from mob loot and structure loot instead.

Say these in this order if you want the problem, then the replacement.

### Why the old path is gone

- **Crafting Recipe Updates** — The enchanting table recipe swaps the center obsidian for an end rod. Bookshelves and lapis still work the same; you just cannot craft the table until you have end rods.
- **Villager Trade Rebalance** — Librarians no longer sell the full enchantment pool. A new librarian rolls one allowed Level I book, and each career level-up offers the next level of that same enchant. Mending, Fortune, Looting, Sharpness, Protection, Power, Infinity, curses, Wind Burst, fishing books, and several exploration books are blocked. Feather Falling is still a librarian book. Base cost is 48–64 emeralds. Other professions still use vanilla prices.
- **Locked Villager Trades** — The first time a villager takes a job, you pick one of a few trade sets (`< Trades N >`). The first trade you complete locks that set. Breaking the workstation or changing jobs does not reroll it.

### Where enchantments come from now

- **Structure Loot Rebalance** — Structure chests roll extra Level I books (Efficiency, Unbreaking, Protection, plus a themed enchant for that structure). Deeper structures roll more books. Mending is a separate rare roll on tier-3 clears only (about three Mending books in four full clears; ancient cities are a bit higher). Silk Touch and Feather Falling never come from these chests. Enchanted gear in ancient cities, bastions, and trial vaults is also rarer. End loot is unchanged. Mineshafts spawn more chest minecarts so those shafts are worth looting.
- **Mob Loot Rebalance** — A small share of hostile mobs spawn as elites (more health and damage). Killing one can drop themed Level I combat books and potions. Mending can appear on that book roll, but it is the rare outcome, not the usual one. Raid waves are never elite. Elite dust only shows while you are looking through a spyglass — save that visual for the later beat.

### What you do with the books once you have them

- **Power and Cost** — Anvils no longer hit "Too Expensive." XP cost follows how strong the item already is and caps around 50 levels. Repairing with materials costs no XP, but heavily enchanted gear gets less durability back per repair. The enchanting table still uses bookshelves to decide what can appear; the levels you pay follow the same power curve as the anvil.

**Optional visual, same beat:** **Re-covered** is a resource pack that changes enchanted-book covers so looted books are easier to tell apart in a chest.

---

## 2. Performance updates

**Beat:** The pack is meant to look and run like a modern client. Shaders and draw distance are the ones worth showing. The rest can be one line ("and the usual performance stack") unless you want to name them.

### Show these

- **Iris** — Loads shader packs on Fabric.
- **Complementary Reimagined** (r5.9.3) — The shader pack the client turns on. This is the look of the pack.
- **Distant Horizons** — Renders terrain far past vanilla render distance as a lower-detail horizon.
- **Sodium** — Replaces the vanilla renderer. Iris needs it. This is the frame-rate half of the shot.

### Name only if you have time

- **Lithium** — Speeds up game logic (ticking, physics, mob AI), not the picture.
- **ImmediatelyFast** — Speeds up HUD, text, and some GUI rendering.
- **Entity Culling** — Skips drawing entities you cannot see.
- **Continuity** — Connected textures (glass, bookshelves, and similar blocks read as one surface). This is a visual, not a performance mod. Mention it only if you show a building.

---

## 3. Quality of life

**Beat:** Small vanilla-feeling conveniences. Hold the spyglass. It belongs with elite hunting.

### Call these out

- **Leash Villager** — You can put a lead on a villager and walk them.
- **Day Night Bed** — Use a bed at any time to flip the world between day and night. Shift-click an Overworld bed to set your spawn without sleeping. The action bar tells you whether a normal click would skip to day or to night. Straw beds still break when you get out and still do not set spawn.
- **Stackables** — Identical potions and identical enchanted books stack to 16. This is what makes the new book loot practical to carry.

### Other QoL in the pack

- **Better Bundles** — Hover a bundle in an inventory to open a 2×2 panel and move items in and out like a tiny chest.
- **RightClickHarvest** — Right-click a mature crop to harvest it and replant in one action.
- **Cut Through** — Leaves, grass, and similar plants do not block your swings.
- **AppleSkin** — Hunger and saturation show on the food bar, and food items preview how much they restore.
- **Mouse Tweaks** — Drag and scroll to move stacks in inventories.
- **Status Effect Bars** — Potion effects show a duration bar instead of only the icon.
- **OrthoCamera** — Optional orthographic camera (flat projection). Skip unless you use it on screen.
- **Last World Panorama** — The title screen uses a shot of the last world you played.
- **Mod Menu** — In-game list of installed mods. Not worth a line in the script.

---

## Hold for a later beat

- **Functional Spyglass** — The vanilla spyglass has three zoom levels. Left-click while scoping cycles them; lowering the glass resets to the first. Elite mobs only show their dust while you are scoping, so this is the "how you hunt elites" tool, not a QoL aside.

---

## In the pack, not in the three beats

Use these only if the script has room for a second pass. They are real changes, and they are not enchanting, performance, or the QoL list above.

- **Ruined Portal Rebalance** — Random ruined portals are gone. Each nether fortress and bastion has a broken portal on its outer wall, and the Overworld has a matching surface ruin at the 8:1 spot. Lighting that portal drops you beside the complex, not in the loot.
- **Mob Spawn Rebalance** — Phantoms spawn at night on mountain peaks instead of after sleepless nights. Breezes also spawn at night on those peaks and on mesa plateaus. About half of surface creeper groups are some other hostile; cave creepers are unchanged.
- **Mob Size Diversity** — Living mobs keep a random size. Elites and normal mobs use different size ranges, so a bigger silhouette is a hint. Reach scales with size. Health, damage, and loot do not.
- **Villager Self Defense** — Villagers fight back when provoked, can be given armor and a weapon from the trade screen, flee when badly hurt, and can call a nearby villager to help.
- **Useful TNT** — TNT crafts with 2 gunpowder and 2 sand. A later TNT blast does not destroy items a previous blast dropped, so chained quarries keep their drops. TNT in the main hand plus flint and steel or a fire charge in the off hand, used on air, drops a lit TNT at your feet that moves with you.
- **Busy Bees** — Bees work torchflowers at night, pitcher plants give more pollen, bees weakly bone-meal plants they fly over, and a full nest can send an adult off to found a new one. You can feed bees inside a hive with flowers.
- **Functional Torchflowers** — Grown torchflowers give off light (level 8). Night pollination is Busy Bees, not this mod.
