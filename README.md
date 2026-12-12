# Cyprus Trails

A personal map of hiking trails in Cyprus showing which ones I have already
walked and which are still ahead. Every trail is drawn as a band 50 m either
side of the track (100 m wide), so together with live GPS the map shows at a
glance whether I am on a known trail and which areas I have already covered.

**Live: <https://willzyx.github.io/cyprus-trails/>**

## Features

- Trails drawn as ±50 m bands whose width is true to scale at every zoom level,
  purple for done and orange for not done yet. Done bands sit on top, so where a
  planned trail overlaps one already walked, the shared part shows as covered.
- From zoom 14, the middle of every band (±25 m) shows the elevation relative to
  that trail's own range: blue at its lowest point, red at its highest, so climbs
  and summits stand out while the edges keep the done / not done color.
- A thin centerline on every band for following the exact track.
- Popup per trail with distance, ascent/descent, elevation range, difficulty,
  trail type (loop, one way, out and back), a Google Maps link to the start of the
  trail (handy for driving there), a link to the original on Wikiloc and one
  to the trail's 3D view.
- Waypoints from the original trail, shown from zoom 14.
- Live geolocation via `watchPosition`, with an accuracy circle. The bottom panel
  shows the totals (trails and km done) and the nearest trail: "On trail" when
  you are inside its band, otherwise the distance to it. 📍 centers the map on
  you and follows you until you drag the map.
- OpenStreetMap, OpenTopoMap (contour lines), Esri satellite and hybrid
  (satellite with roads and place names) base maps, with a metric scale bar.
- The map is limited to Cyprus and the sea around it, so it cannot be dragged
  away by accident.
- A 3D view of any trail ([`3d.html`](3d.html), "3D view" in its popup): a
  relief model of the area around the trail with satellite imagery draped over
  the terrain and a cut through the ground on its sides, to turn around in your
  hands. An elevation profile moves a marker along the trail, the wheel zooms to
  the point under the cursor, a double-click makes a point the centre of
  rotation, and the relief can be exaggerated up to 4×.

## Running locally

The app is plain static HTML with no build step, but it fetches the trail files,
so it has to be served over HTTP (geolocation also needs a secure context —
`localhost` counts):

```sh
python3 -m http.server 8000
# open http://localhost:8000/ (and http://localhost:8000/3d.html for the 3D view)
```

## Managing trails

Everything is done with [`tools/trails.py`](tools/trails.py), which needs only
Python 3.8+ and no packages. After any change, commit and push; GitHub Pages
publishes the new data within a minute or so — the page itself never needs to be
regenerated.

```sh
# Add trails (any number of URLs). Each one becomes trails/<id>.geojson with status "todo"
# (or pass --status done); the id is the URL slug, override it with --id, and the name with --name.
python3 tools/trails.py import https://www.wikiloc.com/hiking-trails/dipotamos-reservoir-163364159

# If Wikiloc refuses the download, save the page from a browser and import the file:
python3 tools/trails.py import URL --html saved-page.html

# Own routes: draw one on https://gpx.studio (it snaps to paths and adds elevation),
# export it as GPX and import the file. Recorded tracks (OsmAnd, Strava, …) work the same way.
# The id defaults to the file name; gpx.studio names files "New file 1", so pass --name.
python3 tools/trails.py import ~/Downloads/route_01.gpx --name "Akamas ridge"

# Redraw just a piece of a trail: draw it from one point of the trail to another (each end
# within 50 m of the trail, either direction) and splice it in place of that stretch.
# Re-importing the original GPX with --force would undo the patch.
python3 tools/trails.py patch akamas-traverse ~/Downloads/route_01_patch.gpx

# Mark progress
python3 tools/trails.py mark dipotamos-reservoir done
python3 tools/trails.py mark dipotamos-reservoir todo

python3 tools/trails.py list            # status, km and ascent of every trail
python3 tools/trails.py refresh --all   # re-import Wikiloc trails from the saved links, keeping names and status
python3 tools/trails.py remove ID       # delete a trail
python3 tools/trails.py check           # validate the data before committing
```

Run the tests with `python3 tools/test_trails.py`.

## How it works

### Data

- [`trails/index.json`](trails/index.json) lists every trail and its status —
  `{"status": "todo"}` or `{"status": "done"}` — keyed by trail id. It is the
  only file that changes when marking progress, and it can also be edited by
  hand (then run `trails.py check`).
- `trails/<id>.geojson` holds one trail as a GeoJSON `FeatureCollection`: one
  `track` feature (a `LineString` of `[lon, lat, elevation]` points with name,
  distance, ascent/descent, elevation range and loop flag; Wikiloc trails also
  have `source_url`, difficulty and trail type) plus one `waypoint` feature per
  waypoint. GitHub previews these files on a map.

### Import

A Wikiloc trail page embeds its track as `mapData` JSON in the HTML. The track
geometry is base64-encoded [TWKB](https://github.com/TWKB/Specification)
(Tiny Well-Known Binary): a LineString of zigzag-varint coordinate deltas with
elevation in Z (0.1 m precision) and timestamps in M. `trails.py` decodes it,
drops the timestamps and computes the distance as a sum of haversine distances.

Ascent/descent and the trail type are taken from the page's `spaMeasures` (the
figures Wikiloc shows, converted from feet if needed). Many tracks carry raw GPS
elevation that jumps by 10–30 m between neighbouring points, and no fixed
smoothing recovers a sensible total from it for every track. Only when a page
has no such figures does `trails.py` estimate them itself, from the elevation
averaged over 50 m of track and counted with a 3 m hysteresis.

A link to a localized Wikiloc site (`nb.wikiloc.com/fottur-loeyper/…`) is fetched
from `www.wikiloc.com`, which redirects any trail path to its English page, and the
English link (the page's `hreflang="en"` alternate) is what gets stored, so the
difficulty, trail type and activity are always in English. A page saved from a
localized site keeps its language; `trails.py` warns and names the English page to
save instead.

Waypoints more than 200 m from the track are dropped, with a note: Wikiloc photo
waypoints keep the camera's geotag, which is sometimes far off the trail.

Photos, descriptions and author details are not copied.

A GPX file is read with the standard-library XML parser (files with a DOCTYPE are
refused): every track segment and route becomes a line, `<wpt>` elements become
waypoints, and timestamps are dropped. Its ascent/descent is always estimated as
above; routes from gpx.studio carry elevation from a terrain model, which is
smooth, so the estimate is accurate.

### Map

Everything lives in [`index.html`](index.html): markup, styles and a single
vanilla-JS IIFE, with [Leaflet 1.9.4](https://leafletjs.com/) loaded from a CDN.
On load it fetches `trails/index.json` and then every trail file.

A band is a polyline with round caps and joins whose stroke width is set to
100 m in screen pixels (`2 × 50 m / metres-per-pixel` at the current zoom and
latitude, recomputed after every zoom). Such a stroke has exactly the shape of a
50 m buffer around the line, and Web Mercator is conformal, so the band is true
to scale without computing any polygons. Bands are drawn opaque inside a
semi-transparent map pane, so overlapping bands do not darken each other.

Leaflet cannot draw a gradient along a line, so the elevation band is split into
12 color levels between the trail's lowest and highest point. Elevation is first
averaged over 50 m of track, as in `trails.py`, so GPS noise does not speckle the
colors. Each level is one multi-polyline of all the stretches that fall into it,
so a trail adds at most 12 paths. They sit in the same opaque-inside pane on top
of the status band: the middle shows the pure elevation color, the edges the pure
status color.

The distance to the nearest trail is the minimum point-to-segment distance in a
local equirectangular projection around the current position.

### 3D view

[`3d.html`](3d.html) is a separate page on [three.js](https://threejs.org/) 0.170,
loaded from jsDelivr as ES modules. The trail id comes from the URL hash
(`3d.html#avakas-gorge-nature-trail`); the page reads the same `trails/` files.

- The model is a square around the trail, 30% larger than its bounding box plus
  600 m. Its elevation comes from the
  [AWS Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) in Terrarium
  encoding (`height = R·256 + G + B/256 − 32768`), which in Cyprus is SRTM at about
  30 m; the sea floor is cut off at 0 m, so the sea stays flat. The texture is Esri
  World Imagery at the highest zoom that keeps it within 4096 px. Both are
  stitched from tiles into a canvas covering exactly that square.
- The terrain is a grid of up to 401×401 vertices sampled bilinearly from the
  elevation canvas. Walls drop from its four edges to a base below the lowest
  point, and the vertical exaggeration only scales the model along the up axis.
- The track is resampled every few metres and laid on the terrain surface (not
  at its GPS elevation, which does not match the model), as a line of constant
  screen width (`Line2`) with a dark outline. The part hidden behind hills is
  drawn faintly with an inverted depth test. The profile below uses the track's
  own elevations.
- Zooming does not use the orbit control's zoom: the point under the cursor is
  found by marching the cursor ray over the elevation grid, and the camera and the
  orbit centre are both scaled towards it, so the point stays under the cursor
  and rotation then turns around the area being looked at.

## Data

Most trail tracks, names and waypoints are imported from public trails on
[Wikiloc](https://www.wikiloc.com/); each such trail file and popup links to its
original. That track data is **not** covered by this repository's license; its
copyright remains with the respective authors. Trails without a Wikiloc link
were drawn by me.

This is a personal tool with no warranty. Trails change, GPS tracks can be
inaccurate — check conditions on the ground.

## License

The code in this repository is released under the [MIT License](LICENSE).
