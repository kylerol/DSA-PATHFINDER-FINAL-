# How the PSU PathFinder backend works (simple explanation)

The backend is the Python part of PSU PathFinder. It runs on the server (your laptop with `python app.py`, or
Render with gunicorn). The browser never opens the database and never calculates a route; it asks the backend.

```
campus_walking_distances.xlsx ─► data_loader.py ─┐
locations / entrances / walkways / footprints .json ─► database.py ─► SQLite (psu_pathfinder.db)
                                                                         │
browser ─► app.py (Flask API) ─► graph.py (walkway graph + Dijkstra) ◄───┘
        ◄─ JSON (route nodes, segments, line, distance, measured reference)
```

## 1. `app.py` – the Flask web server
| Function | What it does | Receives | Returns |
|---|---|---|---|
| `create_app()` | builds the Flask app, opens/updates the database once at start-up, registers every page and API route | database path (optional) | the Flask `app` |
| `index()` | sends the website page (`templates/index.html`) | – | HTML |
| `api_locations()` | the 14 official locations and the map size | – | JSON |
| `api_entrances()`, `api_walkways()`, `api_paths()`, `api_footprints()` | blue entrances, walkway nodes and segments, orange paths (incl. the Quadrangle walkway), building footprints | – | JSON |
| `api_route()` | **main endpoint.** Reads `start` and `destination`, calls `graph.find_route()`, saves the search in the history | `{"start": "eng_bldg_1", "destination": "ptbi"}` | the route JSON, or an error such as `INVALID_DESTINATION` |
| `api_history()` | saved searches from SQLite | `?limit=` | JSON |
| `api_refresh()`, `api_history_clear()`, `api_backup()` | admin actions, refused without the `ADMIN_TOKEN` | header `X-Admin-Token` | JSON / file |
| `healthz()` | health check Render calls to see if the site is alive | – | `{"status": "ok"}` |
| `admin_denied()` | protects the admin actions | – | `None` (allowed) or an error |
| `__getattr__("app")` | lets Render's command `gunicorn app:app` find the app | – | the app |

## 2. `database.py` – everything about SQLite
- `connect()` opens the file with **foreign keys ON**; `transaction()` makes a group of changes all-or-nothing.
- `create_tables()` and `migrate()` create the tables or upgrade an older file (schema **v5**) **without losing the
  route history**. `_migrate_v4()` renamed the old id `pbti` to `ptbi`.
- `initialize_database()` runs at start-up: creates/updates tables, imports the JSON files and the Excel workbook
  **only if they changed** (it compares a SHA-256 hash in `data_imports`, so nothing is imported twice), and
  recalculates the map scale when the measurements change.
- `insert_*()` functions write rows with *upserts* (insert or update) using parameterised SQL (`?`), which also
  protects against SQL injection.
- `get_*()` functions read rows back as dictionaries. `get_walkway_segments()` adds `weight_m`: the measured length
  if the segment was measured, otherwise its map-scale estimate. This is the edge weight Dijkstra uses.
- `save_route_history()`, `get_route_history()`, `clear_route_history()` – the Route History section.
- `storage_status()` warns if the database on Render is not on the persistent disk; `backup_database()` makes a
  safe copy of the live file.

## 3. `graph.py` – the Data Structures and Algorithms part
**Data structures**
- `Graph.adjacency` – a **dict** `{vertex: [Edge, Edge, ...]}` = the **adjacency list**.
- `distances` – dict, best distance found so far for each vertex.
- `previous` – dict, the vertex (and edge) we came from. Used to rebuild the path.
- `visited` – a **set** of vertices whose distance is final.
- `heap` – a Python list used as a **min-heap** with `heapq` (`heappush`, `heappop`).

**Functions**
| Function | What it does |
|---|---|
| `Graph.add_edge(u, v, weight)` | adds an edge both ways; refuses negative, NaN, infinite or non-number weights |
| `dijkstra(graph, sources, targets)` | Dijkstra's algorithm. All `sources` start at 0. The heap always gives the vertex with the smallest tentative distance. Each neighbour is *relaxed*: if `d + weight` is smaller, its distance and `previous` are updated and it is pushed. Stops when the first target is popped. Returns `distances`, `previous`, `reached` and counters (pushes, pops, relaxations). |
| `reconstruct_path(previous, target)` | walks the `previous` dict backwards from the target, then reverses the list |
| `build_walkway_graph(segments, ...)` | **the routing graph**: vertices = walkway nodes, edges = walkable segments (purple, orange, Quadrangle, door links), weight = `weight_m` (metres). Never invents a weight: a segment with no length is skipped. |
| `access_nodes(nodes, building)` | the door / frontage / gate nodes of a building (start and end points of a route) |
| `find_route(conn, start, destination)` | **answers one request**: validates the IDs, runs Dijkstra on the walkway graph from all doors of the start to the nearest door of the destination, checks every segment against the building footprints (a failing segment is removed and Dijkstra runs again), and returns the nodes, segments, line, distance, directions, route type, Quadrangle use, the routes to compare and the measured reference |
| `walkway_route_options(...)` | for comparison: shortest using original walkways only, with orange paths, through the Quadrangle, and the overall shortest (= the selected route) |
| `_through_quadrangle(...)` | the shortest route that must pass **through** the Quadrangle walkway (enters by one Eng'g Bldg. 1 door and leaves by another) |
| `measured_reference(...)` | the group's measured Excel options for the pair (main, alternative 1, alternative 2), each with the closest traced line that matches its description |
| `calibrate_map_scale(conn)` | metres per map pixel = median of (measured main-route metres ÷ that route's length on the map) over 90 pairs → **0.218 m/px** |
| `directions_for_leg(...)` | turns the segments into steps such as "Turn right onto Road between Eng'g Bldg. 1 and PTBI" |
| `build_building_graph()`, `shortest_path()`, `floyd_warshall()` | the 14-building measured graph, used for the data report and tests (Floyd–Warshall double-checks Dijkstra) |

**Time complexity of one Dijkstra run:** `O((V + E) log V)`. Every vertex and edge is handled once, and each heap
push or pop costs `log V`. Here V = 51 walkway nodes and E = 55 walkable segments (110 directed edges). A route
request runs Dijkstra a fixed number of times (selected route, the comparison routes, the Quadrangle portal method
with 3 portals), so it stays `O((V + E) log V)` times a small constant. A dict lookup by ID is `O(1)` on average.

## 4. `data_loader.py` – reading the Excel workbook
- `load_pairs()` opens the workbook **read-only** and reads every row of the *Pairs* sheet.
- `parse_distance()` turns `"61.99 m"` into `61.99`; blank or `"N/A"` becomes `None` (never 0).
- `match_building()` maps the workbook's names to the official IDs (for example "PBTI" → `ptbi`).
- `validate()` checks the whole sheet: 91 unique pairs, 14 locations, no duplicates, and flags suspicious values
  (the 3 m CAE ↔ New Eng'g Bldg. alternative). Nothing is deleted or changed silently.
- `routes_for_database()` / `import_workbook_to_db()` write one `walking_routes` row per available option.

## 5. `map_processor.py` – map geometry
- `pct_to_px()` / `px_to_pct()` convert between percent coordinates (what the database stores) and map pixels.
- `point_in_polygon()` – ray casting: is a point inside a building footprint?
- `polyline_collisions()` samples a line every few pixels and reports every footprint it passes **through**.
  Points inside a *walkable area* (the open Quadrangle walkway) are allowed.
- `validate_walkway_registry()` refuses a walkway model with missing nodes, broken segments or a walkable segment
  through a building – before anything is written to SQLite.
- `crop_original()`, `crop_and_align_annotated()`, `detect_annotation_marks()` prepared the map images and found the
  red, blue, purple and orange marks (used by `prepare_map.py`).

## 6. JSON data files
| File | Contains |
|---|---|
| `locations.json` | the 14 official locations: ID, name, colour, x %, y % |
| `entrances.json` | the 17 possible entrances (blue dots) and the building they belong to |
| `walkways.json` | walkway nodes, segments (purple `original_walkway`, orange `alternative_walkway`, connectors) and the alternative paths, incl. `quadrangle_internal_alt` |
| `footprints.json` | building footprints (no-walk areas) and the Quadrangle walkable area |
