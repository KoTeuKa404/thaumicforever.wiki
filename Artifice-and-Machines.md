# Artifice and Machines

Thaumic Forever's machines are not one progression line. Some process items, some move aura, and some are endpoints for a CV (centi-vis) network. Several blocks also work as parts of a larger installation, so check the relevant section before placing them.

## Machine and utility index

The index is sorted alphabetically. Some entries are infrastructure or dungeon utilities rather than standalone machines.

| Machine or block | Function |
| --- | --- |
| Advanced Node Stabilizer | Protects a node while allowing controlled draining and CV/essentia output through a Port. |
| Alkimium Aquareia Smelter | High-capacity, fluxless smelter for Planar Artifice setups. |
| Alkimium Ichorous Smelter | Very fast, fluxless smelter with a standard-sized reservoir for Planar Artifice setups. |
| Anti-Flight Stone | Disables non-creative flight in its area. Its in-game name is Unflight Stone. |
| Arcane Turret | Uses a focus lens to automatically cast at selected target types. |
| Arcane Workbench Wand Charger | Charging array for wands mounted with an Arcane Workbench. It can use a CV feed through Ports. |
| Aquareia Smelter | Fluxless smelter with three times the normal essentia capacity. |
| Aura Totem | Pushes or pulls a selected primal aura between inner and outer chunk zones. |
| Balanced CV Generator | Converts a Balanced Crystal Shard into an equal CV stream for all six primal aspects. |
| Big Jar | Centralized Mind essentia and experience storage used by nearby devices, such as the Great Research Table. |
| Compressor | Presses ingots into matching plates. `MECHANISM` essentia speeds up processing. |
| Crystallizer | Converts surplus primal aura and CV into primal vis crystals. |
| CV Defender | Builds a CV-powered defensive dome that intercepts hostile projectiles, magic, block effects, and explosions. |
| CV Essentia Converter | Converts aspect-preserving CV into essentia and sends it to an essentia network. |
| Decoy Mannequin | Stationary decoy that attracts hostile mobs. |
| Deconstruction Table | Breaks items with aspects into Knowledge Fragments. |
| Flight Stone | Grants flight while players remain inside its area. |
| Flux Scraper | Periodically removes a small amount of flux or vis from the local aura. |
| Great Research Table | Processes unfinished research notes with Scribing Tools and support from a nearby Big Jar. |
| Ichorous Smelter | Very fast, fluxless smelter with a small reservoir. Requires the Ichor material/integration. |
| Mattery Duplicator | Replicates crafting results using Mattery essentia. Recipes may also require vis and primal aura. |
| Node in a Jar | Captures and preserves an aura node in a dormant state. |
| Node Stabilizer | Prevents a node from draining nearby nodes and helps stabilize it at the cost of regeneration speed. |
| Node Transducer | Converts a stabilized aura node into an energized CV source. |
| Obsidian Totem | Structure-related totem block used by the Obsidian Totem content. |
| Port | CV and aspect-network interface used to connect generators, transducers, converters, and other devices. |
| Primal Aura Converter | Converts incoming primal CV into primal aura in the current chunk. |
| Primal Dioptria | Displays a selected primal aura or flux map for the surrounding 13 by 13 chunk area. |
| Primordial Guardian | Provides temporary death denial through Primordial Pearls, but requires constant essentia and can destabilize nearby aura. |
| Redstone Ticker | Generates changing redstone power at short random intervals. |
| Temporal Accelerator | Strongly accelerates nearby ticking tile entities. |
| Time Stone | Accelerates nearby ticking tile entities in a small area. |
| Void Beacon | Uses essentia and nearby flux rifts to produce configured outputs into adjacent inventories. |
| Void Chest | Shared void-linked storage. Chests can be linked with a name tag. |
| Wand Recharge Pedestal | Recharges a wand or other compatible caster from a CV supply or a nearby suitable aura source. |

## Big Jar and the Great Research Table

The Big Jar is more than a large xp container. It acts as a centralized resource hub for machines that need preserved thought and experience.

- A Big Jar stores `Mind` essentia and absorbs nearby experience orbs.
- Each brain increases the jar's capacity and working reserve. It supports up to six brains, for a maximum of 600 Mind essentia and 12,000 stored experience.
- The jar can be connected to an essentia transport network, so Mind essentia can be supplied without manually filling it.
- A Great Research Table searches for a nearby Big Jar and uses its brains and stored experience to process unfinished research notes. More brains improve the work rate, but the table still consumes ink from Scribing Tools.
- The Big Jar is therefore best placed as shared infrastructure near the Great Research Table and any other compatible essentia equipment, rather than treated as a normal single-purpose jar.

The Great Research Table is made by combining an Old Research Table and a Greatwood Table. It requires Scribing Tools and an unfinished research note; the Big Jar supplies the additional processing support.

## CV network: sources, routing, and converters

CV is the transport form of primal aura used by several advanced machines. A Port is the connection point between sources and consumers. Ports can be linked over distance with an Essentia Resonator and configured for a compatible aspect network.

### Balanced CV Generator

Insert a Balanced Crystal Shard and connect an adjacent Port. The generator supplies 12 CV per tick for each of the six primal aspects. One shard contains 1,200 CV per aspect and lasts about five seconds at full output. Aspect-sensitive devices can use the individual streams, while universal devices receive their combined flow.

### Node Transducer

The Node Transducer uses a stabilized aura node as a finite CV source. Place a Node Stabilizer below the node, place the transducer in the required vertical arrangement, and apply a redstone signal to begin conversion. The node consumes its stored aspects during the process and becomes an Energized Node. Its output is finite and depends on the aspects available when it is converted; route that output through a Port.

Do not interrupt an active transducer setup casually. Removing the signal or breaking equipment can leave the energized node depleted and may cause an overload, flux, or node loss.

### CV Essentia Converter

The CV Essentia Converter is an endpoint for an aspect-preserving CV network. It converts 100 CV into one unit of the same aspect as essentia, then sends the result to a compatible container or pipe. Place a Port above it and link that Port to the CV network with an Essentia Resonator.

### Primal Aura Converter

The Primal Aura Converter turns incoming primal CV back into primal aura in the current chunk. It is useful for maintaining aura reserves, but it does not replace a CV source: it needs a generator or energized node connected through the network.

### CV Defender

The CV Defender creates a spherical defensive field around itself. It requires universal CV through a Port and Praemunio essentia from a compatible essentia network. The field scales from a four-block minimum to a twelve-block maximum according to the recent CV supply.

The field can intercept hostile projectiles, magic, block-changing effects, and explosions that cross its boundary. Each interception consumes CV and Praemunio. If Thaumic Augmentation is installed, the defender also requires an active Impetus connection for its defensive actions.

## Aura Totems, stabilizers, and transducers

### Aura Totems

Aura Totems reshape primal aura between chunk zones rather than charging items directly.

- **Aura Totem: Push** moves the selected primal aura from the inner zone to a random chunk in the outer zone.
- **Aura Totem: Pull** moves it from the outer zone into a random chunk in the inner zone.
- **Inner Poles** expand the central working zone.
- **Outer Poles** expand the reachable outer zone and provide more possible destinations.
- **Pure Poles** reduce the chance that a transfer becomes flux instead of expanding the radius.

The totem is charged by right-clicking it with a vis crystal. One crystal supplies 500 pulses, and the aspect inside the crystal determines which primal aura is moved.

### Node Stabilizer

A basic Node Stabilizer is placed below an aura node. While active, it prevents the node from draining nearby nodes and can stabilize an unstable node. It consumes energy from the node and reduces its regeneration rate, so it is not a free improvement. A redstone signal disables it.

### Advanced Node Stabilizer

The Advanced Node Stabilizer protects a node from being drained while still allowing it to drain nearby nodes. It has stronger stabilization behavior and can be used with a Port beneath it to channel the node's CV or aspects into connected pipes, jars, and containers. Link the Ports with an Essentia Resonator and avoid draining the node too far, because an overloaded setup can damage or remove it.

### Node Transducer and Port arrangement

The Node Transducer, Node Stabilizer, and Port form the main node-powered CV installation. The stabilizer keeps the source controlled, the transducer creates the energized CV output, and the Port distributes that output to converters, defenders, rechargers, or other compatible devices.

## Smelters

All of the specialized smelters are fluxless while operating, but they solve different problems:

- **Aquareia Smelter** keeps the normal processing rate, returns all extracted essentia, and stores three times as much essentia as a common smelter. It is designed for long runs and can use alembics and bellows.
- **Ichorous Smelter** processes essentia several times faster than a common smelter, but has only a standard-sized reservoir. Empty it regularly. It is available only when the Ichor material or required integration is present.
- **Alkimium Aquareia Smelter** keeps the large Aquareia reservoir and fluxless operation while fitting into Planar Artifice processing. It works at the ordinary rate and can be improved with bellows.
- **Alkimium Ichorous Smelter** keeps the smaller reservoir of the Ichorous design but provides much higher processing speed. It also requires the relevant Planar Artifice and Ichor content.

## Primal Dioptria

The Primal Dioptria displays a map of the selected primal aura in the surrounding 13 by 13 chunk area. Right-click it with a Thaumcraft primal crystal to select the aspect; the previous crystal is returned to the player's inventory. Right-clicking with an empty hand switches between primal vis and Thaumcraft flux. The center cell reports its value to a comparator.

## Wand charging

The Arcane Workbench Wand Charger is an integrated charging array intended to work with an Arcane Wand Workbench. It can draw from suitable local aura conditions or from a CV network through Ports.

The Wand Recharge Pedestal is the direct-use version: insert a wand or compatible caster to recharge it, then retrieve it when the charge is restored. It can use incoming primal CV and nearby compatible aura sources, making it useful at the end of a CV network.

## Primordial Guardian

The Primordial Guardian is an optional late-game apparatus provided when the required Thaumic Additions content is installed. It grants temporary death denial through Primordial Pearls, but it must be continuously supplied with essentia. Misuse can destabilize nearby aura, so it belongs in a controlled endgame installation rather than beside an unprotected node.

## General requirements

Machine behavior depends on the block. Depending on the device, the installation may require essentia, vis, primal aura, CV, redstone, a Port, an Essentia Resonator, or a compatible integration mod. A Port is a connector, not a universal battery: the source must still provide enough CV for the connected devices.
