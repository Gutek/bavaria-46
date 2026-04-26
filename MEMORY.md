Bavaria 46 Speed Predictor / Route Forecast - project memory
Date: 2026-04-26

Context
- Static, no-build web app for Bavaria 46 / Cruiser 46 sailing performance and route forecasting.
- Main files:
  - index.html: speed predictor and polar/VMG dashboard.
  - route-leg.html: single-leg calculator.
  - route.html: multi-leg route calculator, GPX import, weather forecast, map, laylines.
  - README.md: run instructions.
  - package.json: npm start scripts.

Implemented / changed

1. Speed predictor: index.html
- Uses two polar profiles:
  - Bavaria Cruiser 46 #401 ALVEDRO II ORC 2025 VPP.
  - Bavaria 46 Cruiser NIKEA ORC 2024 certificate.
- Supports TWS/TWA, actual speed, efficiency factor, target speed, performance %, VMG, polar chart, VMG angle finder, optimal angle table.
- Layout was changed so input parameters are in one full-width row and results are in a second full-width row.
- main width increased to 1320px.
- Added parameter-grid and results-layout so result chart is not squeezed into a narrow column.
- JS syntax check passed after changes.

2. Single route leg calculator: route-leg.html
- Calculates direct ETA vs best VMG heading for one leg.
- Fetches live/current Open-Meteo 10 m wind by lat/lon.
- Can use browser geolocation.
- Diagram was redesigned because wind direction was confusing.
- Current diagram convention:
  - yellow wind arrow starts at the TWD direction and points into the boat: wind from direction -> boat.
  - blue direct arrow points where the boat sails.
  - green VMG arrow points recommended course.
- Then arrows were visually thinned because they were too bold and covered each other:
  - course stroke width ~3.2, opacity .82.
  - wind stroke width ~3.6, opacity .78.
  - smaller arrowheads, smaller wind origin dot, smaller labels.
- Legend and decision text now explicitly say Wind from XXX deg.
- JS syntax check passed after changes.

3. Multi-leg route calculator: route.html
- Supports manual multi-leg route with bearing, distance, TWS, TWD.
- Supports GPX import from rtept/trkpt.
- Calculates distance via haversine and bearing between GPX points.
- Stores start/end/midpoint coordinates in leg dataset.
- Shows OpenStreetMap + OpenSeaMap seamarks via Leaflet.
- SVG fallback preview has fixed dimensions and preserveAspectRatio to prevent page expansion.
- Leaflet resize handling improved with delayed invalidateSize and fitBounds after GPX import.

Weather / forecast
- Existing Fetch weather -> all legs remains as shared current-position weather.
- Fetch weather per leg is now time-aware:
  - Route start time field added.
  - Fetches Open-Meteo hourly wind for each GPX leg midpoint.
  - Chooses forecast hour nearest predicted midpoint ETA.
  - Uses two-pass ETA refinement:
    1. seed ETA from current leg wind,
    2. forecast-based ETA pass,
    3. refined forecast pass.
- Added hourly forecast cache by rounded lat/lon to 2 decimals.
- Added Refresh forecast and Clear cache controls.
- Forecast markers on map are wind arrows with speed and from-direction label.

Route data export/import
- Export CSV added for route summary.
- Export route JSON / Import route JSON added.
- JSON stores profile, efficiency, route start time, lat/lon, legs, start/end/midpoint coords, weather metadata.
- Export layline GPX added for latest generated layline/direct route points.

Map overlays / laylines
- Initial VMG first-vector overlay was replaced with simplified tack/gybe layline overlay.
- Added Layline display mode:
  - Only when faster.
  - Always show.
- Added Draw laylines / Clear variants / Export layline GPX controls.
- Added Layline debug panel showing for each leg:
  - mode: upwind/downwind,
  - direct ETA,
  - layline ETA,
  - delta,
  - tack/gybe count,
  - layline distance,
  - status.
- Layline generator now creates simplified multi-step tacking/gybing route with up to 5 intermediate steps.
- It alternates tack/gybe side and finishes to waypoint.
- It is still a simplified helper, not a full weather router with land/depth constraints.

Layout / UI
- route.html toolbar was grouped into sections:
  - Route setup.
  - Position and weather.
  - Files.
  - Map overlays.
- Map legend added:
  - GPX/direct route.
  - Tack/gybe layline overlay.
  - Wind from direction.
  - Forecast midpoint.

4. README.md
- Added run instructions.
- Describes static app, files, why local HTTP server is recommended, and routing workflow.
- Includes options:
  - npm start.
  - npx http-server . -p 8000.
  - npx serve . -l 8000.
  - pure node -e mini server.

5. package.json
- Added package.json with:
  - npm start -> npx http-server . -p 8000 -c-1
  - npm run serve -> npx serve . -l 8000
- package.json JSON parse check passed.

Validation performed
- Multiple node --check runs on extracted scripts from:
  - index.html
  - route-leg.html
  - route.html
- package.json parsed successfully.
- Temporary tmp_rovodev_* files were removed after checks.

Known limitations / next ideas
- Layline routing is simplified and does not consider land, depth, currents, traffic, or no-go safety zones.
- Layline GPX export exports generated helper route, not a certified navigation route.
- Forecast uses Open-Meteo hourly 10 m wind; mast height and sea state corrections are not implemented.
- Possible next steps:
  - UI parameters for layline max tacks, min tack length, faster threshold.
  - Export enriched GPX with weather metadata.
  - Land/depth constraints.
  - Better shared code extraction across the three HTML files.
