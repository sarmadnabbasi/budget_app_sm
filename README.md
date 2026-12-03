# Budget — Household spending tracker

A small, mobile-first web app for tracking household spending. It was built to
replace an Android app: open it in a phone browser and "Add to home screen" and
it behaves like a native app (full screen, own icon, works offline).

**It runs two ways, both free:** locally on a PC (see *Running it locally*) or on
free static hosting so it's available on both PC and phone (see **HOSTING.md**).
There is no account, no server to pay for and no build step.

**Live site:** https://sarmadnabhas.github.io/budget_app_sm/
(GitHub Pages, free. Repo: `sarmadnabhas/budget_app_sm`.)

Data is stored in the browser's local storage on each device, with JSON
backup/restore built in. Optionally, free Firebase sync can keep one shared
budget across PC and phone (off by default — see **HOSTING.md**).

## What it does

- **Log expenses** with amount, category, optional note, date and payment method
  (cash / debit / credit card).
- **More than one category per entry** — bills often belong to two. Tag
  *Electricity bill* as both **Household** and **Compulsory**. One category stays
  the **main** one (it owns the money, so every total and chart still adds up);
  the others are extra labels shown next to the entry.
- **Log money in** — pay, business income, freelance work and so on, with the
  **source** of each amount. The Home screen then shows *in / out / left over*
  for the month instead of spending alone.
- **Categories** — ships with Household, Compulsory, Entertainment, Food,
  Transport, Health and Other. Any category can be renamed, recoloured, given an
  emoji and an optional monthly limit, reordered or deleted. New categories can
  be added. Deleting a category never deletes money records — its expenses are
  moved to another category.
- **Income sources** — ships with Salary, Business, Freelance, Investment, Gift
  and Other, and you can add your own (Rental, Pension…). Deleting a source keeps
  its entries and moves them to another source.
- **Credit-card installments** — switch on *Split into installments* for a card
  purchase and pick 2–60 months. Only that month's share counts towards
  spending. Rounding remainders are added to the final payment so the parts
  always sum back to the exact purchase amount.
- **This month** view — total spent, comparison with the previous month,
  one-off vs. installment split, money in vs. money out with what is left over,
  optional overall monthly budget bar, spending per category with share and
  limit, and a day-grouped list of entries.
- **History** — 3/6/12-month range switch, total, average per month, highest
  month, money in, a month-by-month bar chart, a category doughnut chart with
  legend, the biggest items (grouped by note) and a jump-to-month list.
- **Plans** — every installment purchase with paid/remaining count, remaining
  amount, a per-month progress strip, and a full payment schedule per plan.
- **Settings** — 33 currencies, monthly budget, category management, income
  source management, dark/light theme, JSON backup download and restore
  (replace or merge), and a reset.
- **Voice entry (push to talk)** — in the add-expense sheet, tap the mic and say
  the expense, e.g. *"spent forty five on groceries yesterday"* or *"1200 over 6
  months laptop"*. The form is pre-filled and read back to you, then you tap
  **Save** yourself. Voice **never** saves on its own — see below.

## More than one category per entry

A single expense often belongs to several buckets at once — an electricity bill
is both a **household** cost and **compulsory**. In the add-expense sheet you can
now tap more than one category chip.

One category is always the **main** one. It owns the money, which is what keeps
the arithmetic honest: a $340 bill tagged Household *and* Compulsory counts
**once** towards the month's total, and shows up under Household in the doughnut
chart. The Compulsory row on the home screen then says *"also tagged on $340"*
rather than adding a second $340 to the pile.

The sheet tells you which one is main (*"Counted under Household · also tagged
Compulsory"*) and lets you tap a name to swap which one owns the amount.
Deleting a category never deletes an expense — records that merely carried it as
an extra tag simply lose that label.

## Money in and where it came from

Tap **Add money in** and pick the **source** — Salary, Business, Freelance,
Investment, Gift, Other, or any source you create in Settings. Each source has
its own emoji and colour, so the Home screen can show you *which* income it came
from and not just a single number.

Income is kept completely separate from spending categories, so it never shows up
in "where it went". The Home screen instead shows three figures for the month —
**in**, **out** and **left over** (or *overspent*) — plus a row per source and
the actual entries. Marking an amount as *repeats every month* records that it is
regular income such as a salary; it is a label, and nothing is created
automatically on your behalf.

## Voice entry

A microphone button sits at the top of the add-expense sheet. Tap it, speak, and
the form fills itself in:

| You say | It fills in |
| --- | --- |
| *"spent forty five dollars on groceries yesterday"* | 45.00 · Household · groceries · yesterday |
| *"coffee three fifty"* | 3.50 · Food · coffee |
| *"fuel 80"* | 80.00 · Transport · fuel |
| *"1200 over 6 months laptop"* | 1200.00 · 6 months · Card · November start |
| *"paid 50 cash for cinema"* | 50.00 · Entertainment · cash |
| *"school fees 500 on the 5th"* | 500.00 · Compulsory · on the 5th |
| *"twelve hundred for a laptop on card"* | 1200.00 · card |
| *"100 doctor day before yesterday"* | 100.00 · Health · two days ago |

**Voice fills the form; it never commits.** After a phrase is heard, the voice
row shows what it understood in plain words (*"Filled $45.00 · Household ·
Nov 22 — check it, then tap Save"*) and puts the cursor on the amount. Speech
recognition confuses *fifteen* and *fifty* often enough that a finance app should
never save a misheard number silently, so **Save** always stays your decision.

**What it understands:** digit amounts (`45`, `45.75`, `1,200`, `2k`), number
words (`forty five`, `twelve hundred`, `two hundred and fifty`), money shorthand
(`three fifty` = 3.50), currency words (dollars, rupees, dirhams, pounds…),
installments (`over 6 months`, `in 4 installments` — which implies card), payment
method (cash / card / credit / debit), dates (today, yesterday, tomorrow, day
before yesterday, weekday names, month names, `on the 5th`) and categories —
both your real category names and common synonyms (`groceries` → Household,
`cinema` → Entertainment).

**Browser support:** Chrome, Edge, and Chrome on Android. Desktop Firefox and
Safari have no speech recognition API; the mic button then shows as disabled
with *"Voice input not available here"* and the form works exactly as before —
typing is never blocked. Voice also needs **https** (or `localhost`), and Chrome
sends the audio to Google's servers to transcribe it, so voice entry needs an
internet connection. All other app features stay fully offline.

**No keys, no cost, no backend.** The parser is plain JavaScript in `js/voice.js`.
There is no AI service, no API key and nothing to pay for.

## Running it locally

**Windows — easiest:** double-click `start-budget.bat`. A command window opens,
and your browser loads the app at `http://localhost:8765/`. Keep the window open
while you use the app; close it to stop. Nothing is installed by this script.

**macOS / Linux:** run `./start-budget.sh` from this folder (if needed, once:
`chmod +x start-budget.sh`). Stop with Ctrl+C.

**What the scripts do:** they start a tiny local web server on your own PC. They
use Python if it is available, otherwise `server.js` (Node.js). If neither is
installed, the launcher just opens `index.html` directly.

**Why a local server instead of opening the file?**

| | Local server (`localhost`) | Double-clicking `index.html` |
| --- | --- | --- |
| All features work | Yes | Yes |
| Data survives page reloads | Yes | Yes |
| Data location is stable | Yes — tied to `localhost:8765` | Tied to the exact file path |
| Works offline / installable | Yes | No (browsers block service workers on `file://`) |
| Bookmark you can rely on | Yes | Yes, but moving the folder breaks the data link |

Either way the data stays on your PC. The local server is simply the more stable
home for it. **Pick one method and stick to it** — browser storage is per-origin,
so data saved via `localhost:8765` will not appear if you later open the file
directly (and vice versa). Use Settings → *Download backup* before switching.

Port 8765 is used by default. If it is busy, either stop the other copy or run:
`set PORT=9000 && node server.js`.

## Files

| Path | Purpose |
| --- | --- |
| `index.html` | App shell: app bar, 4 view containers, 5 bottom sheets, tab bar, FAB |
| `css/style.css` | All styling; mobile-first, dark default + light theme, safe-area aware |
| `js/store.js` | Data layer: persistence, migration, installment math, income, all reports |
| `js/app.js` | UI layer: view rendering, sheets, charts, events, routing, voice wiring |
| `PROJECT-BRIEF.md` | Standing context for a new chat: constraints, data rules, conventions, verification |
| `js/voice.js` | Push-to-talk: pure transcript parser + Web Speech API wrapper |
| `js/sync.js` | Optional cross-device sync via Firebase REST (no SDK, no CDN) |
| `js/firebase-config.js` | Optional: embed your Firebase project so new devices only need email + password |
| `js/vendor/chart.umd.min.js` | Chart.js 4.4.1, bundled locally — no CDN, no internet needed |
| `start-budget.bat` | Windows one-click launcher |
| `start-budget.sh` | macOS / Linux launcher |
| `server.js` | Fallback static server (Node.js, no dependencies) |
| `manifest.json` | PWA metadata so it installs as a phone app |
| `HOSTING.md` | Free hosting (GitHub Pages) + free Firebase sync setup |
| `.nojekyll` | Tells GitHub Pages to serve files as-is, no Jekyll |
| `sw.js` | Service worker: offline cache of the app shell |
| `icons/icon.svg`, `icons/icon-maskable.svg` | App icons |

No build step. Plain HTML/CSS/JS. **Zero external dependencies** — Chart.js is
vendored in `js/vendor/`, so the app makes no network requests at all and works
with your internet disconnected. If Chart.js somehow fails to load, the rest of
the app still works and only the chart boxes stay empty.

## Working on this project

Starting a new chat? Say **one line**:

> Read PROJECT-BRIEF.md and README.md, then: <your task>

`PROJECT-BRIEF.md` holds the parts that never change — zero-cost constraints,
storage keys, the data model, script order, and the three files that must be
edited together when adding a JS file. There is no need to re-explain any of it.

## Entry paths

- `index.html` — opens on the *This month* view (served at `http://localhost:8765/`).
- `index.html#home` / `#history` / `#plans` / `#settings` — deep-links to a view
  (the hash updates as you switch tabs, and reloading keeps the view).
- No URL parameters. The visible month is in-memory state, advanced with the
  ‹ › arrows (or ← → keys on desktop).

## Data model and storage

- **Storage:** `localStorage` under the single key `household-budget-v1`.
  Unreadable data is copied to `household-budget-v1-recovered-<timestamp>`
  before anything else happens, and the app never clears the key on load.
- **Shape:**

```json
{
  "version": 1,
  "settings": { "currency": "USD", "symbol": "$", "locale": "", "theme": "dark", "totalBudget": 2000, "monthStartDay": 1 },
  "categories": [{ "id": "household", "name": "Household", "emoji": "🏠", "color": "#4f9cf9", "budget": 800, "order": 0 }],
  "expenses": [{ "id": "exp_...", "amount": 1200, "categoryId": "compulsory",
                 "extraCategoryIds": ["household"], "note": "Laptop", "date": "2026-09-08",
                 "method": "credit", "months": 6, "createdAt": "..." }],
  "incomeSources": [{ "id": "salary", "name": "Salary", "emoji": "💼", "color": "#3fc4a6", "order": 0 }],
  "incomes": [{ "id": "inc_...", "amount": 4200, "sourceId": "salary", "note": "Monthly pay",
                "date": "2026-09-01", "recurring": true, "createdAt": "..." }],
  "updatedAt": "..."
}
```

- `months` is `0` for a single payment, or `2–60` for an installment plan.
  An installment plan's charges are derived, not stored per month:
  `chargedInMonth(expense, "YYYY-MM")` returns that month's share (or `0`).
- `amount` is always the **full** purchase price, not the monthly share.
- `categoryId` is the **main** category and is the only one that owns money in
  totals and charts. `extraCategoryIds` are additional labels only, so a
  multi-tagged bill can never be counted twice.
- `incomes` are kept apart from `expenses` and never affect spending totals.
  `recurring` is a label; nothing is auto-created.
- Older/odd shapes (`items`, `value`, `cat`, `desc`, `day`, `tags`) are migrated
  on load and on import, so old exports still restore. A store that predates
  income simply gets the default sources and no income records.
- **Backups:** Settings → *Download backup (.json)* writes one file containing
  settings, categories and every expense. Restore offers replace or merge.

## Verified behaviour

Checked in a headless browser on a 390 px phone viewport (and 1280 px desktop):

- Home, History, Plans, Settings and the add-expense sheet all render correctly
  with realistic seeded data; no raw markup leaking, no overlap.
- Both history charts render from the **local** Chart.js copy with no network
  access, confirming the app is fully self-contained and offline-capable.
- No external URLs remain in `index.html`; the app makes no network requests.
- 89/89 automated data-layer assertions pass (multi-category + income build),
  including: a legacy store with no income fields keeps every expense and gains
  default sources; a bill tagged Household + Compulsory counts **once** in the
  month total and the per-category sum still equals that total; the main
  category is never duplicated inside `extraCategoryIds`; deleting a category
  keeps the expense, drops the dead tag, and never leaves the new main category
  in the tag list; income totals, per-source shares and net are correct; invalid
  income is rejected; export→import round trips carry income and tags with no
  duplicates; sync merge carries income, honours remote income deletes, and
  repairs orphaned source ids and ghost tags.
- 89/89 automated UI assertions pass in the real app (390 px), covering: tapping
  two category chips, the "counted under … also tagged" hint, promoting a tag to
  main, tags not leaking into the next entry, the money-in sheet with source
  chips, In/Out/Left over on Home, editing income, refusing a zero amount,
  adding and deleting an income source while keeping its entries, and that tags
  and income survive a page reload.
- 60/60 automated data-layer assertions pass, including: installment parts
  always sum to the total (including `0.05` over 3 and `1000` over 7), charges
  only land inside a plan's month window, cash and single card payments stay in
  their own month, plan progress and end month are correct, category deletion
  preserves expenses with no orphan category ids, comma/symbol amount parsing,
  month arithmetic across year boundaries, invalid amounts rejected, and
  export→import round trips (merge and replace, plus legacy format migration).
- 66/66 automated voice-parser assertions pass, covering the phrasings listed
  above plus the traps: `"6 months"` is never read as the amount, `"the 5th"`
  becomes a date instead of a number, `"day before yesterday"` is two days ago,
  `"three fifty"` is 3.50 not 350, out-of-range installment counts are rejected
  with a warning, renamed/custom category names win over synonyms, and deleted
  categories are not matched.
- 33/33 automated voice UI assertions pass in the real app: the mic fills amount,
  category, note, date, method and the installment switch; the read-back text
  appears; an unrecognised phrase warns instead of guessing; a second phrase
  replaces the first; closing and reopening the sheet resets the mic; and —
  critically — **no expense is ever created by voice alone**, while tapping
  Save right after does store it.

## Remaining ideas

- Recurring monthly bills (rent, subscriptions) auto-created each month.
- Per-category budget alerts and a month-over-month category comparison.
- CSV export for spreadsheets.
- Keyboard-first entry for desktop use (type an amount, Enter to save).
- Edit an income entry directly from the History view.
- A savings/goal view built on money-in minus money-out.
