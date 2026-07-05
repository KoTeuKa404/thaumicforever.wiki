# Aura, Nodes and Totems

Thaumic Forever adds a primal aura layer and several machines for moving, stabilizing, storing and converting aura.

## Primal aura

Primal aura uses six primal types:

| Primal | Thaumcraft aspect |
|---|---|
| Ignis | Fire |
| Terra | Earth |
| Aer | Air |
| Aqua | Water |
| Ordo | Order |
| Perditio | Entropy |

Some machines work directly with primal aura. Others accept centivis or ordinary Thaumcraft aura and convert it.

## Primal Aura Converter

The **Primal Aura Converter** accepts centivis and turns it into primal aura in the current chunk.

| Value | Amount |
|---|---:|
| Buffer per primal | 4000 CV |
| Conversion rate | 100 CV = 1 aura |
| Max conversion | 2 aura/tick per primal |

If it receives a compound aspect, it decomposes the aspect recursively into primal components.

## Crystallizer

The **Crystallizer** can use either:

- 200 CV of a buffered aspect, or
- surplus primal aura in the current chunk

to create a Thaumcraft crystal.

Aura mode requires surplus aura above the chunk's base value. It uses 4 primal aura and waits 40 ticks per operation.

## Aura Totems

Aura Totems move aura rather than creating it from nothing.

| Totem | Meaning |
|---|---|
| Push Totem | Pushes aura outward. |
| Pull Totem | Pulls aura inward. |
| Pole Outer | Aura totem pole variant. |
| Pole Inner | Aura totem pole variant. |
| Pole Pure / Stable | Stable/pure pole variant. |

Recipes are unlocked through **AURATOTEMS**.

## Nodes

| Block/item | Use |
|---|---|
| Jarred Node | Stores/carries a node. |
| Big Jar | Larger jar system connected to node/mind storage. |
| Node Stabilizer | Stabilizes aura nodes. |
| Advanced/Buffed Node Stabilizer | Stronger stabilizer made through infusion. |
| Node Transducer / Node Charger | Sends centivis/aspect energy into compatible machines. |
| Node Magnet | Infusion item that interacts with nodes and aura movement. |
| Node Summon Creative | Creative node item. |

## Node-bound Thaumcraft aura mode

The config contains an experimental mode where ordinary Thaumcraft Vis is controlled by nearby Thaumic Forever aura nodes.

Default values:

| Setting | Default |
|---|---:|
| Enable Node Bound Thaumcraft Aura | false |
| Radius | 4 chunks |
| Vis per node strength | 18 |
| Drain when no node supports a chunk | 0.5 |

## Primal aura to ordinary Vis

By default, primal aura can refill ordinary Thaumcraft Vis.

Important rule:

- conversion stops when any primal aspect is below 40% of its base amount

This prevents the system from fully draining primal aura below a safe threshold.

## Sinister nodes and Eerie biome

By default, sinister nodes can spread the Eerie biome over time.

This can interact with the Eerie biome spawn rules, where additional hostile mobs can appear.
