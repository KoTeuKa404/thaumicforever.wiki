# Configuration

Thaumic Forever creates its main configuration file after the first launch:

`config/thaumicforever.cfg`

The embedded Old Research system is described in [TC4 Research](TC4-Research) and also has a separate configuration file:

`config/oldresearch.cfg`


On multiplayer servers, gameplay settings are controlled by the server. Relevant Old Research and Mystic Slots settings are synchronized with connected players. See [Mystic Slots](Mystic-Slots) for the slot mapping behavior and [Void Trader](Void-Trader) for the trader system.


## General settings

| Option | Default | Description |
| --- | ---: | --- |
| `Enable mechanismComplex Recipe` | `true` | Enables Thaumic Forever's alternative Arcane Crafting recipe for the Thaumcraft Complex Mechanism. |
| `Enable Ancient Ore Generation` | `true` | Enables Ancient Amber, Cinnabar, Coal, Gold and Iron generation in newly generated chunks. |
| `Enable Aquareia Ore Generation` | `true` | Enables Aquareia Ore generation in Magical Forest biomes. |
| `Enable Standard Ore Generation` | `true` | Enables Copper, Tin, Lead and Silver ores, ingots, storage blocks, recipes and world generation. |
| `Enable Thaumic Event Handler` | `false` | Enables a compatibility handler that blocks sneak-interaction with Grass, Dirt and Farmland. |
| `Enable Funny Staff` | `true` | Enables the Monkey Paw item and its related mechanics. |
| `Research List` | Empty | Adds extra research keys to the random research-scroll pool. Built-in research entries are still included automatically. |
| `Enable Thaumic House Generation` | `true` | Enables Thaumic Houses in Magical Forest biomes. |
| `Thaumic House Spawn Chance` | `300` | Thaumic House generation attempt rate: 1 in N eligible chunks. |
| `Enable Silk Touch Fix` | `false` | Enables a compatibility fix for Silk Touch conflicts between Industrial Upgrade and Thaumcraft. |

### Standard ore generation

Disabling `Enable Standard Ore Generation` prevents Thaumic Forever from registering its:

* Copper, Tin, Lead and Silver ores;
* ingots and item forms;
* storage blocks;
* Ore Dictionary entries;
* crafting and smelting recipes;
* world generation.

This option should not be disabled after those blocks or items have already been used in a world.

## Void Trader

| Option | Default | Description |
| --- | ---: | --- |
| `Trade Items` | Empty | Adds custom items to the Void Trader's existing offer pool. |
| `Default Trade Price` | `32` | Coin price used by custom offers that do not have a fixed requirement. |
| `Trade Prices` | Empty | Sets either a coin price or a complete semicolon-separated requirement list for a built-in or custom offer. |
| `Minimum Spawn Days` | `20` | Minimum number of Overworld days before the Void Trader can return. |
| `Maximum Spawn Days` | `90` | Maximum number of Overworld days before the Void Trader can return. |
| `Notify Void Trader Spawn` | `true` | Announces in chat when a new Void Trader appears. |

The trader's next appearance is selected randomly between the minimum and maximum delay.

Custom trade items are added alongside the built-in pool rather than replacing it. Custom items use `Default Trade Price` unless a matching `Trade Prices` entry is configured. The trader interface supports up to three requirement types per offer.

### Trade item format

```properties
modid:item
modid:item@metadata
modid:item*count
modid:item@metadata*count
thaumicforever:knowledge_epiphany{RESEARCH_KEY}
```

### Trade price and requirement format

`Trade Prices` uses one entry per override. A numeric value changes only the coin part of an existing offer:

```properties
thaumicforever:mask=100
thaumicforever:knowledge_epiphany{PRIMALTOOLS}=150
```

To replace the complete requirement list, use semicolons between requirement stacks. This allows an offer to require Coins together with other items:

```properties
thaumicforever:mask=thaumicforever:coin*100;thaumicforever:orb_of_soul
thaumicforever:knowledge_epiphany{PRIMALTOOLS}=thaumicforever:coin*150;thaumicforever:primal_block;thaumcraft:metal_void
```

The key must match the item entry used by the trader. Requirement stacks use the same syntax as trade items: `modid:item`, `modid:item@metadata`, `modid:item*count`, `modid:item@metadata*count`, or `thaumicforever:knowledge_epiphany{RESEARCH_KEY}`. Existing loot-bag coin requirements can also be written as `thaumicforever:lootbag{coins=100}`. Invalid entries are ignored and logged.
