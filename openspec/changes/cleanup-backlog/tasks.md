## 0. Where to resume

Suggested order, from the 2026-12-07 review:

1. Section 1 as ONE bughouse commit to gbtami master (build it on `origin/master` in a temporary
   worktree, no openspec, `git rev-list --count origin/master..HEAD` must be 1 before pushing).
2. Section 2, item by item, cheapest first.
3. Section 3 (`bughouse-shrink-ply-clock-record`).
4. Then define the new feature, and pick from section 4 only what it touches.

Line numbers as of fork master `c89a14ab5`; re-grep before starting.

## 1. Quick bughouse clean-ups, one commit

- [ ] 1.1 `further-round-analysis-unification` 2.3 — one accessor for the two-board app element,
      written four times in three modules today (`APP` in `toolsPlacement.ts` and others).
- [ ] 1.2 `further-round-analysis-unification` 4.1 — `createBoards()` duplicated in `round.ts`
      and `analysis.ts`: the same six board and pocket elements built twice.
- [ ] 1.3 `further-round-analysis-unification` 2.2 — one seat-slot vocabulary across
      `roundSeatView.ts`, `analysisSeatView.ts` and the stylesheet. **Needs a naming decision
      first:** that change's 1.4 lists it as an open question in its `design.md`. Drop it from
      the commit if the naming is not settled quickly.
- [ ] 1.4 Stale `bughouse.css` pointers in comments — the file was split into `static/two-boards/`
      on 2026-09-19. Point each at the file that now holds the rule:
      - `client/two-board/squareUnit.ts:78`, `:180`, `:225`
      - `client/two-board/analysis/analysis.ts:188`, `:361`
      - `client/two-board/round/roundControls.ts:136` (`#resign.resign-confirm`)
      - `client/two-board/analysis/movetimeChart.ts:652` (`--bug-chart-inverted`)
      - `client/two-board/analysis/analysisCtrl.ts:143` (`--bug-part-min-w/h`)
      The two mentions in `static/two-boards/bughouse-lobby.css:2` and
      `components/presets.css:372` are history ("these rules were in bughouse.css") and stay.
- [ ] 1.5 NOT in this commit: `further-round-analysis-unification` 2.5 (`trackToolsPlacement`'s
      unused `container` parameter). It touches `toolsPlacement.ts`, which is under
      `tools-arrangement-review`; leave it to that.

## 2. Small defects and leftovers, in no change yet

- [ ] 2.1 **Stepping through a live round drops the other board's last-move highlight.** Seen
      2026-12-07 in game `XBt7TnNC`: at a board A ply board B shows no highlight, and at the last
      ply neither does the partner board, though the live view shows both. Pre-existing (the
      `board(name)` refactor computes the same for every named step). Likely the round's steps not
      carrying the other board's last move forward, which the analysis page does
      (`analysisCtrl.ts`, "repeat value from previous step"). Reproduce: play a few moves on both
      boards, then First/Next move in a spectating partner's window.
- [ ] 2.2 `client/two-board/round/chat.ts:17` — "first lines and very last copied from chat.ts".
      Share the code with `client/chat.ts` instead of the copy.
- [ ] 2.3 `client/two-board/analysis/engine.ts:243` — a hand-built switch; reuse `toggleSwitch` from
      `view.ts`.
- [ ] 2.4 `client/two-board/common/gameCtrl.ts:268` — chessground is initialised in the parent
      class too; the board may be set up twice.
- [ ] 2.5 `client/two-board/round/roundCtrl.ts:982` — commented-out clock logic for finished games,
      with a TODO asking whether to keep or remove it. Decide, then delete or restore.
- [ ] 2.6 `client/two-board/socket/sockets.ts:22` and `:63` — error handling left unfinished
      (return false instead of an exception; nothing shows the error or reconnects).
- [ ] 2.7 Lower value, listed so they are not forgotten: `twoBoardCtrl.ts:192` (capture detection
      "defer to ffish.js") and `analysis/movetimeChart.ts:55` (marker mapping).

## 3. Medium

- [ ] 3.1 `bughouse-shrink-ply-clock-record` — its own change; start there.

## 4. Larger, only with the new feature

Pointers, no checkbox: take what the feature touches.

- `further-round-analysis-unification` section 3 — the round page mounts its tab panels by
  hand-written position, so a panel can be declared and never shown (one regression already);
  which panels share a space is repeated in up to 6 places.
- `components-own-their-dimensions` — each component reports its own size, starting with the
  board area.
- `tools-arrangement-review` — parked; review, flow diagram, corner cases, video, then a redesign
  from the idempotent pass.
