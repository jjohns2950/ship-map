# Live ship map

A live map of ships worldwide: type, flag, status, path, voyage and destination. One static page, no build step, no keys.

- `index.html`: the whole app.
- `data/`: port list, port codes, search list and a coarse world outline.

To run it on your own computer: `python3 -m http.server`, then open http://localhost:8000.

## Sources

- Ships and sea depths: [Open Waters](https://openwaters.io), called from the viewer's browser within its anonymous limits.
- Map: [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, through [OpenMapTiles](https://www.openmaptiles.org/) and [OpenFreeMap](https://openfreemap.org), drawn with [MapLibre GL JS](https://maplibre.org).
- Exact cargo ship and tanker types: looked up by IMO number, in the visitor's browser, from Wikidata (CC0).
- Warship names and types: looked up by MMSI, in the visitor's browser, from Wikidata (CC0) and Wikipedia (CC BY-SA 4.0).
- Search list, with states, provinces and countries: GeoNames (CC BY 4.0). Ports and port codes: sea-ports (MIT), with about 100 codes added by hand. World outline: Natural Earth (public domain).

Not for navigation. Positions can be late or missing.
