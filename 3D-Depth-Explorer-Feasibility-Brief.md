# Elkhart Lake in 3D: Feasibility & Approach Brief
### Adding a depth-accurate, fly-through bathymetric layer to the biodiversity explorer
*Research via Perplexity + web (June 2026). Sources at the end.*

---

## The short answer

**Yes — this is very buildable, and it's a genuinely great idea.** Elkhart is unusually dramatic in cross-section (a ~119-ft glacial bowl with two basins and a central submerged island), so a 3D depth model will *look* impressive and teach the stratification story far better than a flat screen. The proven recipe is well-trodden: a bathymetric depth grid → a 3D mesh in **Three.js** → fish placed at their true depth → click + orbit + a guided "dive."

There's exactly **one real bottleneck**: Elkhart's depth data exists, but only as a **scanned 1972 paper contour map** from the Wisconsin DNR. Turning that into a 3D surface takes a half-day of GIS work (or we find a pre-digitized copy). Everything else is standard, free, open-source web tech.

The honest cautions: that data-digitizing step, and iOS Safari's known WebGL quirks (manageable with defensive coding). Recommendation: build a **stylized proof-of-concept first** (no data dependency) to lock the feel, then swap in the real basin.

---

## What's already been done (and the gap we'd fill)

The pieces all exist in the wild — they've just never been combined into a polished, *educational* 3D lake experience:

- **Depth-as-axis storytelling** — *neal.fun Deep Sea* (your original inspiration) proves a depth metaphor creates instant mental models. We already do this in 2D scroll.
- **Scroll-driven 3D camera** — NYT ("Snow Fall," Everest, wildfire pieces), National Geographic, Reuters and The Pudding all use *scroll to fly a camera* through 3D terrain with minimal controls. This is the interaction model to borrow.
- **Real 3D lake bathymetry on the web** — the **Loch Ness / Loch Leven / Loch Lomond 3D viewers** (contours.org.uk) are exactly our target: a digitized depth map rendered as a rotatable Three.js basin, running in a browser. They prove the pipeline end-to-end.
- **Subsurface / underwater 3D** — Esri's "subsurface lake bathymetry in 3D," Cesium's *World Bathymetry* (2024), NOAA and EMODnet viewers, and Terradepth's seafloor platform all render *below* the waterline.
- **The aesthetic** — laser-cut "stacked plywood" depth maps and CNC lake carvings show how intuitive **depth bands** are. We can render that digitally.

**The gap = our opportunity:** there is no polished, public, *narrative* 3D lake explorer that ties the basin shape to **stratification (thermocline), water quality, and the actual animals by depth**. That's a clear lane — especially with Lake Pulse, because the thermocline and oxygen layers can eventually be driven by **live sensor data**. A 3D lake whose "invisible wall" is real, measured data is something nobody is doing.

---

## The design model (how it should feel)

Every effective example lands on the same pattern: **guided first, exploratory second.**

- **Guided "dive" (the spine).** Your existing sky-to-lakebed scroll drives a camera through ~6 canonical stops: shoreline → sunlit shallows → epilimnion → **thermocline** → cold deep (~119 ft) → a whole-lake "x-ray" that shows every layer and fish at once. A depth readout ("you're at 35 ft") and a scale bar keep people oriented.
- **Free look, on rails.** At each stop, a "Spin around this layer" button unlocks *constrained* orbit (rotate + limited tilt + pinch-zoom around the lake center). A "Back to the tour" button always resets. Full 6-direction free-fly is disorienting and heavy on phones — we deliberately limit it.
- **Layers as the hero.** The three thermal layers — **epilimnion** (warm top), **thermocline** (the invisible wall), **hypolimnion** (cold deep) — become tinted bands. Each fish sits in its true band, tied to both a depth number and a layer name, and clicking a fish highlights its existing species card.
- **Scale + honesty cues.** A boat/person silhouette at the surface, 2–3× vertical exaggeration so depth reads clearly, and a small temperature/oxygen profile in the margin (later wired to Lake Pulse).

This is additive, not a rewrite: the scroll explorer stays; the 3D basin becomes a "Dive into the lake" section, and the cross-section doubles as the mobile-safe 2D fallback.

---

## Recommended tech

| Option | Verdict for us |
|---|---|
| **Three.js** | ✅ **Recommended.** Light, free (MIT), full control, proven on lake bathymetry (the Loch demos), runs on iOS Safari with care. Build the basin as a mesh, fish as labeled sprites at true depth, `OrbitControls` for the fly-through. |
| **CesiumJS + Cesium ion** | Credible alternative if we want a true globe/lat-lon context and to host the DEM as streamed terrain. Heavier on mobile; overkill for one small lake. |
| **Google Photorealistic 3D Tiles** | ❌ No underwater data (surface cities only) + per-use cost. Not applicable. |
| **Mapbox GL 3D terrain** | ❌ Can't render *inverted* terrain (a basin) — a known, unfixed limitation. Fine only as a flat locator map. |
| **deck.gl** | Good for a tilted bird's-eye geospatial view, but not "fly into the basin." Possible later for a regional context map. |

**Bottom line:** **Three.js** is the pragmatic, license-free, mobile-friendly choice for a solo/small build, and it's exactly what the comparable lake viewers use.

**The hard part — iOS Safari (plan for it from day one):** WebGL context is dropped when a tab is backgrounded (need a `webglcontextlost`/`restored` handler), there's a ~300 MB GPU memory budget, cap `pixelRatio` at 2, keep the mesh ≤ 512×512, disable antialiasing on iPhones, and ship a 2D cross-section fallback for devices that fail a WebGL check. All standard, all known.

---

## The data path (the one real task)

Elkhart's depth data is public but not yet machine-readable:

- **Wisconsin DNR contour map (1972), scanned PDF** — the canonical source: `apps.dnr.wi.gov/doclink/lakes_maps/0059300a.pdf`. Shows the depth contours, two basins, and central island. To use it in 3D we **georeference it in QGIS, trace the contours, interpolate a surface (TIN), and export a GeoTIFF depth grid** — roughly a half-to-full day of GIS work. That grid drops straight into Three.js.
- **Check first (could skip the digitizing):**
  - *UMN Conservancy* digitized many WI/MN DNR lake maps into GIS — free; worth checking for Elkhart.
  - *Wiscartography.com* sells vector contours for ~160 WI lakes — instant if Elkhart's included.
  - *GLOBathy* (global modeled bathymetry) is free and instant but low-accuracy — fine for a first stylized pass, not for detail.
- **For a POC we don't need any of this yet** — we can model a believable basin from the known numbers (292 acres, 119 ft max, 46 ft mean, two basins + island) and swap in the real surveyed surface later without touching the rest of the build.

---

## Suggested phased plan (scoped to avoid biting off too much)

**Phase 1 — Proof-of-concept (no data dependency).** A single self-contained Three.js page: a stylized Elkhart basin scaled to the real numbers, the three thermal layers as tinted bands, ~8 representative fish at their true depths (smallmouth in the shallows, walleye/musky mid-water, **cisco glowing in the cold deep**, bullhead on the bed), orbit + zoom, a depth scale, and a 2D fallback. Goal: feel the vision, get reactions. *Small, self-contained, reuses the species data you already have.*

**Phase 2 — Real bathymetry + guided dive.** Digitize the DNR map → real basin mesh; wire the scroll to drive the camera through the 6 depth stops; add the temperature profile in the margin; polish materials and mobile performance.

**Phase 3 — Make it *yours* (the differentiator).** A season toggle (summer stratification ↔ spring/fall overturn ↔ winter ice), and — the big one — **feed the thermocline and oxygen layers from live Lake Pulse sensor data**, so the 3D lake shows *today's* real layering. That's the version no one else has.

---

## How to do it *better* than what's out there

1. **Ecology + place together.** Existing 3D bathymetry tools are for scientists or anglers. Tying the basin to the *animals* and the *health story* (thermocline, oxygen, invasives) makes it educational and emotional — the neal.fun magic, but real and local.
2. **Guided, phone-first.** Most 3D viewers assume a desktop and a mouse. A scroll-guided dive that's genuinely good on an iPhone is rare and is what your audience needs.
3. **Live data.** The Lake Pulse tie-in — a lake cross-section where the layers are *measured, not illustrated* — is a true differentiator and a natural bridge between the public explorer and your monitoring product.

---

## Sources
Precedents & design: [neal.fun Deep Sea](https://neal.fun/deep-sea/) · [Esri — subsurface lake bathymetry in 3D](https://resources.esri.ca/news-and-updates/modelling-subsurface-lake-bathymetry-raster-data-using-polygons-in-3d) · [Esri — visualize an ocean canyon in 3D](https://learn.arcgis.com/en/projects/visualize-an-ocean-canyon-in-2d-and-3d/) · [USGS Inland Bathymetry](https://www.usgs.gov/3d-elevation-program/inland-bathymetry) · [NOAA seafloor mapping](https://www.ncei.noaa.gov/products/seafloor-mapping)

Working 3D lake viewers (Three.js): [Loch Ness](http://contours.org.uk/bathymetry/ness/3d/) · [Loch Leven](http://contours.org.uk/bathymetry/leven/3d/) · [Loch Lomond](http://contours.org.uk/bathymetry/lomond/3d/) · [GeoTIFF→Three.js terrain demo](https://iamgeoknight.github.io/3d-terrain-mapping-using-threejs/dist/) · [Three.js GeoTIFF terrain tutorial](https://spatial-dev.guru/2024/11/30/creating-3d-terrain-maps-from-geotiff-files-with-three-js/)

Tech alternatives: [Cesium World Bathymetry](https://cesium.com/blog/2024/01/29/cesium-world-bathymetry-in-cesiumjs/) · [deck.gl TerrainLayer](https://deck.gl/docs/api-reference/geo-layers/terrain-layer) · [MapTiler 3D ocean example](https://docs.maptiler.com/sdk-js/examples/ocean-bathymetry/)

Elkhart depth data: [WI DNR Elkhart page (WBIC 59300)](https://apps.dnr.wi.gov/lakes/lakepages/LakeDetail.aspx?wbic=59300) · [DNR 1972 contour map PDF](https://apps.dnr.wi.gov/doclink/lakes_maps/0059300a.pdf) · [WI State Cartographer — lake maps](https://www.sco.wisc.edu/maps/lake/) · [UMN Conservancy WI/MN bathymetry digitization](https://conservancy.umn.edu/handle/11299/216182)

iOS/WebGL cautions: [Three.js forum — iOS WebGL crashes](https://discourse.threejs.org/t/safari-any-web-browser-crash-on-iphone-when-use-webgl/81629)
