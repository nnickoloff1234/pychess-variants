## 1. Investigate

- [x] 1.1 Answer the open questions in the proposal (cache busting, language dir names, no-mount
      pages, failure fallback, Jest).
- [x] 1.2 List every module-level `_()` in `client/` (grep, then read: `const x = _(` at top level,
      tables in `variants.ts`, the `i18n.ts` lists) — each is either a live English-only bug or a
      marker-only list.

## 2. Implement

- [x] 2.1 `po2json.sh` writes `client.js` in place of `client.json`; convert the committed catalogues
      without changing their content.
- [x] 2.2 `base.html` loads it before `{% block js %}`, via `local_static(...)` (versioned, app-served).
- [x] 2.3 `i18n.ts` loads `window.PYCHESS_I18N` and sets the locale on creation; English fallback.
- [x] 2.4 `main.ts`: drop `loadTranslations()`, call `start()` directly; restore normal order for
      `initTopNavDisclosures()`.
- [x] 2.5 `pieceName()` and `presetLabel()` stop translating a second time.
- [x] 2.6 Delete the piece-name list.
- [x] 2.7 Display names and tooltips marked in the variant table; getters drop `_()`; delete both lists.
- [x] 2.8 `colorName()` in `variantColor.ts`; the 14 call sites; delete the colour list.
- [x] 2.9 `alternateStartLabel()` in `view.ts`; lobby, game info, profile; delete the start-name list.
- [x] 2.10 One marked decline-reason table; the bughouse tooltip.

## 3. Verify

- [x] 3.1 Gates: `yarn lint`, `yarn typecheck`, `yarn md`, `yarn test`; Python gates if `server/`
      changed.
- [x] 3.2 Hungarian session: Settings shows "Játék kategóriák", Zen shows "Ki"/"Be", the lobby category picker is translated; Turkish forum categories translated; a board summary names shogi pieces
      in a language that translates them; English and a language with no catalogue still work.
- [x] 3.3 Turkish session: forum categories and variant tooltips translated; a handicap shogi
      game's start name translated on the game page; colour names in a xiangqi lobby seek.
- [x] 3.4 English: every page starts, no console errors; Playwright e2e + gui suites pass.
- [x] 3.5 Network: no `client.json` fetch at start; the catalogue script is cached on the second page.

## 4. Notes from implementation (2026-12-06)

- `pieceName()` keeps its `_()`: catalogued and custom variants carry piece names written by users
  ("queen", "knight"), and that call is what translates the common ones. For the built-in tables
  the second lookup is a no-op. `presetLabel()`, whose table is all built-in, dropped its `_()`.
- "manchu+" is `_('manchu') + '+'`, like the beta suffix, for the msgid translators already have.
- `boardSummary.ts` already had a `colorName(variant, color)`; it calls the new one as
  `variantColor.colorName(...)`.
- `tests/studyGamebookPlayback.test.ts` built a variant with lowercase colours (`'white'`), not a
  `ColorName`; the typed table has no entry for it. Fixture corrected to `'White'`/`'Black'`.
- Verified live: Hungarian Settings "Játék kategóriák", Zen "Ki"/"Be", category picker, puzzle
  "Világos lép"; Turkish forum categories, variant names and tooltips ("TEDARIK SATRANCI ᴮᴱᵀᴬ"
  keeps its translation), the alternative start offered as "Mızrak HC" with value "Lance HC", and
  the game page naming it "Mızrak HC"; only `client.js` requested, no `client.json`; a blocked
  catalogue leaves the page working in English. Playwright e2e + gui 90/90; 14 pages with no
  console errors. Not exercised live: the decline-reason select (needs an incoming challenge).
