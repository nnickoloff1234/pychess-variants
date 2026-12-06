## 0. Status

Opened 2026-12-06 from `misc-findings` 2. Parked: nothing here is scheduled.

## 1. Map what exists

- [ ] 1.1 Inventory every module that takes part in the arrangement, and for each: what it reads,
      what it writes, and what starts it.
- [ ] 1.2 Inventory every published class and custom property, who writes it, who reads it — and
      mark each read-after-write loop.
- [ ] 1.3 Draw the flow diagram: inputs, passes, outputs, triggers, loops. Must be readable without
      the code.

## 2. Corner cases

- [ ] 2.1 Collect every case from the four open layout changes and the archive into one list, each
      with its measurement. Includes the zoneB2 collision (design.md, known issue).
- [ ] 2.2 Measure game over with the cold-load oracle: count passes, end a game, compare the
      arrangement with a fresh load of the same finished game at the same viewports.
- [ ] 2.3 Record a video of the harness walking through the cases (game over, home change, tab
      click, the 904x686 oscillation), narrated so the problem is clear without the code.

## 3. Design

- [ ] 3.1 Design a stable endpoint, starting from the idempotent pass (design.md, Decisions), and
      check it against every case in 2.1.
- [ ] 3.2 Decide what becomes of `idempotent-layout-pass`, `components-own-their-dimensions`,
      `zone-a-semantics` and `layout-matrix-bed`: absorb, replace or re-scope.
- [ ] 3.3 Name the capability the arrangement is specified under, and write its spec.
- [ ] 3.4 Break the implementation into tasks small enough to land one at a time.
