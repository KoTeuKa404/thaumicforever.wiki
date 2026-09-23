# Troubleshooting

## A recipe is not visible in JEI

Check the following in order:

1. Complete the research that unlocks the item or recipe.
2. Check both Thaumic Forever (`THAUMICFOREVER`) and Primal (`PRIMAL`); the recipe may be in the Primal category.
3. Scan the related item, mob or block with a Thaumometer. Some entries require a specific scan before they become available; for example, the Vampirism Ring requires the related mob to be scanned first.
4. Verify that the required optional mod is installed.
5. Verify that the related module or world-generation option is enabled in the server configuration.
6. Check whether the item is obtained through another source instead of a direct recipe. Some rewards come from research, dungeon loot, structures or special offers such as the [Void Trader](Void-Trader).

## A structure does not generate

World-generation content normally affects newly generated chunks only. Test in a new world or travel far enough to enter unexplored terrain.

Also check:

* the correct dimension and biome;
* the configured spawn chance;
* terrain height and open-sky requirements;
* whether the selected area has enough space;

## The Void Trader is not present

The Void Trader is scheduled, not permanently present.

* Enter the personal Void area created by Crystal World.
* Check the separate trader structure south of the main structure.
* Wait for the configured delay in Overworld time.
* Check `Minimum Spawn Days`, `Maximum Spawn Days` and `Notify Void Trader Spawn`.

An active visit lasts three Overworld days. After the visit ends, the trader and temporary interior are removed until the next scheduled visit.

## The Void Trader has no expected item

The trader selects only nine offers from its pool. A particular item may simply not be in the current selection.

* Use a Trade Reroll to replace the current offers.
* Remember that an offer disappears after it is purchased.
* Check whether a custom entry has a valid registry ID and syntax.
* Knowledge Epiphany entries must include a research key in braces.

## Multiplayer configuration problems

Gameplay configuration is server-side. On a dedicated server, change the server's `config/thaumicforever.cfg`, restart if the setting requires it, and make sure clients have the required mod and integration files.

## Useful reference pages

* [Obtaining Items and Content](Obtaining-Items-and-Content)
* [World Generation and Structures](World-Generation-and-Structures)
* [Entities and Mobs](Entities-and-Mobs)
* [Configuration](Configuration)
