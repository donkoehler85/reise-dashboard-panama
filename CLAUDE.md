# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Single-file HTML travel dashboard for Familie Köhler's Panama trip (18.12.2026 – 08.01.2027), hosted on GitHub Pages at `donkoehler85.github.io/reise-dashboard-panama/`. The entire app is `index.html` — no build step, no package manager, no server.

## Validation & Deploy

**Always validate JS before every `git push`:**
```bash
node -e "
const fs = require('fs');
const html = fs.readFileSync('index.html', 'utf8');
const scriptMatch = html.match(/<script>([\s\S]*?)<\/script>/g);
let errors = [];
if (scriptMatch) {
  scriptMatch.forEach((block, i) => {
    const code = block.replace(/<\/?script>/g, '');
    try { new Function(code); } catch(e) { errors.push('Block ' + i + ': ' + e.message); }
  });
}
if (errors.length) { console.error('JS ERRORS:', errors.join('\n')); process.exit(1); }
else console.log('JS OK');
"
```

Deploy is just `git push` — GitHub Pages serves `index.html` from `main` branch automatically.

## Architecture

Everything lives inside `<script>` tags in `index.html`. No modules, no imports, no bundler.

### Data layer (all `const`, hardcoded)
- **`DEFAULT_STOPS`** — 8 itinerary stops, each with `id`, `name`, `location`, `lat`/`lng`, `startDate`/`endDate`, `transportMode`, costs, `paymentStatus`, `deadlineStatus`, `websiteUrl`, `googleMapsUrl`, `activities`
- **`TICKETS`** — 7 ticket entries (flights, car, tours) with `persons`, `bookingRef`, `bookingLabel`
- **`COST_ITEMS`** — 16 line items with `amount`/`paid`/`open` in EUR
- **`GAS_STATIONS`** — 7 stations along the route with `lat`/`lng` and `googleMapsUrl`
- **`SPECIAL_MAPS_LINKS`** — Google Maps URLs for arrival/domestic-flight/departure

Runtime state: `stops` (mutable copy of `DEFAULT_STOPS`, persisted to `localStorage` under key `panama_itinerary_koehler_2026_v1`), `activeStopId`, `map` (Leaflet instance), `gasStationsVisible`.

### Tab system
Five tabs: `route`, `costs`, `deadlines`, `phone`, `tickets`. Switching uses `switchTab(tabName)` which sets `className` on the active button and toggles `hidden` on `tab-content-{name}` divs. **Important:** `switchTab` replaces the full `className` on buttons — do not use `classList.add/remove` only on button active state; keep the full class string consistent.

### Map (Leaflet.js)
OpenStreetMap tiles (`https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png`). `initMap()` creates the instance; `renderMap()` draws markers and polyline route; `renderGasStations()` / `toggleGasStations()` control gas station layer. Switching to the route tab requires `map.invalidateSize()` with a 100ms delay.

### Rendering pattern
All dynamic HTML is generated via JS template literals and injected via `innerHTML`. After any render call that uses Lucide icons, `lucide.createIcons()` must be called. Main entry point is `renderAll()` → calls `renderMap()`, `renderTimeline()`, `renderGantt()`, `renderCostsAndDeadlines()`, `renderTickets()`.

### Currency
`formatCurrency(amount, currency)` — EUR uses `de-DE` locale with `€` suffix; USD uses `en-US` with `$` prefix. Exchange rate **1 EUR = 1.09 USD** is applied inline where USD equivalents are shown. There is no central rate constant — search for `1.09` to find all conversion points.

## External CDNs
- Tailwind CSS (play CDN) — custom theme in `tailwind.config` with colors `jungle`, `sand`, `ocean`
- Leaflet 1.9.4 (unpkg, SRI hashed)
- Lucide icons (unpkg latest) — icons render via `data-lucide` attributes + `lucide.createIcons()`
- Google Fonts (Inter)

## Key conventions
- `paymentStatus` values: `'paid'` | `'partial'` | `'open'`
- `deadlineStatus` values: `'urgent'` | `'pending'` | `'ok'` | `'passed'`
- `transportMode` on stops: `'flight'` | `'car'` — determines line style on map polyline
- Person names: only `'Familie Köhler'` — never invent individual names
- The "Stand" date in the deadlines tab header is hardcoded and must be updated manually when the content is refreshed
- `panama_reise_dashboard_familie_k_hler.html` and `panama_reise_dashboard_family.html` are legacy backups — do not modify them
