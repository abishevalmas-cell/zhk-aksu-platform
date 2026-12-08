# CLAUDE.md — ЖК АКСУ platform

Residential complex management app (Russian UI). Next.js 15 on Vercel; data in
Redis via `@vercel/kv` (falls back to in-memory storage when `KV_REST_API_URL`
is not set). Users talk Russian — answer in Russian.

## Architecture

- `public/app.html` — the whole UI. A **pre-built, minified React bundle**
  (Parcel, one huge `<script type="module">` around line 293–407) plus plain
  `<script>` blocks appended after it (reminders, Green API/WhatsApp, history,
  balance dashboard, utility bill distribution, Kaspi QR). **There is no React
  source in the repo.** `app/page.js` redirects `/` to `/app.html`.
- `public/sync.js` — loaded first. Synchronously loads all data from
  `GET /api/data` into `localStorage`, then mirrors `localStorage.setItem` of
  known keys back to the server (`PUT /api/data`, 800 ms debounce) and polls
  every 30 s. Also defines global helpers and the sidebar tools (see below).
- `public/meter-parser.js` — `window.parseMeterText()`: parser for bulk meter
  input text (WhatsApp format). Used by the bundle's «Массовый ввод».
- `public/export-xlsx.js` — Excel export, loaded on demand; uses SheetJS from cdnjs.
- `app/api/data/route.js` — GET all keys / PUT bulk. `app/api/auth`,
  `app/login` — password login (`APP_PASSWORD`, default `aksu2024`),
  cookie `zhk-auth`. `middleware.js` protects everything else.
- `app/import/page.js` — paste-JSON import page.

## Data keys

Each is a JSON value in KV and in `localStorage`:
`zhk-apartments`, `zhk-meters`, `zhk-payments`, `zhk-employees`, `zhk-salary`,
`zhk-expenses`, `zhk-requests`, `zhk-common-meters`, `zhk-common-meter-defs`,
`zhk-global-tariffs`, `zhk-kaspi-phone` (plain string, not JSON),
`zhk-utility-bills`, `zhk-gas-off-months`, `zhk-odn-periods`.

**Adding a key = update all four lists:** `SYNC_KEYS` in `public/sync.js`,
`allKeys` in `app/api/data/route.js`, `KEYS` in the `data-transfer` script in
`public/app.html`, and the key list in `app/import/page.js`.

Record shapes: apartment `{id, number, owner, area, hasGas, hasIntercom,
hasElevator, hasInternet, hasHeating, tariffs:{electricity, autoCharge, gas,
cleaning, trash, intercom, security, elevator, odn, salary, internet}}`;
meter `{id, apartmentId, month, year, electricity, electricityStorage,
autoCharge, _rawEl, _rawElS, _rawAC, notes}` — `_raw*` are the meter readings,
the other three are usage = reading − previous month's raw reading; payment
`{id, apartmentId, month, year, amount, paidAt, method: cash|transfer|card, note}`.

## Charges (keep all copies consistent)

The monthly charge is computed in several places that must agree:

1. Bundle function `h(e,t,_m,_y)` (apartment, meter-usage object, month, year),
   called at 15 sites — each passes the month/year variables in scope.
2. Three identical plain-JS copies `calcCharges(apt, meter, month, year)` in
   the appended scripts of `app.html` (bulk WhatsApp send, history, balance).
3. `calcCharges` in `public/export-xlsx.js`.

Per-period rules come from helpers in `sync.js`:
`gasOffMonth(month)` (gas not billed in months listed in `zhk-gas-off-months`)
and `odnForApt(baseOdn, month, year)` (per-apartment ОДН from
`zhk-odn-periods["<year>-<month>"].per` for apartments whose base `odn > 0`).

## Editing the minified bundle

- Make surgical replacements of exact, **unique** substrings (a small node
  script that asserts `indexOf` finds exactly one match). Never reformat it.
- Minified variable names differ per scope; read the surrounding code to find
  which variable holds month/year, etc.
- After every edit, extract each inline `<script>` and run `node --check`
  (the module block as `.mjs`).
- Prefer adding behaviour in separate files/scripts (as `sync.js`,
  `meter-parser.js`, `export-xlsx.js` do) and hooking into the bundle with a
  one-line call to a `window.*` function.

## Sidebar tools

Added by `addSidebarExtras()` in `sync.js` into the React sidebar `nav`
(`.fixed.left-0.top-0.h-full.w-56`): Импорт данных, Газ по месяцам, ОДН по
периодам, Исправить период, Выгрузить в Excel, Выход. They are plain-DOM modals
that write `localStorage`, `PUT` the changed keys to the server, then reload
(React state is read from `localStorage` only on load). The nav scrolls; the
last items may be below the fold.

## Testing

No test suite. What works well: a tiny node HTTP server that serves `public/`
and fakes `/api/data` with in-memory test data, plus Playwright (headless
Chromium) to click through the real UI — the bundle runs fine against it. For
`next dev`, log in with the password at `/login`.

## Deploying

Vercel builds every push: `master` → production, other branches → preview
deployments. **Previews use the same KV database as production**, so writes
on a preview change live data.
