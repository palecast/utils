# Browser Utilities

A collection of small, standalone, **ad-free** browser tools and games: everyday utilities, a few word games, and design tools for data centres. No accounts, no tracking, no nonsense.

Live at: **[https://www.duplessis.uk](https://www.duplessis.uk)**

---

## Everyday tools

Time and place, money, and documents and data.

### 🌍 Timezone Compare
Compare times across different timezones easily. Perfect for scheduling international meetings and calls. Supports shareable links so you can send the same view to colleagues.

### 📅 Days Between
Calculate the number of days between two dates, including working days and public holidays.

### ☀️ Daylight Hours
Visualize sunrise and sunset for every day of the year for any city, as a ribbon chart with hover details.

### 🌊 Coastal Conditions
Marine conditions for watersports: wave height, swell, sea temperature, and currents at coastal locations worldwide. Powered by Open-Meteo.

### 💱 Currency Converter
Convert between currencies and view a chart of historical exchange rates. Powered by the [Frankfurter API](https://www.frankfurter.dev) (ECB rates, no API key required).

### 💸 Currency Value Tracker
Compare the relative value of currencies over time against a chosen base currency. Useful for spotting long-term trends. Also uses Frankfurter/ECB data.

### 🏦 Loan Calculator
Amortization schedules with monthly payment, total interest, payoff date, and the effect of extra payments. Export the schedule to CSV.

### 💰 Cost Splitter
Split a bill between any number of people, with support for individual non-shared items and optional tip.

### 🗂️ PDF Toolbox
Merge, split, reorder, rotate, redact and extract PDF pages. Redacting flattens the page to an image, so what is covered is really removed. Files never leave your browser.

### 📄 Markdown Editor
Write Markdown with a live side-by-side preview. Open and save `.md` files locally; export to PDF with selectable text.

### 📝 Text Diff
Compare two text files or snippets side by side, with added/removed/changed highlighting and change navigation.

### 🧰 JSON Formatter
Format, minify and validate JSON. Explore documents in a collapsible tree with search and path copying.

### 🔄 Field Mapper
Map and transform CSV/Excel fields with template expressions — drag source fields into output expressions, preview live, export CSV/Excel.

### 🔲 QR Code Generator
Generate QR codes for URLs, email addresses, Wi-Fi networks, and vCards. All generated client-side — nothing is uploaded.

### 🏢 Org Chart
Design and model org structures. Import/export Excel/CSV, filter by department or role, color-code nodes, and visualize hierarchies as a tree or table. Compare snapshots, merge delegated edits back in, and export to print, PNG, SVG, or PowerPoint SmartArt. Has its own [how-to guide](https://www.duplessis.uk/org-chart-guide).

---

## Games & curiosities

Three word games, each with a daily puzzle, and a globe.

### 🧵 Common Thread
A word-grouping game. Words and phrases from several hidden categories (30 items each) are scattered over a board; link the ones that belong together and work out what the categories are. Drag, tap, multi-select or use the keyboard. Games are saved as you play, and a puzzle link lets someone else play the same board.

### 🚢 Stowaway
A quick word game built on Common Thread's categories. Each round shows twelve words: nine from one hidden category and three stowaways from another that is easily confused with it. Find the three against the clock. Daily puzzle, puzzle links and a score out of 1,000.

### 🔗 Missing Link
A word-chain game. A column of words has gaps in it; each gap takes one word that finishes a compound word or common phrase with the word above and starts another with the word below (fire, **work**, out). Ask for a letter when stuck. Daily puzzle, puzzle links and a score out of 1,000.

### 🌐 Latitude Globe
A globe with country outlines. Pick a country and slide a copy of it east or west along its own latitudes, or flip it to the other hemisphere, to compare how far north or south countries really are. Up to six countries at once; the view is kept in the link for sharing.

---

## Data centre

Design and record-keeping tools for data-centre rooms, power and cabling. They work on files kept on your own machine.

### 🗄️ DC Room Viewer
Design and visualise data-centre room layouts to scale: place racks, PDUs and cooling from a component library onto a tile grid, draw walls, doors, cages and containment, colour equipment by customer or power draw, and export to PNG or PDF. Rooms and component libraries are plain JSON files. Has its own [how-to guide](https://www.duplessis.uk/dc-room-viewer-guide).

### ⚡ DC Single-Line Designer
Design and visualise electrical single-line diagrams for 5–50 MW data centres, from the grid incomer through transformers, MV/LV switchgear, UPS or DRUPS and PDUs to the IT, cooling and facility loads. Generate a sized 2N, catcher or distributed-redundant design from a template, then edit it on an auto-arranged diagram. A power-balance solver gives kW/kVA, losses and loading for every part; scenarios cover stream loss, utility failure and a single-failure sweep; a Sankey view and an analysis page show the power flow, design-point and annualised PUE. Designs are plain `.sld.json` files and nothing leaves the browser. Has its own [how-to guide](https://www.duplessis.uk/dc-single-line-guide).

### 🔀 DC Cross-Connects
Keep a register of data-centre cross-connects and see where they run: trace any circuit hop by hop through patch panels and ODFs, check panel port usage and double-booked ports, and overlay circuits on a floor plan loaded from the DC Room Viewer. Import and export CSV. Registers are plain `.xc.json` files and nothing leaves the browser.

---

## Design philosophy

- **One file per tool** — each tool or game is a single self-contained `.html` file with inline CSS and JavaScript. Some load a version-pinned library from a CDN (charts, PDFs, spreadsheets, the globe); several load nothing but the font.
- **No build step** — open any file directly in a browser, or serve the folder with any static file server.
- **No back-end** — all computation runs in the browser; the only network calls are to the Frankfurter exchange-rate API, the Open-Meteo weather APIs and CDN resources. The word games also re-fetch pages from this site, to check for a newer version and (Stowaway) to read Common Thread's categories.
- **Privacy-first** — no analytics, no ads, no external tracking.

---

## Running locally

```bash
# Python
python3 -m http.server 8000

# Node
npx serve .
```

Then open `http://localhost:8000` in your browser.

---

## Adding a new tool

1. Create a new `tool-name.html` (self-contained: HTML + inline CSS + inline `<script>`).
2. Add an entry to the `utilities[]` array in `index.html`, with a `category` (`tools`, `games` or `data-centre`) that puts its card in the right section of the landing page.
3. Add it to the matching section of this README.
