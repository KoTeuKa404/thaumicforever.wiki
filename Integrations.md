# Integrations

Thaumic Forever supports several optional mods, adding new recipes, research, materials and mechanics when those mods are installed.


## Core and interface compatibility

| Mod | Status | Integration |
| --- | --- | --- |
| Baubles | Required by Thaumcraft | The original implementation enables Thaumic Forever's Mystic Slots; compatible forks can provide normal Baubles slots but disable Mystic Slots. |
| JEI | Recommended | Displays recipes and adds recipe support for Thaumic Forever machines. |
| Thaumic JEI | Supported | Thaumic Forever's Arcane Wand Workbench recognizes its Arcane Crafting recipe categories. |
| GroovyScript | Optional | Allows modpack creators to configure parts of the built-in Old Research system. |

## Baubles compatibility

Thaumcraft requires the Baubles API. Thaumic Forever's Mystic Slots expansion
works only with the original `Baubles` implementation. See [Mystic Slots](Mystic-Slots)
for the slot and research mapping details.

Baubles forks and replacements such as BaublesEX and Bubbles are detected, but
only the Mystic Slots expansion is disabled. Normal Baubles slots, Bauble items
and Thaumcraft remain available.


## JEI integration

JEI is strongly recommended because Thaumic Forever adds many crafting, infusion, crucible and machine recipes.

The integration adds:

* a recipe category for the Deconstruction Table;
* recipe transfer support for the Arcane Wand Workbench;
* the Arcane Wand Workbench and its Charger as compatible Arcane Crafting catalysts;
* compatibility with common Thaumcraft and Thaumic JEI recipe category IDs.

## Content integrations

| Mod | Mod ID | Added compatibility |
| --- | --- | --- |
| Botania | `botania` | Botania wand caps and rods, as well as Botania Alchemy. |
| Blood Magic | `bloodmagic` | Blood Magic wand cap and rod. |
| Embers Rekindled | `embers` | Dawnstone wand cap, Archaic wand rod and Embers Alchemy. |
| Aetherworks | `aetherworks` | Additional Embers Alchemy recipe for Aether Ore. |
| Soot | `soot` | Additional Embers Alchemy recipe for Sulfur Ore. |
| Immersive Engineering | `immersiveengineering` | Immersive Alchemy and an alternative method of obtaining Steel. |
| Industrial Upgrade | `industrialupgrade` | Native clusters, alchemy, machine components and advanced solar-panel recipes. |
| Applied Energistics 2 | `appliedenergistics2` | Certus Quartz clusters and quartz alchemy. |
| Astral Sorcery | `astralsorcery` | Astral Alchemy and a Collector Crystal infusion recipe. |
| Thaumic Additions: Reconstructed | `thaumadditions` or `thaumicadditions` | Wand components, new Primal research and the Primordial Guardian. |
| Thaumic Attempts | `thaumicattempts` | Paradox aspect compatibility. |
| Thaumic Bases | `thaumicbases` | Thauminite wand cap, Thauminite plate processing and Ender Leaves drops. |
| Planar Artifice | `planarartifice` | Alkimium and Bismuth wand caps, Alkimium Aquareia and Alkimium Ichorous Smelters, and aspect compatibility. |
| Thaumic Tinkerer Unofficial / KAMI | `thaumictinkerer` or `kami` | Ichorium wand cap, Ichorcloth wand rod and Ichorous Smelter support. |
| Thaumic Augmentation | `thaumicaugmentation` | Impetus support, focus compatibility and research integration. |
| Thaumic Concilium | Detected through its entities | Trade Seal support for Thaumaturges. |
| Crimson Revelations | Detected through its entities | Adds a special drop to the Overgrown Taintacle. |
| Scape and Run: Parasites | `srparasites` | Adjusts Guardian Mannequins for the higher combat scale of parasite modpacks. |
| Thaumic RoTa | `thaumrota` | Tainted-node compatibility with additional tainted biomes. |

## Botania

Botania adds several materials to the modular wand system.

### Wand caps

* Manasteel Cap
* Elementium Cap
* Terrasteel Cap

### Wand rods

* Livingwood Rod
* Dreamwood Rod

Livingwood and Dreamwood rods can regenerate wand charge over time. Their behavior depends on the rod and the surrounding environment.

Botania Alchemy also adds a crucible method for creating a Black Lotus.

## Blood Magic

Blood Magic adds:

* Alchemical Cap;
* Blood Rod.

The recipes support different registry variants of the Weak Blood Orb and Apprentice Blood Orb used by Blood Magic versions for Minecraft 1.12.2.

The Blood Rod can convert part of the wielder's health into wand charge.

## Embers Rekindled

Embers adds:

* Dawnstone Cap;
* Archaic Rod.

The Archaic Rod slowly restores its stored charge and works especially well in hot environments.

The Embers Alchemy (`EMBERSALKIMIA`) research also provides alchemical compatibility with Embers addons.

### Aetherworks

When Aetherworks is installed, Embers Alchemy gains a crucible recipe for Aether Ore.

### Soot

When Soot is installed, Embers Alchemy gains a crucible recipe for Sulfur Ore.

## Immersive Engineering

The Immersive Alchemy (`IMMERALKIMIA`) research adds an alternative crucible method for obtaining Steel.

The recipe accepts Steel through the Ore Dictionary, allowing it to work with compatible Steel Ingots registered by other mods as well.

## Industrial Upgrade

It adds:

* Chromium Native Clusters;
* Iridium Native Clusters;
* cluster smelting into Industrial Upgrade metals;
* an alchemical method for obtaining Uranium Ore;
* Thaumium Core;
* Void Core;
* advanced Industrial Upgrade solar-panel recipes;
* additional smelting bonuses for supported Industrial Upgrade materials.

Thaumium Core and Void Core are integration-only crafting components and are not used by standalone Thaumic Forever recipes.

The related content is unlocked through Industrial Alchemy (`IUALKIMIA`), displayed as **Industrial Alchemy**.

## Applied Energistics 2

Applied Energistics 2 adds:

* Certus Quartz Native Clusters;
* Charged Certus Quartz Native Clusters;
* smelting results for both cluster types;
* a crucible method for creating Certus Quartz.

The cluster system provides an additional thaumaturgical way to process AE2 quartz materials.

## Astral Sorcery

The Astral Alchemy (`ASTRALALKIIA`) research adds Astral Sorcery alchemy.

It includes crucible methods for creating:

* Aquamarine;
* Starmetal Ore;
* Marble.

The integration also adds an infusion recipe for a Collector Crystal using Astral Sorcery materials.


## Thaumic Additions: Reconstructed

Thaumic Additions: Reconstructed uses the mod ID `thaumadditions`.

### Wand components

* Mithrillium Cap
* Adaminite Cap
* Mithminite Cap
* Adaminitewood Rod

### Primordial Guardian

The integration adds Primordial Guardian (`PrimordialGuardian`) research to the Primal category and enables the Primordial Guardian block.

The Guardian stores Caeles essentia and uses Primordial Pearls to grant a player one-use protection from death.

When the protection activates:

* the player's death is prevented;
* the player is restored to full health;
* the stored protection is consumed.

Primordial Guardian research can also appear among Primal research scrolls.

## Thaumic Attempts

Thaumic Attempts uses the mod ID `thaumicattempts` and provides the Paradox
aspect. Thaumic Forever recognizes it in the aura-node configuration; it is
excluded from newly generated nodes by default through `Aura Node Aspect
Blacklist`.

## Thaumic Bases

Thaumic Bases adds the Thauminite Cap to the modular wand system.

The Compressor also gains direct support for:

* Thauminite Ingots;
* Thauminite Plates.

Thaumic Bases Ender Leaves gain a chance to drop an Ender Pearl when broken.

## Planar Artifice

Planar Artifice adds:

* Alkimium Cap;
* Bismuth Cap;
* Alkimium Aquareia Smelter;
* Alkimium Ichorous Smelter.

Thaumic Forever also recognizes Planar Artifice aspects in compatible infusion
and time-related recipes. The two Alkimium smelter variants adapt the addon
Aquareia and Ichorous smelters to Planar Artifice materials.

The integration requires a Planar Artifice version containing the expected
Alkimium and Bismuth materials and smeltery blocks. If those items are
unavailable, the affected recipes are not registered.

## Thaumic Tinkerer and KAMI

Thaumic Forever can add:

* Ichorium Cap;
* Ichorcloth Rod;
* Ichorous Smelter support.

The compatibility system first searches for matching Ore Dictionary entries and then checks known Thaumic Tinkerer KAMI materials.

The Ichorous Smelter is registered when a supported Ichor or Ichorium material
is available. Both Thaumic Tinkerer Unofficial and KAMI materials are
recognized, and custom materials can be supplied through the configuration.

Custom Ichor materials can be specified in the configuration:

```properties
Ichor Nugget Item=thaumictinkerer:kamiresource@5
Ichor Cloth Item=thaumictinkerer:kamiresource@4
