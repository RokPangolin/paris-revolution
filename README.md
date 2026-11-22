# Paris in Revolution, 1789 to 1794

A bilingual (French and English) web map of the sites of the French Revolution in Paris, quartier by quartier.

**Live map:** https://rokpangolin.github.io/paris-revolution/

> Work in progress. The map currently shows nine sample points. The 123 sites of the Parcours Révolution will replace them.

## Features

- Timeline slider and play button, month by month from 1789 to 1794
- Event categories that toggle on and off, with live counts
- Quartier filter
- French and English interface, popups and descriptions
- Works on phones and desktops

## Files

| File | What it is |
| --- | --- |
| `index.html` | The map page. Settings (data file, categories, colors, timeline range) are at the top of the script. |
| `sites.geojson` | Sites as points. Fields: `id`, `date` (YYYY-MM-DD), `type`, `quartier`, `name_fr`, `name_en`, `desc_fr`, `desc_en`. |
| `quartiers.geojson` | Optional quartier outlines. The map draws them if the file is present. |
| `maplibre-gl.js`, `maplibre-gl.css` | Local copy of MapLibre GL JS 5, so the map never depends on a CDN. |

## Event types

| `type` | English | French |
| --- | --- | --- |
| `uprising` | Uprisings | Insurrections et journées |
| `assembly` | Assemblies and clubs | Assemblées et clubs |
| `justice` | Justice and executions | Justice et exécutions |
| `festival` | Revolutionary festivals | Fêtes révolutionnaires |

## Sources and credits

- Sites: Parcours Révolution
- Basemap: [OpenFreeMap](https://openfreemap.org), © OpenStreetMap contributors
- Map library: [MapLibre GL JS](https://maplibre.org)
- Map by Deron Bennett, [rokpangolin.github.io](https://rokpangolin.github.io/)

## Preview locally

Run a local web server from this folder (for example `python -m http.server`) and open `localhost:8000`. Opening `index.html` directly from a file will not load the data.
