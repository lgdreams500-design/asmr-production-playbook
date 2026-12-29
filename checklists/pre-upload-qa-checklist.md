# Pre-Upload & Pre-Generation Rapid QA Checklist

Run every gate in order—**do not skip ahead** until the current gate passes.

---

## Gate A — Pre-Flow Image Gate (Before Uploading Any Image to Flow)
- [ ] Generated sequentially (1 image at a time, zero `503` drops) at `9:16` vertical macro (`75%–80%` subject fill).
- [ ] **One single hand / one single tool / one single ingredient** per frame (no two-hand simultaneous actions, and **NEVER pre-place a duplicate incoming ingredient on the plate/crumble underneath the incoming spoon** on a Start Frame!).
- [ ] **Zero utensil-through-wall clipping:** Utensils enter through the wide-open front cutout in clear air with visible gap from every curved glass/shell edge.
- [ ] **Correct inside/outside depth:** Foreground container rim visibly passes *in front of / below* any item meant to sit inside.
- [ ] **1:1 continuity with previous clip's exact end frame (`End[N] ↔ Start[N+1]` Shared-Object Bridge Check):**
  - [ ] **Shared Visual Anchor (`End[N] ∩ Start[N+1] ≠ ∅`):** Adjacent process shots share at least one common foreground anchor (e.g., showing the thickened molten sugar lump inside the vessel / being gathered onto the blowpipe tip—never jumping from liquid in a pot straight to a lump on a pipe with nothing in common!).
  - [ ] Transformation/inflation shots start at **`5%–15%` initial state** (`Start Frame` = small molten gather → `End Frame` = full-size blown sphere), NEVER already 90% full-size!
  - [ ] Base footprint matches final assembly; zero teleporting garnishes ("half-decorated plate" check); zero background left/right prop flips.
- [ ] **Real-world culinary physics:** Real lit gas burner / oven grate under hot pans; half-sliced flat cut face next to cut slices; warm kitchen bokeh props in background; zero AI faces, zero floating handles, zero duplicate garnishes.
- [ ] **Climax start frame:** Preserves exact open cutouts from previous clip; target solid dome/crust is 100% smooth and uncracked (no pre-drawn cracks over already-open areas).
- [ ] Superseded frames moved to `_archived_old/` so `frames/` stays clean.
- [ ] **MANDATORY USER STORYBOARD APPROVAL GATE:** Presented **ALL `Begin` & `End` frames for every section + ALL `End[N] ↔ Begin[N+1]` transition pairs** to the user and received explicit approval **BEFORE generating any video clips in Flow**!

---

## Gate B — Post-Flow Video Gate (Before Stitching)
- [ ] Flow settings verified: `Video -> Animate (Frames)`, `Omni 1.2 Flash` / `Veo Omni`, `9:16`, `4s`, `x1`, `Return silent videos: OFF`, `720p` download, `7–10s` pause between submissions.
- [ ] **8-frame contact sheet (`0.1s–3.6s`) inspected** for every clip:
  - [ ] Zero utensil phasing/ghosting through walls during withdrawal (frames 5–8).
  - [ ] Full dome collapse on shatter (`Start + End Frame`): zero intact dome hovering while spoon scoops, and **post-scoop conservation of matter** verified in the bowl below (e.g., central rose/garnish visibly sliced in half + matching scoop indentations in sorbets, zero duplicate mounds).
  - [ ] Zero interior morphing / background bleed-through inside translucent shells.
- [ ] **`0.1s` audio peak timeline inspected:** Exact pre-action dead air and post-action `-180 dBFS` tails trimmed out.
- [ ] **`End[N] ↔ Start[N+1]` Cut-Transition Pair Grid inspected across all cuts:** Zero abrupt scale jumps (e.g., boiling pot → already full-size balloon), zero unplaced teleporting items, zero background flips.

---

## Gate C — Final 5-Gate ASMR Audio & Retention Audit (Before Upload)
- [ ] **Gate 1 (Ear Audit):** Decoded final AAC track from MP4 to `.wav` and listened end-to-end (zero cartoon `"bloop"` drops, zero STFT underwater warble, zero room hiss, zero texture mismatch).
- [ ] **Gate 2 (`0.00s` Curiosity Hook):** Does **NOT** spoil the full finished dish or final shatter; hits **`Peak ≥ -4.0 dBFS`** within **`50–80 ms`**.
- [ ] **Gate 3 (Spectral & Quiet Floors):** `<160 Hz` sub-bass `< 1%`; quiet plating floors **`Floor15% ≤ -42 dBFS`** via broadband time-domain soft downward expansion (no heavy FFT gating).
- [ ] **Gate 4 (Dynamics & Sync):** **`-17.0` to `-18.5 LUFS`**, **`-1.0` to `-1.6 dBTP`** (measured *after* AAC encoding via `fltp` + 4× `192 kHz` limiter), **`LRA 6.0–10.0 LU`**, **`28 ms` equal-power (`sin/cos`) crossfades**, exact `audio == video` frame duration, final `100 ms` **`≥ -30 dBFS`**.
- [ ] **Gate 5 (Thumbnail & Metadata):**
  - [ ] `thumbnail.jpg` (`1080×1920`, `< 2 MB`) is a true **Peek-a-Boo** partial/veiled glimpse (hides 75%–80% of reveal) with **elevated luxury English + curiosity hook**, **AND is baked into the final `4 frames` (`0.133s` @ `30 fps`) of the master `.mp4` with continuous active ASMR audio (`≥ -30 dBFS`, zero silence)** so it can be selected directly from the reel's frame picker!
  - [ ] Zero `"Wait for..."` on-screen text pills.
  - [ ] Title & Alt Titles **`≤ 100 chars`** (`2` title `#hashtags` max: `#asmr #shorts`), **`4` clean description `#hashtags`** (zero off-topic or duplicate tags), and **`8–10` highly favorable, high-signal Studio `Tags` only (`~180–220 / 500` chars)** — zero off-dish tags (no `creme brulee` tags on non-Crème-Brûlée videos) and zero repetitive synonym stuffing!
  - [ ] `Not made for kids`, `AI altered/synthetic content: Yes`, `Related video` binge loop set.
