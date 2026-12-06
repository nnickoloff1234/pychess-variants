## Why

Raised by Nikolay on 2026-10-11 while reviewing PR #2377 (`accessibility-sight-impairment`), on its
`N_()` marker in `client/i18n.ts`: *"isn't this the proper fix though — to always load translations
first before anything else that might depend on them?"* It is.

**The constraint today.** The client is one IIFE bundle (`esbuild.mjs:12`, `format: 'iife'`). When
it runs, every module's top-level code runs at once. Only afterwards does `client/main.ts`
(`loadTranslations()`, ~line 507) `fetch` `/static/lang/<lang>/LC_MESSAGES/client.json` and
`i18n.loadJSON()` it, and `start()` waits for that. An IIFE cannot top-level `await`, so **no
module-level code can ever see the translations**: any `_()` evaluated while the bundle loads
returns the English msgid, and that English is kept for the life of the page.

**A live bug from it, measured 2026-10-11:** `client/i18n.ts:68`
`export const translatedGameCategory = _('Game Category');`. In a Hungarian session the Settings
panel shows its neighbours translated ("Hang", "Háttér", "Tábla beállítások") but **"Game Category"
in English**, although `lang/hu/LC_MESSAGES/client.po` has `msgstr "Játék kategóriák"`.

**The workarounds the constraint has produced:**

- upstream's marker-only lists in `client/i18n.ts` (`translatedColorNames`, `translatedPieceNames`,
  `translatedVariantDisplayNames`, `translatedCustomStartPositions`, `translatedTooltips`, …), headed
  *"Do not use / These lists are only here to mark these texts translatable"*: arrays of `_()` calls
  whose values nobody reads, only so `pybabel extract` finds the strings;
- PR #2377's piece-name tables (`client/pieceNames.ts`, `client/variants.ts`) and bughouse chat
  presets (`two-board/round/chatPresets.ts`): entries written with `_()`, which returns English at
  load, then translated again with `_(name)` at display time (`pieceName()`, `presetLabel()`). An
  `N_()` marker was tried for this and dropped in review;
- upstream `variants.ts` pocket tables written `'p-piece': _('pawn')` at module level, which are
  therefore always English (replaced by `pieceName()` in PR #2377);
- the comment in `main.ts` explaining why the header menus are wired *before* the translation
  fetch: `start()` only runs a round trip after first paint.

**The language never changes without a reload** (the picker POSTs to `/translation/select`), so
"translated once when the page starts" is correct for the whole life of a page.

## What Changes

Load the language's catalogue with a classic `<script>` before the bundle; the browser runs scripts
in order, so it is there before any module code runs.

1. **`lang/po2json.sh`** writes `static/lang/<lang>/LC_MESSAGES/client.js`,
   `window.PYCHESS_I18N = <the JSON>;`, **in place of** `client.json`: `main.ts` is its only reader,
   so there stays one generated file per language.
2. **`templates/base.html`**: `<script src="{{ local_static(...client.js) }}">` for the session
   language just before `{% block js %}` — one place, ahead of every page's bundle tag, versioned and
   served like the bundle (findings.md).
3. **`client/i18n.ts`**: load `window.PYCHESS_I18N` into the `gettext()` instance and set the
   locale when the module is created. `i18n.ts` is imported by nearly every module, so it is
   evaluated first.
4. **`client/main.ts`**: remove `loadTranslations()` and its `fetch`; call `start()` directly. The
   early `initTopNavDisclosures()` special case and its comment go back to normal order.
5. **Translate where the string is written.** With `_()` working at load, the five English-only
   places become correct with no change of their own, and the workarounds go:
   - `pieceName()` and `presetLabel()` return the table entry without their second `_()`;
   - **all five marker-only lists in `i18n.ts` are deleted** (decided 2026-12-06, one PR):
     - piece names: already marked in the piece-name tables, deleted outright;
     - variant display names and tooltips: `displayName: _('…')` and `tooltip: _('…')` in the
       variant table, and the getters drop their `_()`. A variant that has no `displayName` and
       whose name the list marked gets an explicit `displayName: _('<name>')`, so every existing
       translation keeps its msgid. A beta suffix stays outside the msgid
       (`_('supply chess') + ' ᴮᴱᵀᴬ'`), which is the msgid translators already have;
     - colours: `colors.first` is a key (gauge and chart colours, the side icon's CSS class, the
       shogi sente/gote test), so it stays English; a `colorName()` table in `variantColor.ts`,
       typed `Record<ColorName, string>` so a new colour cannot lack a name, replaces
       `_(variant.colors.first)` at its 14 call sites;
     - alternative start names: the name is a key too (KIF paste matching, the handicap suffix
       test), so it stays English; an `alternateStartLabel()` beside `alternateStartName()` in
       `view.ts` holds the 26 names and is used by the lobby, the game info and the profile,
       which today show the name in English.
6. **Two defects of the same kind, fixed while here:**
   - the challenge decline reasons are marked nowhere and so never translated; they are written
     twice (`challengeView.ts`, `directChallenge.ts`) and become one marked table;
   - bughouse's lobby tooltip is the placeholder `'bughousebughousebughousebughouse.'`.

## Open questions — answered 2026-12-06 in `findings.md`

- **Cache busting.** `static()` versions URLs? The catalogue must refresh when translations update,
  like the bundle does.
- **Pages with no `#pychess-variants` element** and the error path: today a failed fetch falls back
  to English (`i18n.setLocale('')`); a missing script must fall back the same way.
- **Language codes**: `data-lang` / `{{ lang }}` vs. the `static/lang/<dir>` names (`zh_CN`,
  `gl_ES`, …) — use whatever `loadTranslations()` uses today.
- **First paint**: one blocking ~30 KB script (cached after the first page) replaces a fetch that
  already delayed `start()`; confirm nothing renders later than today.
- **Tests**: Jest never loads `client.json`; check nothing there relies on the fetch.

## Impact

- `lang/po2json.sh`, `static/lang/*/LC_MESSAGES/client.{json→js}`, `templates/base.html`,
  `client/i18n.ts`, `client/main.ts`, `client/variants.ts`, `client/variantColor.ts`,
  `client/view.ts` and the call sites of colour and start names, `client/challengeView.ts`,
  `client/directChallenge.ts`, `client/two-board/round/chatPresets.ts`. No server change.
- New msgids only where a string was never marked (the drifted display names and tooltips, the
  decline reasons, the bughouse tooltip). Fixes five English-only places (findings.md).
- Upstream decision: it changes how every page starts.
