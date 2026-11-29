# Women of the Revolution in Paris, 1789 to 1795

A bilingual (French and English) web map that follows the women of the French Revolution through Paris: the crowds that marched on Versailles and rose up for bread, the writers and club founders who demanded a political voice, and the prisons and scaffolds where many of them died.

**Live map:** https://rokpangolin.github.io/paris-revolution/

## Features

- Timeline slider and play button, month by month from 1789 to 1795
- Four place categories that toggle on and off, with live counts
- Filter by woman (Olympe de Gouges, Manon Roland, Charlotte Corday and others)
- Guided tour: "Follow her story" flies from site to site for the selected woman, or through all 23 sites in date order (arrow keys work too)
- Sources for every site in its popup, plus an "About this map" panel with the method and full bibliography
- French and English interface, popups and descriptions
- Works on phones and desktops

## Files

| File | What it is |
| --- | --- |
| `index.html` | The map page. Settings (data file, filter field, categories, colors, timeline range) are at the top of the script. |
| `sites.geojson` | 23 sites as points. Fields: `id`, `date` (YYYY-MM-DD, or YYYY-MM when the day is uncertain), `type`, `who`, `who_en`, `name_fr`, `name_en`, `desc_fr`, `desc_en`, `src` (comma-separated source keys, defined in `BIB` in `index.html`). |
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

## How it was made

The sites were chosen and researched for this map and written up in French and English from published histories. Each point was placed by hand in QGIS and checked against today's streets and the 1790 plan. The 1790 plan, georeferenced by the Harvard Map Collection, was reprojected to Web Mercator and cut into WebP tiles (zoom 11 to 16) with a Python script using rasterio and GDAL, then packed into one PMTiles file served as a static file. The modern basemap is a custom parchment style (`style.json`) for OpenFreeMap vector tiles, and the page runs on MapLibre GL JS.

## Bibliography

- David Andress, *The Terror: Civil War in the French Revolution*. Little, Brown, 2005.
- Olivier Blanc, *Marie-Olympe de Gouges : une humaniste à la fin du XVIIIe siècle*. René Viénot, 2003.
- Frédéric Bluche, *Septembre 1792 : logiques d'un massacre*. Robert Laffont, 1986.
- William Bush, *To Quell the Terror: The Mystery of the Vocation of the Sixteen Carmelites of Compiègne Guillotined July 17, 1794*. ICS Publications, 1999.
- Antonia Fraser, *Marie Antoinette: The Journey*. Weidenfeld & Nicolson, 2001.
- Dominique Godineau, *Citoyennes tricoteuses : les femmes du peuple à Paris pendant la Révolution française*. Alinéa, 1988 (English: *The Women of Paris and Their French Revolution*, University of California Press, 1998).
- Olwen Hufton, *Women and the Limits of Citizenship in the French Revolution*. University of Toronto Press, 1992.
- Darline Gay Levy, Harriet Branson Applewhite and Mary Durham Johnson, eds., *Women in Revolutionary Paris, 1789–1795: Selected Documents*. University of Illinois Press, 1979.
- Guillaume Mazeau, *Le Bain de l'histoire : Charlotte Corday et l'attentat contre Marat, 1793–2009*. Champ Vallon, 2009.
- Mona Ozouf, *La Fête révolutionnaire, 1789–1799*. Gallimard, 1976.
- Siân Reynolds, *Marriage and Revolution: Monsieur and Madame Roland*. Oxford University Press, 2012.
- Manon Roland, *Mémoires*, written in prison in 1793; first published in 1795 as *Appel à l'impartiale postérité*.
- Élisabeth Roudinesco, *Théroigne de Méricourt : une femme mélancolique sous la Révolution*. Seuil, 1989.
- Kåre D. Tønnesson, *La Défaite des sans-culottes : mouvement populaire et réaction bourgeoise en l'an III*. Presses universitaires d'Oslo, 1959.

## Sources and credits

- Site selection, dates and text: Deron Bennett, from published historical sources. Many of the buildings are gone, so their locations are approximate.
- 1790 plan: *Plan de la ville et faubourg de Paris* (Mondhare et Jean, 1790), georeferenced by the Harvard Map Collection, Harvard College Library. For educational, non-commercial use only.
- Basemap: [OpenFreeMap](https://openfreemap.org), © OpenStreetMap contributors
- Map library: [MapLibre GL JS](https://maplibre.org)
- Map by Deron Bennett, [rokpangolin.github.io](https://rokpangolin.github.io/)

## Preview locally

Run a local web server from this folder (for example `python -m http.server`) and open `localhost:8000`. Opening `index.html` directly from a file will not load the data.
