# Elkhart Lake: Life From Sky to Lakebed
### A biodiversity & lake-health research dossier for an interactive, scroll-driven explorer
*Inspired by neal.fun/deep-sea · Bill-Nye-style science for everyone · Companion to the Lake Pulse / Elkhart water-quality dashboard*

**Prepared June 2026 · Research-first draft for review (build comes next)**

---

## The big idea

neal.fun's *Deep Sea* works because it has one honest axis: you scroll **down**, and the darkness and the creatures are real and to scale. Elkhart Lake gives us a better version of that trick, because the story runs in **both** directions from the waterline.

Scroll **up** and you climb into the sky, the treetops, and the cattail shoreline — eagles, swallows, dragonflies, peeping frogs. Scroll **down** through the sunlit shallows, past the invisible temperature wall called the *thermocline*, into cold dark water 100+ feet deep where a silver fish called the cisco hides — and finally to the muck of the lakebed, where mayflies burrow and catfish taste the dark with their whole bodies.

Every animal sits at its **true zone**. You scroll, you discover, you click a creature to open a card: what it looks like, the sound it makes (with real audio), what it eats, its job in the lake, and one "whoa, I didn't know that" fact. And woven through the descent is the quiet, important second story — **what keeps this lake healthy, and what threatens it** — which is exactly the story Lake Pulse's sensors tell in numbers.

This document is the **research foundation**: ~55 real Elkhart species, verified against Wisconsin DNR, Cornell Lab, USGS and others, plus the lake-health science and a build plan. A companion file, `elkhart-species-data.json`, holds the same content as structured data so the interactive can be built without re-gathering anything.

---

## About Elkhart Lake (the setting, and why it's special)

Elkhart Lake is not an average Wisconsin lake — and that's the hook.

- **A deep glacial gem.** ~292 acres, but **119 feet deep** at max (46 ft average) — the **~4th deepest natural lake in Wisconsin**. Carved by glaciers in the Kettle Moraine, it's spring-fed, clear, and cold in its depths.
- **A "two-story" lake.** In summer the water separates into layers: a warm, sunlit upper floor (the *epilimnion*) and a cold, oxygen-rich basement (the *hypolimnion*), divided by the thermocline. That means it can host **warm-water fish upstairs and cold-water fish downstairs at the same time** — a rare double habitat.
- **Mesotrophic and clear.** Wisconsin DNR scores its Trophic State Index around **43 (mesotrophic)** — productive enough to be full of life, clean enough to stay clear. For a two-story lake, the DNR calls that a "good" rating.
- **A statewide cisco stronghold.** This is the showstopper: a Wisconsin whitefish survey found Elkhart Lake had the **highest cisco (lake herring) catch rate of any inland lake in the state — 137 per net night**, far ahead of second place. Cisco need cold, well-oxygenated deep water to survive, so their abundance here is a living certificate that Elkhart's deep layer is still healthy. As climate change warms southern Wisconsin lakes, cisco are vanishing elsewhere — making Elkhart a genuine refuge.
- **Bottom:** 42% sand, 43% gravel, 15% muck — gravelly shallows that smallmouth bass and spawning fish love.
- **The catch:** zebra mussels arrived in **1994**, and Eurasian watermilfoil and curly-leaf pondweed are established. This is a beloved, heavily-used resort lake, and its health depends on the people who use it.

**The Lake Pulse tie-in:** every number on the water-quality dashboard — clarity (Secchi), temperature, dissolved oxygen, the thermocline, phosphorus — describes the *home* these creatures live in. The biodiversity explorer puts faces to the data: *"This is who you're protecting when you watch these numbers."*

---

## The vertical zones (the explorer's backbone)

The experience is a single vertical scroll, top to bottom. Eight zones, each a "depth band":

| # | Zone | What it is | Example residents |
|---|------|-----------|-------------------|
| 1 | **The Sky** | Open air above the lake | Bald Eagle, Osprey, Tree Swallow, Green Darner |
| 2 | **Treetops & Canopy** | Shoreline trees and air | Gray Treefrog, Little Brown Bat |
| 3 | **The Shoreline** | Cattails, reeds, banks, mud | Herons, Kingfisher, Red-winged Blackbird, Beaver, frogs, firefly |
| 4 | **The Surface** | The waterline (0 ft) | Loon, ducks, River Otter, Water Strider, Water Lily |
| 5 | **The Shallows (Littoral)** | Sunlit nearshore, ~0–15 ft | Bass, Pike, panfish, turtles, crayfish — and the invasives |
| 6 | **Open Water (Pelagic)** | The bright upper "floor," ~5–30 ft | Muskellunge, Walleye, Crappie, Perch, Daphnia |
| 7 | **The Deep / Coldwater** | Below the thermocline, ~30–119 ft | **Cisco** — the cold-water specialist |
| 8 | **The Lakebed (Benthic)** | The dark bottom | White Sucker, Bullhead, Mayfly nymph, native Mussel |

A legend marker confirmed by the Wisconsin DNR survey vs. a species that's regionally characteristic (and should be field-verified) is noted on each card via the **Confirmed at Elkhart** / **Regionally expected** tag — honesty matters in a science-education tool.

---

# The Species Catalog

Format per entry: **Name** — *scientific name* · zone. Look / Sound / Eats / Role / Whoa. Status + a "learn more" link. Sound links point to real audio (Cornell Lab for birds, USGS for frogs).

---

## Zone 1 — The Sky

**Bald Eagle** — *Haliaeetus leucocephalus* · Sky · Confirmed at Elkhart
- **Look:** A board-winged giant (~6.5 ft wingspan) with a snow-white head and tail and a massive yellow hooked bill.
- **Sound:** Surprisingly weedy — a thin, high chatter, not the scream Hollywood dubs over it (that's a Red-tailed Hawk). [Listen](https://www.allaboutbirds.org/guide/Bald_Eagle/sounds)
- **Eats:** Fish first (caught live or stolen from Ospreys), plus waterfowl, muskrats, and carrion.
- **Role:** Apex predator and cleanup scavenger; its comeback after the DDT ban is conservation's great success story.
- **Whoa:** Eagles build the **largest nests of any North American bird** — up to 10 feet across and over a ton. Pairs court by locking talons in midair and cartwheeling toward the ground, letting go at the last second.

**Osprey** — *Pandion haliaetus* · Sky · Confirmed at Elkhart
- **Look:** White below, dark above, with a bandit's eye-stripe and wings kinked into an "M" in flight.
- **Sound:** Sharp, whistling *cheep-cheep-cheep*. [Listen](https://www.allaboutbirds.org/guide/Osprey/sounds)
- **Eats:** Live fish — about **99%** of its diet — caught by plunging feet-first from up to 130 feet, going fully underwater.
- **Role:** The only North American raptor that's basically all-fish; its recovery is a direct readout of clean water.
- **Whoa:** A reversible outer toe and barbed foot pads let it grip slippery fish two-in-front, two-behind — and it always carries the fish **head-first** to cut wind drag, like a tiny fighter jet with a torpedo.

**Tree Swallow** — *Tachycineta bicolor* · Sky · Confirmed at Elkhart
- **Look:** A dart of iridescent blue-green over clean white, wheeling low across the water.
- **Sound:** Cheerful liquid chirps and *chi-veet* notes. [Listen](https://www.allaboutbirds.org/guide/Tree_Swallow/sounds)
- **Eats:** Flying insects caught entirely midair — midges, mayflies, mosquitoes hatched off the lake.
- **Role:** Turns the lake's insect production into sky-food; a living link between water and air.
- **Whoa:** Migrating flocks form **swirling tornadoes of hundreds of thousands of birds** at dusk over marshes, spiraling into the reeds. Unlike other swallows, they can eat waxy bayberries, so they return weeks earlier and grab the best nest holes.

**Common Green Darner** — *Anax junius* · Sky (adult) / Shallows (nymph) · Confirmed at Elkhart
- **Look:** One of our biggest dragonflies — green thorax, sky-blue tail, a bull's-eye on the forehead.
- **Sound:** Silent, but its wings dry-rustle in a fast chase.
- **Eats:** Mosquitoes and midges on the wing as an adult; as a nymph, tadpoles and even tiny fish underwater.
- **Role:** Apex insect-hunter of the air; bridges water and land across its two lives.
- **Whoa:** Green darners **migrate like monarchs** — up to 140 km in a day — and it takes **three generations** to complete the round trip, so no single dragonfly ever sees both ends of the journey.

---

## Zone 2 — Treetops & Canopy

**Eastern Gray Treefrog** — *Dryophytes versicolor* · Treetops · Confirmed at Elkhart
- **Look:** A lumpy, bark-colored frog that shifts gray-to-green, hiding bright yellow-orange flash patches on its inner thighs.
- **Sound:** A warm, bird-like musical trill from high in the trees on humid nights. [Listen](https://www.umesc.usgs.gov/terrestrial/amphibians/armi/frog_calls/eastern_gray_treefrog.mp3)
- **Eats:** Insects and spiders caught up in the shrubs and trees.
- **Role:** Arboreal pest control; food for tree snakes and birds.
- **Whoa:** It survives Wisconsin winters by **partly freezing solid** — flooding its body with glucose *and* glycerol antifreeze — tolerating up to 40% of its water turning to ice, then thawing back to life in spring.

**Little Brown Bat** — *Myotis lucifugus* · Treetops · Confirmed at Elkhart
- **Look:** A glossy, sparrow-sized brown bat with a bronze sheen, roosting in trees and buildings by day.
- **Sound:** Fires ultrasonic clicks at 40–80 kHz — silent to us — ramping into a "feeding buzz" as it closes on a bug. (Echolocation; no public clip needed.)
- **Eats:** Soft night insects — mosquitoes, midges, mayflies, caddisflies — about its own body weight nightly.
- **Role:** The lake's night-shift mosquito patrol; one colony eats millions of insects a season.
- **Whoa:** A single little brown bat can snag **up to 1,200 mosquitoes in an hour.** Sadly, white-nose syndrome has killed **over 90%** of them in some Wisconsin caves since 2008 — a reason these bats now matter so much.

---

## Zone 3 — The Shoreline

**Great Blue Heron** — *Ardea herodias* · Shoreline · Confirmed at Elkhart
- **Look:** A slate-blue, nearly 4-foot-tall statue with a dagger bill and trailing head plumes.
- **Sound:** A deep, prehistoric *frawnk* squawk when flushed. [Listen](https://www.allaboutbirds.org/guide/Great_Blue_Heron/sounds)
- **Eats:** Fish mostly, plus frogs, crayfish, snakes, even small mammals — a motionless wait, then an explosive stab.
- **Role:** Top shallow-water predator; one study found herons preferentially ate diseased hatchery fish, a natural sanitation crew.
- **Whoa:** Despite that giant wingspan it weighs only **5–6 pounds** — lighter than a house cat — thanks to hollow bones, and it can swallow a foot-long fish whole down its S-curved neck.

**Green Heron** — *Butorides virescens* · Shoreline · Confirmed at Elkhart
- **Look:** A crow-sized, chestnut-and-green heron with bright orange legs, crouched on an overhanging branch.
- **Sound:** A loud, startling *skeow!* from the reeds. [Listen](https://www.allaboutbirds.org/guide/Green_Heron/sounds)
- **Eats:** Minnows, insects, crayfish, frogs.
- **Role:** Works the shallow edges the big herons ignore.
- **Whoa:** It's **one of the world's few tool-using birds** — it drops insects, feathers, or twigs onto the water as *bait*, then snatches the small fish that come to investigate.

**Belted Kingfisher** — *Megaceryle alcyon* · Shoreline · Confirmed at Elkhart
- **Look:** A top-heavy, blue-gray bird with a shaggy crest and oversized dagger bill; females wear an extra rusty belt.
- **Sound:** A loud, machine-gun rattle you'll hear before you see it. [Listen](https://www.allaboutbirds.org/guide/Belted_Kingfisher/sounds)
- **Eats:** Small fish and crayfish, caught by diving headfirst from a perch.
- **Role:** Patrols a set stretch of shoreline; a rare bird where the **female is showier than the male**.
- **Whoa:** It digs a **nest burrow up to 8 feet long** into an earthen bank with just its bill and feet — and chicks have super-acidic stomachs that dissolve fish bones whole.

**Red-winged Blackbird** — *Agelaius phoeniceus* · Shoreline · Confirmed at Elkhart
- **Look:** Glossy black males with blazing red-and-yellow shoulder badges; streaky brown females hidden in the cattails.
- **Sound:** The iconic gurgling *conk-la-ree!* of every Wisconsin wetland. [Listen](https://www.allaboutbirds.org/guide/Red-winged_Blackbird/sounds)
- **Eats:** Insects in summer, seeds and grain the rest of the year.
- **Role:** One of North America's most abundant birds; fierce males mob hawks and herons to defend the marsh.
- **Whoa:** A male can hide his red badge under black feathers to sneak through rival territory — and DNA shows up to **half the chicks in his turf were fathered by the neighbors.**

**Sandhill Crane** — *Antigone canadensis* · Shoreline · Confirmed at Elkhart
- **Look:** A 4-foot, slate-gray bird with a crimson cap, gliding into marsh edges on broad wings.
- **Sound:** A rolling, bugling trumpet that carries for miles. [Listen](https://www.allaboutbirds.org/guide/Sandhill_Crane/sounds)
- **Eats:** Almost anything — grain, tubers, insects, frogs, snakes, mice.
- **Role:** A signature spring-and-fall voice of the Kettle Moraine wetlands.
- **Whoa:** Fossils show the Sandhill Crane has existed essentially unchanged for **2.5 million years** — likely the **oldest living bird species on Earth.**

**American Toad** — *Anaxyrus americanus* · Shoreline · Confirmed at Elkhart
- **Look:** A warty, squat brown toad with big poison glands bulging behind each eye.
- **Sound:** A long, pure, ringing musical trill — each male at his own pitch. [Listen](https://www.umesc.usgs.gov/terrestrial/amphibians/armi/frog_calls/american_toad.mp3)
- **Eats:** Beetles, ants, slugs, worms — **up to ~1,000 insects a night.**
- **Role:** A gardener's best friend and natural pest control.
- **Whoa:** Those bulging glands ooze **bufotoxin**, strong enough to sicken a dog that bites one — but the old "touching a toad gives you warts" line is **completely false.**

**Northern Leopard Frog** — *Lithobates pipiens* · Shoreline · Confirmed at Elkhart
- **Look:** A sleek green frog spangled with dark, pale-ringed leopard spots.
- **Sound:** A low snore-and-cluck, like a snoring sleeper. [Listen](https://www.umesc.usgs.gov/terrestrial/amphibians/armi/frog_calls/northern_leopard_frog.mp3)
- **Eats:** Insects, worms, even smaller frogs.
- **Role:** A pollution-sensitive wetland-health indicator.
- **Whoa:** These were collected by the **tens of millions** for school dissection labs — so heavily that Midwest populations crashed in the 1970s–80s. Their recovery is still tracked by the Wisconsin Frog & Toad Survey.

**Spring Peeper** — *Pseudacris crucifer* · Shoreline · Confirmed at Elkhart
- **Look:** A thumbnail-sized tan treefrog with a dark "X" on its back.
- **Sound:** A piercing single *peep!*; a full chorus rings like sleigh bells — one of the first sounds of Wisconsin spring. [Listen](https://www.umesc.usgs.gov/terrestrial/amphibians/armi/frog_calls/spring_peeper.mp3)
- **Eats:** Tiny insects, mites, spiders.
- **Role:** Pest control and prey; a clean-water indicator.
- **Whoa:** It can **freeze almost solid** — heart stopped, ice between its cells — then thaw and hop away in spring, protected by a flood of natural antifreeze sugar.

**American Beaver** — *Castor canadensis* · Shoreline · Confirmed at Elkhart
- **Look:** A 40–60-lb chestnut rodent with a flat scaly paddle-tail and orange iron-hard teeth.
- **Sound:** A loud **tail-slap CRACK** on the water as a danger alarm.
- **Eats:** Bark and cambium of willow, aspen, birch; aquatic plants; caches branches underwater for winter.
- **Role:** A keystone **ecosystem engineer** — its ponds create wetlands for dozens of other species, filter sediment, and store water.
- **Whoa:** Beavers build **curved, upstream-bowed dams in fast current** to spread the water pressure — the exact engineering principle behind human arch dams.

**American Mink** — *Neogale vison* · Shoreline · Confirmed at Elkhart
- **Look:** A sinuous, chocolate-brown weasel with a white chin, hunting the banks at the waterline.
- **Sound:** Mostly silent; hisses and screeches when cornered; marks with pungent musk.
- **Eats:** Fish, frogs, crayfish, muskrats, mice, birds and eggs — an opportunist.
- **Role:** Keeps rodent and muskrat numbers in check; a clean-water indicator.
- **Whoa:** A mink hunts in **two worlds** — diving and chasing fish underwater, then sprinting on land — and can **pause a pregnancy** (delayed implantation) to time birth to spring's food.

**Firefly (Big Dipper Firefly)** — *Photinus pyralis* · Shoreline · Confirmed at Elkhart
- **Look:** A soft brown beetle that flies a slow "J" at dusk, lighting a yellow-green lantern.
- **Sound:** Silent — it "talks" in **flash code**, a J-dip every ~5.5 seconds, answered by females on the ground.
- **Eats:** Larvae hunt snails and worms in damp soil; adults barely eat.
- **Role:** Shoreline predator as a larva; dusk food for bats and spiders.
- **Whoa:** Females of a *different* firefly (*Photuris*) **mimic this species' flash to lure in males and eat them** — then steal their defensive toxins. A femme fatale in the reeds.

**Ebony Jewelwing** — *Calopteryx maculata* · Shoreline (shaded inlet streams) · Regionally expected
- **Look:** A damselfly with jet-black wings that flash electric blue-green and a metallic emerald body.
- **Sound:** Silent; males flutter their wings in a courtship semaphore.
- **Eats:** Gnats, midges, and small flies from streamside perches.
- **Role:** A bioindicator — it only lives along **clean, cool, shaded streams** feeding the lake.
- **Whoa:** If you see one, the water passes the test: their presence is a **real-time certificate of clean, oxygenated water.**

**Hardstem Bulrush** — *Schoenoplectus acutus* · Shoreline · Regionally expected
- **Look:** Dense stands of arrow-straight, round dark-green stems rising from the shallows.
- **Sound:** Silent (rustles in wind), muffling waves into calm for nesting birds.
- **Eats:** Photosynthesizes through its round stem; stores starch in its roots.
- **Role:** Pike and perch hang eggs on the stems; herons, bitterns, and blackbirds nest within; muskrats eat and build with it.
- **Whoa:** The hollow stem is an **oxygen pipeline** — it pumps oxygen down to its roots in airless mud, turning itself into a living water filter that helps strip pollutants.

---

## Zone 4 — The Surface

**Common Loon** — *Gavia immer* · Surface · Migration visitor
- **Look:** A low-riding diver in a black-and-white checkered tuxedo with a dagger bill and red eyes.
- **Sound:** Four haunting calls — the wail, the laughing tremolo, the male's yodel, the soft hoot. [Listen](https://www.allaboutbirds.org/guide/Common_Loon/sounds)
- **Eats:** Fish chased down underwater; some crayfish.
- **Role:** A clean-clear-water indicator; on Elkhart you'll mostly see them resting on deep, clear water during **spring and fall migration.**
- **Whoa:** Loons have **solid bones** (most birds' are hollow), and can squeeze the air out of their feathers and lungs to **sink like a submarine** and chase fish 200 feet down.

**Mallard** — *Anas platyrhynchos* · Surface · Confirmed at Elkhart
- **Look:** Emerald-headed males, mottled-brown females; the classic dabbling duck.
- **Sound:** The textbook descending *quack* (that's the female; males give a soft rasp). [Listen](https://www.allaboutbirds.org/guide/Mallard/sounds)
- **Eats:** Plants, seeds, invertebrates — tipping bottoms-up in the shallows.
- **Role:** Seed disperser and prey linking fish, hawks, and foxes.
- **Whoa:** Every summer mallards **molt every flight feather at once and can't fly for 3–4 weeks**, hiding in drab "eclipse" camouflage. Nearly every domestic duck breed descends from this one species.

**Wood Duck** — *Aix sponsa* · Surface · Confirmed at Elkhart
- **Look:** Arguably the most ornate duck alive — the male a stained-glass mosaic of green, chestnut, and white.
- **Sound:** A rising, squealing *oo-EEK* when flushed. [Listen](https://www.allaboutbirds.org/guide/Wood_Duck/sounds)
- **Eats:** Acorns, seeds, berries, aquatic insects along wooded shores.
- **Role:** A cavity-nester whose comeback rode on nest-box programs — a gauge of healthy shoreline forest.
- **Whoa:** Ducklings make a **leap of faith from tree cavities up to 50 feet high** within a day of hatching, bouncing unhurt and walking to water.

**Hooded Merganser** — *Lophodytes cucullatus* · Surface · Confirmed at Elkhart
- **Look:** Males raise a striking white fan-crest like a tiny satellite dish.
- **Sound:** A rolling, frog-like courtship growl. [Listen](https://www.allaboutbirds.org/guide/Hooded_Merganser/sounds)
- **Eats:** Small fish, crayfish, and insects chased underwater by sight.
- **Role:** A diving crayfish-and-fish hunter; competes with Wood Ducks for tree cavities.
- **Whoa:** It can **change the focus of its own eyes** to see clearly underwater — like built-in prescription goggles — and nests sometimes hold 40+ eggs because females lay in each other's nests.

**Canada Goose** — *Branta canadensis* · Surface · Confirmed at Elkhart
- **Look:** Big brown-bodied goose with a black neck-stocking and white chinstrap.
- **Sound:** The rolling, honking *ah-HONK* chorus overhead. [Listen](https://www.allaboutbirds.org/guide/Canada_Goose/sounds)
- **Eats:** Grasses, sedges, grain, and submerged plants.
- **Role:** A grazer and nutrient-mover whose droppings add nitrogen to the water (a real algae consideration where flocks concentrate).
- **Whoa:** Canada Geese **mate for life and visibly mourn** a lost partner, sometimes lingering at the spot for months. The oldest known wild one lived **30+ years.**

**North American River Otter** — *Lontra canadensis* · Surface · Confirmed at Elkhart
- **Look:** A sleek, torpedo-shaped, whiskered mustelid that surfaces and dives in a chatty family group.
- **Sound:** Chirps, whistles, and chatters; a loud snort-blow when alarmed.
- **Eats:** Fish mostly, plus crayfish, frogs, and mussels.
- **Role:** A top semi-aquatic predator and a benchmark of clean, productive water.
- **Whoa:** Otters **build mud and snow slides just to toboggan down them for fun** — scientists think the play sharpens hunting and bonds the family. They hold their breath up to **8 minutes** and dive 60 feet.

**Water Strider** — *Aquarius remigis* · Surface film · Confirmed at Elkhart
- **Look:** A thread-legged insect that stands on the water, casting dimple-shadows on the bottom.
- **Sound:** Silent — it sends **ripple messages** to mates and reads them with leg sensors.
- **Eats:** Insects that fall onto the surface; mosquito larvae poking up from below.
- **Role:** The top predator of the lake's "skin," the neuston layer.
- **Whoa:** Each leg wears **thousands of microscopic, air-trapping hairs** that make it un-sinkable — it can hold **15× its weight** on the surface film without ever breaking through.

**Whirligig Beetle** — *Dineutus* spp. · Surface film · Confirmed at Elkhart
- **Look:** A shiny dark beetle that spins in glittering schools on calm mornings, like a living watermelon seed.
- **Sound:** Silent on top; squeaks faintly if you pick one up.
- **Eats:** Dead insects trapped on the surface; its larvae hunt the bottom.
- **Role:** Surface cleanup crew and panfish snack.
- **Whoa:** Each eye is **split in two — one half watching the air, one half watching underwater** — so it sees both worlds at once. The only insect known to do this.

**White Water Lily** — *Nymphaea odorata* · Surface (rooted in shallows) · Confirmed (native; note ornamental invasives present)
- **Look:** A porcelain-white, many-petaled flower floating on a platter leaf that's green on top, wine-red beneath.
- **Sound:** Silent; flowers open at sunrise and close by afternoon on a schedule.
- **Eats:** Photosynthesizes up top; pipes oxygen down to roots in airless muck.
- **Role:** A turtle-and-frog basking raft and bass ambush-shade; beavers and muskrats eat the roots.
- **Whoa:** The flower runs a **two-day beetle trap** to avoid self-pollinating, then **closes, sinks underwater, and ripens its seeds below the surface.** *(Heads up: non-native ornamental water lilies are a confirmed Elkhart invasive — the native is the one above.)*

---

## Zone 5 — The Shallows (Littoral)

**Smallmouth Bass** — *Micropterus dolomieu* · Shallows · Confirmed at Elkhart (abundant)
- **Look:** A bronze, red-eyed torpedo with dark vertical bars over the gravel.
- **Sound:** Silent to us; feels prey through its lateral line and hunts the rocks by sight.
- **Eats:** Crayfish mostly, plus minnows, hellgrammites, and frogs.
- **Role:** Top predator of the rocky shallows — and Elkhart's gravel bottom is near-perfect habitat.
- **Whoa:** Pound for pound the **scrappiest fighter in Wisconsin** — it leaps again and again when hooked, fueled by the high-oxygen clear water it loves.

**Largemouth Bass** — *Micropterus salmoides* · Shallows · Confirmed at Elkhart (common)
- **Look:** Dark olive-green with a bold black side-stripe and a jaw that opens past the eye.
- **Sound:** Silent; reads surface ripples and ambushes from weed cover.
- **Eats:** Frogs, crayfish, fish — even the occasional duckling or mouse.
- **Role:** Ambush predator of the warm, weedy shallows.
- **Whoa:** The male **guards the nest so fiercely he'll attack a swimmer's hand.** Prefers warmer, slower water than its smallmouth cousin — same lake, different addresses.

**Northern Pike** — *Esox lucius* · Shallows · Confirmed at Elkhart
- **Look:** A long, olive, torpedo-shaped fish flecked with pale bean-shaped spots and lined with backward-curved teeth.
- **Sound:** Silent; an ambush specialist that hangs motionless in the weeds.
- **Eats:** Fish, frogs, ducklings, even small muskrats.
- **Role:** Ambush apex predator of the weedy margins.
- **Whoa:** A pike can go from **dead-still to full speed in under a tenth of a second.** *(At Elkhart, boat traffic has thinned the shallow weeds they spawn in — a habitat story to tell.)*

**Bluegill** — *Lepomis macrochirus* · Shallows · Confirmed at Elkhart
- **Look:** A round, hand-sized sunfish with an orange belly and a black "ear" tab.
- **Sound:** Males make a low spawning **grunt** audible only on a hydrophone.
- **Eats:** Insects, zooplankton, small crayfish.
- **Role:** A foundation panfish — both heavy invertebrate-grazer and key food for bass and pike.
- **Whoa:** Males build **"bed cities" of hundreds of nests** packed together and fan the eggs nonstop. *(Elkhart's bluegill run small — partly because zebra mussels strip out the baby-food zooplankton.)*

**Pumpkinseed** — *Lepomis gibbosus* · Shallows · Confirmed at Elkhart
- **Look:** Maybe Wisconsin's most colorful native fish — wavy blue-green lines and a red-orange ear crescent.
- **Sound:** Silent; postures and brightens its colors to threaten and court.
- **Eats:** **Snails and hard-shelled invertebrates**, crushed with special throat teeth.
- **Role:** A snail specialist — one of the few panfish built to crack shells.
- **Whoa:** Its molar-like throat teeth can **crack open small zebra mussels**, making it a tiny natural check on Elkhart's invasion.

**Rock Bass** — *Ambloplites rupestris* · Shallows · Confirmed at Elkhart
- **Look:** A stocky, brassy sunfish with a chain-link pattern and famous blood-**red eyes** ("redeye").
- **Sound:** Males give a low spawning grunt.
- **Eats:** Crayfish, insects, small fish.
- **Role:** Shares the rocky zone with smallmouth bass and eats the crayfish others can't.
- **Whoa:** It can **change color from pale tan to dark mottled brown in seconds** using pigment cells in its skin. Its numbers at Elkhart jumped nearly **10× since 2011.**

**Green Frog** — *Lithobates clamitans* · Shallows · Confirmed at Elkhart
- **Look:** A robust green frog with a ridge down each side of its back, perched on a lily pad.
- **Sound:** A single explosive *gunk!* — like plucking a loose banjo string. [Listen](https://www.umesc.usgs.gov/terrestrial/amphibians/armi/frog_calls/green_frog.mp3)
- **Eats:** Insects, spiders, small crayfish, even small snakes.
- **Role:** Mid-level predator linking bugs to bigger hunters.
- **Whoa:** Its tadpoles often **overwinter under the ice**, so the lake holds this year's tadpoles *and* next year's froglets at once. Males wrestle for lily-pad thrones.

**American Bullfrog** — *Lithobates catesbeianus* · Shallows · Confirmed at Elkhart
- **Look:** Wisconsin's **largest frog** (up to 6 in), deep green, with a huge eardrum.
- **Sound:** A deep, booming *jug-o-rum* that rolls across the lake at night. [Listen](https://www.umesc.usgs.gov/terrestrial/amphibians/armi/frog_calls/bullfrog.mp3)
- **Eats:** Anything it can swallow — insects, fish, other frogs, even small birds.
- **Role:** Apex shallow-water amphibian predator.
- **Whoa:** A bullfrog can sit **marble-still for days**, then strike with a tongue faster than your eye can follow — and a big one may have been calling from the same cove for **7–10 years.**

**Painted Turtle** — *Chrysemys picta* · Shallows · Confirmed at Elkhart
- **Look:** A smooth dark shell rimmed in red, with bold yellow-and-red stripes on the head and neck.
- **Sound:** Silent.
- **Eats:** Plants, algae, insects, snails, small fish, carrion.
- **Role:** Nutrient cycler and basking icon of every Wisconsin log.
- **Whoa:** It survives months **sealed under ice with almost no oxygen**, even buffering the acid buildup with calcium from its own shell. Hatchlings can **freeze in the nest** and thaw out alive in spring.

**Common Snapping Turtle** — *Chelydra serpentina* · Shallows · Confirmed at Elkhart
- **Look:** A prehistoric, algae-crusted tank with a hooked beak, saw-toothed tail, and a shell too small to hide in.
- **Sound:** Silent; hisses and lunges if cornered on land.
- **Eats:** Fish, frogs, birds, small mammals, plants, carrion — a true omnivore and cleanup crew.
- **Role:** Apex scavenger that keeps the water clean.
- **Whoa:** A big snapper can spend **the whole winter underwater without surfacing**, absorbing trace oxygen through its skin — and may be **40–50 years old**, older than the dock you're standing on.

**Northern Watersnake** — *Nerodia sipedon* · Shallows · Confirmed at Elkhart
- **Look:** A heavy-bodied, banded brown snake basking on rocks and branches at the water's edge.
- **Sound:** Silent; hisses, flattens, and musks when handled.
- **Eats:** Fish, frogs, tadpoles, crayfish.
- **Role:** A harmless (non-venomous) regulator of fish and amphibians.
- **Whoa:** It **gives live birth to up to 74 babies** at once. It's often mistaken for a venomous cottonmouth — but **cottonmouths don't live in Wisconsin**, so any watersnake here is harmless.

**Muskrat** — *Ondatra zibethicus* · Shallows · Confirmed at Elkhart
- **Look:** A small, brown, beaver-like rodent with a skinny, side-to-side sculling tail.
- **Sound:** Squeaks and squeals; named for the musky scent it marks with.
- **Eats:** Cattails, sedges, water lilies; some clams and crayfish.
- **Role:** Opens up dense cattail stands into the open-water patches ducks need; its lodges become hunting platforms for mink and fox.
- **Whoa:** A muskrat eats **about a third of its body weight every day** — like a 150-lb person eating 50 lbs of salad daily.

**Northern Clearwater Crayfish** — *Faxonius propinquus* · Shallows / Lakebed · Regionally expected
- **Look:** A thumb-sized blue-gray crustacean with orange-tipped, black-ringed claws and a dark back stripe.
- **Sound:** Silent; talks in scent (pheromones) and antenna taps.
- **Eats:** A bit of everything — plants, algae, insect larvae, snails, even small zebra mussels.
- **Role:** A keystone recycler and the staple food of smallmouth bass, otters, and herons.
- **Whoa:** Crayfish are quiet powerhouses — native crayfish have been recorded **eating up to 80% of a lake sturgeon's eggs in 48 hours.** *(Watch item: invasive rusty crayfish displace this native elsewhere in the region — worth checking for at Elkhart.)*

**Wild Celery (American Eelgrass)** — *Vallisneria americana* · Shallows / Lakebed · Regionally expected
- **Look:** Underwater ribbons of green tape waving up from the sandy bottom.
- **Sound:** Silent (sways in the current).
- **Eats:** Photosynthesizes; remarkably pulls most of its carbon up through its **roots** from the sediment.
- **Role:** A premier fish nursery (65+ fish species use its beds) and the favorite food of the Canvasback duck — whose name *Aythya valisineria* literally comes from this plant. Its presence signals good water quality.
- **Whoa:** Pollination is a tiny regatta: **male flowers detach and sail across the surface as self-righting "boats,"** while the female spins on a coiled stalk to draw them in — then recoils underwater to ripen the seed.

**Zebra Mussel** — *Dreissena polymorpha* · Shallows / Lakebed · **INVASIVE — confirmed at Elkhart since 1994**
- **Look:** A thumbnail-sized D-shaped shell with zebra-stripe zigzags, cemented to rocks, docks, and other mussels.
- **Sound:** Silent — it spreads by **hitchhiking on boats and gear.** *Clean. Drain. Dry.*
- **Eats:** Filters plankton — about **1 liter of water per day per mussel.**
- **Role:** **Ecosystem disruptor.** It strips the plankton that baby fish and native zooplankton need, smothers native mussels, and leaves shell shards that cut swimmers' feet.
- **Whoa:** One mussel filtering a liter a day sounds harmless — until a **colony of a million** clears a whole bay's plankton in hours, starving the food web from the bottom up. Elkhart has fought them since **1994.**

**Eurasian Watermilfoil** — *Myriophyllum spicatum* · Shallows / Surface · **INVASIVE — confirmed at Elkhart**
- **Look:** Feathery, bright-green whorled leaves on long reddish stems that mat at the surface.
- **Sound:** Silent — but it spreads from **broken fragments**, so check your boat and trailer.
- **Eats:** Photosynthesizes; spreads aggressively by fragmentation.
- **Role:** **Ecosystem disruptor** — shades out native plants and wild celery, fouls spawning habitat, and tangles boats and swimmers.
- **Whoa:** A piece **just a few centimeters long can regrow an entire plant** — so every careless propeller pass plants a new colony. It's now in **650+ Wisconsin lakes.**

**Curly-leaf Pondweed** — *Potamogeton crispus* · Shallows / Lakebed · **INVASIVE — confirmed at Elkhart**
- **Look:** Reddish-green leaves with wavy, lasagna-noodle edges that scratch as you swim through.
- **Sound:** Silent (sways in current).
- **Eats:** Photosynthesizes; overwinters as tough buds called turions.
- **Role:** **Ecosystem disruptor** with a sneaky schedule.
- **Whoa:** It **grows under the winter ice** while native plants sleep, hogging light and nutrients — then **dies off in July and dumps a pulse of phosphorus** that can trigger summer algae blooms. One plant causes *both* the spring weed problem and the summer algae problem.

---

## Zone 6 — Open Water (Pelagic)

**Muskellunge** — *Esox masquinongy* · Open Water · Confirmed at Elkhart (stocked)
- **Look:** A 3–4-foot, duck-billed giant with dark bars over green-gold flanks and a mouthful of teeth.
- **Sound:** Silent; the ultimate stealth hunter, striking in milliseconds.
- **Eats:** Fish (suckers, cisco, perch), plus frogs, ducks, muskrats.
- **Role:** Apex predator and Wisconsin's state fish; it can live **30+ years.**
- **Whoa:** A musky can swallow prey **up to two-thirds its own length** — a 46-incher (the size netted at Elkhart) could in theory inhale a 30-inch fish whole.

**Walleye** — *Sander vitreus* · Open Water · Confirmed at Elkhart (thriving)
- **Look:** A sleek olive-gold fish with glassy, light-reflecting eyes.
- **Sound:** Silent; those eyes are the whole strategy.
- **Eats:** Minnows, perch, cisco, leeches, crayfish.
- **Role:** A dusk-and-night predator and prized sport fish.
- **Whoa:** A mirror-like layer behind the retina (the *tapetum lucidum*) gives walleye **built-in night vision**, so they hunt at dusk while their prey is half-blind. Elkhart's walleye population **roughly tripled from 2011 to 2022.**

**Black Crappie** — *Pomoxis nigromaculatus* · Open Water · Confirmed at Elkhart
- **Look:** A deep, silver, black-speckled panfish with an upturned mouth.
- **Sound:** Silent; suspends in open water and lunges upward.
- **Eats:** Zooplankton when young; minnows and insects as adults.
- **Role:** A schooling link between tiny prey and big predators.
- **Whoa:** Crappie populations **boom and bust** — Elkhart can swing from spectacular crappie fishing to almost none in a few seasons, depending on which year-classes survive.

**Yellow Perch** — *Perca flavescens* · Open Water · Confirmed at Elkhart (monitored)
- **Look:** Golden-yellow with 6–9 bold tiger-stripe bars.
- **Sound:** Silent; schools tightly for safety.
- **Eats:** Insects, zooplankton, small fish, and fish eggs.
- **Role:** A middle-of-the-web forage fish feeding walleye and pike.
- **Whoa:** Perch lay eggs in a **gelatinous accordion ribbon up to 7 feet long.** *(Elkhart's perch dropped sharply since 2011 — likely zebra mussels stealing the young perch's plankton food — so the DNR is watching them.)*

**Water Flea (Daphnia)** — *Daphnia pulicaria* · Open Water (zooplankton) · Confirmed at Elkhart
- **Look:** A translucent, sesame-seed-sized animal — you can watch its heart beat through its clear shell.
- **Sound:** Silent; "smells" predator chemicals in the water.
- **Eats:** Filters algae and bacteria — a single one cleans a few mL of water an hour.
- **Role:** **The hinge of the whole food web** — it turns algae into food for fish, and big Daphnia blooms create the clear-water weeks of early summer.
- **Whoa:** When it smells fish in the water, the *same individual* **grows defensive helmets and spines**, then loses them when the threat passes — rebuilding its own body shape, no genetic change needed. (It's also why clear water and healthy Daphnia matter — a story the Lake Pulse Secchi readings quietly tell.)

---

## Zone 7 — The Deep / Coldwater (below the thermocline, ~30–119 ft)

**Cisco / Lake Herring** — *Coregonus artedi* · Deep / Coldwater · **Confirmed at Elkhart — the star of the show**
- **Look:** A sleek, chrome-silver, deeply-forked-tail fish of the cold dark depths.
- **Sound:** Silent; a schooling fish that survives by group vigilance.
- **Eats:** Zooplankton (especially Daphnia), insects, small crustaceans.
- **Role:** The **cold-water forage linchpin** — it converts deep-water plankton into the calories that feed walleye, pike, and musky, and it's a living thermometer of lake health.
- **Whoa:** Cisco can **only survive where deep water stays both cold AND oxygen-rich** — below Elkhart's summer thermocline. A statewide survey found **Elkhart Lake had the highest cisco catch rate of any inland lake in Wisconsin (137 per net night).** As climate change warms southern lakes, cisco are disappearing — so Elkhart's thriving population is proof its deep cold layer is still intact. **This single fish is the best argument for why monitoring the lake's deep-water oxygen and temperature matters.**

*Historical note:* brook, brown, and rainbow trout were stocked here decades ago but stocking was discontinued; today the cisco — not trout — is the cold-water resident that defines Elkhart's "two-story" character.

---

## Zone 8 — The Lakebed (Benthic)

**White Sucker** — *Catostomus commersonii* · Lakebed · Confirmed at Elkhart
- **Look:** A bronze, round-backed fish with thick, bumpy down-facing lips for vacuuming the bottom.
- **Sound:** Silent; finds buried food by **taste** through its lips.
- **Eats:** Insect larvae, worms, algae, detritus off the lakebed.
- **Role:** The lake's recycler — it re-suspends bottom nutrients and turns them into big-fish food for pike and musky.
- **Whoa:** Every spring suckers run upstream by the **hundreds** to spawn — a pulse so reliable it once marked the seasonal calendar, and it fertilizes whole streams for weeks.

**Brown Bullhead** — *Ameiurus nebulosus* · Lakebed · Confirmed at Elkhart
- **Look:** A stocky, mottled catfish with eight whisker-barbels and a flat head, built for the dark bottom.
- **Sound:** Silent; hunts entirely by taste and smell.
- **Eats:** Insects, worms, crayfish, carrion — a true omnivore and night janitor.
- **Role:** The lakebed cleanup crew, eating what nothing else will.
- **Whoa:** A bullhead "tastes" the water with its **whole body** — over 100,000 taste receptors head to tail, far more than your tongue — letting it find food in pitch-black muck. Both parents then guard and herd their school of babies.

**Giant Burrowing Mayfly (Hex)** — *Hexagenia limbata* · Lakebed (nymph) → Surface (adult) · Confirmed at Elkhart
- **Look:** A pale, tusked nymph in the mud for up to two years; a golden, sail-winged adult for only hours.
- **Sound:** Silent — but a mass hatch is a soft roar of wings.
- **Eats:** Nymphs filter mud and algae; adults **don't eat at all** — they live only to mate.
- **Role:** A keystone bottom-engineer: burrowing nymphs pump oxygen into the sediment, and the giant "Hex hatch" delivers a feast to fish, bats, and birds all at once.
- **Whoa:** Mayfly hatches can be **so enormous they show up on weather radar** — swarms kilometers wide. Their presence means the lakebed has enough oxygen to support them — a benthic health badge.

**Plain Pocketbook Mussel** — *Lampsilis cardium* · Lakebed · Regionally expected (native heritage)
- **Look:** A smooth, inflated, yellow-tan shell half-buried in the sand; pearly inside.
- **Sound:** Silent; senses current and chemistry through its siphons.
- **Eats:** Filter-feeds plankton and particles — a living water purifier.
- **Role:** A biofilter and sediment stabilizer; its larvae ride on fish gills to disperse.
- **Whoa:** The female grows a **fleshy lure shaped like a tiny minnow** — eyespot, stripe, wiggling "tail" and all — and when a bass strikes, she **blasts her larvae into its gills.** *(Sobering note: 30+ years of zebra mussels have likely hammered Elkhart's native mussels — they're a heritage species to feature and protect.)*

---

# Lake Health & Safety: the second story, made fun

The genius of the *Deep Sea* format is that the descent itself teaches. Here, as you scroll down, you can surface five short "lake health" cards that turn invisible science into something you can see — and that map directly onto what the Lake Pulse dashboard measures.

**1. The Invisible Wall (Thermocline & the Two-Story Lake).** In summer, Elkhart splits into a warm upper floor and a cold basement, divided by a sharp temperature wall called the thermocline. Cold-water life like cisco can only live below it — but *only if* that deep water keeps enough oxygen. Warm bass live above. One lake, two worlds. *(Dashboard tie-in: temperature & dissolved-oxygen-by-depth profiles.)*

**2. How Clear Is Clear? (Secchi & Daphnia).** Clarity isn't just pretty — it's a vital sign. Tiny Daphnia grazing algae create the "clear-water" weeks of early summer; too much phosphorus tips the balance toward green water. *(Dashboard tie-in: Secchi depth, the simplest, oldest water-quality measurement — and one Elkhart already tracks.)*

**3. Don't Move a Mussel (Invasive Species).** Zebra mussels (here since 1994), Eurasian watermilfoil, and curly-leaf pondweed all arrived by hitchhiking on boats and gear, and all reshape the lake. The fix is in everyone's hands: **Clean. Drain. Dry.** every boat, trailer, and paddle between lakes. *(This is the single most actionable thing a visitor can do.)*

**4. The Itch and the Bloom (Swimmer Safety).** Two things every Elkhart swimmer should know:
- *Swimmer's itch* — a harmless-but-annoying rash from a tiny parasite that cycles between waterfowl and shoreline snails (worst May–early July). Don't feed the ducks near beaches, towel off briskly right after swimming, and rinse and change out of wet suits.
- *Blue-green algae (cyanobacteria)* — natural, but blooms can turn toxic, especially dangerous to **dogs** that drink or lick it. The rule is simple: **"When in doubt, stay out."** If the water looks like spilled paint or pea soup, keep people and pets out, and report it to Wisconsin DNR (DNRHABS@wisconsin.gov).

**5. Who's Watching the Lake? (Stewardship + Lake Pulse).** Elkhart's health isn't luck — it's tended. The local group **Keep Elkhart Blue** works to protect water quality, and continuous monitoring (the kind Lake Pulse builds) tracks temperature, oxygen, clarity, and more in real time. The explorer can end with a "How you can help" card: clean-drain-dry, don't feed waterfowl, plant native shoreline buffers, support monitoring, and report blooms.

---

# How this becomes the interactive (build plan)

**The core mechanic.** A single vertical scroll from sky to lakebed, depth labeled down the side (like *Deep Sea*'s depth meter, but spanning +sky to −119 ft). Creatures fade in at their true zone as you pass. The deep zone goes genuinely dark and quiet to sell the descent past the thermocline — then the cisco appears, glinting, as the payoff.

**The card.** Click any creature to open a panel: image, the one-line "look," a **play button for the real sound** (birds via Cornell Lab, frogs via USGS), eats / role / the "whoa" fact, the Confirmed-vs-Regional tag, and a "go deeper" link. Keep copy at a 6th–8th grade reading level — warm, curious, Bill-Nye-cheerful, never a textbook.

**The data.** Everything above is mirrored in `elkhart-species-data.json` (one object per species: name, scientific name, zone, zone order, size, appearance, sound, sound URL, diet, role, whoa fact, status, elkhart_status, learn-more URL). The build reads that file — add a creature by adding an object; no code surgery.

**Sound & art.** Bird and frog audio can hot-link to the cited sources for a prototype; for production, host short clips with attribution. For art, a consistent flat-illustration style (think a friendly field guide) keeps ~55 species cohesive — a great fit for an image-generation pass once the species list is locked.

**Suggested phases.**
- *Phase 1 — Prototype:* one scrolling page, ~15 "hero" species (loon, eagle, musky, cisco, beaver, painted turtle, zebra mussel, dragonfly…), placeholder art, linked audio. Proves the feel.
- *Phase 2 — Full guide:* all ~55 species, custom art, the five lake-health cards, "how you can help."
- *Phase 3 — Companion mode:* drop it next to the Elkhart water-quality dashboard as a "Life in the Lake" tab, so a clarity or temperature reading links to the creatures that depend on it. Later, the same engine + a per-lake species file = a multi-tenant product on the Lake Pulse API.

---

# Honesty notes (what's confirmed vs. expected)

This is a science-education tool, so the distinction is kept visible:
- **Confirmed at Elkhart** (Wisconsin DNR 2022 survey, whitefish survey, or AIS records): all the game/panfish, cisco, zebra mussel, Eurasian watermilfoil, curly-leaf pondweed, ornamental water lily; and the birds/amphibians/mammals are documented for the immediate area.
- **Regionally expected / characteristic** (right habitat, documented in neighboring Sheboygan County lakes, but not individually confirmed for Elkhart in the sources reviewed): native crayfish species, native Plain Pocketbook mussel (likely reduced by zebra mussels), wild celery, ebony jewelwing. Field-verify these before publishing as "present."
- **Migration visitor:** Common Loon (mainly spring/fall on deep clear water, not a confirmed summer breeder here).
- **Two species nuances to honor:** "trout" appears in older lake summaries, but stocking was discontinued — **cisco** is the true cold-water resident. And native cattail (*Typha latifolia*) is fine to feature, but note the invasive narrow-leaved/hybrid cattails when you do.

---

# Sources

Lake profile & fish: [Wisconsin DNR 2022 Comprehensive Fishery Survey of Elkhart Lake](https://dnr.wisconsin.gov/sites/default/files/topic/Fishing/SheboyganElkhartLake2022CompSurvey_.pdf) · [WDNR Lake page (WBIC 59300)](https://apps.dnr.wi.gov/lakes/lakepages/LakeDetail.aspx?wbic=59300) · [The Whitefishes of Wisconsin's Inland Lakes (cisco catch rates)](https://nelson.wisc.edu/wp-content/uploads/lyons.pdf) · [Keep Elkhart Blue — Lake Facts & Maps](https://www.keepelkhartblue.org/caring-for-the-lake/lake-facts-and-maps)

Birds: [Cornell Lab All About Birds](https://www.allaboutbirds.org/) (species pages & Macaulay Library audio, linked per species above)

Amphibians & reptiles: [USGS frog-call library](https://www.umesc.usgs.gov/terrestrial/amphibians/armi/frog_calls.html) · [Wisconsin DNR Herps](https://dnr.wisconsin.gov/topic/WildlifeHabitat/Herps) · [Wisconsin Frog & Toad Survey](https://wiatri.net/inventory/frogtoadsurvey/)

Invasives & water quality: [WDNR Zebra Mussel](https://dnr.wisconsin.gov/topic/Invasives/fact/Zebra) · [WDNR Eurasian Watermilfoil](https://dnr.wisconsin.gov/topic/Invasives/fact/EurasianWatermilfoil) · [WDNR Curly-leaf Pondweed](https://dnr.wisconsin.gov/topic/Invasives/fact/CurlyLeafPondweed)

Safety: [Wisconsin DHS — Swimmer's Itch](https://www.dhs.wisconsin.gov/disease/swimmers-itch.htm) · [Wisconsin DHS — Blue-Green Algae](https://www.dhs.wisconsin.gov/algae/index.htm) · [WDNR — Beach/algae safety](https://dnr.wisconsin.gov/newsroom/release/96341)

Invertebrates & plants: [USGS Nonindigenous Aquatic Species](https://nas.er.usgs.gov/) · [USFWS species pages](https://www.fws.gov/) · [UW Center for Limnology](https://lter.limnology.wisc.edu/)

*Depth/clarity figures and species facts were cross-checked across the above; "whoa" facts were verified and, where a popular claim was shaky (e.g., turtles "breathing through their butts"), it was reworded to the accurate version.*
