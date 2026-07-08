# Golemancy, Cores and Seals

The `NEWGOLEMANCY` branch expands Thaumcraft golems with upgrade cores and advanced control seals.

## Golem cores

Cores are installed directly onto golems and modify their abilities without replacing normal seal behavior.

| Core | Purpose |
| --- | --- |
| Goliath | Enlarges the golem and improves durability for heavy-duty work. |
| Ironskin | Improves defense and reduces normal incoming damage. |
| Arcane | Enables arcane-caster behavior and is required for the Arcane Caster seal. |
| Swift | Increases golem movement speed. |
| Primal | Adapts to different damage types using primal aspects. |

The Primal core can switch between aspect-based defenses. For example, it can adapt to fire, drowning, falling, poison/wither effects, projectiles or normal physical damage. The first hit usually triggers adaptation, while matching follow-up damage can be blocked while the aspect is active.

## Control seals

| Name | Purpose |
| --- | --- |
| `Seal Trade` | Lets golems perform automated trades with supported merchants. |
| `Seal Arcane Caster` | Lets a golem use a wand or caster gauntlet with a focus. Requires the Arcane core. |
| `Seal Fishing` | Fishing seal that generates fishing loot near water. |
| `Advanced Fishing Seal` | Adds catch category control, filtering and optional redstone signaling. |
| `Seal Refill` | Refills Arcane Workbench crystal slots with the crystals. |
| Advanced Use | Improved use seal with repeat, redstone and empty-target options. |

## Trade seal

The Trade seal allows golems to automate merchant interactions. It requests the required payment items through provider seals, checks the wanted trade output against its filter, and then performs the trade.

Supported merchant types include:

| Merchant type | Notes |
| --- | --- |
| Villagers and normal merchants | Works with vanilla villagers and other entities using standard merchant recipes. |
| Pech | Works with tamed Thaumcraft Pech trading. |
| Thaumic Concilium Thaumaturges | Works with Thaumaturge trading when Thaumic Concilium is installed. |

The seal supports repeat trading and NBT matching. Filters are applied to trade outputs, so the golem can be configured to target specific rewards instead of blindly accepting every trade.

## Arcane Caster seal

The Arcane Caster seal lets a golem cast using a carried wand or caster gauntlet with an installed focus.

The golem must have the Arcane core installed. The seal can request a matching caster item through logistics, then use it against configured target types such as enemies, friendly entities, animals or players.

## Crystal Refill seal

The Crystal Refill seal is placed on an Arcane Workbench. It monitors the six primal crystal slots and requests missing crystals through golem logistics.

When a golem brings the correct crystal type, the seal inserts it into the matching workbench slot. This is useful for keeping automated crafting setups supplied without manually refilling each primal aspect slot.

## Fishing seals

The basic Fishing seal can be placed near water and lets a golem collect fishing loot.

The advanced version adds more control. It can enable or disable fish, junk and treasure catches, apply item filters, and optionally emit a redstone signal after a successful catch.

## Setup

1. Complete Thaumcraft's basic golemancy.
2. Unlock `NEWGOLEMANCY`.
3. Craft the required core or seal.
4. Install cores directly onto suitable golems.
5. Place seals and configure filters, area, priority and toggles.
6. Use provider seals or nearby logistics when a seal needs items.
