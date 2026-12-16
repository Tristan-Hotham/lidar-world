# The Bare Earth · Data, services and imagery

Tristan Hotham · https://doi.org/10.5281/zenodo.23866755

The original study described 15 services. This December 2026 edition uses 14 national or regional services and covers all 23 places. Škocjan is a location note with a link to GURS. Its survey image and live layer are omitted. This edition contains no aerial comparison and no Esri global basemap. The 22 gallery images come from individual providers. Extents and colours can differ from earlier screenshots and the interactive map.

## Gallery

[IMAGE-CREDITS.csv](IMAGE-CREDITS.csv) identifies each view, agency, terms, source request, page number, changes and file digest. Copy the credit for the relevant image, check its product and service terms for your intended use and mark any further changes. The header is the Maiden Castle view from the Environment Agency. No study-wide grant covers the gallery.

## Map

The national layers load directly from providers. The service register and in-map credits identify the source for each view. OpenFreeMap supplies the labels and water, © OpenStreetMap contributors under the [ODbL](https://www.openstreetmap.org/copyright). Natural Earth coverage geography is public domain. Global relief and tilt use [Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) from Mapzen via AWS Open Data, accessed December 2026. See [terrain provider credits](https://github.com/tilezen/joerd/blob/master/docs/attribution.md).

## Original work

Tristan Hotham’s original text, gallery notes and original elements of figures use [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). His original software uses MIT. Third-party material retains its own terms. Historical scripts describe the initial production process. The current files incorporate a separate review of imagery and services.

## Files

coverage.geojson shows approximate extents for the 14 enabled services and does not guarantee coverage within each boundary. data/layers.json describes the live services. data/finds.json contains all 23 locations, their map centres, zoom settings and notes. For Škocjan the historical layer key si refers to the external source only. Run a local HTTP server from the extracted directory to view index.html. Viewing the map requires access to external tile providers.
