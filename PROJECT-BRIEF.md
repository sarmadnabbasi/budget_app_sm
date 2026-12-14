# Project brief — Budget app

**Read this first.** It is the standing context for any new chat working on this
repo, so the owner never has to re-explain the project. Point a new chat at this
file instead of pasting a long brief.

---

## The project

A household spending tracker, built as a mobile-first PWA. Plain HTML/CSS/JS —
**no build step, no framework, no npm.**

| | |
| --- | --- |
| Repo (public, free plan) | `sarmadnabhas/budget_app_sm` |
| Live site | https://sarmadnabhas.github.io/budget_app_sm/ |
| Used on | Windows PC + Android phone |
| Original goal | Replace an Android app; log spending, split card purchases into installments, see past months and where money goes |

## Hard constraints

These are not preferences. Breaking one breaks the project.

1. **Cost must be zero.** No paid hosting, no Firebase Blaze, no Cloud Functions,
   no service that needs a credit card.
2. **Static files only.** No bundler, no npm dependency, no backend. `server.js`
   exists only as an optional local dev server.
3. **No runtime CDN.** Chart.js is vendored at `js/vendor/chart.umd.min.js` so the
   app works with the internet off. A new library must be vendored locally by
   hand, or better, written from scratch.
4. **The repo is public.** No secrets, no private keys. The Firebase `apiKey` is
   public by design; real protection is the Realtime Database rules.
5. **Offline-first.** Everything must work with no connection, except Firebase
   sync and voice transcription.
6. **Mobile-first.** Correct at 390 px, also correct at 1280 px desktop.

## Data rules — the most important section

Losing a user's money records is the worst possible failure here.

- **One storage key:** `household-budget-v1` in `localStorage`.
  - Never rename it. Never `localStorage.clear()`. Never `removeItem()`.
  - Never point at a new key that ignores old records.
  - Never use default/sample data to "fix" missing records.
- Unreadable data is copied to `household-budget-v1-recovered-<timestamp>`
  before anything else happens. Keep that behaviour.
- Other keys: sync config `household-budget-sync-config`, session
  `household-budget-sync-session`, opt-out `household-budget-sync-disabled`.
- **Shape:**

```json
{
  "version": 1,
  "settings": { "currency": "USD", "symbol": "$", "locale": "", "theme": "dark",
                "totalBudget": 2000, "monthStartDay": 1 },
  "categories": [{ "id": "household", "name": "Household", "emoji": "🏠",
                   "color": "#4f9cf9", "budget": 800, "order": 0 }],
  "expenses": [{ "id": "exp_...", "amount": 1200, "categoryId": "compulsory",
                 "extraCategoryIds": ["household"], "note": "Laptop",
                 "date": "2026-09-08", "method": "credit", "months": 6,
                 "createdAt": "...", "updatedAt": "..." }],
  "incomeSources": [{ "id": "salary", "name": "Salary", "emoji": "💼",
                      "color": "#3fc4a6", "order": 0 }],
  "incomes": [{ "id": "inc_...", "amount": 4200, "sourceId": "salary",
                "note": "Monthly pay", "date": "2026-09-01", "recurring": true,
                "createdAt": "...", "updatedAt": "..." }],
  "tombstones": { "expenses": {}, "categories": {}, "incomes": {}, "incomeSources": {} },
  "updatedAt": "..."
}
```

- `amount` is the **full purchase price**, never the monthly share.
- `months` is `0` for a single payment, or `2–60` for installments.
- **Installment charges are derived, never stored.** `splitAmount()` works in
  integer cents and puts the remainder on the final part, so parts always sum
  back to the exact total. Don't regress this.
- **Multi-category is one main + extra labels.** `categoryId` is the MAIN
  category and the ONLY one that owns money in totals and charts.
  `extraCategoryIds` are labels only. This is deliberate: it keeps every total
  and chart adding up, so a bill tagged Household + Compulsory is counted once.
  Never sum `extraCategoryIds` into a total — that double-counts real money.
- When the primary category changes or is deleted, the new primary must also be
  removed from `extraCategoryIds`, or `normalise()` strips it on next load.
- `incomes` are separate from `expenses` and never affect spending. `recurring`
  is a label only — nothing is auto-created.
- Legacy import shapes (`items`, `value`, `cat`, `desc`, `day`, `tags`,
  `credits`, `source`) must keep migrating on load and on import. A store that
  predates income gets default sources and zero incomes; do not invent records.
- **Filters are UI-only and never persisted.** `ui.filters` in `js/app.js` is
  in-memory. Do not write it to `localStorage` or to the synced payload: a filter
  left over from a previous session could silently hide real records and look
  like data loss. Filters always reset to "all" on reload.
- **Filtering never changes a total.** A filter narrows only the *listed* rows.
  The month total, the In/Out/Left-over figures and every chart stay whole. The
  entry count becomes `n of m · <filtered total>` so the user can see it is a
  partial view.
- **The category filter matches the primary OR an extra tag** (`matchesCategoryFilter`).
  It is a read-only view helper. It must not be confused with the "main owns the
  money" rule above — never feed a filtered total back into a stored value.
- **CSV export is read-only.** `exportCSV()` builds a string and returns it; it
  must never mutate, re-save or re-order the store. Guardrails in it:
  UTF-8 BOM (Excel), CRLF, RFC-4180 quoting applied **exactly once** at join
  time, numeric columns emitted verbatim (no quoting, no thousands separators),
  and a leading apostrophe on any cell starting `= + - @` to defuse spreadsheet
  formula injection. Escape once — escaping while building *and* at join yields
  doubled `""""` quotes.

## Files

| Path | Purpose |
| --- | --- |
| `index.html` | App shell: app bar, 4 views, 3 bottom sheets, tab bar, FAB |
| `css/style.css` | All styling, mobile-first, dark default + light theme |
| `js/store.js` | Data layer: persistence, migration, installment math, reports |
| `js/app.js` | UI layer: rendering, sheets, charts, events, routing, voice wiring |
| `js/voice.js` | Push-to-talk: pure transcript parser + Web Speech wrapper |
| `js/sync.js` | Optional cross-device sync via Firebase REST (no SDK) |
| `js/firebase-config.js` | Optional embedded Firebase project config |
| `js/vendor/chart.umd.min.js` | Chart.js 4.4.1, vendored |
| `sw.js` | Service worker, offline cache (`CACHE_VERSION`) |
| `manifest.json` | PWA metadata |
| `download.html` | Tool page that zips every app file. **Not** the app |
| `README.md` | User-facing docs |
| `HOSTING.md` | GitHub Pages + Firebase setup steps |

## Conventions

- Vanilla ES5-style JS inside IIFEs. Globals: `window.BudgetStore`,
  `window.BudgetSync`, `window.BudgetVoice`.
- **Script order in `index.html` matters:**
  `store.js` → `firebase-config.js` → `sync.js` → `voice.js` →
  `chart.umd.min.js` (defer) → `app.js` (defer).
- **Adding a new JS file requires three edits**, not one:
  1. `<script>` in `index.html`
  2. `ASSETS` in `sw.js` **and** bump `CACHE_VERSION`
  3. `FILES` in `download.html`
- CSS: variables in `:root` plus `[data-theme="light"]`. Keep
  `[hidden] { display: none !important; }` — component `display` rules
  otherwise beat it and sheets appear on load.
- Escape every user string with `esc()`. Never write a literal `</script>` or
  `<script>` inside inline JS.

## Verification rules

- **Logic changes:** console/DOM assertions only. **No screenshots.**
- **Layout changes:** one 390 px mobile check and one 1280 px desktop check.
  Never accept a clean console as proof of correct rendering.
- Stub `window.BudgetVoice.start` to test voice paths headlessly.
- I cannot reach `github.io`. My fetches return 404. Do not try to verify the
  live site; ask the owner instead.
- A fresh Playwright browser has empty `localStorage`. That is not evidence the
  owner's data was lost.

## Deployment

- The agent **cannot push to GitHub** — no token, no OAuth. The agent edits the
  project files; the owner pushes with GitHub Desktop.
- `download.html` builds the zip. Rebuild it only when actually pushing, not on
  every change.

## Non-negotiables in the app

- **Voice never saves.** Speech fills the form; the user taps Save. A silent
  misheard number in a finance app is worse than no feature.
- Deleting a category never deletes expenses — they move to another category.
  Records that only carried it as an extra tag just lose that label.
- Deleting an income source never deletes income — entries move to another
  source. The last remaining category/source cannot be deleted.
- Sync must never overwrite newer local records (timestamp merge + tombstones;
  `load()` uses `lastRaw` stale-detection for two-tab safety). All four
  collections (expenses, categories, incomes, incomeSources) sync the same way
  via `SYNC_KINDS` in `store.js`.

---

## Starting a new chat

Paste **one line**, not a brief:

> Read PROJECT-BRIEF.md and README.md, then: <your task>

## Task message template

```
Task: <one feature, one sentence>

Behaviour:
- <bullet>
- <bullet>

Files: <name them, or "you decide">
Constraints: static only, no build step, keep the storage key and all data rules
in PROJECT-BRIEF.md
Verification: logic only, no screenshots
Report back: files changed + what you tested
```
