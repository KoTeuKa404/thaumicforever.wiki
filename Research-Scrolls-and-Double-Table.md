# Research Scrolls (TC3 Research) and Double Table

Thaumic Forever has a separate research-scroll pipeline built around the Double Table. It uses three item states: a package, an unidentified scroll and a completed scroll.

## Scroll states

| Item | Registry ID | Function |
| --- | --- | --- |
| Scroll Package | `thaumicforever:scroll_p` | Right-click to generate a scroll containing a randomly selected research and its required aspects. |
| Scroll Open | `thaumicforever:scroll_o` | Stores the research key and the remaining aspect requirements. Insert it into a Double Table for decryption. |
| Scroll Complete | `thaumicforever:scroll_c` | Right-click to complete the research stored in the scroll. The scroll is consumed. |

## Where to find scrolls

In survival, the source of scrolls is the **Revive Skeleton**. It can
appear in Taiga Maze encounters and can also be summoned by dropping four Old
Bones close together. A Revive Skeleton has a small chance to spawn holding a
Scroll Package. If it is killed, the carried package is dropped as normal loot.

## How the puzzle works

Opening a Scroll Package creates an unidentified Scroll.

The scroll is solved by supplying items with registered Thaumcraft aspects.

The Double Table shows two different aspect lists:

* the left side shows the aspects supplied by the items currently placed in
  the five aspect-item slots;
* the center shows the scroll's remaining requirements.

The center display deliberately reveals the puzzle gradually. A requirement
at `7` is hidden, a requirement at `6` or `5` is shown as an unknown icon, and
requirements at `4` or lower show their actual aspect and remaining amount.
This means the first attempts are partly exploratory: use known aspect items,
process them, and use the revealed requirements to choose better items.

## Creating a completed scroll

1. Hold a Scroll Package and right-click it.
2. The package is consumed and becomes a Scroll Open in the inventory.
3. Place the Scroll Open in the Double Table's scroll slot.
4. Put paper in the paper slot.
5. Put up to five items with known aspects into the aspect-item slots.
6. Click the table's processing button to make one decryption attempt.
7. Repeat the process while replacing the consumed items until every
   requirement reaches zero.

Each processing attempt consumes one paper. For every required aspect that is
present in the supplied items, one point is removed from the scroll. Matching
items are consumed as they provide those points. An occupied aspect-item slot
that does not match any remaining requirement also loses one item.

The most efficient approach is to start with all five aspect-item slots filled.
This tests several possibilities at once and can reveal whether any of the
supplied aspects match the scroll. After finding a match, switch to one item
per attempt so that you can identify the useful aspect and avoid wasting extra
items. The best test items are cheap items with a many unique aspect, or with as
few additional aspects as possible. Prefer aspects that are not shared by the
other test items, because items with many unrelated or overlapping aspects
make the result harder to identify and can consume materials without giving
useful information.

When all requirements are depleted, the table changes the Scroll Open into a
Scroll Complete. Right-clicking the completed scroll unlocks the research
stored the scroll.

## Double Table layout

| Slot group | Count | Purpose |
| --- | ---: | --- |
| Aspect-item slots | 5 | Items whose registered aspects are used to decrypt the scroll. |
| Scroll slot | 1 | Accepts a Scroll Open. |
| Paper slot | 1 | One sheet is consumed per processing operation. |

## Research pool

The random research pool includes the built-in entries such as Eternal Blade, Crystal World, Potion Sprayer, Primal Foci and Primal Elements. Extra entries can be appended with `Research List` in `thaumicforever.cfg`; built-in entries remain in the pool.

This system is separate from solving an Old Research Note. For the hex-grid research system, see [TC4 Research (Old Research)](TC4-Research).
