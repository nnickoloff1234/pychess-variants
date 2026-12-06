## Context

This is the research so far, collected 2026-12-06 while answering `misc-findings` 2. It is a
starting point for the review, not a design.

### How a pass starts today

The arrangement is decided by `place()` in `toolsPlacement.ts`, wrapped in a `pass()` that also
attaches the standing tab, publishes the preset gap and clears the boards' cached bounds. A pass
starts from any of these:

1. A `ResizeObserver` over the app, the column, both board stacks, and every droppable part — the
   elements that exist when `trackToolsPlacement()` runs. An element created later is not watched.
2. `notifyOnToolsHomeChange` — `squareUnit.ts` calls it when it changes the home class, because a
   home change moves parts without resizing any of them.
3. `setOnSelect` — a tab click moves a board without resizing it, so it gets its own callback
   (settle only, not a full pass).
4. Load, once.

`seatNamePlacement.ts` has its own `ResizeObserver` and its own pass, and what it publishes
(`own-name-outside`, `partner-name-outside`) changes a height `place()` reads. `squareUnit.ts`
decides the home from the viewport. Three modules, three triggers, no defined order.

### The pattern every fix so far has followed

| Case | Why no pass ran | What was added |
|---|---|---|
| Home change (viewport height, width-capped boards) | parts move, nothing resizes | `notifyOnToolsHomeChange` |
| Tab click in the last resort | board moves, nothing resizes | `setOnSelect` |
| Arriving at 390x844 from 820x640 | own stack read but not watched | own stack observed |
| `strip-in-zoneb` into portrait | toggled in a branch portrait skips | open |
| Analysis page 904x686, boards ~72.4 / ~99.5 | a pass reads what the last pass wrote | open — period-2 cycle, pegs a core |
| Game over | `game-over` class read but a class does not resize | none needed, by coincidence |

### Game over, read from the code

`roundCtrl.gameOver()` calls `markGameOver()` (adds `game-over` to `.round-app.bug`), then
`renderGameOverControls()`, which patches `.bug-gameover` in place — it exists from load
(`round.ts:370`) and keeps its selector, so the observer still watches it. In that one frame three
watched things change size: the first preset panel collapses, `.bug-gameover` fills (128px), the tab
bar shrinks. So a pass runs, after layout, and sees both the class and the filled block.

The coincidence: `place()` decides `drop-gameover-a` from `classList.contains('game-over')`. If the
block were ever pre-sized, or swapped for something of equal height, the answer would change and
nothing would start a pass.

Measured 2026-09-26 (recorder at 120ms, three modes): presets 54 / 119 / 81px → 0, gameover block
→ 128px, tab bar 40 → 32 (landscape) and 40 → 28 (portrait), drop classes identical before and after
in all three windows, nothing wrong on screen. NOT yet measured: whether a pass actually ran, and
whether the result equals a cold load of the same finished game.

### Ideas on the table

- **`idempotent-layout-pass`'s invariant**: a pass reads nothing a pass writes, so a second pass is
  a no-op by construction and extra or reordered passes are harmless. Its primary cut: parts
  DECLARE their needs in CSS as constants, and the cascade compares declarations, never
  measurements.
- **State as the trigger, not size.** A pass that is a pure function of (viewport, page state —
  game on/over, selected tab, zoom) can be called explicitly whenever one of those changes, and
  needs no observer over its own output at all. This is also where Nikolay's rule points: `body`
  is the only observed element.
- **One pass, one owner.** Home decision, name placement and tools placement each run their own
  pass today; one ordered pass would remove the "which ran first" class of defect.
- **The cold-load oracle.** For any transition, the arrangement afterwards should equal a fresh
  load in the same state. That is the test to apply to every corner case, and it is stronger than
  "did a pass run".

### Known issue to carry into the rework: the zoneB2 collision

Moved from `misc-findings` 4 on 2026-12-06. On the analysis page in the `tools-below` home, two
rules give the same grid area to two parts:

```
layout/landscape.css:309  .analysis-app.bug.tools-below .bug-tool-group > .analysis-controls-panel { grid-area: zoneB2 }
layout/landscape.css:337  .analysis-app.bug.tools-below .bug-parts > [role='tablist']              { grid-area: zoneB2 }
```

They never meet because `place()` always moves the controls up to `zoneA3` (`drop-tools2`) first.
That happens only if the band beside the partner board is at least 13ch wide (the controls'
`--bug-part-min-w`) and tall enough for the engine box plus 40px. Nothing guarantees it in that
home; it just holds in all 30 matrix viewports, and in 25 zoom combinations tried in p2 at
1701x1871. `landscape.css:251` even says "zoneB2 is the strip's", and :309 contradicts it.

Demonstrated by forcing it: with the controls held in `zoneB2` they land on the exact same box as
the tab strip (11,1831 1644x40) and the nav buttons draw over the tab labels.

Both a CSS question (what each zone B row is for, shared with `zone-a-semantics`) and an
arrangement question (a placement that is safe only because of a runtime decision). The rework
should end with either a cell of its own for every part, or a decision that is provably constant.

## Goals / Non-Goals

**Goals:** understand the whole flow; a diagram; a complete corner-case list; a video; a design
with a stable endpoint; a decision on the four overlapping changes.

**Non-Goals:** fixing anything during the review; adding another trigger.

## Decisions

### Leading direction: the idempotent pass (not yet decided)

Nikolay, 2026-12-06, on hearing it described: it "sounds like the right thing to do as a stable
solution". Recorded as the direction the review starts from, to be confirmed or overturned by the
map and the corner-case list — not adopted ahead of them.

In plain terms, the endpoint is a layout that is a **calculation, not a conversation**:

- The inputs are only things the layout does not change itself: the viewport, the zoom, and the
  page state (game on or over, which tab is selected, whose names are long).
- Each part says up front, in CSS, how much room it needs, as a fixed number. The calculation
  compares those numbers against the room available; it never measures a part, so a part
  resizing because of the last decision cannot change the next one.
- The calculation runs when one of its inputs changes, called explicitly by whatever changed it
  (resize, zoom, game over, tab click). Running it twice gives the same answer, so running it too
  often is harmless and there is nothing to watch for.

What it removes: the observers over the layout's own output, the extra trigger hooks, the
dependence on which module ran first, and with them the oscillation and the one-pass lag.

What it costs, and what the review has to size: every droppable part needs an honest declared
size (today only two have one), parts must cope with getting exactly that size, and the three
modules' passes have to become one ordered calculation.

## Risks / Trade-offs

- The redesign may touch every two-board layout rule. The `layout-matrix-bed` (264 rows, baseline
  127 failing) is the safety net; diff row sets, never counts.
