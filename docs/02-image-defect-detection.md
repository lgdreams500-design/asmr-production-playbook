# 02 — Image Generation & Pre-Flow Visual Defect-Detection Gate

**Golden Rule:** Fixing a geometry or continuity flaw in a still image takes 15 seconds and zero video credits. Fixing it *after* animating in Flow wastes credits, time, and re-uploads. **Inspect every generated start/end frame at full resolution before uploading to Flow.**

---

## 1. The 8 Image Defects That Cause Rework (And How to Catch Them)

### Defect 1: Utensil-Through-Solid-Wall Clipping (Hollow Shells, Domes, Glasses)
- **What goes wrong:** On a hollow blown-sugar sphere or glass dome with an open front-left window (`7:30–11:30`) and a solid right wall (`1:00–5:00`), entering with a right-hand spoon or tweezers from `2:00–3:00` causes the AI to draw the metal handle **piercing straight through the solid right glass wall**.
- **How to detect:** Zoom in on the exact intersection between the utensil shaft/prongs and every curved glass edge. Look for translucent colored glass overlapping *in front of* or *around* the handle.
- **How to prevent:** Route the single gloved hand and utensil straight through the **wide-open front cutout gap** (`7:30–8:00` or `8:30–9:30`) in **100% open air**, leaving visible open space between the handle and every glass rim edge.

### Defect 2: Inside vs. Outside Depth / Occlusion Errors
- **What goes wrong:** A spoon enters too low (`6:30–7:00`) and drops a sorbet quenelle *in front of* the bottom rim of a crystal dome—so the item sits **outside** the crystal on the outer crumble instead of **inside** the cavity.
- **How to detect:** Trace the **foreground lower rim** of the container/shell. For an item to be genuinely *inside*, the curved foreground bottom lip MUST visibly pass **in front of / underneath** the item's lower edge.
- **How to prevent:** Enter at **mid-window height (`8:30–9:30`)** above the foreground bottom lip and below the upper dome arch, and explicitly specify: *"the curved lower red sugar-glass rim is clearly visible in front of and below the sorbet quenelle."*

### Defect 3: "Half-Decorated Plate" & Base-Footprint Jumps
- **What goes wrong:** Clip 4 drops a compact center mound of crumbs into a bare bowl, then Clip 5's start frame suddenly shows green pistachio moss, coral tuiles, and 3 mango drops already sitting on the plate while squeezing mango drops—OR places mango drops next to a tiny center mound instead of around the final spread-out crumble perimeter.
- **How to detect:** Place the **exact last frame of the previous video clip** side-by-side with the **new start frame** before uploading. Every ingredient present in the new start frame must either already exist at the end of the previous clip or be the exact single item being added right now.
- **How to prevent:**
  1. Extract the exact final frame (`ffmpeg -ss <end_t> -frames:v 1`) of the previous clip and feed it as the direct 1:1 visual reference.
  2. When spreading a base (e.g., hazelnut crumble), match the **exact final-assembly crumble footprint** first, with **zero** other garnishes, so outer-perimeter drops land in their true final coordinates.

### Defect 4: Re-Cracking an Already-Open Area (Crystal/Crust Continuity)
- **What goes wrong:** Clips 2–4 show a crystal sphere with an open front window; Clip 5's start frame regrows spiderweb-cracked glass across that exact open window so the spoon "cracks" the part that was already open.
- **How to detect:** Compare the intact vs. open zones of the previous clip (`frame4`) against the climax start frame (`frame5a`).
- **How to prevent:** Keep the exact same open window from the previous frame, leave the **solid upper dome roof 100% smooth and uncracked** (never pre-draw spiderweb cracks!), and position the spoon just touching the **solid uncracked upper apex** from outside/above.

### Defect 5: Missing Real Heat Source Under Hot Pans
- **What goes wrong:** Oil, butter, or sugar syrup appears bubbling inside a skillet or copper pot resting on bare marble or slate.
- **How to detect:** Check directly beneath the base of every hot pot/skillet.
- **How to prevent:** Always mandate a **real lit blue-flame commercial gas stove burner grate** (or glowing stone-deck bakery oven for baking).

### Defect 6: Uncut Whole Ingredients Next to Pre-Cut Slices
- **What goes wrong:** A cutting board shows 5 shaved slices of potato or onion sitting next to a completely round, uncut whole potato/onion.
- **How to detect:** Inspect the remaining piece being cut on any chopping board.
- **How to prevent:** Explicitly specify that the remaining ingredient is **half-sliced with a flat cut face** parallel to the knife blade.

### Defect 7: Sterile Countertops, Floating Utensils & Duplicate Items
- **What goes wrong:** Empty plain marble looks artificial/AI-generated; spoons/knives hover without a hand; a second knife or duplicate white sorbet lump appears inside the bowl.
- **How to detect:** Scan all 4 corners of the background, verify every utensil is gripped by a gloved/chef hand, and count every hero garnish inside the plate.
- **How to prevent:** Always include warm, softly out-of-focus kitchen bokeh props (candlelight, Edison bulb, copper pot, crumble jar, herb sprigs, linen towel) and explicitly forbid duplicate garnishes and floating handles.

### Defect 8: The "90%-Already-Done Start Frame" Transformation Jump
- **What goes wrong:** Clip 1 shows liquid ruby sugar boiling in a copper pot, and Clip 2's Start Frame immediately shows the blown-sugar glass balloon **already at 90%–100% full size** on the blowpipe—skipping the actual inflation from a small molten sugar gather into a sphere! (Image models default to drawing the dramatic "finished" state of an action unless forced to draw the `10%` starting state.)
- **How to detect:** Compare `End[Clip N]` side-by-side with `Start[Clip N+1]`, AND compare `Start[Clip N+1]` with `End[Clip N+1]`. If the object barely changes size/state across Clip `N+1` because it started already 90% complete, the transition from Clip `N` will feel abrupt and fake.
- **How to prevent:** For ANY growth, inflation, spreading, or assembly transformation, ALWAYS generate a **Flow `Start Frame` (`5%–15%` initial state) + `End Frame` (`100%` completed state)** pair—for example:
  - `Start Frame`: Small, thick, glowing molten ruby sugar blob/gather freshly mounted on the brass blowpipe tip (`15%` size).
  - `End Frame`: Fully inflated, paper-thin translucent ruby sugar-glass sphere (`100%` size).
- **Chain Every Storyboard Pair (`End[N] == Start[N+1]`):** Generate storyboard frames strictly as a causal chain where the **End state of Beat `N`** (or the exact extracted last frame of Clip `N`) is the direct visual foundation for **Start of Beat `N+1`**—eliminating unshown teleporting items (like a second quenelle appearing unplaced) and background left/right prop flips.

### Defect 9: Missing "Shared Visual Anchor" Bridge Between Process Stages (`End[N] ∩ Start[N+1] = ∅`)
- **What goes wrong:** Even after fixing the blown-sugar sphere to start at `15%` size on the blowpipe (`Start[2]`), cutting directly from **bubbling liquid syrup inside a copper pot on a stove** (`End[1]`) to **a formed molten teardrop lump already mounted on a brass blowpipe over a wooden table** (`Start[2]`) still skips *how* the boiling liquid became a thick molten lump on the pipe! There is **nothing in common** in the active foreground between the two frames.
- **The Simple Detection Trick ("What Is Common in Both Transitioned Frames?"):**
  Look at `End[Beat N]` and `Start[Beat N+1]` side-by-side and ask:
  1. **Do these two frames share at least one common active foreground object/vessel/tool in the same physical state?** (e.g., *Was a thickened molten ruby sugar lump actually shown inside the copper vessel?*)
  2. **Was the physical transfer/mounting action shown?** (e.g., *Was that molten ruby sugar lump shown being **picked up and attached/mounted onto the brass blowpipe device**, rather than magically appearing already attached to the device in the next cut?*)
  3. **Did the substance change phase (watery boiling liquid → dense pliable molten taffy/lump → thin solid glass) off-camera during the cut?**
     - *Critical Culinary Example:* You cannot dip a blowpipe into frothy watery boiling syrup and magically pull out a dense solid teardrop! You must **visibly show the phase change on camera**: pouring the frothy boiling liquid out of the copper pot onto a cooling slab/mat where it pools and thickens into a viscous glossy mass, then folding/gathering that dense pliable molten ruby taffy lump and pressing/mounting it onto the brass blowpipe nozzle!
- **How to prevent:** Whenever an ingredient changes phase OR moves from a cooking vessel to a specialized tool, include a **`~1.0s` Bridge Shot that contains BOTH objects in the same frame** (e.g., dipping the brass blowpipe tip into the thickened glossy molten ruby sugar mass inside the copper vessel and lifting/twirling a glowing viscous gather bud out of it):
  - `Beat 1` (*Boiling & thickening in copper pot*) ↔ `Beat 1B` (*Brass blowpipe lifting thick molten ruby lump from the **same copper pot***) → shares `{copper pot + molten sugar}`!
  - `Beat 1B` (*Thick molten ruby lump on **brass blowpipe***) ↔ `Beat 2` (*Inflating that **exact molten ruby lump on the brass blowpipe** from `15% → 100%`*) → shares `{brass blowpipe + molten ruby lump}`!

### Defect 10: Cloned Food After a Scoop/Bite ("Conservation of Matter" Error)
- **What goes wrong:** On a finale End Frame where a spoon or fork lifts a loaded bite (e.g., half a berry rose + sorbet), the dish sitting in the bowl below **still shows a 100% intact, uncut full berry rose**!
- **How to detect:** Compare every ingredient sitting *on the lifted utensil* against the dish *below it*. Anything on the spoon MUST be visibly missing/cut from the dish below.
- **How to prevent:** Explicitly specify in the End Frame prompt that the center element (e.g., berry rose, pastry core, quenelle) in the bowl below is **visibly cut open / missing a curved spoon-scooped wedge** exposing its cut cross-section and the crumble underneath—never an untouched full clone.

### Defect 11: Parallel Generation Capacity Failures (`HTTP 503`)
- **What goes wrong:** Firing 3–4 image generation calls simultaneously triggers `HTTP 503 UNAVAILABLE: No capacity available`.
- **How to prevent:** Generate start/end frames **strictly sequentially, one image at a time** (retrying a single failed call once if needed).
