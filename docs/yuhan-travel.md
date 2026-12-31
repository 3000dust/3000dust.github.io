# Yuhan's Travel — unlisted map

This standalone page has its own 2026-only data. It is not linked from the homepage or navigation, and its Jekyll front matter has `sitemap: false`. The HTML also contains a robots `noindex,nofollow,noarchive,nosnippet` tag. It uses `layout: null` so no public site's header, author card, news, footer, or other sections appear.

**Important privacy limit:** This is an **unlisted URL, not an authenticated/private site**. Anyone with its address can open it, and the source files are in the public GitHub repository. Do not put sensitive travel information here. For password-required access, use a host with authentication rather than public GitHub Pages.

- Page: `_pages/yuhan-travel-2026.html`, permalink `/travel/yuhan-bf6ca9a75f1ba5e94bb8/`.
- Personal flights: `assets/data/yuhan-2026-flights.csv` (`date,from,to,note`). The rows `2026,BOS,LAX` and `2026,LAX,BOS` intentionally use year-only dates because their precise dates were not supplied. The main Flight History data remains unchanged.
- Personal road trips: `assets/data/yuhan-2026-road-trips.csv` (`year,trip,leg,from,to,note`), initially includes all 2026 road trips from the public map.
- Shared interactive map: `_includes/flight-history.html`, `assets/js/flight-map.js`, and `assets/css/flight-map.css` (the include supports optional CSV URLs; the parser accepts year-only dates only when the include has `allow_year_only=true`).

The unlisted page contains six flight legs: BOS→BWI, BWI→BOS, BWI→HOU, HOU→BWI, BOS→LAX and LAX→BOS. The seven excluded 2026 flight legs are BWI↔DEN, BWI↔MHT, BWI→SFO, OAK→LGB and LAX→BWI. For now it also contains five road trips (15 segments). All flights from 2025 and before are omitted.

Year filtering is visually hidden, since every record is from 2026; the Flights and Road trips toggles remain available. The public `/life/` page still reads its original CSVs and retains all existing records.
