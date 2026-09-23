# Void Trader

The Void Trader is a temporary, invulnerable endgame merchant in the separate trader structure beside a player's personal Void area. It uses a custom interface rather than vanilla villager trading.

## Access

1. Complete the Primal research route until Crystal World (`TELEPORT`) is available.
2. Use the Crystal World artifact to create or enter the personal Void area.
3. Travel south from the main Void structure to the trader platform.
4. Wait for the trader's scheduled visit.

The trader is stationary and cannot be damaged, pushed or naturally despawned during an active visit.

## Visits and offers

Each visit selects nine unique offers from the current pool. A visit lasts
three Overworld days, even though the trader is located in the Void dimension.
After the visit ends, the entity is removed and the next visit is scheduled
randomly between the configured minimum and maximum delays.

The built-in pool contains:

| Offer | Default requirements |
| --- | --- |
| Knowledge Epiphany: Void Beacon (`VOID_BEACON`) | Loot Bag with 224 coins, Nether Star, Dragon's Breath x4 |
| Knowledge Epiphany: Temporal Accelerator (`PRIMALTIMESTONE`) | Loot Bag with 446 coins, Condensed Primal Pearl, Matterya Block |
| Knowledge Epiphany: Primal Tools (`PRIMALTOOLS`) | Loot Bag with 112 coins, Primal Block, Void Metal |
| Mask | Loot Bag with 82 coins, Orb of Soul |
| Greedy Ring | Loot Bag with 176 coins, Thaumcraft ring |
| Broken Future Lens | Loot Bag with 160 coins, Nether Star, Thaumcraft Goggles |
| Warp Blade | Loot Bag with 240 coins, Primal Ingots x7, Void Sword |
| Golem Core: Primal | Loot Bag with 208 coins, Nether Star Block, Primordial Pearl |
| Knowledge Epiphany: Primal Rupture (`PRIMAL_RUPTURE`) | Loot Bag with 144 coins, Condensed Primal Pearl, Nether Star Block |
| Knowledge Epiphany: Amulet of Taint (`TAINT_AMULET`) | Loot Bag with 128 coins |
| Knowledge Epiphany: Void Singularity (`VOID_SINGULARITY`) | Loot Bag with 384 coins, Nether Star Block x4 |
| Trade Reroll | Loot Bag with 900 coins |
| Flux Lamp | Coins x32 |

An offer disappears after a successful purchase and cannot be bought again from the same visit. Trade Reroll replaces the current selection and is consumed.

## Requirements

The payment interface supports up to three requirement types. Requirements must
match the item and NBT data exactly. To make a Loot Bag, place coins in at
least two crafting-grid slots; the result is one bag containing the combined
coin total. You can also add coins to an existing Loot Bag in the same way.
A Loot Bag stores the listed number of coins; right-clicking it releases coin
items, while some offers directly require Coins.

## Custom offers and settings

The `Void Trader` category in `config/thaumicforever.cfg` controls the schedule and offer pool:

| Option | Default | Function |
| --- | ---: | --- |
| `Trade Items` | Empty | Adds extra output items to the built-in pool. |
| `Default Trade Price` | `32` | Coin requirement for custom offers without another requirement. |
| `Trade Prices` | Empty | Changes a coin price or replaces an offer with a semicolon-separated requirement list. |
| `Minimum Spawn Days` | `20` | Minimum Overworld delay before a new visit. |
| `Maximum Spawn Days` | `90` | Maximum Overworld delay before a new visit. |
| `Notify Void Trader Spawn` | `true` | Announces a new visit in chat. |

Legacy numeric entries change only the coin part:

```properties
thaumicforever:mask=100
```

A full list can combine Coins with other items:

```properties
thaumicforever:mask=thaumicforever:coin*100;thaumicforever:orb_of_soul
```

The trade supports up to three requirement types per offer. See [Configuration](Configuration#void-trader) for the full entry syntax and [Obtaining Items and Content](Obtaining-Items-and-Content#void-trader) for acquisition context.
