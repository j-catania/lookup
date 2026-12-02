# Look Up

**GitHub description:** Interactive 3D globe for exploring satellite orbits, air traffic, space debris, weather imagery, and near-Earth objects.

Look Up is a responsive, bilingual (French/English) browser-based globe built with CesiumJS. Search and filter map layers, inspect object details, follow selected objects with the camera, and optionally center the globe on your location.

## Features

- 3D Earth with satellite imagery and geographic labels.
- Satellite groups loaded from CelesTrak and propagated in the browser with SGP4.
- Aircraft states fetched from OpenSky Network for a European bounding box, with simulated flights as a fallback.
- Weather imagery from RainViewer.
- Selectable layers for orbital debris, stratospheric balloons, and near-Earth objects.
- Search, telemetry details, camera tracking, responsive controls, and French/English UI.

## Data notes

Not every displayed object represents a live observation. Satellite data and aircraft states are fetched from external services when available. If OpenSky cannot be reached, the aircraft layer uses generated sample flights. Debris TLEs, balloon locations, and near-Earth object positions are hard-coded illustrative entries; they are not live tracking data. Availability and freshness of external data depend on the upstream services and browser network access.

## Run locally

No build step or package installation is required. Serve the repository as a static site, for example:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Browser location access requires permission and a secure context (localhost or HTTPS).

## External services and libraries

- [CesiumJS](https://cesium.com/platform/cesiumjs/) — 3D globe and rendering.
- [CelesTrak](https://celestrak.org/) — satellite general perturbations/TLE data.
- [OpenSky Network](https://opensky-network.org/) — aircraft state vectors.
- [RainViewer](https://www.rainviewer.com/) — weather imagery.
- Tailwind CSS, [satellite.js](https://github.com/shashwatak/satellite-js), and [Phosphor Icons](https://phosphoricons.com/) are loaded from CDNs.
- Esri World Imagery and World Boundaries and Places provide map imagery and labels.

External services may have their own usage terms, rate limits, and attribution requirements.
