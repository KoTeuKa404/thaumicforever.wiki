# TC4 Research (Old Research)

Thaumic Forever adds a TC4-style research step to normal Thaumcraft
researches. When it is enabled, research stages that normally use Theory can
also require you to complete an Old Research Note in the Old Research Table.
By default, this does not replace normal Thaumcraft research: both steps work
together. The Primal category remains a separate late-game research branch,
while the `scroll_p`, `scroll_o` and `scroll_c` items use a different system.

If `OldResearch Reborn` is installed, Thaumic Forever automatically disables
its built-in Old Research system and switches to OldResearch Reborn. If Reborn
is not installed, Thaumic Forever uses the embedded system described on this
page.

## How it works

The usual research loop is:

1. Complete First Steps (`FIRSTSTEPS`) and craft a Thaumometer.
2. Scan blocks, items and creatures to discover aspects and gain research points.
3. Learn or combine aspects in the research table.
4. Select an available research in the Thaumonomicon while carrying paper and Scribing Tools.
5. Place the resulting Research Note in an Old Research Table.
6. Connect the starting aspects through compatible aspects on the hexagonal research grid.
7. Finish the puzzle to turn the note into a completed discovery.

Placing aspects spends research points. The research puzzle also consumes ink from the Scribing Tools, so both the aspect pool and the tools must be maintained.

## Research tables

| Table | Function |
| --- | --- |
| Old Research Table | Holds Research Notes and provides the aspect-combination puzzle. A Greatwood Table can be converted with Scribing Tools. |
| Great Research Table | Automates Research Notes using Scribing Tools, experience, Cognitio essentia and a nearby Big Jar. |

The Old Research Table is not the same block as the Double Table.

## Research layers

| Layer | Main object | Result |
| --- | --- | --- |
| Old Research | Research Note and Old Research Table | An additional step for eligible Thaumcraft research stages |
| Thaumcraft research | Thaumonomicon, observations and theories | Standard Thaumcraft research completion |
| Primal research | `RESEARCHPRIMAL` and `PRIMAL` | Late-game Primal items and effects |

With the default settings, a research stage can require both the normal
Thaumcraft requirements and an Old Research Note. If `Enable Old Research
Only` is enabled, the normal Observation and Theory requirements are removed,
so completing the Old Research Note becomes the main requirement. Check the
research entry and JEI when a recipe appears to be missing.

## Configuration

The main toggles are in `config/thaumicforever.cfg`:

| Option | Effect |
| --- | --- |
| `Enable Old Research` | Enables the embedded Old Research system. |
| `Enable Old Research Only` | Uses Old Research Notes as the primary research gate and removes the standard Observation/Theory gate. |

Additional Old Research settings are stored in `config/oldresearch.cfg`. On a server, the server-side configuration controls the gameplay result.

See [Getting Started](Getting-Started) for the first progression route and [Research Tree Overview](Research-Tree-Overview) for research names and keys.
