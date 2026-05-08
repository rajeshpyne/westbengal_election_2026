# WB 2026 — Election Strategy Command Centre

A single-file, zero-dependency election intelligence tool for the **2026 West Bengal Legislative Assembly election**. Built for an expert election strategist — constituency-level drill-down, comparative 2021 vs 2026 analysis, swing intelligence, and a seat heatmap across all 294 Assembly Constituencies.

---

## Table of Contents

1. [Overview](#overview)
2. [Project Structure](#project-structure)
3. [Architecture](#architecture)
4. [Data Pipeline](#data-pipeline)
5. [Data Schema](#data-schema)
6. [UI Architecture](#ui-architecture)
7. [Views & Features](#views--features)
8. [Design System](#design-system)
9. [Tool Stack](#tool-stack)
10. [Deployment](#deployment)
11. [Key Electoral Findings](#key-electoral-findings)
12. [Extending the Tool](#extending-the-tool)

---

## Overview

| Attribute | Detail |
|-----------|--------|
| **Election** | West Bengal Legislative Assembly, 2026 |
| **Seats** | 294 total (291 contested Phase 1: 23 Apr; 3 deferred Phase 2: 21 May) |
| **Coverage** | All 294 constituencies with 2021 + 2026 results |
| **Deliverable** | `strategist.html` — single self-contained file, 243 KB |
| **Dependencies** | Zero — no npm, no bundler, no CDN calls |
| **Target user** | Expert election strategist (power user, desktop) |

---

## Project Structure

```
wb-election-2026/
├── strategist.html       # ← Main deliverable. Everything is here.
├── data_2026.json        # 294 constituency results, 2026 (102 KB)
├── data_2021.json        # 294 constituency results, 2021 (102 KB)
├── data_2021_raw.json    # Raw scraped Wikipedia tables, 2021 (45 KB)
├── data_combined.json    # Merged dataset with swing fields (209 KB)
├── index.html            # Earlier prototype (superseded by strategist.html)
└── README.md             # This file
```

> `strategist.html` embeds the entire `data_combined.json` payload inline as a JavaScript constant (`const CONSTITUENCIES = [...]`). Serving the file requires no database, no API, and no build step.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    strategist.html (243 KB)                   │
│                                                               │
│  ┌──────────┐  ┌───────────────────────────┐  ┌───────────┐ │
│  │  <style> │  │        <script>            │  │  <body>   │ │
│  │          │  │                            │  │           │ │
│  │  CSS     │  │  const CONSTITUENCIES=[..] │  │  #app     │ │
│  │  tokens  │  │  (294 records × 22 fields) │  │  #sidebar │ │
│  │  layout  │  │                            │  │  #main    │ │
│  │  views   │  │  View renderers            │  │  #detail  │ │
│  │  panels  │  │  Filters & search          │  │  -panel   │ │
│  │  pills   │  │  Swing analysis engine     │  │           │ │
│  │          │  │  Margin distribution       │  │           │ │
│  └──────────┘  │  Detail panel renderer     │  └───────────┘ │
│                │  Heatmap renderer           │                │
│                └───────────────────────────┘                 │
└─────────────────────────────────────────────────────────────┘
```

**Design principle:** All data is embedded at parse time. There are zero network requests after the file loads. The entire tool works offline, on a USB drive, or behind a firewall.

### Layout model

```
┌─────────────────────────────────────────────────────────────┐
│  nav#sidebar (220px)  │  #main (flex:1)         │  #detail  │
│                        │                          │  -panel   │
│  Brand                 │  #topbar (52px)          │  (380px)  │
│  Nav items             │  ─────────────────────  │           │
│  Quick stats           │  #content-area           │  Slides   │
│                        │  (scrollable)            │  in/out   │
│                        │                          │  on click │
└─────────────────────────────────────────────────────────────┘
```

- Sidebar: fixed 220px, always visible
- Main area: flex-grows to fill remaining width, hosts one active `<div class="view">` at a time
- Detail panel: fixed 380px, hidden off-screen via `transform: translateX(380px)`, slides in with CSS transition when `.open` class is added

---

## Data Pipeline

The constituency data was extracted from Wikipedia using **Playwright MCP** (browser automation) and processed with Python.

### Step 1 — Scrape 2026 results

```
Playwright MCP → Wikipedia 2026 WB election page
  browser_navigate("https://en.wikipedia.org/wiki/2026_West_Bengal_Legislative_Assembly_election")
  browser_evaluate("document.querySelectorAll('table')[22].outerHTML")
  → 74,170-character HTML table (too large for direct read)
  → saved to tool-results file
```

### Step 2 — Scrape 2021 results

```
Playwright MCP → Wikipedia 2021 WB election page
  browser_navigate("https://en.wikipedia.org/wiki/2021_West_Bengal_Legislative_Assembly_election")
  browser_evaluate("document.querySelectorAll('table')[N].outerHTML")
```

### Step 3 — Parse with Python

Wikipedia table HTML was converted to structured JSON:

```python
import json, re

# The Playwright result is a JSON-encoded string inside another JSON envelope.
# Double-parse pattern:
content = re.sub(r'^### Result\n', '', raw.strip())
data_str = json.loads(content.split('\n')[0])   # outer envelope
data     = json.loads(data_str)                 # inner array

# Each row becomes a constituency record
record = {
    "no":           int(cells[0]),
    "name":         cells[1].strip(),
    "district":     cells[2].strip(),
    "winner":       cells[3].strip(),
    "party":        cells[4].strip(),
    "votes":        int(cells[5].replace(',', '')),
    "vote_pct":     float(cells[6]),
    "runner":       cells[7].strip(),
    "runner_party": cells[8].strip(),
    "runner_votes": int(cells[9].replace(',', '')),
    "runner_pct":   float(cells[10]),
    "margin":       int(cells[11].replace(',', '')),
    "margin_pct":   float(cells[12]),
}
```

### Step 4 — Merge and compute swings

```python
combined = []
for c2026 in data_2026:
    c2021 = lookup_2021[c2026["no"]]
    record = {
        **{f"{k}_2026": v for k, v in c2026.items()},
        **{f"{k}_2021": v for k, v in c2021.items()},
        "flipped":        c2026["party"] != c2021["party"],
        "flip_direction": f"{c2021['party']}→{c2026['party']}" if flipped else None,
        "swing":          round(c2026["margin_pct"] - c2021["margin_pct"], 2),
        "deferred":       c2026.get("deferred", False),
    }
    combined.append(record)
```

### Step 5 — Embed into HTML

The final `data_combined.json` array (294 records) is minified and written directly into `strategist.html` as:

```javascript
const CONSTITUENCIES = [/* 294 minified JSON records */];
```

---

## Data Schema

Each record in `CONSTITUENCIES` has **22 fields**:

| Field | Type | Example | Notes |
|-------|------|---------|-------|
| `no` | int | `1` | Assembly Constituency number (1–294) |
| `name` | string | `"Mekliganj (SC)"` | AC name; `(SC)` = Scheduled Caste reserved, `(ST)` = Scheduled Tribe |
| `district` | string | `"Cooch Behar"` | One of 23 districts |
| `winner_2026` | string | `"Dadhiram Roy"` | Winning candidate name |
| `party_2026` | string | `"BJP"` | Winning party |
| `votes_2026` | int | `119109` | Winner's vote count |
| `vote_pct_2026` | float | `54.42` | Winner's vote share % |
| `runner_2026` | string | `"Paresh Adhikary"` | Runner-up candidate |
| `runner_party_2026` | string | `"AITC"` | Runner-up party |
| `runner_votes_2026` | int | `89525` | Runner-up vote count |
| `runner_pct_2026` | float | `40.91` | Runner-up vote share % |
| `margin_2026` | int | `29584` | Victory margin (votes) |
| `margin_pct_2026` | float | `13.51` | Victory margin (%) |
| `winner_2021` | string | `"Adhikary Paresh Chandra"` | 2021 winner |
| `party_2021` | string | `"AITC"` | 2021 winning party |
| `votes_2021` | int | `99338` | 2021 winner's votes |
| `vote_pct_2021` | float | `49.98` | 2021 winner's vote share % |
| `runner_2021` | string | `"Dadhiram Ray"` | 2021 runner-up |
| `runner_party_2021` | string | `"BJP"` | 2021 runner-up party |
| `margin_2021` | int | `14685` | 2021 margin (votes) |
| `margin_pct_2021` | float | `7.39` | 2021 margin (%) |
| `flipped` | bool | `true` | Did the seat change party? |
| `flip_direction` | string\|null | `"AITC→BJP"` | e.g. `"BJP→AITC"`, `null` if held |
| `swing` | float | `6.12` | `margin_pct_2026 − margin_pct_2021` (pp) |
| `deferred` | bool | `false` | `true` for 3 seats polled 21 May |

**Parties present:** BJP, AITC, INC, AJUP, CPI(M), ISF, IND

---

## UI Architecture

### View system

Six views, each a `<div class="view" id="view-{name}">`. Only the active view has `display:block`. Switching is instant (no re-fetch, no router):

```javascript
function switchView(view, el) {
  document.querySelectorAll('.view').forEach(v => v.classList.remove('active'));
  document.getElementById(`view-${view}`).classList.add('active');
  // trigger lazy render on first visit
  renderMap[view]?.();
}
```

### Rendering model

All views render from the in-memory `CONSTITUENCIES` array. There is no virtual DOM — views build HTML strings via template literals and set `innerHTML`. This is fast enough for 294 records with zero perceived lag.

```javascript
// Example: constituencies table row
const html = filtered.map(c => `
  <tr onclick="openDetail(CONSTITUENCIES.find(x=>x.no===${c.no}))">
    <td>${c.no}</td>
    <td>${c.name}</td>
    ...
  </tr>
`).join('');
document.getElementById('const-tbody').innerHTML = html;
```

### Key JavaScript functions

| Function | Purpose |
|----------|---------|
| `switchView(view, el)` | Activate a named view, update sidebar highlight |
| `openDetail(c)` | Slide in the detail panel with full 2021+2026 data for constituency `c` |
| `closeDetail()` | Slide out the detail panel |
| `renderSwings()` | Paginated swing cards, filtered by type (all/AITC→BJP/BJP→AITC/others) |
| `renderDistrictStats()` | Compute per-district seat tallies and render district cards |
| `renderConstituencies()` | Searchable + filterable 294-row table |
| `renderMargins()` | Sub-tabbed view: closest margins, biggest wins, margin distributions |
| `renderMarginDistribution(seats, party, color)` | Histogram bar chart bucketed by margin % |
| `renderHeatmap()` | 294-tile color-coded constituency grid |
| `renderNotableResults()` | Dynamically builds the "notable seats" table from live data |
| `renderStrategicIntel()` | Computes vulnerable seats (<5% margin), near-misses, and flip anomalies |
| `partyPill(party)` | Returns `<span class="party-pill {cls}">` with CSS class normalization (handles `CPI(M)` → `CPM`) |
| `handleSearch(val)` | Live search across name, winner, runner-up, district |
| `setSwingFilter(type, el)` | Filter swing cards by flip direction |
| `switchMarginTab(tab, el)` | Switch sub-tab within Margins Intelligence |

### Detail panel

The panel is always in the DOM; it slides in/out via CSS transform:

```css
#detail-panel {
  transform: translateX(var(--detail-w));   /* hidden: off-screen right */
  transition: transform .3s cubic-bezier(.16,1,.3,1);
}
#detail-panel.open {
  transform: translateX(0);                 /* visible */
}
```

`openDetail()` adds `.open`; `closeDetail()` removes it. No JS-driven animation, no `setTimeout`.

---

## Views & Features

### 1. Overview
- **8 stat cards**: BJP seats, AITC seats, majority threshold, seats flipped, BJP avg margin, AITC avg margin, FPTP amplification, competitive seats
- **Seat bar**: proportional visual of 207 BJP / 80 AITC / other
- **Phase breakdown**: Phase 1 (291 seats) vs Phase 2 (3 deferred seats)
- **Region summary table**: North Bengal vs South Bengal vs Kolkata
- **Notable seats**: dynamically rendered from live data (Nandigram, Bhabanipur, thinnest margins, etc.)
- **Strategic Intelligence**: 55 BJP vulnerable seats (<5% margin), 12 AITC slim seats, top "mega-flip anomalies"

### 2. Swing Analysis
- **Filter bar**: All Flips / AITC→BJP / BJP→AITC / Others
- **Sort**: by 2021 margin (ascending) to surface the most surprising upsets
- **Paginated cards** (20 per page): each card shows 2021 winner + 2026 winner with party pills, exact vote counts, margin %, and swing delta in pp
- **135 total flips** across all categories

### 3. Districts
- **23 district cards**: seat count, BJP/AITC bar, 2026 vs 2021 seat change (Δ with arrow)
- **Click any district** → filters Constituencies view to that district

### 4. Constituencies
- **Search box**: real-time filter across name, winner, runner-up, district
- **Filter buttons**: All / BJP / AITC
- **Sortable table**: AC#, name, district, winner, party, margin %, runner-up party, 2021 winner, status badge (FLIP / HOLD)
- **294 rows** with horizontal scroll for overflow columns
- **Click any row** → opens detail panel

### 5. Margins Intelligence
Four sub-tabs:

| Sub-tab | Content |
|---------|---------|
| **Closest Margins** | 40 most competitive seats sorted by margin % ascending, with 2021 status badge |
| **Biggest Wins** | 40 largest margins — landslide seats sorted by margin % descending |
| **BJP Margin Dist.** | Histogram: seats bucketed into <1%, 1–5%, 5–10%, 10–20%, 20–30%, >30% with constituency name chips |
| **AITC Margin Dist.** | Same histogram for AITC seats |

Header stat cards: seats won with <1% margin (8), seats won with 1–5% (47), BJP avg margin (12.8%), AITC avg margin (13.7%).

### 6. Seat Heatmap
- **294 tiles** in a responsive CSS grid, each coloured by winning party and margin intensity
- Legend: BJP strong (>20%) / BJP slim / AITC strong (>20%) / AITC slim
- **Click any tile** → opens detail panel
- Tooltips on hover: constituency name + party + margin %

---

## Design System

The UI follows a **dark luxury** visual direction — deep navy backgrounds, restrained neon accent colours, sharp typographic hierarchy. Designed at 1440px minimum width for desktop/laptop strategist use.

### Colour tokens

```css
:root {
  /* Surfaces */
  --bg0: #0B0B11;   /* page background */
  --bg1: #13131C;   /* sidebar, topbar, panels */
  --bg2: #1A1A27;   /* cards */
  --bg3: #232336;   /* hover states */
  --bg4: #2C2C44;   /* badges, chips */

  /* Borders */
  --border:    #2E2E48;
  --border-hi: #4A4A72;

  /* Text */
  --text-hi:   #F0F0FF;   /* headings, values */
  --text:      #C8C8E8;   /* body */
  --text-dim:  #6E6E9E;   /* labels, secondary */
  --text-muted:#3E3E5E;   /* section labels */

  /* Party colours */
  --bjp:  #FF7B1E;   /* BJP orange */
  --aitc: #2ECC71;   /* AITC green */
  --inc:  #3B82F6;   /* INC blue */
  --ajup: #A855F7;   /* AJUP purple */
  --cpm:  #EF4444;   /* CPI(M) red */
  --isf:  #F59E0B;   /* ISF amber */

  /* Status */
  --flip: #FF4466;   /* seat flipped */
  --hold: #22D3EE;   /* seat held */
}
```

### Typography

System font stack prioritising SF Pro on macOS (the strategist's likely device):

```css
--font: -apple-system, BlinkMacSystemFont, "SF Pro Display", "Segoe UI", system-ui, sans-serif;
```

Font sizes: 28px stat values → 16px view title → 14px body → 13px table → 11px labels/badges.

### Animation

Single easing curve used everywhere for consistency:

```css
--ease: cubic-bezier(.16, 1, .3, 1);  /* expo out — fast start, soft settle */
```

Transitions: 150ms (hover state colour) / 300ms (detail panel slide).

### Party pill component

CSS class normalisation handles special characters in party names:

```javascript
function partyPill(party) {
  if (!party) return `<span class="party-pill IND">IND</span>`;
  const classMap = { 'CPI(M)': 'CPM', 'AISF': 'ISF' };
  const cls = classMap[party] || party.replace(/[^A-Z0-9]/gi, '');
  return `<span class="party-pill ${cls}">${party}</span>`;
}
```

---

## Tool Stack

### Data extraction

| Tool | Role |
|------|------|
| **Playwright MCP** | Browser automation — navigated Wikipedia, evaluated `document.querySelectorAll('table')[N]` to extract raw HTML tables |
| **Python 3** (stdlib only) | HTML-to-JSON parsing, data merging, swing computation — `json`, `re`, `html.parser` |

### UI

| Technology | Role |
|------------|------|
| **Vanilla HTML/CSS/JS** | Entire UI — no framework, no library |
| **CSS Custom Properties** | Design token system (colours, spacing, radii, easing) |
| **CSS Flexbox + Grid** | Three-column layout, stat card grids, heatmap grid |
| **CSS Transforms** | Detail panel slide animation (`translateX`) |
| **Template literals** | All dynamic HTML rendering — no JSX, no template engine |

### Development environment

| Tool | Role |
|------|------|
| **Claude Code** (Anthropic) | Principal development — data pipeline, UI architecture, all code |
| **Playwright MCP** | In-session browser automation for scraping and visual QA |
| **Python HTTP server** | Local development server (`python3 -m http.server 8055`) |

---

## Deployment

### Local (zero setup)

```bash
# Option 1: Python built-in server
cd wb-election-2026
python3 -m http.server 8055
# Open: http://localhost:8055/strategist.html
```

```bash
# Option 2: Any static file server
npx serve .
# or
npx http-server . -p 8055
```

```bash
# Option 3: No server needed
# Double-click strategist.html in Finder / File Explorer.
# All data is embedded — file:// protocol works fine.
```

### Production (static hosting)

The file is a single self-contained HTML artifact. Drop it on any static host:

| Platform | Steps |
|----------|-------|
| **AWS S3** | `aws s3 cp strategist.html s3://your-bucket/wb-2026/` + enable static website hosting |
| **Cloudflare Pages** | Push the file to a git repo, connect to Cloudflare Pages, deploy as static site |
| **GitHub Pages** | Push to `gh-pages` branch or `docs/` folder, enable Pages in repo settings |
| **Netlify** | Drag-and-drop the file (or folder) onto netlify.com/drop |
| **Internal / Intranet** | Copy `strategist.html` to any shared drive or web server — no runtime dependencies |

> No environment variables, no server-side code, no database, no CDN required.

### Access control

If the data is sensitive, wrap access with:
- **S3 + CloudFront signed URLs** for time-limited access
- **Nginx basic auth** on an internal server
- **Password-protection wrapper** — a thin HTML login page that reveals the tool only after a client-side passphrase check (suitable for low-stakes internal use)

---

## Key Electoral Findings

Computed directly from the embedded dataset:

| Metric | Value |
|--------|-------|
| BJP seats | **207** / 294 (70.4%) |
| AITC seats | **80** / 294 (27.2%) |
| Majority threshold | 148 |
| BJP majority | **207** — 59 seats above majority |
| Seats flipped | **135** (45.9% of all seats changed hands) |
| AITC→BJP flips | **128** |
| BJP→AITC flips | **7** |
| Closest margin | 316 votes / 0.12% — Rajarhat New Town (AC 145) |
| Largest margin | 87,879 votes / 48.80% — Metiaburuz (AC 30, AITC hold) |
| BJP avg winning margin | 12.8% |
| AITC avg winning margin | 13.7% |
| BJP seats won with <5% margin | **55** (potentially vulnerable in next election) |
| AITC seats won with <5% margin | **12** |
| Vote share gap (BJP–AITC) | ~5pp |
| Seat share gap (BJP–AITC) | ~43pp |
| FPTP amplification factor | ~8.6× |

### Notable constituencies

| AC | Constituency | Note |
|----|-------------|------|
| 210 | Nandigram | BJP CM-elect Suvendu Adhikari retained with 9,665 margin (3.82%); in 2021 beat Mamata Banerjee by just 1,956 votes (0.85%) |
| 159 | Bhabanipur | Mamata Banerjee (AITC) lost her own seat — flipped AITC→BJP |
| 145 | Rajarhat New Town | Thinnest margin in entire election: 316 votes (0.12%) |
| 30 | Metiaburuz | Largest BJP margin: 87,879 votes (48.80%) |

---

## Extending the Tool

### Add new election data

1. Scrape a new Wikipedia results table using the same Playwright evaluate approach
2. Parse to the same schema (see [Data Schema](#data-schema)) with updated year suffixes
3. Add new `_20XX` fields to each constituency record
4. Extend the `openDetail()` renderer to show the third year's result block
5. Recompute `swing` as the rolling delta across all available years

### Add a search-all shortcut

A global `⌘K` / `Ctrl+K` command palette can be wired by listening to `keydown` and rendering a floating overlay filtered against `CONSTITUENCIES`:

```javascript
document.addEventListener('keydown', e => {
  if ((e.metaKey || e.ctrlKey) && e.key === 'k') {
    e.preventDefault();
    showCommandPalette();
  }
});
```

### Add division-level aggregation

West Bengal has 5 administrative divisions (Jalpaiguri, Malda, Burdwan, Medinipur, Presidency). Add a `division` field to each record and extend the Districts view with a division-level roll-up row.

### Export to PDF / CSV

```javascript
// CSV export
function exportCSV() {
  const headers = ['no','name','district','party_2026','margin_pct_2026','flipped','flip_direction'];
  const rows = CONSTITUENCIES.map(c => headers.map(h => c[h]).join(','));
  const blob = new Blob([headers.join(',') + '\n' + rows.join('\n')], { type: 'text/csv' });
  const a = Object.assign(document.createElement('a'), { href: URL.createObjectURL(blob), download: 'wb2026.csv' });
  a.click();
}
```

### Update data after Phase 2 (21 May 2026)

Three seats were deferred (`"deferred": true`): update their records with actual results once available, set `deferred: false`, and the tool will automatically include them in all aggregations.

---

## Data Sources

- **2026 results**: [Wikipedia — 2026 West Bengal Legislative Assembly election](https://en.wikipedia.org/wiki/2026_West_Bengal_Legislative_Assembly_election)
- **2021 results**: [Wikipedia — 2021 West Bengal Legislative Assembly election](https://en.wikipedia.org/wiki/2021_West_Bengal_Legislative_Assembly_election)

Data extracted via Playwright MCP on **8 May 2026**. Wikipedia data reflects results as published at that date. The 3 deferred Phase 2 seats are marked with `"deferred": true` and show placeholder data.
