# Guide to Craftalot's perfect playability
Craftalot's underlying difficulty is how the game is setup and how to make it function best.
The plugin is fully customizable and you can go nuts!

***

_Although.._

***

Craftalot requires in my words a lot of synchronisation.
All of these requirements must co-inside with each other to work properly:
* Craftlist
* (Optional) Material Regions
* Kit Configuration
* and kinda time limit and restock delay.

***
## Stone Pickaxe Example Scenario
In order to add a Stone Pickaxe as a craftlist item in which the player is tasked with crafting a Stone Pickaxe, the following requirements are needed for players to be able to craft it:
* **Materials Required:** `x3 Cobblestone` & `x2 Sticks`
* **Kit Requirements:** `Minimum x1 Wooden Pickaxe`

So in this scenario, you would need to have atleast 1 region, and you will need a way of getting both `Cobblestone` and `Sticks`.
Additionally you will need to add a `Wooden Pickaxe (or higher ranked pickaxes)` to mine the `Cobblestone`.

## Enchant Table Example Scenario
In order to add an Enchant Table as a craftlist item in which the player is tasked with crafting a Enchant Table, the following requirements are needed for players to be able to craft it, let's apply the same logic:
* **Materials Required:** `x4 Obsidian` & `x2 Books` & `x1 Diamond`
* **Kit Requirements:** `x1 Diamond Pickaxe` & `x1 Minimum Wooden Axe`

So in this scenario, you would need to have atleast 1 region, and you will need a way of getting `Obsidian`, `Books`, and `Diamonds`.
In order for a player to retrieve `Obsidian` and `Diamonds` they will need `x1 Diamond Pickaxe`, and to get books the material regions will need `Bookshelves` as sugar can will not work as a material region.
And bare in mind unless you are giving players `Furnaces` with unlimited `Coal`, they will need a material region with `Diamond Blocks` so they don't need a `Furance`.

## Time Limit vs. Restock Delay
The time limit will need to allow for enough region restocks to occur. So let's look at some examples:
* **Time Limit:** `600 seconds (10m)`
* **Restock Delay:** `30 seconds (0.5m)`
* **Total Resulting Restocks:** `20 Restocks`

Try to avoid anything like this as it is inconsistent and non-efficient:
* **Time Limit:** `533 seconds`
* **Restock Delay:** `215 seconds`
* **Total Resulting Restocks:** `2 Restocks`

Not quite as important but just something to bare in mind during customisation!