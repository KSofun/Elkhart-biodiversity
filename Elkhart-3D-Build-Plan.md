# Elkhart Lake 3D Explorer — Build Plan
### From the cluttered v1 to a spaced-out, logical, animated, unified experience
*One track at a time. June 2026.*

---

## The vision in one line
A calm, uncluttered 3D Elkhart you can fly through — **birds in the air, frogs and mammals on the shore, fish at their true depths** — where you *discover* animals, tap to learn, and watch a growing set of them come alive as **animated 3D models**, all fused with the sky-to-lakebed scroll guide, running well on a phone.

Three tracks, sequenced so each step ships something you can look at:

1. **Track A — Space & logic** (fix the clutter; the right animal in the right place). *Start here.*
2. **Track B — Animated 3D models** (find them, click them, watch them move).
3. **Track C — Merge** (one experience: the scroll guide + the 3D world).

Plus cross-cutting concerns (mobile, licensing, deploy, live data) that ride along the whole way.

---

## Track A — Space it out & make it logical (do first)

**The problem:** all 55 animals, all at once, all as flat photos → noise. **The fix:** fewer animals, real 3D space between them, and each one where it actually belongs.

### A1. Curate to ~half (~27), by habitat
Keep the iconic, recognizable species; drop the redundant ones (we keep the full 55 in the scroll guide — the 3D is the "greatest hits"). Proposed keep-list (swap freely):

| Where | Animals (~27) |
|---|---|
| **In the air** (above the water) | Bald Eagle, Osprey, Tree Swallow, Sandhill Crane, Green Darner (dragonfly) |
| **On the shore / land ring** | Great Blue Heron, Belted Kingfisher, Red-winged Blackbird, American Bullfrog, Spring Peeper, Green Frog, American Beaver, River Otter, Muskrat, Painted Turtle, Snapping Turtle, Hardstem Bulrush |
| **On / just under the surface** | Common Loon, Mallard, Wood Duck, White Water Lily |
| **In the water, by depth** | Smallmouth Bass (8 ft), Largemouth Bass (12 ft), Northern Pike (11 ft), Walleye (30 ft), Muskellunge (26 ft), Yellow Perch (20 ft), Bluegill (7 ft), **Cisco (80 ft — the deep star)**, White Sucker / Brown Bullhead (lakebed ~105 ft), Crayfish (12 ft), Zebra Mussel (one, as the ecosystem-health flag) |

### A2. Add a land collar (so shore animals stand on land)
Right now the 3D is only the lake basin. We'll extend a **low land/beach ring** outward from the real shoreline so frogs, mammals, and shore birds sit *on the ground around the outskirts* — not floating. The basin geometry stays exact; we just grow a gentle green/tan apron around it.

### A3. Place by logic + enforce spacing
- **Air:** birds spread at varied heights above the surface; dragonfly low over the water.
- **Shore ring:** frogs, mammals, turtles, shore birds distributed around the perimeter on the land collar, well separated.
- **Water:** fish/inverts at their true depths *and* spread horizontally across the basin so they don't stack — minimum 3D distance between any two, fewer per layer.
- Loose **habitat clustering** so it reads as a story ("the shallows neighborhood," "the deep").

### A4. Declutter the labels
Show the photo always, but reveal the **name only when a creature is near / hovered / selected** (or above a zoom threshold). Cuts ~75% of the visual text instantly.

**Ships:** a clean, spaced Elkhart 3D — air / shore / water, ~27 animals, land collar, calm labels.

---

## Track B — Animated 3D models (discover them, watch them move)

The leap from "photo on a card" to "a fish swimming there."

### B1. Proof of concept (no sourcing)
Drop **2–3 free animated sample models** (a flapping bird over the lake, a swimming fish below) using Three.js `GLTFLoader` + `AnimationMixer`. Confirms the motion pipeline + mobile performance before we spend on assets. *Fast, low-risk.*

### B2. Source a "hero" set (~8–12 models)
Get rigged, animated `.glb` models for the headliners — e.g., Bald Eagle, Common Loon, Largemouth Bass, Muskellunge, Northern Pike, Cisco, Painted Turtle, Beaver, Dragonfly, Bullfrog. Source: **Sketchfab** (many CC-BY free, some paid ~$5–20). You download the chosen `.glb` files → drop in the folder → I wire each in (same flow as the bathymetry file). We track license/attribution per model.

### B3. Hybrid load (keep phones fast)
Default = lightweight photo billboard for everyone. **On click / zoom-in, swap in the animated 3D model on demand**, and unload it when you move away. So we never load 27+ models at once — only the few you're looking at. Models idle-animate in place (swim/flap); later we can give them gentle swim paths.

**Ships:** click an animal → it becomes a moving 3D creature; a growing roster over time.

---

## Track C — Merge into one experience

Fuse the **sky-to-lakebed scroll guide** (great for narrative + all 55 species + the lake-health story) with the **3D world** (great for free exploration).

- **Single entry point:** one page; a "Dive into Elkhart in 3D" hand-off from the scroll, or the scroll itself *drives the 3D camera* through depth stops (scrollytelling).
- **Shared everything:** both read the same species data; the same info card opens in both; consistent photos + calls.
- **Two modes:** Guided (scroll narrative) ↔ Explore (free 3D) toggle.
- **Optional later — Cesium intro:** start on a map of Wisconsin, fly in to Elkhart from "space," then hand off to the Three.js lake. Adds the Google-Earth feel without it carrying the underwater load.

**Ships:** one cohesive product, not three separate files.

---

## Cross-cutting (every phase)
- **Mobile / iOS:** load-on-demand models, dispose when away, WebGL context-loss recovery, geometry budget, a 2D fallback. Phone-first.
- **Licensing:** confirm Wiscartography allows publishing the bathymetry-derived map; track Sketchfab model licenses; Wikimedia photos/audio already attributed.
- **Deploy:** Netlify, assets bundled (images/, audio/, models/).
- **Live data (future):** drive the thermocline + oxygen layers from real Lake Pulse sensors — the true differentiator.

---

## The sequence (one at a time)
1. **Track A — declutter & re-place** (curate ~27, land collar, logical air/shore/water placement, spacing, label-on-demand). ← *next step*
2. **Track B1 — animated-model proof** (sample bird + fish moving).
3. **Track B2/B3 — hero models, hybrid load** (model by model).
4. **Track C — merge** with the scroll explorer.
5. **Polish + licensing sign-off + deploy.**
6. *(Optional)* Cesium fly-in intro; Lake Pulse live-data layer.

---

### To start Track A, I need one thing from you
Glance at the **keep-list table (A1)** and tell me any animals to add or cut. Default: I run with that ~27. Then I'll rebuild the 3D — spaced out, logical, with the land ring — and you react to v2.
