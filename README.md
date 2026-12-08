# Breznik and the water crisis — interactive map

Single interactive map for the CIJI / OBCT article **“Democracy Running Dry”**, designed to be embedded in an article page.

Open **`index.html`** in a browser, or embed it:

```html
<iframe
  src="index.html"
  title="Breznik and Bulgaria's water crisis — interactive map"
  style="width:100%; height:640px; border:0"
  loading="lazy">
</iframe>
```

The page fills the iframe viewport; the host page only needs to set a height. A height of 560–720 px works well for a 16:10 or 3:2 article column.

## Embed

The map is published from this repository with GitHub Pages. It is served in **English at `/`**, in **Italian at `/?lang=it`** (a request for `/it/` redirects there) and in **French at `/?lang=fr`** (`/fr/` redirects there). All three languages are the same `index.html`: the translated texts for the places, the interface and the country labels already live in `PLACES`, `I18N` and `COUNTRY_LABELS`, and `?lang=` simply selects them. Any other value, or no value at all, falls back to English, so old links keep working.

Each article therefore needs **one snippet**, with the same markup apart from the `src`:

```html
<!-- English article -->
<iframe
  src="https://franzkappa.github.io/breznik-map/"
  title="Breznik and the water crisis — interactive map"
  style="width:100%; height:800px; border:0; display:block"
  loading="lazy"
  allow="fullscreen">
</iframe>
```

```html
<!-- Italian article -->
<iframe
  src="https://franzkappa.github.io/breznik-map/?lang=it"
  title="Breznik e la crisi idrica — mappa interattiva"
  style="width:100%; height:800px; border:0; display:block"
  loading="lazy"
  allow="fullscreen">
</iframe>
```

```html
<!-- French article -->
<iframe
  src="https://franzkappa.github.io/breznik-map/?lang=fr"
  title="Breznik et la crise de l’eau — carte interactive"
  style="width:100%; height:800px; border:0; display:block"
  loading="lazy"
  allow="fullscreen">
</iframe>
```

Notes:

- Both pages carry `noindex`, so the map is not indexed on its own; the search engines index the articles.
- Use `style="height:…"` rather than the `height="800px"` attribute: the CSS value is valid HTML and wins over builder styles.
- If the iframe is pasted through a shortcode (`[fusion_code]`) that strips `loading`, nothing breaks; it only means the map starts loading immediately.
- To preview another language from the console: `?lang=en` (or no parameter), `?lang=it`, `?lang=fr`.

### Pasted through Avada / Fusion Builder

balcanicaucaso.org uses Avada. Its `[fusion_code]` block stores the markup as **base64** of the HTML, which is why the published embed code arrives as a long `PGlmcmFtZ…` string:

```
[fusion_code admin_label="" render_logics=""]PGlmcmFtZSBzdHlsZT0i…PC9pZnJhbWU+[/fusion_code]
```

Both forms work: paste the plain `<iframe …>` in the block's HTML field and Fusion re-encodes it, or paste the base64 in the raw-text field. To build the base64 of a snippet:

```bash
python3 -c 'import base64,sys;print(base64.b64encode(sys.stdin.read().encode()).decode())'
```

The payloads used for the articles, with the original embed's attributes (`style="border:1px #FFFFFF none"`, `width="100%"`, `height="800px"`, `scrolling="no"`, `frameborder="no"`), are:

- **English**: `<iframe style="border:1px #FFFFFF none" src="https://franzkappa.github.io/breznik-map/" title="Breznik and the water crisis — interactive map" width="100%" height="800px" scrolling="no" frameborder="no" allow="fullscreen"></iframe>`
- **Italian**: the same markup with `src="https://franzkappa.github.io/breznik-map/?lang=it"` and `title="Breznik e la crisi idrica — mappa interattiva"`.
- **French**: the same markup with `src="https://franzkappa.github.io/breznik-map/?lang=fr"` and `title="Breznik et la crise de l’eau — carte interactive"`.

## Basemap

The map now uses a **tiled, vector basemap** instead of a single local raster image, so roads and water stay sharp at every zoom level.

- **CARTO Positron** vector style: `https://basemaps.cartocdn.com/gl/positron-gl-style/style.json`
- **MapLibre GL JS 4.7.1**, vendored in `vendor/`.
- **Relief**: `ArcGIS World Hillshade` raster tiles, desaturated and blended at low opacity. The service sends CORS headers, so it works on GitHub Pages and from `file://`. The hillshade sits above the land colours but below water, roads and labels.
- CARTO’s own country and sea symbol layers are hidden. Country names and the **Black Sea** are drawn by a custom Montserrat SemiBold layer whose label points sit inside each Natural Earth polygon (or clearly in the sea), so Greece, Turkey and the other neighbours stay on the correct side of the border at every zoom and viewport size.
- **Administrative regions** and **secondary cities** are separate GeoJSON layers, deliberately quieter than the story labels. Region names are the 28 Bulgarian oblasts; the larger cities appear as small dots and labels.
- **River and lake names** are OSM names transliterated into Latin script, because the CARTO tiles carry an English `name:en` for only a small minority of Bulgarian water features (around Breznik, one named river in four). `assets/water-names.js` holds the lookup and `map.js` applies it to the basemap’s own labels, so the line and its name stay together. The table uses the official Bulgarian system plus a few conventional spellings (Danube, Struma, Maritsa); names that cannot be written in Latin script are suppressed instead of shown in Cyrillic.
- Bulgaria has a slightly darker warm fill, loaded from `assets/bulgaria-highlight.js`, so it reads as the subject country against its neighbours. The polygon comes from the OSM Bulgaria boundary. A classic `<script>` is used instead of a local GeoJSON fetch so the map also works when `index.html` is opened directly from disk.
- National borders are drawn from `assets/borders.js`: the Bulgarian segments use the **same simplified polygon as the fill**, so the dashed line and the fill edge coincide exactly at every zoom. The other Balkan borders come from Natural Earth’s 10m land-boundary lines, which are continuous instead of breaking into short fragments. Maritime stretches are clipped at the coast, so no border continues into the Black Sea or the Aegean. CARTO’s own boundary lines are hidden.
- The locator inset uses the same Montserrat SemiBold typography, colours and dashed borders as the main map. It is regenerated from Natural Earth with `scripts/build_map_assets.py`.

The visual treatment in `map.js` follows the Le Monde reference: paper background, very light warm-grey roads with a thin grey casing, thin pale-blue rivers, dark-brown dashed national borders, muted administrative labels and pale urban areas/buildings from zoom 13.

## What is in the map

- **One map**, covering Bulgaria and its immediate neighbours, with Breznik, Krassava reservoir, Sofia, Pernik, Studena, Stomana, Pleven, Gorni Dabnik, Panagyurishte, the Konska river, Bardo Hill, Milin Kamak and the Bardo spring.
- **Hillshade relief** in transparency across the whole frame, with the Rhodopes, Pirin, Stara Planina and the Danube plain clearly readable.
- **Administrative region labels** for the Bulgarian oblasts, plus a quiet layer of larger secondary cities. The story labels remain the strongest typography.
- **Locator inset** at bottom right: Bulgaria in the Balkans, with an orange rectangle that updates while the map is panned and zoomed. Clicking the inset recentres the map.
- **Legend inside the map**, in a semi-transparent panel at top left, with a short explanation and a key for the point and line symbols used on the map. Points sit in the left column and lines in the right one.
- **Guided tour bar** at the bottom centre: previous/next buttons move through the eleven story stops and open the matching popup; a dedicated **Overview** button returns to the general view.
- **Popups** with the article’s key facts. The Breznik popup also summarises the very local places — Bardo Hill, Milin Kamak, the Konska and the Bardo spring — which at the national scale would otherwise sit on top of each other. If a popup would overlap the legend, the legend minimises automatically so the popup stays readable. On phones, a direct tap on a pin nudges the map so the whole popup stays on screen and above the tour bar.
- **English, Italian and French**: the same page, chosen with `?lang=` (see “Embed”). The place names, popup texts, interface and country labels are already translated in `PLACES`, `I18N` and `COUNTRY_LABELS`; river, lake, region and city labels stay in their Latin transliteration in every language.
- The **French copy** (December 2026) follows the same editorial choices as the Italian: “réservoir de …” for every reservoir, “Réservoirs” and “Sites miniers” as legend keys, French typography (spaces before `:` and `;`, non-breaking thousands: `5 426 habitants`, `47,75 ha`), and “Inset map” kept as an untranslated source credit.
- The **Italian copy was revised editorially** in November 2026: all thirteen popups, the deck, the legend keys and the source line. The Italian uses “bacino idrico di …” for every reservoir (Krassava, Studena, Gorni Dabnik), “Bacini idrici” and “Siti minerari” as legend keys, “Collina del Bardo” (the Breznik popup still says “monte Bardo”), the present tense for ongoing conditions, and “Inset map” as an untranslated source credit. The residents figure stays `5.426 abitanti`.
- **Author credit**: `Map: Federico Caruso / OBCT` (`Mappa: …` in Italian) closes the legend, right after the basemap source line, in the same small muted type (no rule or bold). Hidden with the sources when the legend is collapsed. The changes also removed the duplicate `map credits` CSS block that had crept into `index.html`.
- In short iframes (height below 680 px) or narrow ones (width below 760 px) the legend starts collapsed to a single bar with the line “Bulgaria • Water and democracy” (or “Bulgaria • Acqua e democrazia”); the **+** button expands it.
- **Phone layout**: the “Tour” word is dropped to shorten the bar, the partner logos sit on the same bottom line on the left, the locator sits above it, the legend can be opened without covering the whole screen, and popups shrink to the viewport and scroll when a short landscape viewport would clip them. Safe-area insets are respected.
- Map labels carry only the place name, without a second descriptive line.

## Guided tour

The guided tour is integrated into `index.html`; `tour.html` is only a redirect kept for old links.

- A **Tour** bar at the bottom centre has **‹** and **›** buttons, a counter (`1 / 11`) and an **Overview** button that flies back to the full Bulgaria frame.
- Each button flies to the next or previous pin in story order — Breznik, Milin Kamak, the Bardo spring, Krassava, Konska, Pernik, Studena, Stomana, Panagyurishte, Pleven, Gorni Dabnik — and opens that place’s popup when the movement ends. Bardo Hill keeps its pin and popup but is not a tour stop. The stops are deliberately close-in (zoom 10.4–13.4) so each place reads as a place rather than as a point on a national map; the two secondary POIs around Breznik need zoom 11 or more before their pins are drawn.
- The two ends of the sequence are disabled: **‹** on the first stop, **›** on the last. **Overview** also resets the counter and clears the active pin.
- Clicking a pin directly also updates the counter, so the buttons continue from the place the reader just opened; Bardo Hill opens its popup but clears the counter, since it is not a stop.
- The **left and right arrow keys** do the same when the page or the tour bar has focus. When the map canvas has focus the arrows keep panning the map instead. **Home** returns to the general view.
- The buttons respect `prefers-reduced-motion`: the map jumps without animation and opens the popup immediately.

## Files

```
index.html                 the iframe-ready map, with the integrated guided tour (?lang=en|it|fr)
it/index.html              redirect to ../?lang=it, for the Italian embed
fr/index.html              redirect to ../?lang=fr, for the French embed
tour.html                  redirect to index.html for old links
map.js                     MapLibre setup, CARTO styling, markers, popups, locator
tour.js                    guided-tour sequence, buttons and keyboard controls
HANDOFF.md                 current state, next task and verification commands
scripts/
  check.sh                 quick syntax, dependency and geolocation check
  build_map_assets.py      rebuilds the locator inset and the highlight script
  build_borders.py         rebuilds the national-border lines (OSM + Natural Earth 10m)
  build_labels.py          rebuilds the region and city label layers
  build_water_names.py     rebuilds the Latin river and lake name lookup (Overpass)
assets/
  bulgaria-highlight.js    runtime OSM Bulgaria polygon (works from file://)
  bulgaria-osm.geojson     source polygon for the highlight and Bulgarian borders
  neighbors-osm.geojson    OSM neighbour polygons used to clip the Bulgarian border
  borders.js               national-border lines, land-only (Bulgarian segments share the fill geometry)
  place-labels.js          administrative region and secondary-city label points
  water-names.js           Cyrillic -> Latin lookup for river and lake labels
  balkans-countries.geojson  Natural Earth polygons used to build the locator
  locator.webp             Balkans locator basemap, Montserrat labels
  logos/                   OBCT and CIJI navy logos
vendor/                    MapLibre GL JS 4.7.1
verification/              POI geolocation audit, script and minimal reference data
favicon.ico
```

The map uses the coordinates verified in `verification/`: 12 pins plus Sofia as a label-only reference (no pin or popup). The three local POIs around Breznik (Bardo Hill, Milin Kamak, Bardo spring) have their own pins from zoom 11 and their labels from zoom 12, so at the national scale they do not pile up on the town; below zoom 11 their content lives in the Breznik popup. The Bardo spring coordinate was corrected to `42.7313343, 22.9028954`.

## Running and testing

```bash
python3 -m http.server 8000
# English: http://localhost:8000
# Italian: http://localhost:8000/?lang=it (or http://localhost:8000/it/)
# French:  http://localhost:8000/?lang=fr (or http://localhost:8000/fr/)
```

Quick check before a commit:

```bash
./scripts/check.sh
```

The script cannot run the JavaScript: after a change, reload the page and check the console in **every** language.

You can also open `index.html` directly from disk; the local highlight, borders and labels are scripts, not fetched GeoJSON files. Network access is required for the CARTO style/tiles and the ArcGIS hillshade. The CARTO, OpenStreetMap and Esri/USGS/NASA attributions must remain visible; see `verification/README.md` for the POI audit.

To rebuild the locator inset and the `bulgaria-highlight.js` wrapper after a palette or typography change:

```bash
python3 scripts/build_map_assets.py   # locator + Bulgarian fill wrapper
python3 scripts/build_borders.py      # dashed national borders
python3 scripts/build_labels.py       # oblast and city labels
python3 scripts/build_water_names.py  # Latin river and lake names
```

`build_map_assets.py` downloads Natural Earth 50m data on its first run and expects Montserrat SemiBold in `~/Library/Fonts`; use `--font` and `--font-italic` to point elsewhere. `build_borders.py` downloads Natural Earth 10m land and land-boundary lines on its first run. `build_labels.py` downloads Natural Earth 10m admin-1 on its first run. `build_water_names.py` queries Overpass for named rivers and lakes within Bulgaria plus a 30 km margin; it caches the two responses in `/tmp` and retries on a mirror if the main server is busy.

## Handoff

`HANDOFF.md` is the compact source of truth for a new session: current state,
next task, key files and verification commands. Update it at the end of every
session and keep it under ~100 lines.

Session workflow:

- `/checkpoint` saves state in `HANDOFF.md` without committing or pushing.
- `/handoff` updates `HANDOFF.md`, runs `./scripts/check.sh` and proposes a local commit.
- `/publish` runs the checks, commits and pushes to `origin/main` (GitHub Pages).

## Notes

- The map depends on external CARTO vector tiles and ArcGIS hillshade tiles; the old local relief basemap and its rendering scripts have been removed.
- Roads are intentionally light, following the Le Monde reference. Their hierarchy comes from width and casing rather than dark colour.
- If CARTO or the hillshade service is unavailable, the map still renders the vector base without relief. For production, evaluate self-hosting both tile sets.
- The Bulgarian border and fill now come from the same simplified OSM polygon; keep `bulgaria-osm.geojson`, `bulgaria-highlight.js` and `borders.js` in sync when updating the boundary.
