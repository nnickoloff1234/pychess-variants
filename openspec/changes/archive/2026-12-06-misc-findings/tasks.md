## 0. Status

**Opened 2026-09-26 as a holding pen.** Every item below is measured and none is scheduled. The
work is deciding where each belongs, not fixing it here — a finding that gets adopted by another
change should be struck from this list with a pointer, and one that turns out to be nothing should
be struck with the reason.

**This change is finished when the list is empty**, whatever emptied it. It is not a backlog to
grow: a new finding gets appended only if it is genuinely unowned, and anything with an obvious
home goes straight there instead.

## 1. The draw offer tells the offerer nothing — DONE 2026-12-06

Resolved by reading the code; the comment was the fault, not the page. The server sends the offer to
all four players (`wsr_bug.py`, `full=True`), both members of the offering team get `offering`,
which DISABLES their Draw button (`roundControls.ts`), and the opponents get the green "Accept
draw". A move by the team asked declines it (`utils_bug.py`, "Draw offer rejected" to all four); a
move by the offering team does not. Both have been so since 2026-08-22, before the 2026-09-26
measurement, which matched the code but did not record `disabled`. Nikolay: no cancel needed, the
opponents move on two boards, so an offer cannot linger. The `round.ts` comment now says this.

- [x] 1.1 Check the PARTNER's view first, because it may change what the finding is. A bughouse
      draw is a team offer (`bughouse-team-offers`); if the offerer's partner is prompted to
      confirm, the offerer's own silence may be deliberate rather than missing. Not measured on
      2026-09-26 — only the offerer and one opponent were read.
- [x] 1.2 Decide whether `round.ts`'s comment describes an intent that was never carried out, or a
      behaviour that was lost with `.bug-offer-dialog`. The wording — "a look on the control that
      made it" — reads as the former, and the look is measurably on the control that did not.
- [x] 1.3 Then either give it a change of its own (offerer feedback, and something to cancel with)
      or correct the comment to describe what the page actually does. **Do not leave both.**

## 2. No re-cascade when the game ends — MOVED 2026-12-06

Moved to `tools-arrangement-review`. Reading the code showed it is one case of a class (the pass
runs only when a watched element resizes, and the game-over class it reads does not), so it needs
a review of the whole arrangement rather than a fix here. The research went with it.

## 3. The zoneA tools home removal is recorded nowhere — DONE 2026-09-26

- [x] 3.1 Recorded in `zone-a-semantics`, which inherited zone A's subject when
      `what-zone-a-is-for` was archived. It is in that change's proposal, under the ground that
      moved beneath the questions it carries.
- [x] 3.2 Re-read the 43 open tasks against it, and two were moot because of it: 3.7 (the zone A
      HOME places the whole panel with no fit test — there is no such home) and 2.7 (whether
      `TOOLS_MIN_SQUARES` stays at 2 — the constant went in the same period). Both struck with the
      reason rather than carried into a successor.
- [x] 3.3 Section struck. It was a transcription task and the transcription is done.

## 4. The zoneB2 collision — MOVED 2026-12-06

Moved to `tools-arrangement-review` as a known issue for the rework: the rules are safe only
because of a runtime decision nothing guarantees, so it is part of the arrangement mess rather
than a CSS fix on its own. Demonstrated there by forcing it.

## 5. Draw and resign sizing — DONE 2026-09-26, 5.2 moved 2026-12-06

- [x] 5.1 Answered yes and implemented in `portrait-tools-arrangement` (its section 1b). The cause
      was that they followed nothing: `site.css:2276` gave them a flat `height: 40px` from the
      single-board page, so they were the tallest thing in the bar and set its row — costing
      8.07/7.47/8.15/12.31px in the four harness windows. They now take the tablist's height.
- [x] 5.2 MOVED 2026-12-06 to `layout-matrix-bed` 3.4. the bed has no check that the controls match the tabs, so
      the two can drift apart again silently. It does check tap targets against 24px, which would
      catch them going too SMALL but not too large. Belongs in `layout-matrix-bed`.

## 6. Not in this change

Pointers, carrying no checkbox on purpose.

- **`P5-C4-100x100`** — the third of the matrix's three failing rows, analysis page in portrait,
  partner stack painting 4px outside itself (box 132x165, painted 132x172). Unowned like the four
  above, but it is a live failing row rather than a finding, so it belongs to whoever next works
  the matrix rather than to a holding pen. Recorded here only so it is not mistaken for accounted
  for.
- **The matrix bed's `ok` flag disagrees with its own `failures` array** on that same row: `ok`
  reads true with a non-empty failure list. The run summary counts by `failures`, so the headline
  number is right. A bed fix.
