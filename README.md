## Revised files · 16 December 2026

[Paper](release/paper/Hotham_The_Bare_Earth.pdf) · [Source terms](LICENCES.md) · [Data guide](DATA_GUIDE.md). Prefer this edition to older downloads. Analysis scripts document the original workflow and may need separate inputs. Review generated files against the source terms before distribution.

# The Bare Earth: a lidar map of the world

> **Sources and reuse** · The map uses third-party services. National and global imagery, including screenshots, remain subject to provider terms. The download omits the Maiden Castle aerial comparison and the Škocjan screenshot. Its gallery retains all 23 locations. CC BY 4.0 covers Tristan Hotham’s original contributions where he holds the rights. Source material keeps its own terms. Original code is under MIT. See [LICENCES.md](LICENCES.md).

The original build scripts record the study workflow. Reapply the publication exclusions in LICENCES.md after rebuilding. The current paper uses the provider views identified in IMAGE-CREDITS.csv.

**Live map:** https://maps.tristanhotham.com/lidar-world/
**Paper, data and code:** https://doi.org/10.5281/zenodo.23866755

A zoomable world map that joins fourteen national lidar hillshade services (England, Flanders, the Netherlands, France, North Rhine-Westphalia, Bavaria, Czechia, Austria, Switzerland, Luxembourg, Spain, Norway, Japan and the United States) to a global shaded relief, with a gallery of 23 places where lidar shows landscapes hidden by trees, crops and time: hillforts, Roman mines, First World War craters, burial mounds and landslides.

Nothing is copied or stored. The page asks each agency's own open web map service (WMS or WMTS) for shaded relief as you pan and zoom, and draws it with MapLibre GL JS. Each layer is clipped to an outline of its country or region from Natural Earth.

## Layers

See `data/layers.json` for the service address, resolution, publisher and original licence description of each layer, and the table on the page.

## Files

- `index.html` the page (built by `code/03_build_page.py` from `code/page_template.html`)
- `js/lidar-map.js` the map
- `data/layers.json` the fourteen national services
- `data/coverage.geojson` outlines of the areas each service covers
- `data/finds.json` the 23 places in the gallery, with notes and Wikipedia links
- `code/layers.py`, `code/01_coverage.py`, `code/02_finds.py`, `code/03_build_page.py` build scripts
- `code/paper.py` builds the short paper

## Licences

CC BY 4.0 covers Tristan Hotham’s original contributions where he holds the rights. Source material keeps its own terms. Original code is under MIT. See [IMAGE-CREDITS.csv](IMAGE-CREDITS.csv) and [LICENCES.md](LICENCES.md). Place names and water © OpenStreetMap contributors (ODbL) via OpenFreeMap. Natural Earth outlines are public domain.

## Cite

Hotham, T. (2026) The Bare Earth: a lidar map of the world. Zenodo. https://doi.org/10.5281/zenodo.23866755

Dr Tristan Hotham, Independent researcher. ORCID 0000-0003-4931-9349.

