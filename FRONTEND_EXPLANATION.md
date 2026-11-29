# How the PSU PathFinder frontend works (simple explanation)

The frontend is what runs in the browser: **HTML** builds the page, **CSS** makes it look good on a laptop, tablet
or phone, and **JavaScript** reacts to clicks, asks the Flask backend for data and draws the map layers with **SVG**.
It uses no libraries and no CDN. It contains no building names, coordinates or distances: everything comes from
the API, so the page can never show something different from the database.

## 1. `templates/index.html` – the page
One page with five sections, matching the menu:
1. **Home** (`#home`) – PSU logo, "Pangasinan State University", project title, introduction, the campus
   photograph and the *Start Navigation* button.
2. **Campus Map** (`#navigate`) – the route planner (search box, start and destination selectors, swap button,
   *Find Shortest Route*, *Reset*), the route result card, the map legend, and the map itself:
   - `<img id="mapImage">` – the campus map picture;
   - `<svg id="mapSvg" viewBox="0 0 944 1472">` – drawing layers on top of the picture
     (`layerFootprints`, `layerWalkways` purple, `layerAlternatives` orange, `layerRoute` blue, `layerAltRoute` dashed);
   - `<div id="markerLayer">` – building markers, the red Main Gate, blue entrances and the A/B pins.
3. **Route History** (`#history`) – the searches saved in SQLite.
4. **About Project** (`#about`) – overview, purpose, objectives, technologies, how it works, access through Render.
5. **Our Team** (`#team`) – the five proposal portraits and the roster.

It is a Flask (Jinja) template: `{{ url_for('static', ...) }}` builds file links, and the Render address only appears
when the server provides it (`{% if public_url %}`).

## 2. `static/css/styles.css` – the look
- Colours are variables in `:root` (`--blue`, `--yellow`, `--cyan`, …), taken from the original prototype's design.
- Desktop first: `.nav-grid` puts a 400 px side panel next to a large map. Media queries (`@media (max-width: …)`)
  stack them on tablets and switch phones to a full-screen map with a bottom sheet.
- Map layers: `.layer-route .line` is the blue route; `.quad-glow` is the orange highlight under the Quadrangle part
  of a selected route; `.layer-altroute .alt-line` is the dashed line of a route you are comparing (green when it
  is a measured route).

## 3. `static/js/app.js` – the behaviour
| Part | What it does |
|---|---|
| `api(path, options)` | wraps `fetch()`: sends JSON to Flask, turns error answers into readable messages |
| `init()` | loads `/api/locations`, `/api/entrances`, `/api/walkways`, `/api/paths`, `/api/footprints` at the same time, then draws everything |
| `px(p)` and `pathD(points)` | convert percent coordinates to SVG units and build the SVG path text `M x,y L x,y …` |
| `placeAt(node, x, y)` | positions a marker with `left: x%; top: y%`, so markers stay aligned at every screen size |
| `drawWalkways()`, `drawAlternativePaths()`, `drawFootprints()`, `drawMarkers()` | draw the purple walkways, the orange paths (incl. the Quadrangle walkway), the footprints and the markers |
| `onSelectChange()` | runs whenever the start or destination changes: clears an old route and, when both are chosen, calls `findRoute({ auto: true })` after a short delay (automatic routing) |
| `findRoute()` | sends `POST /api/route`. Each request gets a number (`S.reqSeq`); only the newest answer may draw, so a slow old answer can never replace a newer route |
| `renderRoute(r)` | removes the old lines, draws **only** `r.route_geometry` (the segments Dijkstra chose), highlights the Quadrangle part, and fills the card: distance with its status (estimated / measured), doors used, the "Measured by the group" table, warnings, directions and Dijkstra statistics |
| `renderAlternatives(r)` / `showAlternative(i)` | the *Compare routes* list (walkway routes and measured routes); *View* draws one as a dashed line, *Hide* removes it |
| `loadHistory()` | shows the saved searches; *View on map* asks the server again so the route is always up to date |
| search functions | `searchLocations()` matches names and aliases (e.g. "quad", "PBTI") and fills the selectors |
| zoom / pan / bottom sheet | `setZoom()`, `fitBounds()`, `bindMapInteraction()`, `bindSheet()` – mouse, touch and keyboard control of the map |

## 4. How a route reaches the screen
1. You choose *Acad Bldg. 2* and *PTBI*.
2. `onSelectChange()` → `findRoute()` → `POST /api/route {"start":"acad_bldg_2_sas","destination":"ptbi"}`.
3. Flask runs Dijkstra and answers with `route_geometry`, `distance` ≈ 83.63, `distance_status` "estimated",
   `quadrangle_path_used` true, `measured_reference` (111.24 m / 173.77 m) and `alternative_routes`.
4. `renderRoute()` clears the old SVG paths and draws the new line along exactly those points.
