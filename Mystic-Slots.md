# Mystic Slots

Mystic Slots expand the Baubles inventory with additional research-gated bauble slots. The system uses the original `Baubles` API and is disabled for incompatible forks such as BaublesEX and Bubbles.

## Slot groups

The first seven physical Baubles slots remain the standard Baubles slots. Mystic slots are placed after those base slots and are assigned in this order:

1. Immediate slots from the `Immediate Slots` configuration list.
2. Category slots from the `Category Slots` configuration list.

An immediate slot is available from the beginning. A category slot becomes available only when every research entry in the mapped Thaumcraft research category is complete.

The default configuration grants two immediate ring slots and maps these categories:

| Research category | Default bauble type |
| --- | --- |
| `BASICS` | `HEAD` |
| `ALCHEMY` | `BELT` |
| `AUROMANCY` | `AMULET` |
| `ARTIFICE` | `BODY` |
| `INFUSION` | `RING` |
| `GOLEMANCY` | `RING` |
| `ELDRITCH` | `CHARM` |

## Configuration

The settings are in the `Mystic Slots` category of `config/thaumicforever.cfg`:

| Option | Default | Function |
| --- | --- | --- |
| `Enable Mystic GUI Button` | `true` | Shows or hides the inventory button used to open the Mystic Slots tab. |
| `Immediate Slots` | `RING`, `RING` | Bauble types available without completing a research category. |
| `Category Slots` | `BASICS=HEAD`, etc. | Maps a completed research category to a bauble type. |

Supported bauble types include `AMULET`, `RING`, `BELT`, `HEAD`, `BODY`, `CHARM` and `TRINKET`. The available number of physical slots also depends on the installed Baubles implementation.

See [Infusion and Baubles](Infusion-and-Baubles) for the baubles that can be placed in these slots and [Integrations](Integrations) for compatibility requirements.
