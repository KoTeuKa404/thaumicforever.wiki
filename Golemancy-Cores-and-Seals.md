# Golemancy, Cores and Seals

Thaumcraft golems use separate upgrade systems:

- **Cores** are installed directly into a golem and change its abilities.

A golem can have only one core installed at a time. Right-click the golem with
a core to install it. Sneak-right-click with another core replaces the current
one. Seals are placed on blocks or surfaces and then configured through their
seal GUI.

## Golem cores

All cores below are installed on the golem body and are mutually exclusive.
Seven of them are crafted through the `GOLEMSCORE` research; the Primal core
is a separate late-game offer.

| Core | Registry ID | Effect |
| --- | --- | --- |
| Golem Core: Arcane | `thaumicforever:golem_core_arcane` | Enables arcane automation and is required for the Arcane Caster seal. |
| Golem Core: Experience | `thaumicforever:golem_core_experience` | Pulls nearby experience orbs into the golem and converts them into rank experience for Smart golems. A glass bottle can recover stored experience. The core works up to rank 10. |
| Golem Core: Flux Filter | `thaumicforever:golem_core_filter` | Slowly removes flux from the aura of the chunk where the golem is standing: 1 flux every 40 ticks. |
| Golem Core: Goliath | `thaumicforever:golem_core_goliath` | Makes the golem 50% larger, increases health by 30% and armor by 15%, and reduces normal incoming damage. |
| Golem Core: Iron Skin | `thaumicforever:golem_core_ironskin` | Increases armor by 60% and improves resistance to normal damage. |
| Golem Core: Primal | `thaumicforever:golem_core_primal` | Adapts between Terra, Ignis, Aqua, Aer, Perditio and Ordo. It can suppress matching threats; Ordo adaptation blocks projectile damage. This core is sold by the Void Trader rather than crafted through `GOLEMSCORE`. |
| Golem Core: Swift | `thaumicforever:golem_core_swift` | Increases movement speed by 50%. |
| Golem Core: Vis | `thaumicforever:golem_core_vis` | Slowly restores the chunk's vis up to its natural aura level: up to 1 vis every 40 ticks. |

### Choosing a core

- Use **Goliath** or **Iron Skin** for guards and golems that are expected to
  take damage.
- Use **Swift** for transport, collection or task-area golems.
- Use **Experience** on a Smart golem near a mob farm or other XP source.
- Use **Flux Filter** in a contaminated workshop chunk.
- Use **Vis** in a workshop that regularly spends aura but should recover it
  naturally over time.
- Use **Arcane** only when the golem must operate the Arcane Caster seal.
- Use **Primal** as an endgame defensive core for dangerous environments.

## Control seals

| Seal | Research | Function |
| --- | --- | --- |
| Control Seal: Arcane Caster | `SEALARCANECASTER` | Uses a carried wand or caster gauntlet with a focus. It can target enemies, friendly entities, animals or players through its toggles. Requires a Golem Core: Arcane. |
| Advanced Control Seal: Fishing | `GOLEM_CORE_FISH` | Lets a golem fish near water and collect fishing loot. The advanced version adds fish, junk and treasure toggles, item filters and an optional redstone pulse after a catch. |
| Advanced Control Seal: Crystal Refill | `SEAL_GOLEM_CORE_ESSENTIA` | Monitors an Arcane Workbench and requests the correct Aer, Terra, Ignis, Aqua, Ordo and Perditio crystals when slots are empty or incomplete. |
| Advanced Control Seal: Trade | `SEALTRADE` | Automates supported merchant trades using payment items supplied through golem logistics. It can repeat trades and match NBT. |
| Advanced Control Seal: Use | Addendum to `SEALUSE` | Extends the normal Use seal with repeat tasks, redstone activation and an option to use only on empty or replaceable targets. |

## Fishing seals

The basic Fishing seal must be placed on or next to water. It creates fishing
tasks and uses the vanilla fishing loot tables. It requires a golem with Scout
and Deft traits.

The advanced Fishing seal keeps the same water requirement but adds:

- separate toggles for fish, junk and treasure;
- a nine-slot whitelist/blacklist item filter;
- an optional redstone pulse after a successful catch;
- a small chance of catching a Golden Fish.

## Crystal Refill seal

The Crystal Refill seal is placed on an Arcane Workbench. It checks all six
primal crystal slots and requests the matching crystal type through golem
provisioning. A golem carrying the correct crystals can insert them directly;
otherwise a provider seal can supply them.

This is useful for automated Arcane Workbench setups because the seal keeps
crystal slots filled without mixing aspects between slots.

## Trade seal

The Trade seal searches its area for a usable merchant, requests the payment
items and performs the selected trade. Filters can limit which output is
accepted, so the golem does not have to trade blindly.

Supported integrations include:

| Merchant | Support |
| --- | --- |
| Vanilla villagers and standard merchants | Uses normal merchant recipes. |
| Thaumcraft Pech | Supports tamed Pech trading. |
| Thaumic Concilium Thaumaturges | Supported when Thaumic Concilium is installed. |

The seal requires a Smart, Deft and Scout golem. Provider seals or another
logistics setup must supply the payment items.

## Arcane Caster seal

The Arcane Caster seal turns a golem into a ranged focus user. Place a wand or
caster gauntlet in its filter or provide one through logistics, and make sure
the item contains a focus. The golem then uses the focus against targets in
its configured area.

The seal requires a Smart, Deft and Scout golem with the Arcane core installed.
Its target toggles allow separate control over enemies, friendly entities,
animals and players. Without a valid caster item and focus, the golem cannot
perform the task.

## Advanced Use seal

The Advanced Use seal is an addendum to Thaumcraft's normal Use seal. It keeps
the normal item filters and use behavior, but adds controls for:

- repeating the task instead of stopping after one use;
- requiring a redstone signal;
- using only on empty or replaceable targets.

This is useful for dispensers, farms and block-processing setups where a golem
must repeatedly interact with the same target.

## Big Jar and Great Research Table

The Big Jar is part of **Advanced Golemancy** (`NEWGOLEMANCY`). It is a central
golemancy support block rather than a normal storage jar:

- it stores multiple brains and experience;
- nearby Mind essentia sustains the stored minds;
- it can work on unfinished Research Notes when placed in front of a Great
  Research Table;
- more brains and experience make note solving faster, while ink is still
  consumed normally.

The Great Research Table (`GREATRESEARCHTABLE`) is built by combining an Old
Research Table with a Greatwood Table and activating the seam with Salis
Mundus. Place a Big Jar in front of it, add Scribing Tools and an unfinished
Research Note, and the preserved minds will solve the note over time.

## Obtaining the content

| Content | How to unlock or obtain it |
| --- | --- |
| Crafted golem cores | Complete Golem Cores (`GOLEMSCORE`), then use the listed arcane recipes. |
| Primal core | Buy `thaumicforever:golem_core_primal` from the Void Trader. |
| Trade seal | Complete `SEALTRADE`; its recipe uses the provider seal as a base. |
| Arcane Caster seal | Complete `SEALARCANECASTER`; its recipe upgrades a Guard seal. |
| Fishing seals | Complete `GOLEM_CORE_FISH`; the advanced version is an addendum to the base seal. |
| Crystal Refill seal | Complete `SEAL_GOLEM_CORE_ESSENTIA`; its recipe starts from a normal seal. |
| Advanced Use seal | Complete the addendum under `SEALUSE`; its recipe upgrades the normal Use seal. |
| Great Research Table | Complete `GREATRESEARCHTABLE` after the required Big Jar research. |
