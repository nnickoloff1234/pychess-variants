## Why

The two-board pages decide where their tools go (presets, controls, tab strip, end-of-game buttons)
with a layout pass that runs whenever something it watches changes size. Every defect found in it so
far was fixed by adding one more way to start the pass, and the result is code nobody can explain
as a whole — including the person who has to approve changes to it. Before any more fixes, the
whole flow needs to be reviewed, drawn and redesigned towards something stable.

Prompted by `misc-findings` 2 (no re-cascade when the game ends), moved here 2026-12-06. Reading
the code says the pass does run at game over — but only because an element it watches happens to
resize in the same frame as the class it actually reads. That works by coincidence, and the
finding turned out to be one case of a whole class rather than one defect in one place. Nikolay:
"I don't think we can just plug one more refresh hook and fix it."

## What Changes

- **Review first, no code.** Map the arrangement as it is: every module involved, every input each
  one reads, every output it writes, and every event that starts a pass.
- **Draw it.** A flow diagram of the whole thing, readable by someone who has not read the code —
  this is the deliverable that matters most, because the logic cannot be judged until it can be
  seen.
- **List the corner cases** with the measurements already taken, so a redesign can be checked
  against all of them rather than against the last one found.
- **Explain it visually.** A recorded video of the harness walking through the cases that bother
  us — game over, a layout-mode change, a tab click, the analysis-page oscillation — so the
  problem can be grasped without reading the code.
- **Then design a stable endpoint**, and decide what happens to the four open layout changes that
  each hold a piece of it (`idempotent-layout-pass`, `components-own-their-dimensions`,
  `zone-a-semantics`, `layout-matrix-bed` — 83 open tasks between them). The review may absorb,
  replace or re-scope them; it should not leave five changes describing one system.

## Capabilities

### New Capabilities

None yet. The review is what decides which capability the arrangement is specified under; the
design phase names it.

### Modified Capabilities

None yet.

## Impact

- No code until the design is agreed.
- Code under review: `client/two-board/common/toolsPlacement.ts` (1365 lines),
  `client/two-board/squareUnit.ts` (937), `client/two-board/common/seatNamePlacement.ts` (266), the
  callers in `round/roundCtrl.ts` and `analysis/analysisCtrl.ts`, and the `static/two-boards/layout/`
  stylesheets that turn the published classes into a grid.
- Large, and not urgent: nothing is visibly broken today except the one analysis-page oscillation.
  Parked for another time; a candidate to take along with a feature that touches the two-board
  layout.
