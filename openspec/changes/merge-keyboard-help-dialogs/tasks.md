## 1. Merge

- [ ] 1.1 Move the analysis dialog's section list into a section builder; render it with the game
      dialog's `showGameKeyboardHelp`
- [ ] 1.2 `AnalysisController` passes its sections instead of overriding `openKeyboardHelp`
- [ ] 1.3 Remove `client/analysis/keyboardHelp.ts` and the second container element; fold its CSS

## 2. Verify

- [ ] 2.1 Gates (lint, typecheck, md, test)
- [ ] 2.2 `?` on round, analysis, study, embed, puzzle and both two-board pages: same sections and
      keys as before, Escape closes, focus returns
