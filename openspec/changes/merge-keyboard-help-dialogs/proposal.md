## Why

Two modules draw the same keyboard help dialog. `client/analysis/keyboardHelp.ts` (gbtami,
2026-05) serves analysis, study, embed and the puzzle; `client/gameKeyboardHelp.ts` (#2295,
2026-08) serves the round page and the two-board pages. They repeat the `?` shortcut test, the key
labels, the key rendering, the view, show/hide and the focus return, so every change to the dialog
is made twice (#2442 had to).

## What Changes

- One module for the keyboard help dialog: shortcut test, key labels, rendering, show/hide and
  focus return written once.
- Pages keep their own sections: the analysis page's list and the game page's list become section
  builders that both feed the one dialog.
- `AnalysisController` no longer replaces `GameController.openKeyboardHelp` with a second dialog;
  it passes its sections.
- No change for users: same keys, same lists, same container behaviour.

Deferred: out of scope for #2442 (accessibility), a separate small upstream PR later.

## Capabilities

### New Capabilities
- `keyboard-help-dialog`: the one help dialog every board page opens with `?`.

### Modified Capabilities

## Impact

- `client/gameKeyboardHelp.ts`, `client/analysis/keyboardHelp.ts` (merged; one removed)
- `client/gameCtrl.ts`, `client/analysis/analysisCtrl.ts`, `client/two-board/twoBoardCtrl.ts`
  (callers)
- The two container elements (`#keyboard-help`, `#analysis-keyboard-help`) and their CSS
