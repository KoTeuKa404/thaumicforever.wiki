# Installation and Compatibility

## Required environment

| Component | Required version or note |
| --- | --- |
| Minecraft | `1.12.2` |
| Minecraft Forge | `14.23.5.2820` or newer 1.12.2 Forge |
| Thaumcraft | `6.1.BETA26` |
| MixinBooter | `10.5+`; required for the embedded research and compatibility mixins |
| Java | `Java 8+` |
| Baubles | Mystic Slots are automatically disabled when a fork is detected. Use the original Baubles implementation for Mystic Slots. |

JEI is optional but strongly recommended for finding the mod's arcane,
crucible, infusion and machine recipes.

## Installation

1. Create a Minecraft 1.12.2 instance with Forge `14.23.5.2820` or newer.
2. Put the required jars, Thaumcraft, MixinBooter and Thaumic Forever, in the
   instance's `mods/` directory.
3. Add the optional mods you want:
   - Install Baubles because it is required by Thaumcraft. Use the original
     Baubles implementation if you want Thaumic Forever's Mystic Slots;
4. If `OldResearch Reborn` is installed, Thaumic Forever automatically
   disables its built-in research system and switches to OldResearch Reborn.
   If Reborn is not installed, Thaumic Forever uses its own embedded TC4-style
   Old Research system.
5. Start the game once. This creates `config/thaumicforever.cfg` and the
   configuration files used by the embedded research system.
6. Before creating a permanent world, review the world-generation, research,
   Mystic Slots and Void Trader settings.


## Systems included in Thaumic Forever

These features do not require separate addon jars:

| System | What it adds |
| --- | --- |
| TC4 Research (Old Research) | Research Notes, aspect puzzles, Old Research Tables |
| Research Scrolls (TC3 Research) | `scroll_p`, `scroll_o` and `scroll_c`, completed in the Double Table |
| Mystic Slots | Research-unlocked Bauble slots and configurable category mappings |
| Aura infrastructure | Aura nodes, node jars, stabilizers, transducers, primal aura and converters |
| Golemancy | New golem cores, control seals, Big Jars and automated research support |
| Void Trader | Personal Void access, scheduled offers and configurable custom requirements |
| World generation | Ores, Aura Clouds, Hilltop Stones, Totems, Thaumic Houses and Taiga Maze content |

`Enable Old Research` is enabled by default and changes affected Thaumcraft
research stages to use TC4-style Research Notes. Set it to `false` if you want
the original Thaumcraft research progression. See [Getting Started](Getting-Started)
and [Configuration](Configuration) before changing this on an existing server.

## Optional integrations

Integrations are conditional. The related recipes, research or compatibility
behavior are registered only when the required mod is detected.

| Mod | Mod ID | Added compatibility |
| --- | --- | --- |
| Botania | `botania` | Manasteel, Elementium and Terrasteel wand caps; Livingwood and Dreamwood rods; Botania Alchemy |
| Blood Magic | `bloodmagic` | Alchemical wand cap and Blood Rod |
| Embers Rekindled | `embers` | Dawnstone wand cap, Archaic Rod and Embers Alchemy |
| Aetherworks | `aetherworks` | Aether Ore recipe through the Embers alchemy branch |
| Soot | `soot` | Sulfur Ore recipe through the Embers alchemy branch |
| Immersive Engineering | `immersiveengineering` | Immersive Alchemy and an alternative Steel recipe |
| Industrial Upgrade | `industrialupgrade` | Native clusters, Industrial Alchemy, machine components and solar-panel recipes |
| Applied Energistics 2 | `appliedenergistics2` | Certus Quartz clusters and quartz alchemy |
| Astral Sorcery | `astralsorcery` | Astral Alchemy and Collector Crystal infusion and cap|
| Thaumic Additions: Reconstructed | `thaumadditions` or `thaumicadditions` | Wand components, Primal research and the Primordial Guardian |
| Thaumic Attempts | `thaumicattempts` | Paradox aspect compatibility |
| Thaumic Bases | `thaumicbases` | Thauminite wand cap, Thauminite processing and Ender Leaves drops |
| Planar Artifice | `planarartifice` | Alkimium and Bismuth wand caps, Alkimium Aquareia and Alkimium Ichorous Smelters, and aspect compatibility |
| Thaumic Tinkerer Unofficial / KAMI | `thaumictinkerer` or `kami` | Ichorium wand cap, Ichorcloth Rod and Ichorous Smelter support |
| Thaumic Augmentation | `thaumicaugmentation` | Impetus support, focus compatibility and research integration |
| Thaumic Concilium | Detected through its entities | Trade Seal support for Thaumaturges |
| Crimson Revelations | Detected through its entities | Additional Overgrown Taintacle drop support |
| Scape and Run: Parasites | `srparasites` | Guardian Mannequin adjustments for parasite modpacks |
| Thaumic RoTa | `thaumrota` | Tainted-node support in additional tainted biomes |

For details and integration-specific prerequisites, see [Integrations](Integrations).


## Baubles compatibility

Thaumcraft requires Baubles. Thaumic Forever supports the normal Baubles API,
but its Mystic Slots expansion targets the original Baubles implementation.
When a fork such as BaublesEX or Bubbles is detected, only the Mystic Slots
expansion is disabled.

If Bauble items exist but extra slots do not appear:

1. Confirm that Baubles is installed and working for Thaumcraft.
2. If a Baubles fork is installed, replace it with the original Baubles mod;
   Mystic Slots are disabled automatically for BaublesEX and Bubbles.
3. Check `Enable Mystic GUI Button` in the `Mystic Slots` config category.
4. Check `Immediate Slots` and `Category Slots` mappings.
5. Restart the server after changing the configuration.

See [Mystic Slots](Mystic-Slots) for the slot mapping rules.

## Important configuration

The main file is:

`config/thaumicforever.cfg`

The settings most likely to affect installation or compatibility are:

| Option | Purpose |
| --- | --- |
| `Enable Old Research` | Enables the embedded TC4 Research integration. When false, affected Thaumcraft research returns to its normal progression. |
| `Enable Old Research Only` | Uses Research Notes as the primary gate and removes standard Observation/Theory requirements where supported. |
| `Enable Mystic GUI Button` | Shows or hides the button used to open the Mystic Slots interface. |
| `Immediate Slots` | Defines Bauble types available immediately. |
| `Category Slots` | Maps completed research categories to additional Bauble types. |
| `Trade Items` | Adds custom items to the Void Trader's existing offer pool. |
| `Default Trade Price` | Sets the default coin price for custom offers without an explicit requirement. |
| `Trade Prices` | Overrides a built-in or custom offer with a coin price or a full list of item requirements. |
| World-generation settings | Control ore, structure, node and maze generation chances. |

World-generation changes apply to newly generated chunks. Changing a chance
does not retroactively create structures or ores in terrain that has already
been explored.

## Common problems

| Symptom | What to check |
| --- | --- |
| Crash or mixin errors during startup | Confirm that MixinBooter is installed and compatible with Forge 1.12.2. |
| Thaumcraft or Forge dependency error | Use Thaumcraft `6.1.BETA26` and Forge `14.23.5.2820+`. |
| The wrong Old Research system is active | `oldresearch`/OldResearch Reborn takes priority automatically. Remove it and enable `Enable Old Research` if you want Thaumic Forever's embedded system instead. |
| Research stages do not require notes | `Enable Old Research` may be false, or the server configuration may override the client setting. |
| Mystic Slots button or slots are missing | Check whether a Baubles fork is installed. Mystic Slots are disabled for BaublesEX and Bubbles; use the original Baubles mod, check the Mystic Slots settings and restart the server. |
| Optional recipe is missing | Install the integration mod with the expected mod ID, then check the research prerequisites and JEI. |
| A recipe references an unavailable item | The recipe belongs to an optional integration that is not installed or uses a different mod version. |
| No ores, nodes or structures appear | Travel to new chunks and check the relevant generation settings. Existing chunks are not retroactively populated. |
| Server and client disagree about content | Compare Forge, Thaumcraft, Thaumic Forever and all content-providing integration versions on both sides. |

JEI can help locate recipes, but research prerequisites, scans, loot sources
and Void Trader offers are documented in the relevant wiki pages and may not
appear as ordinary crafting recipes.
