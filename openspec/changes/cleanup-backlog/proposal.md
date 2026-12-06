## Why

On 2026-12-06/07 Nikolay reviewed every open change for one purpose: **wrap up loose ends and
refactor towards a better foundation before starting a new feature**. Only small defect fixes and
clean-ups that make the code easier to maintain qualified. Once the new feature is defined, the
plan is to bring along only the larger refactors it actually touches.

That review picked the items below. Some have a change of their own; some live nowhere but in this
list. This change keeps them, and the reasoning that picked them, until the work resumes.

**It is a holding list, like `misc-findings` was.** It is finished when the list is empty: each
item either gets done, gets its own change, or is struck with a pointer. Add only items that come
out of the same kind of review.

## Already done in that review

- `translations-before-bundle`: PR #2489, Codex review addressed, CI green, waiting for gbtami.
  Archived.
- `misc-findings`: emptied and archived. Findings 2 and 4 went to `tools-arrangement-review`, 5.2
  to `layout-matrix-bed`.
- `two-board-board-by-name`: on gbtami master as `0ff2f1a01`, with a ply 0 fix. Archived.
- `accessibility-sight-impairment`: #2442 merged, archived.

## What is left, and why each one qualified

**Small, no behaviour change, bughouse only — one commit straight to gbtami master, as
`0ff2f1a01` did:**

- Three quick pieces of `further-round-analysis-unification` (tasks 2.3, 4.1, 2.2): duplicated
  code and two vocabularies for the same thing on the round and analysis pages. Each is under an
  hour; together they make the next two-board change touch one place instead of two.
- Eight comments in five files that still point to `bughouse.css`, split into
  `static/two-boards/` on 2026-09-19. A reader following them finds nothing.

**Small defects and leftovers, not yet in any change:** the two-board TODOs and the lost last-move
highlight, listed with their evidence in `tasks.md`.

**Medium:** `bughouse-shrink-ply-clock-record` — store one clock per move instead of four. Mostly
deletion; the real work is reading old games that store four values. Touches the server.

**Larger, only when the new feature touches them:** the structural part of
`further-round-analysis-unification` (section 3), `components-own-their-dimensions`, and
`tools-arrangement-review` (parked; it decides the fate of `idempotent-layout-pass`,
`zone-a-semantics` and `layout-matrix-bed`).

**Judged out of scope for the clean-up:** `zone-a-semantics`, `layout-matrix-bed` (both now under
the arrangement review), `app-wide-online-presence`, `lobby-seek-announcements`.

## Capabilities

None. A holding list; each item names its own capability in its own change if it needs one.

## Impact

No code. Pointers and evidence only.
