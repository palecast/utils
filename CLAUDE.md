# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A collection of standalone, ad-free browser tools and games, in three groups: everyday utilities, games and curiosities, and data-centre design tools. Each tool is a **single self-contained HTML file** with no build system, no package manager, and no server required. Open any `.html` file directly in a browser to run it.

## Running / Development

No build step. Just open files in a browser. For local development with live reload, any simple static file server works:

```bash
python3 -m http.server 8000
# or
npx serve .
```

## Architecture

### Adding a New Tool

1. Create a new `tool-name.html` file (self-contained: HTML + inline CSS + inline `<script>`)
2. Register it in `index.html` by adding an entry to the `utilities` array in the `<script>` block, with a `category` that is the id of one of the `sections` (`tools`, `games`, `data-centre`)
3. Add it to the matching section of `README.md`

### File Structure

- `index.html` — Landing page. `renderSections()` draws one headed section per entry in `sections[]` (Everyday tools, Games & curiosities, Data centre) and fills it with the `utilities[]` entries whose `category` is that section's id, in array order; the header nav and the phone-only jump links are built from the same list. A section sets the card label (`action`: "Open tool →", "Play →"); an entry may override it with its own `action` and may carry a short `tag` ("Daily puzzle", "How-to guide"), which `tagUrl` turns into a link of its own (the word games' tags open `#daily`, the guide tags open the tool's guide). A card is a `div` whose title link is stretched over it with `.card-link::after`, so the tag link can sit on top without nesting one link in another. An entry with a missing or unknown `category` is shown in the first section with a console warning. Tool URLs stay flat (`/stowaway`, not `/games/stowaway`): shared puzzle links and Stowaway's fetch of `common-thread.html` depend on them. Page title changes based on `window.location.hostname`. The hero carries a decorative dotted landscape (hiker, reader under a tree, kayaker, low sun) drawn on `<canvas id="scene">` by the last `<script>` block; it is animation only, has no dependencies, stands still under `prefers-reduced-motion` and stops while off screen.
- Each `*.html` — A standalone utility with no external file dependencies (except CDN links)
- `disclaimer.html` — Shared terms/disclaimer page linked from tool footers
- `org-chart-guide.html` — Static how-to guide for the Org Chart tool, linked from its header Help button
- `dc-room-viewer-guide.html` — Static how-to guide for the DC Room Viewer tool, linked from its header Help button
- `dc-single-line.html` — DC Single-Line Designer: electrical single-line diagrams for 5–50 MW data centres with a power-balance solver, scenarios, Sankey and PUE (see below)
- `dc-single-line-guide.html` — Static how-to guide for the DC Single-Line Designer, linked from its header Help button
- `dc-cross-connect.html` — DC Cross-Connects: register of cross-connects with hop trace, panel port maps and a room overlay (see below)
- `common-thread.html` — Common Thread, a word-grouping game. The `CATEGORY_DATA` array in its first `<script>` block feeds the whole game: add a category there (unique permanent id, 30 items, none that could belong to another category) and nothing else changes. A game deals all 30 items of each category or a random 10, 15 or 20 (`DEALS`, default 15, drawn by the seed), so `game.size`, not `SIZE`, is the number in play. A naturally closed smaller set (Greek letters) may have 15 to 29 items (`MIN_SIZE`); `pickCats(seed, count, avoid, size)` leaves it out of any game that draws more items than it has, and a link asking for more is rejected. Thirty stays the norm. Two categories whose members genuinely overlap (Oxford and Cambridge colleges) name each other in an optional `notWith` list, and `pickCats()` never puts them in the same game; `notWith` also covers an item that belongs in the other category without being listed there, and only such a pair may list the same item (a puzzle link that pairs them is rejected). An optional `goodWith` list names categories whose items are easily confused with this one's, and about every other pick is drawn from the partners of those already chosen. `difficulty` (1–3) is used too: a game gets at least one easy and one hard category. Keep a category from being guessable by form (few shared suffixes or head words, no item containing the category name). Invalid categories are skipped with a console warning. `?debug` exposes `window.commonThread` for testing and runs `formCheck()`, which warns in the console about categories guessable by form; keep it silent. The daily puzzle is seeded from the player's local date (`d` + YYYYMMDD, six categories of 15 items, history ignored so everyone gets the same board); `#daily` opens it. Give every new category `added` (the UTC date, `YYYY-MM-DD`): the daily puzzle leaves a category out until `DAILY_WAIT` (2) days after that date, so a day's board is the same for a copy of the page loaded before the category existed. Changing an existing category's items or pairings still changes that day's puzzle. The page checks for a newer version of itself (`checkVersion()`: on load, on returning to the tab and on opening New game, at most every five minutes) by fetching its own URL and comparing a hash of its two `<script data-ct>` blocks, and offers a refresh; its CSP therefore allows `connect-src 'self'` and nothing else. Mistakes are tallied per pair of categories in `game.mix` and shown as "What fooled you" in the summary. A solved game gets one score from `scoreOf()`: adjusted time (time played plus `MISTAKE_COST` and `HINT_COST` seconds per mistake and hint) set against a par of `PAR_PER_ITEM` seconds an item, as points out of 1,000 (par = 500); the constants are untuned first guesses, and a game given up has no score. The summary's "Share to WhatsApp" button opens `wa.me/?text=` with `shareText()`: a daily puzzle is named by its day with the `#daily` link, any other game carries its puzzle link; nothing is sent from the page itself
- `stowaway.html` — Stowaway, a word game with no word list of its own: at load it fetches `common-thread.html` (same origin), takes the `CATEGORY_DATA` array out of its first `<script data-ct>` block and `JSON.parse`s it, so **`CATEGORY_DATA` must stay strict JSON** (quoted keys, no comments or trailing commas inside the array). Opened from `file://` the fetch fails and the page says so; it needs a static server. A round is twelve words: nine from a home category (`CREW`) and three from another (`STOW`), and the two are always a `goodWith` pair that `notWith` does not forbid (`edgesOf()`), so adding a category with a `goodWith` partner to Common Thread adds rounds here with no change to this file. `pickRounds(seed, count, avoid, from)` draws the pairs (unmet pairings first, no category twice in a game), and which side is the crew depends on the seed and the pair alone. The clock runs only while a round is open: not between rounds and not under a dialog, when the words are also hidden. The daily puzzle (`d` + YYYYMMDD, `DAILY_ROUNDS` 8, history ignored, `#daily` opens it) honours Common Thread's `added` date and the same two-day wait. Scoring mirrors Common Thread's (`scoreOf()`: `MISTAKE_COST`, `HINT_COST`, `PAR_PER_ROUND`, untuned). It checks for a newer version of its own `<script data-sw>` block and of the category data, as Common Thread does for itself. `?debug` exposes `window.stowaway`
- `missing-link.html` — Missing Link, a word-chain game. The `LINK_DATA` object in its first `<script data-ml>` block feeds the whole game: each key is a first word and its value a space-separated list of words that can follow it to make a compound or fixed phrase (`"fire": "work place ..."`, order matters, single lower-case a–z words only); add pairs there and nothing else changes. A word is only usable as a missing link if it both follows something and has followers of its own, so give a new follower its own entry where possible. `makeChain(seed, links)` walks the pairs (seeded, backtracking, no word twice) to a chain of `2 × links + 1` words; the even places are shown and the odd ones are the gaps. A guess is right if it is the chain's word **or any other word that `fits()` both neighbours**, so a valid alternative is never marked wrong. "Letter" reveals the intended word a letter at a time; the last letter solves the gap as `'letters'`. The puzzle link is just `#seed=…&n=…` (`LINKS` 4, 6 or 8; `#daily` is `d` + YYYYMMDD with `DAILY_LINKS` 6), so **changing `LINK_DATA` changes the chain a seed or day produces** — unlike Common Thread there is no `added` date to shield the daily puzzle; the saved game keeps its own words, so a game in progress is unaffected. The clock stops and the chain is hidden while a dialog is open. Scoring mirrors Common Thread's (`scoreOf()`: `MISTAKE_COST`, `LETTER_COST`, `PAR_PER_LINK`, untuned). It checks for a newer version of its two `<script data-ml>` blocks, as Common Thread does. `?debug` exposes `window.missingLink`
- `latitude-globe.html` — Latitude Globe: slide copies of up to six countries east or west round a globe, each keeping its latitudes, to compare how far north or south they are. A canvas with d3-geo's orthographic projection; a slide only adds an offset to every longitude (`transform()`), and the per-country "Flip to other hemisphere" toggle (`F`) also negates latitudes. **Flipping must reverse each ring's vertex order**: d3-geo reads winding as inside/outside, so an unreversed ring fills the rest of the globe. By default a copy and its latitude band use only the country's main part, the polygons linked to the largest one by gaps under 500 km (`mainCluster()`); "Include outlying territories" uses them all. The 110m map is drawn while anything moves and the 50m map 150 ms after it stops. Places without an ISO number (Kosovo) are keyed `x-<name>`. `?debug` exposes `window.latitudeGlobe` for testing
- `dc-inventory.html` — **Obsolete**: unmaintained, deliberately absent from `index.html` (role-gated in `staticwebapp.config.json`); do not extend

### DC Room Viewer: 2D plan vs 3D view

`dc-room-viewer.html` has two tabs over the drawing area. The **2D plan** (Konva) is the only
authoritative editor — it owns `doc` and every mutation. The **3D view** (three.js) is a pure
render of the same `doc`: it never writes to it, and `markDirty()` marks the 3D scene stale so it
rebuilds on the next tab switch (or immediately, if 3D is already showing). Keep it that way — put
new editing affordances in the 2D path only.

Because a plan has no Z, three **optional** keys carry height, read only by the 3D view and
ignored by the plan and all 2D exports:

| Key | Where | Meaning |
|-----|-------|---------|
| `footprint.h` | component def | Component height in mm |
| `visual.mount` | component def | `'ceiling'` hangs the top at the ceiling (default: floor) |
| `visual.mountHeight` | component def | Underside height above the floor in mm; wins over `mount` |
| `room.ceilingHeight` | room | Wall/column height, and the anchor for ceiling mounts (default 3000) |

All are optional and absence is normal: `objectHeight()` / `objectBaseZ()` fall back to
`CATEGORY_HEIGHTS`, so rooms saved before heights existed still render correctly. `ensureDocDefaults`
backfills `room.ceilingHeight` the same way it backfills `wallThickness`. Equipment is drawn as its
extruded footprint — custom `visual.shapes` artwork, labels and dimensions stay in the 2D drawing.

Equipment is rendered with `InstancedMesh` (one unit box scaled per instance, plus one for
monitoring markers and one for front faces), which keeps a 2,000-rack hall at ~6 draw calls while
still giving per-object picking via `instanceId` → `userData.instanceIds`.

### DC Single-Line Designer: module layout

`dc-single-line.html` is one inline `<script>` that starts `const SLD = {};`. Each module is an
IIFE that attaches one namespace to `SLD` (e.g. `SLD.engine`), separated by
`// ===================== MODULE: <name> =====================` banners, in this order: util, catalog, model, rules, templates,
engine, layout, symbols, render, app, ui, fileio, editor, inspector, scenarios, sankey, analysis,
main. Modules only reference each other inside functions, never at load time, and optional modules
are called behind existence guards.

- `SLD.app.doc` is the single authoritative document (the saved `.sld.json`). Every edit goes
  through `SLD.app.commit(label, fn)` (one undo step; re-runs auto-layout on topology changes when
  `settings.autoArrange` is on, then re-solves and redraws).
- **engine** (`SLD.engine.solve`, capacity, contingency, annual, sankey…) and **layout**
  (`SLD.layout.auto` / `route`) are pure functions of `doc`: no DOM, no mutation (`layout.apply`
  is the only writer of positions). util, catalog, model, rules and templates are pure as well.
  Render, the Sankey and the analysis view only read `doc` and the solve result.
- **Adding a component type:** define it in the catalog's type list (ports, defaults, inspector
  `fields` with `help`) and add palette presets; allow its connections in the rules' feeder matrix
  (`SLD.rules.ALLOWED`); give it a drawing in the symbols module; then teach the engine its
  demand/loss/loading. `model.ensureDefaults` drops unknown types, so all four steps are needed.
- Zero JS dependencies: SVG drawing, auto-layout, Sankey and charts are hand-built.

### DC Cross-Connects: relationship to the room viewer

`dc-cross-connect.html` is a separate tool with its own file (`.xc.json`, `format: 'dc-cross-connect'`).
It never writes a room file: "Load room" reads a DC Room Viewer document and `roomFromDcRoom()`
copies a slim snapshot (outline, walls, cages, columns, non-monitoring equipment) into `doc.room`
as a read-only backdrop, so a register opens self-contained. The room viewer needs no knowledge of it.

- A circuit is an ordered list of `hops` (A end first, Z end last). A hop has a location and an
  optional panel and port; a hop that names a panel takes the panel's location (`effLoc()`).
- Locations are matched to room equipment by label, then pinned to the room object `id` (`locId`)
  so a later rename in the drawing still follows. `loc` (the label) stays as the fallback and CSV key.
- Every edit goes through `commit(fn)` (one undo step, then `renderAll()`); `reindex()` rebuilds
  the derived lookups and the issues list (port conflicts, unknown locations, out-of-range ports).
- Plan lines are schematic arcs between locations, not cable routes — the room format has no trays.
- Zero JS dependencies; the plan is hand-built SVG.

### Visual Design Conventions

See [DESIGN.md](DESIGN.md) for the full style guide (colors, typography, components, motion, responsive rules). Quick summary:

- **Palette**: warm off-white page (`#FAF8F5`), sage-green accent (`#4A5D47`), warm brown text (`#3A2F28` / `#6B5F54`). Shadows and borders are brown/accent-tinted — never black or gray.
- **Font**: Inter (weights 300/400/500/600) from Google Fonts, with a system-font fallback stack.
- **Layout**: white cards on the off-white background (not on a gradient); `border-radius` ladder of 8 / 12 / 16; single responsive breakpoint at `max-width: 768px`.
- **One-offs**: `ccy-tracker.html` uses `DM Serif Display` for its distinct branding — intentional exception, not the standard.

When adding or modifying a tool, follow DESIGN.md rather than copying styles from an arbitrary existing file — older tools may still reflect an earlier purple-gradient theme.

### External Dependencies (CDN)

- **Inter** (`fonts.googleapis.com/css2?family=Inter`) — loaded by every standard tool (weights 300/400/500/600)
- **Chart.js** (`cdn.jsdelivr.net/npm/chart.js`) — used by `currency-converter.html`, `ccy-tracker.html`, and `loan-calculator.html`
- **qrcode-generator** (`cdnjs.cloudflare.com/ajax/libs/qrcode-generator/1.4.4`, SRI-pinned) — used by `qr-generator.html` (UTF-8-correct QR encoding)
- **DM Serif Display, Work Sans** (Google Fonts) — used only by `ccy-tracker.html` (intentional design exception)
- **Tabulator** (`cdn.jsdelivr.net/npm/tabulator-tables@6.5.2`, SRI-pinned) — used by `org-chart.html` for the table/grid view
- **OrgChart (Dabeng)** (`cdn.jsdelivr.net/npm/orgchart@5.0.0`, SRI-pinned) + **jQuery 3.7.1** (SRI-pinned) — used by `org-chart.html` for the tree visualization. The SVG export re-fetches the orgchart CSS at runtime with the same integrity hash (`ORGCHART_CSS_SRI` must match the `<link>` tag)
- **html2canvas** (`cdn.jsdelivr.net/npm/html2canvas@1.4.1`, SRI-pinned) — used by `org-chart.html` for PNG export/print
- **SheetJS (xlsx)** (`cdn.jsdelivr.net/npm/xlsx@0.18.5`, SRI-pinned; the npm package is frozen at 0.18.5) — used by `org-chart.html` for Excel import/export
- **pdf-lib** (`cdn.jsdelivr.net/npm/pdf-lib@1.17.1`, SRI-pinned) — used by `pdf-toolbox.html` for PDF assembly (merge/split/rotate/extract, embedding redacted pages as images) and by `dc-room-viewer.html` for PDF export (embeds the rendered PNG on an A3 page)
- **Konva** (`cdn.jsdelivr.net/npm/konva@10.3.0`, SRI-pinned) — used by `dc-room-viewer.html` as its canvas engine (stage, layers, selection/transform, export raster). Its Visio (.vsdx) export needs no dependency: the OPC/XML is built inline and zipped by a built-in store-only ZIP writer (adapted from MIT-licensed `McMarius11/svgtovisio`)
- **three.js** (`cdn.jsdelivr.net/npm/three@0.187.0/build/three.module.min.js`, ESM dynamic `import()` on first use) — used by `dc-room-viewer.html` for its read-only 3D view. No SRI is possible: jsDelivr minifies these modules on the fly and the entry pulls in `three.core.min.js`, so the exact version pin is the mitigation (same reasoning as `pdfjs-dist` below). It is loaded lazily, so rooms only ever edited in 2D never fetch it
- **pdfjs-dist** (`cdn.jsdelivr.net/npm/pdfjs-dist@6.1.200`, ESM dynamic import + CDN worker via `GlobalWorkerOptions.workerSrc`) — used by `pdf-toolbox.html` for page thumbnails, the redaction editor, and rasterising redacted pages on export (redaction flattens a page to an image so covered content is truly removed; pages are copied by ref through one `PDFObjectCopier` per source so internal links land on the exported page; links to a redacted page are retargeted to its image page, links to deleted or unexported pages are removed, and any stray page left outside the page tree is stripped to its geometry before unreachable objects are dropped, so that content never ships). v4+ is ESM-only, so no SRI is possible on the dynamic import; the exact version pin is the mitigation
- **fflate** (`cdn.jsdelivr.net/npm/fflate@0.8.3`, SRI-pinned) — used by `pdf-toolbox.html` for the split-to-ZIP export (store-only zipping), and by `org-chart.html` to repack Excel exports with a real table (ListObject), frozen header and sized columns
- **d3-array** (`3.2.5`), **d3-geo** (`3.1.2`), **topojson-client** (`3.1.0`) and the **world-atlas** data files `countries-110m.json` / `countries-50m.json` (`2.0.2`, Natural Earth boundaries, public domain), all `cdn.jsdelivr.net/npm/…` — used by `latitude-globe.html`. The scripts are SRI-pinned on their tags and the data files through `fetch(url, { integrity })` (the `DATA` constant), so a version bump means new hashes for both
- **None for `dc-single-line.html` or `dc-cross-connect.html`** — they load only Inter from Google Fonts; no JS libraries and no network calls
- **frankfurter.dev API** (`api.frankfurter.dev/v1`) — live and historical ECB exchange rates, used by both currency tools. No API key required.
- **Open-Meteo APIs** (`marine-api.open-meteo.com`, `api.open-meteo.com`, `geocoding-api.open-meteo.com`) — marine conditions, weather forecast, and place search, used only by `coastal-conditions.html`. No API key required.

### State Persistence

Several tools persist user state to `localStorage`:

| Tool | Key | What is saved |
|------|-----|---------------|
| `ccy-tracker.html` | `currencyTrackerState` | Selected currencies, time period, base currency |
| `currency-converter.html` | `currencyConverterState` | From/to currencies, amount, selected period. The amount is stored as the raw field text, so it may be an uncommitted arithmetic expression (e.g. `(45+55)*3`), not just a number |
| `timezone-compare-app.html` | `world-timeboard-state-v1` | City rows, home timezone, start hour |
| `loan-calculator.html` | `loanCalculatorState` | Loan inputs (amount, rate, term, start month, extra payment, currency symbol) |
| `coastal-conditions.html` | `coastalConditionsState` | Selected location (lat/lon/name), favourite spots. A `?lat=&lon=&name=` deep link overrides the saved location |
| `org-chart.html` | `orgChartUiState` | UI chrome only (sidebar/section collapse state) |
| `org-chart.html` | `orgChartTagColors` | Browser-global mirror of per-tag colour overrides (the file's "Tag colours" sheet is the source of truth; this keeps colours across CSV round trips) |
| `org-chart.html` | `orgChartDiffIgnoredFields` | Fields ignored by Compare's "Show on chart" view (stored as the ignored set, so new fields count by default) |
| `org-chart.html` | `orgChartAutosave:<tabId>` | Per-tab crash-recovery snapshot of unsaved working data (debounced; cleared on save/open; restore offered on next visit for snapshots whose tab is dead, judged via the `orgChartAutosaveHb:<tabId>` heartbeat key; tab id lives in `sessionStorage` as `orgChartTabId`) |
| `dc-room-viewer.html` | `dcRoomViewerUiState` | UI chrome only (sidebar/section collapse state) plus the 3D view's show/hide toggles |
| `dc-room-viewer.html` | `dcRoomAutosave:<tabId>` | Per-tab crash-recovery snapshot of the unsaved room document (same heartbeat scheme as org-chart, via `dcRoomAutosaveHb:<tabId>` and `sessionStorage` `dcRoomTabId`) |
| `dc-single-line.html` | `dcSldUiState` | UI chrome only (sidebar/section collapse state) |
| `dc-single-line.html` | `dcSldAutosave:<tabId>` | Per-tab crash-recovery snapshot of the unsaved design (same heartbeat scheme, via `dcSldAutosaveHb:<tabId>` and `sessionStorage` `dcSldTabId`) |
| `dc-single-line.html` | `dcSldMinimap` | Diagram minimap collapsed (`'1'`) or expanded |
| `dc-cross-connect.html` | `dcXcUiState` | UI chrome only (active tab, "all filtered circuits" plan toggle) |
| `dc-cross-connect.html` | `dcXcAutosave:<tabId>` | Per-tab crash-recovery snapshot of the unsaved register (same heartbeat scheme, via `dcXcAutosaveHb:<tabId>` and `sessionStorage` `dcXcTabId`) |
| `common-thread.html` | `commonThreadGame` | Game in progress (seed, category ids, items per category, chip positions, groups and nicknames, stats, mistakes per pair of categories, elapsed time) plus a fingerprint of its items; discarded if the dataset has since changed. The URL hash carries the seed, count, items per category (`k`; absent in older links, meaning 30) and category codes and wins over the saved game |
| `common-thread.html` | `commonThreadHistory` | Completed category ids (new games prefer unplayed ones), best results (score, time, mistakes) per categories-and-items combination (`6x15`), the last New game choice, the daily-puzzle streak (last day solved, its score and run length), whether How to play has been shown. The New game dialog's "Clear history" button removes the key (the game in progress is kept) |
| `stowaway.html` | `stowawayGame` | Game in progress (seed, the crew and stowaway category ids of each round, current round, tiles picked rightly and wrongly, hints, time per round and in all) plus a fingerprint of its words; discarded if the dataset has since changed. The URL hash carries the seed, round count and two category codes a round, and wins over the saved game |
| `stowaway.html` | `stowawayHistory` | Pairings met (new games prefer unmet ones), best results (score, time, mistakes) per round count, the last round count chosen, the daily-puzzle streak, whether How to play has been shown. The New game dialog's "Clear history" button removes the key |
| `missing-link.html` | `missingLinkGame` | Game in progress (seed, the chain's words, and per gap the word given, letters asked for, wrong guesses and how it was solved; time, mistakes). The URL hash (`seed`, `n`) wins over the saved game |
| `missing-link.html` | `missingLinkHistory` | Best results (score, time, mistakes) per number of links, the last number chosen, the daily-puzzle streak, whether How to play has been shown. The New game dialog's "Clear history" button removes the key |

`org-chart.html` also uses a `BroadcastChannel` (`org-chart-tabs`) to warn when the same file appears to be open in more than one tab; `dc-room-viewer.html` does the same on `dc-room-tabs`, and `dc-single-line.html` on `dc-sld-tabs`.

`cost-splitter.html` and `days-between.html` do **not** persist state. `latitude-globe.html` stores nothing either, but keeps its state in the URL hash so a view can be shared: `#c=826:-74:f,250:12:t&a=826` (country id, offset in degrees, flags `f` flipped and `t` with outlying territories; `a` is the active country).

### Security Conventions

When user-supplied strings are inserted into HTML via template literals or `innerHTML`, always escape them first. `cost-splitter.html` has a reusable `escapeHtml()` function as a reference:

```js
function escapeHtml(str) {
    return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
}
```

Similarly, `qr-generator.html` has `escapeVCardField()` (escapes `\`, `;`, `,`) and `escapeWiFiString()` (escapes `\`, `;`, `,`, `:`, `"`) for format-specific output.

`org-chart.html` carries a Content-Security-Policy `<meta>` tag guaranteeing org data cannot leave the browser: network access is limited to same-origin, the SRI-pinned jsDelivr libraries, and Google Fonts (`connect-src 'self' cdn.jsdelivr.net`). `dc-room-viewer.html` carries a similar (slightly tighter, `connect-src 'self'`) CSP. When changing either tool's CDN dependencies or adding network calls, update both the CSP and the SRI hashes. `dc-single-line.html` is the strictest: `default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline' https://fonts.googleapis.com; font-src https://fonts.gstatic.com; connect-src 'none'; img-src 'self' data: blob:; base-uri 'none'; form-action 'none'; object-src 'none'` — no network access at all beyond the font; exports are built in-page as blobs. `dc-cross-connect.html` carries the same policy. `latitude-globe.html` uses the same base but allows `https://cdn.jsdelivr.net` in `script-src` and `connect-src` for its libraries and boundary data.

### No Back-End

All computation happens in the browser. The only network calls are to the frankfurter.dev API (currency tools), the Open-Meteo APIs (`coastal-conditions.html`), and CDN resources.

### Hosting Infrastructure

Deployed as an **Azure Static Web App** (Free tier), auto-deployed from the `main` branch via GitHub Actions.

| Property | Value |
|----------|-------|
| Azure resource name | `Utils` |
| Resource group | `rg-static-web` |
| Region | Central US |
| Default hostname | `victorious-island-015b3f010.3.azurestaticapps.net` |
| GitHub repo | `https://github.com/palecast/utils` |
| Deploy branch | `main` |

Pushing to `main` triggers deployment automatically — no manual deploy step needed.

`staticwebapp.config.json` sets `Cache-Control: no-cache` on every response (`globalHeaders`), so browsers revalidate a page before reusing their copy and a normal visit always gets the latest deploy.

To inspect or manage via Azure CLI:
```bash
az staticwebapp show --name Utils --resource-group rg-static-web
az staticwebapp list --output table
```