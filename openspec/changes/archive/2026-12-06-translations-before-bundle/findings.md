# Findings — the open questions, answered 2026-12-06

## Cache busting

Today's catalogue is **not versioned**. `main.ts` fetches `model.assetURL + '/lang/…/client.json'`,
where `assetURL` is `STATIC_ROOT` (`data-asset-url`), with no query string. The bundle itself is
versioned: `env.globals["js"] = "/static/pychess-variants.js" + SOURCE_VERSION`
(`server/views/templating.py:53`). `local_static_url()` (`server/settings.py:82`) builds exactly
that shape for any path: `/static/<path>?v=<SOURCE_VERSION>`, served by the app rather than
`STATIC_ROOT`.

**So:** the catalogue tag uses `local_static("lang/" ~ lang ~ "/LC_MESSAGES/client.js")`. It is
then versioned and served like the bundle, which also fixes today's unversioned fetch. No server
helper is needed: `local_static` is already a template global.

## Language names

The session language is `LOCALE.get()` (`server/lang.py:10`), set from `session["lang"]` in
`middlewares.py:130` and rendered as `data-lang="{{ lang }}"`. `main.ts` uses that same value for
the folder name, so the template uses `{{ lang }}` unchanged. `static/lang/` has 28 folders,
including `en`.

## Fallback

A language with no folder gives a 404 for the script; `window.PYCHESS_I18N` is then undefined and
`i18n.ts` stays in English, which is what today's `catch` does with `setLocale('')`. English has a
catalogue (151 entries, identity translations) and keeps loading it, as it does today.

## Pages

Every template that emits the bundle tag (`{{ js }}`) extends `base.html`, directly or through
`template.html` / `team-base.html`. `base.html` ends with `{% block js %}{% endblock %}` after
`</html>`; a tag written just before that line, outside the block, is emitted on every such page
ahead of the bundle. The few standalone templates (`404.html`, `api.html`, `cwda_diagrams.html`)
load no bundle.

## First paint

The largest catalogue is Turkish, 92 KB pretty-printed and 85 KB compact; most are under 50 KB.
The `start()` that waits for a fetch today runs straight away instead, so the page starts sooner,
not later. The header-menu special case in `main.ts` (wired before the fetch) loses its reason.

## Jest

No test loads a catalogue. `tests/studyPractice.test.ts` mocks `client/i18n` entirely. jsdom's
`window` has no `PYCHESS_I18N`, so the module stays in English, as now.

## Translations evaluated at load (task 1.2)

Found with a TypeScript AST walk (gettext calls outside any function body or instance field):
248 calls in 6 files.

| Where | Calls | Used as | Today |
|---|---|---|---|
| `i18n.ts` "Do not use" lists | ~140 | never read; mark strings that are translated at runtime by key (`_(variant.colors.first)`, `_(this._displayName)`, `_(this._tooltip)`) | correct; **keep** — removing them would drop the strings from extraction |
| `i18n.ts:63` `translatedGameCategory` | 1 | shown as is | **English-only bug**, measured |
| `i18n.ts:65` `GAME_CATEGORY_LABELS` | 8 | shown as is via `gameCategoryLabel()` (lobby category picker, variant groups) | **English-only bug** (`hu`, `tr`, `en_GB` translate them) |
| `zen.ts:8` Zen mode Off/On | 2 | shown as is | **English-only bug**, measured; `Off` is translated in 19 languages |
| `forum.ts:136` default forum categories | 10 | shown as is | **English-only bug**, measured; only `tr` translates them so far |
| `study/studyView.ts:73` permission choices | 5 | shown as is | **English-only bug**; no catalogue translates them yet |
| `variants.ts` piece-name tables | 57 | translated again in `pieceName()` | correct today; the second `_()` becomes redundant |
| `two-board/round/chatPresets.ts` | 10 | translated again in `presetLabel()` | correct today; the second `_()` becomes redundant |

Measured on the harness in a Hungarian session, forum page: Settings showed "Hang", "Háttér",
"Tábla beállítások" translated and **"Game Category"** in English; the Zen choices read **"Off" /
"On"** (catalogue: "Ki" / "Be"); the forum categories read in English (no Hungarian translation
exists for them).

**Not this bug:** the Settings "Language" button reads "Language" in a Hungarian session. It is
looked up by the *browser's* language (`navigator.language`, `i18n.ts:22`), on purpose, so someone
who picked a language they cannot read can still find the button. Left alone.

## Consequences for the plan

- 2.6 (delete the marker-only lists) is **dropped**: every list marks strings translated by key at
  runtime, which is still needed for extraction.
- The fix repairs five English-only places, not one.
