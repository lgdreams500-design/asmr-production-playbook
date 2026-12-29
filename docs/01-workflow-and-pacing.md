# 01 — Production Workflow, Pacing & Retention Rules

## 1. Proven Retention & Duration Formula

Analytics across `@TheCozyCrunchASMR` uploads proved two clear retention patterns:
- **Average Percentage Viewed (APV):** Tight `12.0–15.5s` Shorts with zero dead air consistently achieve **`100%–155%+` APV**.
- **Stayed to Watch (`68%–75%+` target):** Driven by **extreme close-up macro (`75%–80%` frame fill)** in warm, cozy dark lighting, instantly recognizable appetizing textures, **zero `"Wait for..."` on-screen text pills**, and **zero final-reveal spoilers** in second 1.

### Kinetic Pacing Curve (Fast Prep → Natural Climax)
Slow early prep kills retention (e.g., a `2.2s` slow crumb drop in an empty bowl feels boring). Use a dynamic speed-ramp arc:

| Phase | Target Cut Length | Video Speed | Purpose |
|---|---|---|---|
| **Opening Curiosity Hook (`0.00s`)** | `0.90–1.10s` | `1.1–1.5×` | Instant visual curiosity + crisp sound within `50–80 ms` |
| **Early Prep / Base Building** | `1.00–1.20s` | `1.5×–2.7×` | Rapid, energetic momentum (crumble cascade, gel dots, garnish bridge) |
| **Precision Hero Assembly** | `1.40–1.60s` | `1.2×–1.4×` | Clear, satisfying 1-by-1 single-hand plating |
| **Grand Finale Reveal & Shatter/Slice** | `2.80–3.20s` | `1.00×` | Natural full-speed payoff & mouthwatering loaded scoop/bite |

- **Exact Frame Alignment:** Keep every beat duration an exact multiple of `0.10s` (`3` frames at `30 fps`) so video and audio have **`0.000 ms` cumulative drift**.

---

## 2. Single-Hand Sequential Assembly Rule

- **Strictly ONE single hand / ONE single tool placing ONE ingredient at a time** in logical culinary order.
- **Never** animate two hands adding two different items simultaneously (e.g., left hand pouring crumble while right hand squeezes gel).
- **Never** jump from a bare bowl straight to a half-decorated plate. If multiple base garnishes (e.g., green moss + coral tuiles) must be present before the hero element lands, insert a snappy `1.0s` single-hand garnish bridge clip.
- **Zero AI Faces / Mouths** by default (hands, spoons, knives, forks, tweezers, blowpipes, siphons only).

---

## 2.5 Mandatory Human Storyboard & Transition Approval Gate (BEFORE Any Video Generation!)

**Hard Rule — Zero Unapproved Video Generation:**
1. First generate **all `Begin` and `End` still frames** for every section of the Short (ensuring every phase change—such as watery boiling liquid poured onto a cooling slab & folded into a dense molten lump before mounting on a tool—is explicitly shown).
2. Render and present a complete **Visual Storyboard & `End[N] ↔ Begin[N+1]` Transition Review Sheet** to the user showing:
   - `[Begin Frame | End Frame]` for every section `1..K`, AND
   - `[End of Section N | Begin of Section N+1]` across every cut boundary.
3. **STOP and wait for the user's review and approval.** Fix any Continuity / Phase / Prop issues at the still-image stage.
4. **ONLY AFTER explicit user approval** proceed to Google Flow video animation!

---

## 3. Autonomous Subagent Execution & Google Flow Settings

- **End-to-End Built-In Subagents (No API Key Needed):**
  - **`image-generator` Subagent (Nano Banana):** Generates/edits sequential `9:16` Start & End frames locally so every pixel can be audited before video generation.
  - **`browser` Subagent (Google Flow Web App — `flow.google.com`):** Drives the live Google Flow web app directly with zero API key needed. **Important Browser Security Nuance (Verified Live):** Because browser host security blocks `<input type="file">` (`setInputFiles`) uploads on protected `*.google.com` domains, **generate or edit new `9:16` frames natively inside Flow's built-in `Image` mode** (attaching existing project frames as reference ingredients so the new image saves directly into Flow's `Images` library with zero disk upload!), then immediately switch to `Video -> Animate` (`Start` + `End` frames) and download `720p` MP4s into `browser_sandbox/downloads/`.
- **Recommended Flow Settings:** `Video -> Animate (Frames)` · `Omni 1.2 Flash` (or `Veo Omni`) · `9:16 Portrait` · `4s` · `x1` output · `Return silent videos: OFF` (Audio ON) · Download `Original size (720p)`.
- **Known Limitation:** `Veo 3.1 - Lite` does **not** allow attaching start-frame images—always use a Frames-compatible model.
- **Avoid Bot-Check / Rate-Limit Blocks:**
  - Pause **`7–10 seconds`** between submitting consecutive video generations.
  - Clear both `Start` and `End` frame slots before configuring the next clip.
  - Always verify visually in the Flow asset picker that you selected the **newest `v2`/`v3` image** (not an older archived frame with a similar thumbnail).
  - If Flow triggers a bot-verification check, stop immediately—never retry in a loop or attempt to bypass it.

---

## 4. Workspace Hygiene & Non-Destructive Versioning

- Name project folders descriptively by dish (e.g., `ruby_sugar_sphere_dessert/`, `scratch_uzbek_layered_samsa/`)—rename to `video#n` only when uploading.
- Move superseded start frames and rejected video clips into `<dish_folder>/_archived_old/` immediately so `frames/` only holds active assets and nobody accidentally uploads an outdated frame to Flow.
- **Never overwrite an approved master MP4** when testing an alternate opener or pacing cut—save new variants with clear suffixes (e.g., `_PeekABoo_Start_ASMR.mp4`, `_LiveCuriosity_ASMR.mp4`).
- Keep temporary WAVs, contact sheets, and render scripts in a scratch directory outside the clean upload folder.
