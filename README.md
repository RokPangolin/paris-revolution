# Women of the Revolution in Paris, 1789 to 1795

A bilingual (French and English) web map that follows the women of the French Revolution through Paris: the crowds that marched on Versailles and rose up for bread, the writers and club founders who demanded a political voice, and the prisons and scaffolds where many of them died.

**Live map:** https://rokpangolin.github.io/paris-revolution/

## Features

- Timeline slider and play button, month by month from 1789 to 1795
- Four place categories that toggle on and off, with live counts
- Filter by woman (Olympe de Gouges, Manon Roland, Charlotte Corday and others)
- French and English interface, popups and descriptions
- Works on phones and desktops

## Files

| File | What it is |
| --- | --- |
| `index.html` | The map page. Settings (data file, filter field, categories, colors, timeline range) are at the top of the script. |
| `sites.geojson` | 23 sites as points. Fields: `id`, `date` (YYYY-MM-DD, or YYYY-MM when the day is uncertain), `type`, `who`, `who_en`, `name_fr`, `name_en`, `desc_fr`, `desc_en`. |
| `plan-1790.pmtiles` | The 1790 Mondhare et Jean plan of Paris as WebP web tiles (zoom 11 to 16), shown by the 1790 / Today switch. |
| `style.json` | The parchment basemap style (OpenFreeMap vector tiles). |
| `pmtiles.js` | PMTiles reader for MapLibre. |
| `maplibre-gl.js`, `maplibre-gl.css` | Local copy of MapLibre GL JS 5, so the map never depends on a CDN. |

## Place categories

| `type` | English | French |
| --- | --- | --- |
| `crowd` | Crowds and uprisings | Foules et journées |
| `voice` | Writing, salons and clubs | Écrits, salons et clubs |
| `life` | Lives and fates | Vies et destins |
| `prison` | Prison and scaffold | Prison et échafaud |

## Sources and credits

- Site selection, dates and text: Deron Bennett, from published historical sources. Many of the buildings are gone, so their locations are approximate.
- 1790 plan: *Plan de la ville et faubourg de Paris* (Mondhare et Jean, 1790), georeferenced by the Harvard Map Collection, Harvard College Library. For educational, non-commercial use only.
- Basemap: [OpenFreeMap](https://openfreemap.org), © OpenStreetMap contributors
- Map library: [MapLibre GL JS](https://maplibre.org)
- Map by Deron Bennett, [rokpangolin.github.io](https://rokpangolin.github.io/)

## Preview locally

Run a local web server from this folder (for example `python -m http.server`) and open `localhost:8000`. Opening `index.html` directly from a file will not load the data.
