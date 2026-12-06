## 1. Implement

- [x] 1.1 Re-grep the sites (command in the proposal); update the table if the count changed.
      2026-12-07: TEN sites, the nine of the table (lines moved) plus the keyboard help's own-board
      getter, `twoBoardCtrl.ts:146`, added since. The other `=== 'a' ?` conditionals pick a step
      FIELD (`fen`/`fenB`, `move`/`moveB`, clocks), not a controller, and are out of scope.
- [x] 1.2 Add `board(name: BugBoardName): GameControllerBughouse` to `TwoBoardController`.
- [x] 1.3 Replace every site with `this.board(...)`; the own board as
      `this.board(ownBoardName(this.seats))`.
- [x] 1.4 The two `Step.boardName` sites (`twoBoardCtrl.ts:183`, `analysis/analysisCtrl.ts:328`):
      decide each fallback explicitly, see the proposal; record any real bug separately.
      Both are now `step.boardName || 'a'` (`||`, because `BoardName` also admits `''`). The
      missing case IS reachable: ply 0 has no board name, and "first move" renders it.
      **BUG FIXED, in `goPlyCore`:** it tested `=== 'a'` for the board, the fen and the move, but
      `=== 'b'` for the partner's fen and move, so at ply 0 it picked board B AND gave board A,
      the partner, board B's position (`fenB` twice). Invisible in plain bughouse, whose two
      boards always start alike (`fairy_board.py`: `new_fen + " | " + new_fen`, 960 included);
      wrong for a custom start that differs per board. Every conditional now reads one resolved
      name. The analysis tree site already meant board A and all its neighbours agreed.

## 2. Verify

- [x] 2.1 Gates: `yarn lint`, `yarn typecheck`, `yarn md`, `yarn test`.
- [x] 2.2 Live: a bughouse round (moves on both boards, a game end) and the bughouse analysis page
      (stepping through moves on both boards) behave as before.
      2026-12-07: analysis `b0A76ATG` stepped first→end and back; live game `XBt7TnNC`, ten
      moves (both boards, captures), first/next/previous/last in p2, team resignation; each
      window's status landed in its OWN board summary (p1/p3 `-a`, p2/p4 `-b`).

## 3. Not in this change

- **Stepping through a live round drops the OTHER board's last-move highlight.** At ply 2 (a
  board A move) board B shows none, and at the last ply neither does the partner board, though
  the live view shows both. Pre-existing: for every step that has a board name the new code
  evaluates exactly what the old did. Likely the round's steps not carrying the other board's
  last move forward, which the analysis page does (`analysisCtrl.ts`, "repeat value from previous
  step"). Unowned; not investigated.
