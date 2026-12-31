# Flight History maintenance

The map is embedded in `_pages/life.md` with `{% include flight-history.html %}`. The include loads static assets from `assets/js/flight-map.js` and `assets/css/flight-map.css` directly; there is no iframe. It can show OpenStreetMap tiles when the network allows them, and has a bundled world-boundary fallback if map tiles are unavailable.

To add a flight, edit only `assets/data/flights.csv`: `date,from,to,note`. One row per leg; return flights and repeat dates are separate curves. Use `YYYY-MM-DD` dates, although Excel-style `M/D/YYYY` is also supported. Existing airport codes work without any code changes; to add an airport outside the built-in dictionary in `assets/js/flight-map.js`, add its coordinates there.

For troubleshooting: load `/assets/data/flights.csv`, `/assets/js/flight-map.js`, and `/assets/css/flight-map.css` directly in the browser to confirm they are not 404s. The JavaScript marks the map root with `data-ready="true"` after reading flights. The year selector should become enabled. The map renders 69 records as of the November 2026 dataset, including 9 flights recorded in 2026.

## Road Trip maps

All nine road trips in `_pages/life.md` are embedded directly from their original Google Maps directions URLs (default Google road-map style), so visitors see Google's actual driving routes rather than approximate straight-line connections. The `<iframe>` embeds are set to `loading="lazy"` and retain full-screen controls. These Google embeds are independent from the interactive Flight History component, which continues to use the separate flight-map JavaScript and CSS. The old OpenStreetMap road-trip preview assets are no longer used.

## Travel History road-trip overlay (2026)

The combined **Travel History** map shows blue solid flight routes from `assets/data/flights.csv` and orange dashed road-trip segments from `assets/data/road-trips.csv`. The selector and Flights/Road trips checkboxes filter both. The nine original detailed Google Maps road-trip embeds further down the page are unaffected.

To add a road trip, edit `assets/data/road-trips.csv` with `year,trip,leg,from,to,note`. Each row is one consecutive segment and `leg` gives order. The road data has only year granularity because exact dates were not supplied. Airports are **geographic proxies, not actual road-travel stops**: MQI for central Outer Banks, GED for Rehoboth Beach, LEB for Lebanon/Hanover and BGR for Bangor. BWI, BOS, LGB, SAN and LAX complete the four requested trips. This does **not** imply that any of these trips were flights or that the arcs reproduce actual driving roads. New airport identifiers must be added to the map's `airports` dictionary before use.

### Florida return segment (2026)

The 2026 return portion of **Florida · Winter 2025** is recorded as **Florida Return** using one representative airport per state after Daytona: **TPA → DAB → SAV → CAE → SVH → SHD → BWI**. This captures Tampa, Daytona Beach, Savannah, an approximate South Carolina transit point near Columbia, North Carolina near Statesville/Hiddenite, Virginia's Shenandoah Valley near Mount Jackson, and Baltimore. The approximate airport markers are geographic stand-ins, **not airports used for flights and not actual driving directions**. Specific dates are not inferred; the entries are recorded under 2026 as requested. The original Google driving route map on the page stays unchanged.
