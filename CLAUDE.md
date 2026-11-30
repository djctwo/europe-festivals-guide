# Europe Festivals Guide

## Overview
Single-page public guide (`index.html`) to festivals, carnivals, wine fests and Christmas markets. **In depth:** Germany, France, Belgium, the Netherlands, Luxembourg. **Headline level only (added 2026-11-30):** Switzerland, Austria, Italy, Spain, Portugal, Greece, Croatia, UK, Ireland, Norway, Sweden, Estonia, Latvia, Lithuania — the festivals worth a flight, ~6–25 per country, never village fêtes. For expats and travellers. Season shown: **November 2026 – December 2027**.

## How content works (read before editing)
- **`events.json` is the canonical festival list.** Never hand-edit the calendar cards in `index.html`.
- **`markets.json`** holds the Christmas markets (by category), the weekend trip routes and the "open past 24 December" list.
- **`tools/build_calendar.py`** rewrites only the marked blocks in `index.html`: `MONTHPILLS`, `CALENDAR`, `MARKETS`, plus the `EVENTCOUNT` / `MARKETCOUNT` numbers. Run `python3 tools/build_calendar.py` (add `--check` to validate without writing).
- The script refuses to build if an event starts before 2026-11-01 or after 2027-12-31, lacks a field or coordinates, sits outside the region box, repeats a name+start, leaves a month empty, or breaks the date rule below.
- **Date rule:** `status: "verified"` = a 2027 (or 2026) date read from an official/reliable source page, shown plain. `status: "projected"` = estimated from the usual pattern; `dates_display` must start with `~`, which renders as the hand-written **est.** tag. Each projected event carries a one-line `basis`.
- Month notes (carnival week, Totensonntag 2027) live in `MONTH_NOTES` in the build script.
- **Filters are multi-select (2026-11-30):** tap several month chips and/or several country/region chips; OR within a row, AND across rows; "All" clears its row; the status line shows "tap more to combine" after the first pick. State lives in the `months` / `places` arrays in the filter script.
- **Multi-month events (2026-11-30, Doug chose option B):** a festival's full card stays in its START month; every later month it runs in lists it in a compact **"Still on from earlier"** box (built from `start`/`end` by `build()`; first 6 lines shown, "+ N more" button; tap a name → jumps to the card, clearing the month filter if needed). Month filters match festivals by start month and still-on lines by their month box; **Christmas markets match every month they run in** (`data-months`). `markets.json` entries now carry `end` (derived 2026-11-30 from `dates_display`; "Advent weekends" = 20 Dec 2026). Month headers read "N events · M still on". Still-on lines also feed the map pins.
- **Reveal-on-scroll uses threshold 0** (fixed 2026-11-30): with `threshold: 0.05` a month many screens tall never reached 5% visibility, so July/August stayed BLANK on phones (bug present since the 11/16 redesign). Never use a percentage threshold on the month bands.
- Map pins are built in the browser from the cards (one pin per location, popup lists everything there), so there is no second list to keep in sync. Filters also filter the pins.
- Favourites are stored in localStorage under `kl-expat-favorites` (old key kept so saved stars survive), keyed by event name.

## Design ("Rhine Nights", shipped 2026-11-16; mobile polish same day)
- Night-sky hero with a line-drawn Rhine castle + vineyard + half-timbered houses (SVG, draws in), nine-colour band (five countries + four regions), sticky filter bar (month chips Nov '26 → Dec '27 + All year; country chips; Saved).
- Fonts: Fraunces (display), Bricolage Grotesque (body), Caveat (hand-written accents). Colours are oklch tokens on `:root`; country colours `--c-de/fr/be/nl/lu`.
- Bands alternate paper / cream with scalloped edges; giant month numerals; cards have a country-colour top band, ink date chip, hard offset shadow. Christmas markets are a night section with falling snow.
- Sister sites in the same family: SD × Baja guide (djctwo.github.io/sd-baja-guide).

## Tech
- Static HTML, embedded CSS/JS, no framework. Leaflet 1.9.4 + leaflet.markercluster 1.5.3 + leaflet-gesture-handling 1.2.2, all from unpkg with SRI hashes (recompute if a version changes).
- Map behaviour: nearby pins cluster (split at zoom 10); two fingers to pan on touch, ctrl/cmd + scroll to zoom on desktop. The map must be created with `maxZoom` before the cluster group attaches, or markercluster throws.
- Mobile (≤820px): the sticky filter bar tucks away on scroll-down and returns on scroll-up (threshold measured from `.flagband`, because a sticky element's offsetTop moves). Save stars have 44px tap targets.
- **Map tiles: OpenStreetMap** (`tile.openstreetmap.org`) darkened with a CSS filter. CARTO basemaps now need an API key, so don't go back to them. OSM blocks requests with no Referer: preview with `python3 -m http.server`, never `file://`.
- Public-content rules: no home pin, no "home-base" wording, no military or personal references. Drive times "from KL" are fine.

## Content stats (2026-11-30)
- **589 festivals** (347 verified dates, 242 estimated): DE 194 · FR 86 · NL 59 · BE 49 · UK 24 · ES 24 · IT 23 · CH 16 · AT 15 · LU 14 · PT 13 · GR 12 · IE 12 · SE 10 · NO 10 · HR 10 · EE 6 · LV 6 · LT 6.
- **58 Christmas markets** (2026/27 season): 41 in the core five countries + 17 headline markets further afield (Vienna, Salzburg, Basel, Zurich, Montreux, Bolzano, Edinburgh, Hyde Park, Galway, Tallinn, Riga, Vilnius, Skansen, Oslo, Zagreb, Barcelona, Óbidos) + 4 weekend routes.
- **Regions (build script `REGION`):** core countries keep their own colour + chip; headline countries share a colour + filter chip per region: `alps` (CH, AT), `south` (IT, ES, PT, GR, HR), `isles` (UK, IE), `north` (NO, SE, EE, LV, LT). Cards carry `data-country` + `data-region`; picking a chip re-frames the map (`frameMap()`). `BBOX` now spans the Canaries/Madeira to Lapland.
- **Distance field:** drives ≤ ~7h = "~3h30 from KL"; farther = "✈ ~2h from Frankfurt" (the build turns a leading ✈ into the plane icon, class `drive fly`).
- Research history: 2026-11-16 (core five, cap-limited). **2026-11-30:** six agents for the 14 new countries + markets, two for the thin regions (Burgundy, Hauts-de-France: +22; Saarland, Westerwald, Hunsrück, BW/Hesse/Bavaria: +31), two re-checking all 148 estimated dates against official sites (19 confirmed, 2 dropped: Rock en Seine pauses 2027, Africa Festival Würzburg ended; 13 dead links replaced). Most estimated 2027 dates simply weren't announced yet on 30 Nov.
- **Next date pass: Jan–Feb 2027**, when most 2027 dates are out. Many fixed-date traditions (Up Helly Aa, Puck Fair, Palio, San Fermín, Fallas…) are still "est." only because no official 2027 page existed: promote them when one does. Dead links left as-is: nationaletulpendag.nl (expired cert), kallstadt.de (down), Simmerner Kerb links to Instagram.

## Yearly upkeep
- **Autumn 2027:** replace `markets.json` with verified 2027/28 market dates (most cities publish Sep–Oct), compute Totensonntag with Python, and re-check estimated 2027 events as dates are announced (flip to verified, drop the `~`).
- To roll the calendar forward: update `events.json`, change `EARLIEST`/`LAST` and `month_keys()` in the build script, rebuild.

## Repo
- Remote: `https://github.com/djctwo/europe-festivals-guide.git` (main) · GitHub Pages
- Live: https://djctwo.github.io/europe-festivals-guide/ (renamed from kl-expat-guide 2026-10-27; the old address is a 404 by design)
