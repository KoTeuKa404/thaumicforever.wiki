# Getting Started

Thaumic Forever supports two research progression modes. The important
setting is `Enable Old Research` in `config/thaumicforever.cfg`.

When `Enable Old Research` is enabled (the default), the mod changes the
Thaumcraft progression by adding TC4-style Research Note requirements to
research stages that normally use Theory. In practice, the early and addon
research path is gated through Research Notes instead of relying only on the
standard Thaumonomicon research. Normal Thaumcraft requirements still apply
unless `Enable Old Research Only` is enabled.

When `Enable Old Research` is disabled, these patches are restored. Thaumcraft
uses its normal Observation and Theory progression, and the embedded Old
Research system does not change the initial research path. This does not
disable Thaumic Forever content; it only disables its Old Research integration.

## The first steps

The beginning is shared by both modes:

1. Complete First Steps (`FIRSTSTEPS`) and craft a Thaumometer. Thaumic
   Forever provides a version of the recipe that does not require primal
   crystals.
2. Scan blocks, items and creatures. Scanning reveals aspects, supplies
   research knowledge and can unlock hidden scan-based research.
3. Complete Basic Information (`BASICS`) and keep Paper and Scribing Tools
   available. These are needed for normal Thaumcraft research and for the
   Old Research workflow when it is enabled.
4. Unlock Thaumic Forever (`THAUMICFOREVER`). This is the main entry point to
   the addon branches.

### If Old Research is enabled

Select a research in the Thaumonomicon, obtain its Research Note and solve it
in the Old Research Table or Great Research Table. The note is an additional
progression gate for most affected stages. This table is separate from the
Double Table used by the TC3 Research scroll system.

If `Enable Old Research Only` is enabled as well, the normal Observation and
Theory requirements are removed where possible, so completed Research Notes
become the main gate. This option only has an effect while Old Research is
enabled.

### If Old Research is disabled

Use the standard Thaumcraft research workflow in the Thaumonomicon: scan
objects, gain Observation and Theory knowledge, and complete the normal
research stages. You can ignore the Old Research Table and Research Notes
unless you want to use them for another purpose.

## Recommended early order

There is no single mandatory order, but this route unlocks the most useful
systems without forcing unnecessary endgame research first.

### Thaumcraft research

1. **First Steps** (`FIRSTSTEPS`) - unlocks the basic Thaumcraft tools and
   the initial progression.
2. **Basic Information** (`BASICS`) - improves access to aspects, scanning and
   the general research workflow.
3. **Basic Artifice** (`BASEARTIFICE`) - complete the basic part of this
   branch. It is required by the addon aura route and unlocks useful practical
   machines and utilities.
4. **Auromancy** (`AUROMANCY`) - complete this branch, or get as close to the
   end as possible, including **Greater Auromancy** (`FOCUSGREATER`). The
   addon focus and aura research builds directly on it.
5. **Alchemy** (`ALCHEMY`) - complete the main branch rather than stopping at
   its first recipes. The addon alchemy progression assumes a broad alchemy
   foundation.
6. **Infusion** (`INFUSION`) - complete the basic part before moving into
   addon infusion and bauble research.
7. **Golemancy** (`BASEGOLEMANCY`) - complete most of the branch before
   starting addon Golemancy, especially if you want to use the Great Research
   Table and Big Jar mechanics.

### Thaumic Forever research

1. **Thaumic Forever** (`THAUMICFOREVER`) - the central addon entry.
2. **Scribing Tools** (`TFSCRIBINGTOOLS`) - recommended immediately when Old
   Research is enabled; it improves the research-note workflow and provides
   better research supplies.
3. **New Alchemy** (`NEWALKIMIA`) - the starting point of the addon alchemy
   branch, not its recommended stopping point. Continue through **Ignis
   Alkimia** (`IGNISALKIMIA`) and unlock **Praecantatio Alchemy**
   (`PRAECANTATIOALKIMIA`) for the full recommended route.
4. **New Artifice** (`NEWARTIFICE`) - opens addon machines and utility blocks.
5. **Mastery of the Auromancy** (`NEWAUROMANCY`) - the addon continuation of
   the Thaumcraft Auromancy branch.
6. **Aura and Nodes** (`VISAURA`) - requires the relevant Thaumcraft and
   addon prerequisites. Follow its scan requirements, including the Vis
   Resonator when requested.
7. **Aura Node** (`AURANODE`) - scan an aura node to continue into node jars,
   stabilizers, transducers and other aura infrastructure.
8. **Basic Thaumaturgy** (`BASETHAUMATURGY`) - scan a Wand Workbench to open
   addon rods, caps, wand cores, staves, scepters and charging devices.

## Which branch should I follow?

| Branch | Recommended when | What it provides |
| --- | --- | --- |
| Alchemy | You need materials or want the full conversion route | Crucible conversions, resource processing and special utility recipes; follow the branch through Praecantatio Alchemy (`PRAECANTATIOALKIMIA`) |
| Auromancy and Foci | You want combat or spell utility | Focus effects, casting upgrades and advanced focus mechanics; complete most or all of the Auromancy branch first |
| Aura Nodes | You want stable Vis production | Aura nodes, node jars, stabilizers, transducers and aura infrastructure |
| Wands | You have a Wand Workbench and node access | Rods, caps, wand cores, staves, scepters and charging systems |
| Artifice | You want machines or automation | Complete the basic Artifice branch first, then unlock compressors, duplicators, Flux Scrapers, Void Chests, turrets and time devices |
| Infusion | You are moving into upgrades | The basic Infusion branch is enough to start; addon infusion enchantments, runic equipment, cloaks and baubles come afterward |
| Golemancy | You want automation through golems | Complete most of the Thaumcraft branch first, then unlock addon golem cores, seals, Big Jars and the Great Research Table |


### Practical routes

**For combat and spell casting:** complete Auromancy and Greater Auromancy, or
get close to the end of that branch, then research `NEWAUROMANCY`, the focus
entries and wand progression.

**For resources and automation:** complete the addon alchemy path through
`PRAECANTATIOALKIMIA`, then take the basic Artifice branch and Aura Nodes.
Aura infrastructure supports later wand charging and utility machines.

**For research progression:** unlock `TFSCRIBINGTOOLS` early, then use the
Old Research Table for TC4 notes. Complete most of Thaumcraft Golemancy before
using addon Golemancy and the Great Research Table, especially once you have a
stable supply of research materials.

## Scan-based unlocks

Some entries are unlocked by scanning an object rather than by completing a
normal parent research first.

| Research | Scan or obtain |
| --- | --- |
| Aura Node (`!aura_node_scan`) | An aura node |
| Wand Workbench (`!wand_workbench`) | A Wand Workbench |
| Empty Focus (`!empty_focus_scan`) | An Empty Focus, commonly found in Hilltop Stones loot |
| Mysterious Scrolls (`!mysterious_scrolls_scan`) | The relevant mysterious scroll |
| Mob and structure research | The entity or structure requested by the research |


## Later progression

After the normal and addon branches are established, unlock Ancient Research
(`RESEARCHPRIMAL`) and then the Primal (`PRIMAL`) category. Primal is a late
game branch containing high-tier materials, tools, machines and focus effects;
it is not intended as an early crafting shortcut.

Crystal World (`TELEPORT`) leads to the personal Void area and the Void Trader
route. The trader is a scheduled merchant, so it is not necessarily present
every time the Void is visited. See [Void Trader](Void-Trader) for its offers,
schedule and configurable prices.

## Configuration and world generation

| Option | Effect |
| --- | --- |
| `Enable Old Research` | Enables the embedded TC4 Research Note integration and patches affected Thaumcraft research stages. When false, the original Thaumcraft research requirements are restored. |
| `Enable Old Research Only` | When Old Research is enabled, removes normal Observation/Theory gates where supported so Research Notes become the primary gate. |

These are server-side settings. On a dedicated server, change the server
configuration and restart when required. If `OldResearch Reborn` is installed,
Thaumic Forever's built-in research system is automatically disabled and the
game switches to OldResearch Reborn. Without Reborn, the embedded system is
used.

World-generated ores, Aura Clouds, nodes and structures are created when new
chunks generate. Changing a generation chance does not populate terrain that
has already been explored; test generation changes in new chunks. Most
structure and feature chances can be adjusted in `config/thaumicforever.cfg`.

If a recipe or research is missing, check the English research name and key,
scan the requested object, verify which of the three research systems it uses,
and check whether the item is obtained from a structure, mob, world feature
or Void Trader instead of from a direct recipe.
