# Live ship map

A live map of ships worldwide: type, flag, status, path, voyage and an estimate of whether a cargo ship is loaded. One static page, no build step, no keys.

- `index.html`: the whole app.
- `data/`: port list, search list and a coarse world outline.

To run it on your own computer: `python3 -m http.server`, then open http://localhost:8000.

## Sources

- Ships and sea depths: [Open Waters](https://openwaters.io), called from the viewer's browser within its anonymous limits.
- Map: [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, through [OpenMapTiles](https://www.openmaptiles.org/) and [OpenFreeMap](https://openfreemap.org), drawn with [MapLibre GL JS](https://maplibre.org).
- Search list: GeoNames (CC BY 4.0). Ports: sea-ports (MIT). World outline: Natural Earth (public domain).

Not for navigation. Positions can be late or missing, and load estimates are rough.
