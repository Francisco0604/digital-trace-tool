# Digital Trace Tool

A browser-based mapping utility for drawing village or hamlet boundaries and exporting the results as GeoJSON.

## Features

- Interactive map with satellite imagery and place search
- Draw, edit, move, and remove polygon boundaries
- Record a name, feature type, parent village, and timestamp for each boundary
- Export all boundaries from the current session as a GeoJSON `FeatureCollection`

## Technology

- HTML, CSS, and JavaScript
- [Leaflet](https://leafletjs.com/) for interactive maps
- Leaflet-Geoman for drawing and editing geometry
- Leaflet Control Geocoder for place search

## Run locally

This is a static site. Clone the repository and open `index.html` in a modern browser, or serve the folder with any static-file server.

## Data handling

Boundary data is held only in the browser session until it is exported as a GeoJSON file; this repository does not include a backend or database. The map tiles and geocoding control use third-party services, so do not enter sensitive information into the tool.

## Repository contents

```text
digital-trace-tool/
├── index.html
└── README.md
```
