# Aura Nodes and Primal Aura

Thaumic Forever reintroduces physical aura nodes and adds a separate Primal Aura system based on the six primal aspects: Ignis, Terra, Aer, Aqua, Ordo and Perditio.

## Research progression

The aura and node system starts with Aura and Nodes (`VISAURA`). This research introduces aura nodes, primal aura and the basic rules for observing and extracting energy from nodes.

Main progression:

Aura and Nodes (`VISAURA`) to Aura Node (`AURANODE`)

After Aura Node (`AURANODE`), the node branch expands into several directions:

| Research | Unlocks |
| --- | --- |
| Node Stabilizers (`STABILIZER`) | Basic Node Stabilizer for safely holding and controlling nodes. |
| Advanced Node Stabilizers (`BUFFSTABILIZER`) | Advanced Node Stabilizer and Port-based aspect extraction. |
| Node in a Jar (`NODEJAR`) | Capturing aura nodes inside a jar for transport. |
| Node Attraction (`NODEMAGNET`) | Moving aura nodes by attracting them with a Node Magnet. |
| Node Transducer (`TRANSDUCER`) | Converting stabilized nodes into Energized Nodes. |
| Singular Aura Node (`PRIMALNODE`) | Advanced primal-node interaction using primordial energy. |

Related aura technologies branch from the same system:

| Research | Unlocks |
| --- | --- |
| Aura Totems (`AURATOTEMS`) | Aura Totems for moving or balancing Primal Aura between chunks. |
| Essentia Crystallization (`ESSENTIACRYSTALCONVERTER`) | Crystallizer mechanics connected to aura and crystal conversion. |
| Primal Aura Converter (`PRIMALAURACONVERTER`) | Conversion between primal centivis and Primal Aura. |
| Basic Thaumaturgy (`BASETHAUMATURGY`) | Wand and thaumaturgy-related systems based on aura nodes. |
| Wand Charging Array (`WANDCHARGE`) | Wand charging infrastructure using advanced node and centivis systems. |

Some researches are hidden and appear only after the required parent researches, scans, items or crafting steps are completed.

## Primal Aura

Primal Aura is stored per chunk as six independent aspect values. Each biome has its own natural balance, so some aspects are more common in certain areas than others.

Primal Aura slowly regenerates toward its local base values. Aura nodes can influence this regeneration: a node rich in certain aspects helps the surrounding primal aura recover more strongly toward those primal roots.

## Ordinary Thaumcraft vis

By default, Primal Aura can help refill ordinary Thaumcraft vis. This conversion stops when any primal aspect drops below 40% of its base value, preventing the primal aura from being completely drained.

The config also includes an experimental node-bound aura mode. When enabled, ordinary Thaumcraft vis is controlled more directly by nearby Thaumic Forever aura nodes instead of being freely restored from Primal Aura.

## Aura Clouds

Aura Clouds are rare surface aura entities that are normally visible through Aquareia Goggles. They gradually restore ordinary Vis around themselves and periodically remove a small amount of Flux from their own chunk.

Using an empty Thaumcraft Phial on an Aura Cloud creates a Phial of Aura. Normal attacks do not damage the cloud. To destroy one, hit it with either **Alumentum** or a **Causality Collapser**.

## Aura Nodes

Aura nodes are physical magical entities found in the world. Each node stores one or more aspects and has a size based on the total amount of aspects inside it.

Nodes can regenerate their stored aspects over time, interact with nearby nodes and be used as sources of magical energy. Wands, staves and scepters can be charged from nodes by drawing their stored aspects and converting them into primal charge.

## Node types

| Node type | Description |
| --- | --- |
| Normal | The common node type. It usually contains 1-3 random aspects and can slowly support local aura. |
| Pure | Contains Life or Aura aspects. It can purify flux and spread Magical Forest biome nearby. |
| Sinister | Contains Darkness or Undead aspects. It can spread Eerie biome when enabled in config and may attract hostile creatures. |
| Hungry | Contains Void. Pulls in items and living entities, damages nearby creatures, consumes blocks and absorbs their aspects. |
| Tainted | Corrupted node type. Adds flux, may spawn taint seeds and can corrupt nearby biomes into tainted variants. |
| Unstable | Volatile node type. Can lose aspects over time and spawn wisps based on its stored aspects. |

## Node regeneration types

Nodes also have a regeneration subtype. This is separate from the main node type.

| Regeneration type | Meaning |
| --- | --- |
| Bright | Faster regeneration. |
| Normal | Standard regeneration. |
| Pale | Slower regeneration. |
| Fading | Does not regenerate naturally. |

## Stabilizers

The Node Stabilizer holds a node above it and makes it safer to work with. It prevents dangerous node interactions, can stop unstable behavior, and may slowly improve a fading node.

The stabilizer does not fully drain the node, but it reduces the node's regeneration speed. A redstone signal disables the stabilizer.

The Advanced Node Stabilizer is a stronger version. It can protect the node more reliably, allows more controlled aspect extraction, and works with Ports for automation.

## Node Transducer and Energized Nodes

The Node Transducer works with a stabilized node and converts it into an Energized Node.

An Energized Node no longer works like a normal aura node. It no longer stores or regenerates vis for direct wand charging. Instead, it produces centi-vis output for compatible relay and charging systems.

## Node in a Jar

Aura nodes can be captured using the Node in a Jar structure. Build the jar structure around a node and apply Salis Mundus to contain it.

A jarred node can be picked up, moved and placed elsewhere. While inside the jar, the node is dormant and cannot be used normally. Capturing a node can damage it, so rare nodes should be handled carefully.

## Node Magnet

The Node Magnet is used to move aura nodes by pulling the nearest unstabilized node within 32 blocks toward itself.

While active, the magnet uses charge restored from the local vis aura. Larger nodes move more slowly, making them harder and riskier to relocate.

Moving nodes this way is unsafe. The process can release flux near the dragged node or spawn wisps based on the node's aspect. Nearby wisps become hostile, usually targeting the magnet's owner, or the magnet itself if no owner is available.

The magnet is fragile and can break if it is pushed or moved too violently. The owner can pick it back up by sneaking and right-clicking it.

## Primal Node

The Singular Aura Node (`PRIMALNODE`) research unlocks advanced interaction between aura nodes and primordial energy.

Using primordial power on a node can improve or alter its aspect composition and regeneration behavior, but the process is unstable and can release flux or cause dangerous side effects.

## Primal Aura Converter and Crystallizer

The **Primal Aura Converter** turns centi-vis received through a Port into Primal Aura in the current chunk.

## Crystallizer

The Crystallizer creates vis crystals from supplied CV or surplus local Primal Aura.

When CV is provided through a Port, the Crystallizer stores it by aspect and condenses it into a matching vis crystal once enough CV has been collected.

If no usable CV is available, the Crystallizer switches to local Primal Aura mode. In this mode, it looks for the strongest primal aspect above the chunk's natural base level, drains part of that surplus, and creates the matching primal vis crystal.

Crystals are inserted into the inventory in front of the block. If no valid inventory is available, they are dropped into the world.

## Safety advice

* Do not place Hungry, Sinister or Tainted nodes near a base.
* Be careful when moving nodes with a Node Magnet.
* Do not break energized node setups while they are active.
* Monitor all six primal aura values, not only total aura.
