## Context

`gameKeyboardHelp.ts` exports `buildGameKeyboardHelpSections`, `showGameKeyboardHelp`,
`hideGameKeyboardHelp` and `isKeyboardHelpShortcut`; `GameController.openKeyboardHelp` and
`TwoBoardController.openKeyboardHelp` call them. `analysis/keyboardHelp.ts` exports its own
`buildKeyboardHelpSections`, `showKeyboardHelp`, `hideKeyboardHelp`, `isKeyboardHelpShortcut`, and
`AnalysisController` overrides `openKeyboardHelp` to use them. Both keep a module-level vnode and a
`returnFocus`. The game version has compact key rows (drops) the analysis one lacks.

## Goals / Non-Goals

**Goals:** one dialog module; section builders per page; identical behaviour.

**Non-Goals:** new shortcuts or wording; restyling the dialog.

## Decisions

- Keep `gameKeyboardHelp.ts` as the one module (the newer one, with compact rows and a sections
  parameter); move the analysis list into a section builder beside the analysis controller.
- One container element; the analysis one's CSS rules fold into the game one's if they differ.
- `AnalysisController` stops overriding `openKeyboardHelp`; it overrides only the sections it
  passes.

## Risks / Trade-offs

- Container and CSS differences between the two dialogs → compare both rendered dialogs before
  and after on each page kind.
