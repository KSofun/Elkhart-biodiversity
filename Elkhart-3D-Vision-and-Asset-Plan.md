# Elkhart Lake 3D — Vision & Asset Plan
### Make nature go *"whoa."* A living, playful, Bill-Nye-for-Gen-Z lake you can swim through.
*June 2026. Research via Perplexity + web; sources at end.*

---

## The big idea (the "step back")
Today's 3D explorer is a great **map**. The next version is a **place that's alive** — a charming, low-poly lake where fish swim, birds wheel overhead, a beaver works the shore, and a loon dives when you tap it. It's "neal.fun's Deep Sea, but it's a real lake, in 3D, and everything's moving." You wander, you poke at things, they react, and a punchy card tells you **what they're doing, why, how they pull it off, and who they mess with** — then you screenshot it and send it to a friend.

Target feeling: **"Damn, nature is actually sick."** Accurate enough that it teaches; playful enough that a 13-year-old shares it.

---

## The key decision: a hybrid look (this is the unlock)
You don't have to choose between "real" and "fun." Best of both:

- **The world = stylized low-poly, animated** — cohesive, charming, *free*, and buttery on phones. This is the Gen-Z/Alpha aesthetic and it's where the motion lives.
- **The learning moment = real** — when you tap a creature, the card shows the **actual photo, real facts, and its real recorded call** (everything we already built).

So the lake is a playful cartoon you can swim through, but every "tell me more" is legit. That combination is the whole personality.

---

## The honest asset truth (and the pro move)
There is **no free, animated, species-accurate 3D model** for every Elkhart species (no rigged "walleye" or "cisco" sitting in a free library). Every pro studio and museum solves this the same way — a **tiered cast**:

| Tier | What it is | How many | Source |
|---|---|---|---|
| **Heroes** | The headliners, with a signature behavior (loon dives, walleye ambushes, beaver builds). Closest camera, richest story. | ~8–10 | Curated CC0 + light custom tweaks |
| **Stand-ins** | One charming low-poly model per *type* reused across species (a "panfish," a "duck," a "songbird," a "frog"). | ~12 | CC0 packs |
| **Ambient** | Schools & flocks driven by code (boids), not individually clickable — pure "the lake is alive" atmosphere. | hundreds, cheap | 1–2 rigs, instanced |

This is exactly how **ABZÛ** does an ocean: a few hero creatures + endless generic schools. It keeps it free, fast, and gorgeous.

---

## Where the free assets actually are
The standout: **Quaternius** — 2,500+ low-poly models, **100% CC0** (free, commercial OK, *no attribution required*), including **rigged/animated fish and animals**. This single source can define our whole look.

| Source | License | Animated? | Best for |
|---|---|---|---|
| **Quaternius** (quaternius.com, itch.io) | **CC0** | Yes — Animated Fish (swim), Animated Animals (idle/walk/run/jump), Ultimate Animated Animal Pack | **Our backbone** — fish, mammals, the cohesive look |
| **Poly Pizza** (poly.pizza) | CC0 / CC-BY (per model) | Some | Direct **GLB** downloads (incl. Quaternius), birds, props, plants |
| **Sketchfab** (license-filtered) | CC0 / CC-BY | Some rigged | One-off heroes (e.g., a loon or heron) when worth an attribution line |
| **Kenney**, **OpenGameArt** | CC0 | Mostly static | Plants, rocks, docks, stylized stand-ins to rig |
| **ithappy / Unity packs** (paid ~$10–40) | Commercial | Yes, fully | If we want polished hero mammals/birds fast |

**Format note:** for the web we want **GLB**; Poly Pizza serves Quaternius models as GLB directly, and anything in FBX/Blend converts in one step. All CC0 = no legal headaches for a public site (unlike the bathymetry, which still needs that license check).

---

## Casting Elkhart (our ~28, tiered)
- **Heroes (signature behavior):** Cisco (deep-water star — a glinting school you dive toward), Walleye, Largemouth Bass, Muskellunge/Northern Pike, Common Loon (the dive), Great Blue Heron (the stab), Bald Eagle (the swoop), Beaver (at the lodge), River Otter (the play-roll), Bullfrog (the jump + *jug-o-rum*).
- **Stand-ins (one rig per type):** panfish (bluegill/perch/crappie/rock bass/pumpkinseed), duck (mallard/wood duck), songbird (red-winged blackbird/tree swallow/kingfisher), wading bird (sandhill crane), small mammal (muskrat), frog (spring peeper/green frog), turtle (painted/snapping), dragonfly (insect), low-poly plants (lily, bulrush, wild celery), a zebra-mussel cluster.
- **Ambient:** a cisco school in the cold deep, a panfish school in the shallows, a couple of gulls/swallows drifting above. Boids-driven, always moving.

---

## Make it *alive*: the behavior & interaction layer
- **"Always sometimes moving":** every creature has an **idle loop** (breathing, tail-flick) + a **locomotion loop** (swim/fly/walk) + **occasional behaviors** that fire on random, staggered timers — so the lake never freezes but never looks like a chaotic screensaver.
- **Tap = signature move:** tapping a hero plays its set-piece and the camera does a soft follow (loon dive down past the thermocline; walleye bursts into a cisco school and it scatters; beaver slaps its tail).
- **Who-eats-who (we already have the data):** every species card has diet + role, so we can draw the **food web** — tap "what I eat" and little arrows light up to the bluegill and crayfish; tap enough creatures and you unlock a mini "Elkhart food web" view.
- **The card, rewritten for the feel:** four punchy beats — **What I'm doing · Why · How I pull it off · Who I deal with** — in a fun, confident voice (real facts, meme energy), plus the photo and the call. Optional shareable "weird fact" badges ("the fish that crushes mussels with its throat-teeth").
- **Discovery > menus:** no big text walls; you *find* animals. Light "spot all the heroes" / "collect the depth-zone badges" progression for the Gen-Alpha completionists.

---

## Phones first (the performance plan)
- **~10–30 fully-animated (skinned) models** on screen is the safe iOS budget; heroes get full rigs, everything else is lighter.
- **Schools/flocks** = a couple of rigs **instanced** + code-driven motion (not 200 skeletons).
- **Load-on-demand:** ambient + stand-ins always present (cheap); a hero's detailed model loads when you approach/tap, and unloads when you leave.
- Low-poly + simple lighting + small textures = fast, and it *is* the art style. 2D fallback stays for no-WebGL devices.

---

## The plan, one step at a time
1. **Lock the look (B-pilot):** I wire **~6 CC0 Quaternius models** (a couple of fish, a bird, a frog, a mammal) into the real Elkhart scene with idle + behavior state machines and one food-web tap — so you can *feel* the living, stylized version and approve the aesthetic. *(You download the chosen CC0 GLBs from Poly Pizza/Quaternius — 5 min, no account — or I pull a few CDN-hosted ones to start.)*
2. **Cast the heroes:** lock the ~8–10 hero list; source/tweak their models + signature behaviors.
3. **Fill the stand-ins & ambient:** one rig per type, plus the cisco + panfish schools (boids).
4. **Rewrite the cards** in the Gen-Z/Bill-Nye voice (what/why/how/who) + the food-web overlay + shareable badges.
5. **Merge with the scroll guide** (Track C): the scroll narrates; the 3D world is the playground.
6. **Polish + perf pass + deploy.** *(Optional later: Cesium "fly in from Wisconsin," and the live-Lake-Pulse thermocline.)*

**Division of labor:** I build all the Three.js, behaviors, and wiring. You (or I, from CC0 CDNs) supply the GLB models — all free/CC0 so there's nothing to clear. Heroes can optionally use a cheap paid pack if we want them extra-polished.

---

## What I need from you to start step 1
1. **Thumbs up on the hybrid look** (playful low-poly world + real photo/fact/call on tap) — or tell me you'd rather chase photoreal models (slower, costlier, heavier).
2. **How to get the models:** want me to start with a few **CDN-hosted CC0 models right now** (fastest, I just wire them), or will you **hand-pick** favorites from Quaternius/Poly Pizza and drop the GLBs in the folder?

Say go and I'll build the living pilot.

---

### Sources
Assets: [Quaternius (CC0, 2500+ models)](https://quaternius.com/) · [Quaternius Animated Fish (CC0)](https://quaternius.itch.io/lowpoly-animated-fish) · [Quaternius Animated Animals (CC0)](https://quaternius.itch.io/lowpoly-animated-animals) · [Poly Pizza (free GLB)](https://poly.pizza/) · [Sketchfab animated low-poly fish (CC-BY)](https://sketchfab.com/3d-models/animated-low-poly-fish-64adc2e5a4be471e8279532b9610c878) · [OpenGameArt CC0 animals](https://opengameart.org/content/cc0-3d-animals-creatures) · [ithappy animated pack (paid)](https://superhivemarket.com/products/animals-low-poly)

Inspiration / playbook: ABZÛ (hero creatures + ambient schools) · [neal.fun Deep Sea](https://neal.fun/deep-sea/) · Apple / National Geographic scroll stories · Monterey Bay Aquarium interactives
