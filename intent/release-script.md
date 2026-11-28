### Intro


### Whats the problem

        [fixed camera shot of building a base]
        I come back to this game more than any other game I own. It kind of blows my mind that I speant 20$ on this and have been playing it for over 15 years now, all while the game has been consistently updated. and though the updates havent all been great, the ones that were were truly great. I mean the first time I played the cliffs and caves update I felt like I was playing the game for the first time again. But I think its safe to say there's still a fair bit of stale content in the game. And the last few times I've played, I hit a wall I just couldnt bring myself to get over.
        And as I was hitting this wall most recently I got to a point where I just wanted to fix it myself. So, I began working on a modpack.

        [talking head]
        My goal was to fix the stale content without losing a true vanilla experience. My rules were simple, no new blocks. no new items. no new structures. no new mobs.

        That leaves just game mechanics and game balance.

        First lets talk about the problem with minecraft

## Fork in the road

        [talking head]
        Minecraft can be split into 3 progressable lanes

        [player building a house]
        Building 

        [player putting gear on]
        Gearing Up

        [player hoping into an end portal]
        Main story line

        [talking head]
        The main story splits the game into stages, and I like that I can treat it as optional. I can follow it when I want, set it aside and just build, or spend that time getting better gear.

        [shot of building]
        I really like building, for the most part. Minecraft has done a pretty good job with expanding the block pallet. And the world gen offers a nearly endless canvas for new build ideas. 
        
        [talking head]
        My problem is with getting better gear
        
        [mining diamonds]
        The gearing up phase breaks down into: getting better materials, 
        
        [killing zombie] [at enchanting table]
        and getting enchantments.

        There is a problem with each of these paths but Ill start with the materials phase first. 

        [talking head]
        I really like how, especially in the early game, a cave feels like something to conquor. 
        
        [equiping iron armor, going into a cave]
        I need iron gear to feel confident exploring deeper into caves, and once I have that 
        
        [coming out with diamond armor]
        I have so much fun finding diamonds and walking out with a complete set. 
        
        [talking head]
        But I can usually get full diamond armor, and a half stack or so of diamonds, from a single cave and a couple days of play time. Which is about all I typically need for the early to mid game since getting a mending villager means I wont have to make diamond gear ever again, which brings me to my issue.

        [talking head]
        For a game called minecraft I find it kind of silly that you can reach a point in this game where you dont need to mine ores anymore. I'll come back to this point in a minute, but first we need to talk about enchanting.

        [talking head]
        Lets say you want a best in slot pair of boots. 

        [building an enchanting setup]
        You start at the enchanting table. You build the bookshelves, 
        
        [pov selecting a level 30 enchant]
        you sink 30 levels into a roll, and you take whatever lands. 
        
        [graphic of protection, feather falling, and unbreaking, then mending crossed out]
        You can get Protection, Feather Falling, and Unbreaking this way, but you cant get Mending. You also almost never get a max roll on any of them, and boots still want Depth Strider and Thorns on top of that. So you'll need to combine books and boots a few times to get there. 
        
        [talking head]
        And herin lies the problem. Every time you combine or repair something, the anvil marks it and that markup doubles each time: so first only 1 level, then 3, then 7, then 15, then 31. And In survival the anvil refuses any operation that costs 40 levels or more. The button just says Too Expensive. so maybe you grind out some level 30 rolls, combine a few pairs to get to Protection IV and Feather Falling IV, and then do the same with Unbreaking and Depth Strider. Each combine doubles the mark the boots are carrying.

        [boxed in villager while breaking lecturns]
        Mending still is not on the boots, because the table never had it. So you go get a mending villager. You box them in, break the lectern until Mending comes up, and you bring that book back to finish the boots. But, you didn't add your enchantments in the right order and now the quote crosses 39. The anvil tells you Too Expensive.

        [talking head]
        If you know what you're doing this is a totally viable route, but there's another route that is guaranteed to be faster, and you are guaranteed to get best in slot gear every time. Of course I'm talking about a librarian trading hall. 
        
        [talking head]
        And as much as I hate the slot machine that is enchanting table rolls, I hate the lecturn breaking penny slot even more. Its a grind that is so monotinous and segregated from the rest of the game that it feels utterly wrong that the reward for doing this is best in slot gear. 

        [talking head]
        This is the primary mechanic I want to fix. and my goal for fixing it is to integrate the proces of getting better gear into other game content, so it doesnt feel like a completely separate grind from everything else that you're doing.

        [graphic]
        To accomplish this we will need to

        1. Give an alternate path to obtaining enchantments that feels more incorperated into the other content in game

        2. Give an alternate path to mending your gear.

        [talking head next to anvil]
        Both of these require a change to how this thing works

        [graphic vanilla prior work penalty graph with max line added]
        the anvil is problematic in that it has an exponential cost curve, meaning the more enchantments you put on and the more repairs you do, the more expensive the action is, and once you hit a certain point, the anvil stops you from taking the action all together.
        
        [talking head]
        So I reworked the anvil to derive exp level costs from the resulting items power level (trade mark pending), Power level you can think of as just a combination of the raw material the item is made from and the items enchantments. What that means in game is, adding an enchantment to a heavily enchanted item costs more than adding one to an unenchanted item. 
        
        [graphic Sigmoid Curve from calculator]
        Similar to the vanilla behavior, except in this modpack the experience level cost is a sigmoid curve, meaning the cheapest enchantments cost 1 level and the most exponsive ones max out at around 50. Because this curve natrully caps out, there's no longer a need for a too expensive limit.
        
        [pov repairing some gear]
        Finally it removes the exp cost of repairing enchanted gear. Instead repairs are proportional to the sum of material cost to create the item plus the power level of the item. 
        
        [pov repairing damaged shove, repairing damaged chestplate, repairing a heavily enchanted shestplate]
        So a shovel is relatively cheap to repair, it only cost one diamond to make afterall, and a chestplate is more expensive. and as you add more enchantments to your gear, you'll need more materials to repair that same item, compared to its unenchanted counterpart.

        [talking head]
        Now, you can improve your gear over the course of your gameplay. And the material repair cost means that stack of diamonds you got in your first cave will run out eventually. And just like that, the mines are calling again.

        [talking head]
        But we still need to give a path to obtaining enchantments that isnt a villager lecturn grind, or a roll of the dice on enchanting tables. 

        [graphic]
        for starters lets remove the highest value enchantents from the villager trade pool like mending, sharpness, efficiency, etc... I just dont think best in slot gear should be obtainable through a low level villager trade. Lets also rework the enchanting table crafting recipe to require an end rod. To me, this type of slot machine feels like end game content. It's a very fast method to getting high level enchants on gear, and moving it to end game fits with the type of gear you'll alrady get access to in the end. But we still need a way to get books in the early and mid game.

        And like I said, my goal is to incorperate the power grind directly into existing game content.
        
        [mobs wandering, mob kill book drop]
        Like killing mobs. In this pack, mobs drop combat related books like sharpness and protection, and your kill method matters. So using an axe or a sword will yeild sharpness books, and using a bow will yield power books. Mobs will also drop other goodies like health potions and extra vanilla loot rolls on occasion.
        
        [diverse sized mobs target on the big one]
        However, not all mobs roll these loot tables, only a rare stronger, larger, variant of the mob can roll the table. You can identify these mobs by their size, though that is not always a direct indicator. 
        
        [talking head]
        And thats where this can help 
        
        [pov looking through spyglass]
        You can use a spyglass to confirm your suspisions. While looking through the spyglass, you'll notice some mobs emit a subtle firefly type particle, those are the ones that will roll the additional loot tables. 
        
        [talking head]
        Mobs dont just drop the core books though, they also drop themed books. So creepers might drop knockback or blast protection. Piglin brutes and pillagers might drop looting, and so on. For a full list of loot table changes you can visit the modrinth page.

        Now the books you get from kill

        [talkin head]
        Its worth pausing here and noting a couple of spawn changes. 
        
        [phantoms on peak]
        For starters, phantoms no longer spawn at night, no matter how much sleep you missed. instead, they spawn in the peak biomes, so you'll need to find a large mountain to hunt them. And creepers slightly prefer to spawn underground. A subtle, but noticable change.

        [talking head]
        I've also reworked the loot that you find from structures to include enchantments

        [exploring mineshaft, trial chambers, and underwater ruins]
        In this modpack, structure loot has been updated to include mining and gear related books like unbreaking, and efficiency. The structures, like the mobs, also have themed loot. so underwater structures will yield water related enchants, Burried treasure is where you'll find fortune, and so on. Again, theres a full list of the structure loot changes on the modrinth page, there's a lot more than books added to these tables.

        [talking head]
        For me, this modpack really became viable with the changes that came with 26.3, 
        
        [pov cartographer and trade screen]
        specifically the cartographer selling maps to structures. I did tweak some functionality for these cartographer trades, mostly allowing for a player to get many maps from a single cartographer, instead of requiring yet another trading hall. Those maps come in tiers. The first tier points you at other villages, and at the small structures that fit that villager's biome, like a jungle temple or a swamp hut. Level them up and the next tier opens ocean monuments, trial chambers, and ruined portals. A master cartographer adds woodland mansion maps on top of that. The ruined portal maps are worth calling out, because ruined portals are much rarer now.

        [ruined portal and bastion or fortress]
        Speaking of structures the only worldgen update I made in this pack was on the ruined portals. These things felt random, and I thought it would be fun to tie them to nether structure locations. So if you find a ruined portal in the overworld, you can be sure that there is a bastion or a fortress on the other side.

 
        [talking head]
        While I tried to move as much of the core enchanting books away from villager trades, 
        there are still many books that the villagers offer.
        And I want to put an end to the lecturn rerolling, so I made a mod called Locked villager trades. 
        
        [pov trading breaking trading scoping in on a new villager]
        which restricts a villager to a single set of first trades. You can cycle through and choose from a set of first trade offers on a villager, but breaking and replacing their profession block is not going to change that set. If you want different offers, you'll need to try another villager. 

        [talking head]
        Speaking of villagers, as players start pouring resources into their villagers, there is an undeniable pull to lock them in a 1x1 space in order to keep them safe. 
        
        [peacful village, then zombie attack]
        I have always preferred a free range vilage, but the idea of losing a high level villager to single zombie because the iron golem wasnt paying attention is awful. 
        
        [talking head]
        So I made this mod, Villager self Defense. 
        
        [demonstration of villager running away then attacking, shot of villager healing after taking damage]
        In this mod, villagers first instinct is to run away, but if a villager is attacked it will fight back and signal nearby villagers to join the defense. If a villager falls below a certain level of health it will flee, preferring to preserve its own safety. Injured villagers will heal to full after a full minecraft day, so damage doesnt stack over time. 
        
        [pov trade with villager give it gear, then wide of the villager killing a zombie while geared]
        In addition to this, once you've traded with a villager, you gain access to their own gear menu, where you can equip them with weapons and armor to give them a fighting chance. 

        [pov trying to lure a villager with a profession block]
        the last villager update in this pack is a mod from Nico4play which allows you to use a leash on a villager. 

        [talking head]
        I also made some slight tweaks to some other features, to support in various aspects of the game and breathe some new life into stale content. 

        [Bees flying around torch flower and pitcher plant]
        Busy Bees is a mod that gives some functionality to the excedingly difficult to obtain torchflower and pitcher plant. 
        
        [bee on torchflower at night]
        Bees will work at night if there is a torchflower nearby, 
        
        [bee flying with polen]
        and pitcher plants make the bees pollinization effect stronger. 
        
        [stray bee founding a nest]
        Additionally a stray bee will wander until it eventually creates a new nest. 

        [talking head]
        I always found TNT to be too expensive and almost never used it for any projects because of this. 
        
        [pov crafting tnt]
        In this pack, TNT is now much cheaper to craft. 
        
        [tnt chain reaction]
        In addition, it no longer destroys item entities, so blast mining is a viable way to obtain many blocks.

        [talking head]
        Now that mobs are more valuable, I find myself wanting to skip to night, but I have no way of making that happen, other than waiting. We have a way to skip through the night, lets add a way to skip through the day. 
        
        [pov shift clicking bed then sleeping in it during the day]
        Beds now work as a toggle between day and night, shift clicking will give you a hint as to which you will sleep through if you're unsure of the exact time. happy mob hunting!

        [pov, using a bundle in a full inventory]
        Last on the list is Bundles. Bundles are updated in this pack to be an actual storage expansion, providing a simple 2x2 storage capacity inside the players inventory. A middle ground between the early game and shulker boxes. 

        []
        I want to highlight a resource pack in this modpack made by carl_classic called Re-covered, which provides custom textures to the enchanting book inventory items. This retexture is so good, and really helps to organize your inventory, now that so many books are added to loot tables.

