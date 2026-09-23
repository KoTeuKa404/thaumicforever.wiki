# Foci

Thaumic Forever registers additional Thaumcraft focus nodes.

| Focus element | Role |
| --- | --- |
| Calm | Suppresses aggression or calms affected targets |
| Cleanse | Removes harmful magical effects |
| Mind Control | Targets a hostile mob and forces it to attack a nearby living creature within a 10-block radius |
| Chain Flight | Suppresses a targeted player's existing flight permission for 200 ticks (10 seconds), forcing them out of flight until it is restored |
| Chain Lightning | Deals magic damage to the initial target, then jumps to the nearest living target within 3 blocks that has not already been hit; higher Power increases both damage and maximum jumps |
| Flight | Grants or drives flight movement |
| Explosion | Explosive effect |
| Blink | Short-range displacement |
| Sky Beam | Beam-style focus medium |
| Boost Power | Increases effect power at additional complexity/cost |
| Time Cooldown | Time-oriented focus modifier |
| Primal (Chaos) | Alternates between preparing and releasing a random valid chain containing one or two focus mediums and a random effect; the rolled settings and resulting spell can change after every cast |
| Primal Element | Applies Air, Earth, Fire and Frost effects to the same target in sequence; also adds Water when Thaumic Augmentation and its Water focus effect are available |
| Primal Rupture | Deals direct absolute magic damage to a living target, bypassing armor and forcibly applying the intended health loss through absorption or defenses that cancel ordinary attacks |

Chain Lightning does not distinguish enemies from allies when selecting its
next target, so it should be used carefully around players, pets and other
friendly creatures.

## Progression

Standard additions are spread through Mastery of the Auromancy (`NEWAUROMANCY`) and its related entries.

The Primal category contains three independent focus researches:
Focus Effect: Chaos (`PRIMAL_FOCI`), Focus Effect: Primal Elements (`PRIMAL_ELEMENT`) and Focus Effect: Primal Rupture (`PRIMAL_RUPTURE`). They are separate
effects rather than stages of one research chain.

Blank Max Focus (registry ID: `focus_4`) and Blank Ultimate Focus (registry ID: `focus_5`) provide expanded complexity
limits. Their configured defaults are 80 and 120 complexity respectively;
pack authors can change both values in `thaumicforever.cfg`.

## Obtaining the two expanded foci

Both items are made with Infusion Crafting after unlocking Mastery of the
Auromancy (`NEWAUROMANCY`). The exact aspect costs and instability are shown
in the Thaumonomicon and JEI.

| Focus | Registry ID | How to obtain |
| --- | --- | --- |
| Blank Max Focus | `thaumicforever:focus_4` | Infusion recipe unlocked by `NEWAUROMANCY`; see the Thaumonomicon or JEI for the recipe. |
| Blank Ultimate Focus | `thaumicforever:focus_5` | An advanced infusion made from an Empty Focus after the `NEWAUROMANCY` addendum is unlocked. |

Empty Focus can be found in Hilltop Stones dungeon chests. When a Hilltop
Stones chest generates an Empty Focus, it is replaced with an Abandoned Chest.

Blank Max Focus has a default complexity capacity of 80. Blank Ultimate Focus
has a default capacity of 120 and requires Blank Max Focus as part of its
infusion.
