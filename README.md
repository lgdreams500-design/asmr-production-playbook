# Cozy Crunch ASMR — Production Workflow, Learnings & Visual/Audio Defect-Detection Playbook

A battle-tested production engineering handbook built from real YouTube Shorts retention data, Google Flow (`Veo Omni` / `Omni 1.2 Flash`) generations, and studio ASMR mastering for **[@TheCozyCrunchASMR](https://www.youtube.com/@TheCozyCrunchASMR)**.

Every rule in this repository exists for one purpose: **eliminate rework, cut generation iterations, and catch image, video, and audio defects BEFORE spending credits or uploading.**

---

## End-to-End 8-Stage Production Pipeline (With Mandatory Human Storyboard Approval Gate)

```mermaid
flowchart LR
    A["1. Concept & Curiosity Arc"] --> B["2. Generate All Begin & End Frames"]
    B --> C{"3. Agent Pre-Check & Transition Grid"}
    C -->|Fix defects| B
    C -->|Present All Begin/End + Transitions| D{{"4. MANDATORY USER REVIEW & APPROVAL"}}
    D -->|User flags changes| B
    D -->|User Approves| E["5. Google Flow Video Gen"]
    E --> F{"6. 8-Frame Video Contact-Sheet Gate"}
    F --> G["7. 5-Gate ASMR Audio Master & Ear Audit"]
    G --> H["8. Peek-a-Boo Curiosity Thumbnail & Upload"]
```

> [!IMPORTANT]
> **Mandatory Human Storyboard Approval Gate (Zero Unapproved Video Generation):**
> NEVER proceed to Google Flow video generation until you have presented **every section's `Begin` and `End` frames plus all `End[N] ↔ Begin[N+1]` transition pairs** to the user and received their explicit review & approval. Fixing a still frame before video generation costs 15 seconds and 0 video credits; animating unapproved frames wastes credits and forces full re-renders.

---

## Autonomous Agent Tooling Stack (Zero API Key / Zero Manual Handoff)

The entire 7-stage pipeline runs end-to-end using two built-in subagents—no external API keys or manual file-upload handoffs required:

1. **Built-in `image-generator` Subagent (Nano Banana):** Generates and edits `9:16` (`1080×1920`) photorealistic start/end frames sequentially, chaining each frame from the previous clip's exact end state (`End[N] == Start[N+1]`).
2. **Built-in `browser` Subagent (Google Flow Web App — `flow.google.com`):** Operates the authenticated Google Flow web interface directly (both uploading staged frames from `browser_sandbox/uploads/<filename>` via `setInputFiles` / `fileChooser.setFiles` or generating frames directly in Flow's `Image` mode, then animating `Start` / `Start + End` frames in `Video -> Animate` and downloading `720p` MP4s).
3. **Local Python + FFmpeg Studio Mastering:** Automatically renders `8-frame` per-clip contact sheets, `End[N] ↔ Start[N+1]` cut-transition grids, `32-bit float` 4× oversampled `-18 LUFS` audio masters, and `1080×1920` Peek-a-Boo thumbnails.

---

## Documentation Index

| Guide | What It Solves |
|---|---|
| [01 — Workflow, Pacing & Retention Rules](docs/01-workflow-and-pacing.md) | 12–15.5s fast-paced structure, single-hand sequencing, Google Flow settings, bot-check avoidance, and file hygiene |
| [02 — Image Defect-Detection Gate](docs/02-image-defect-detection.md) | Catching utensil-through-glass clipping, inside/outside depth errors, half-decorated plate jumps, and culinary physics bugs **before** generating video |
| [03 — Video Defect-Detection Gate](docs/03-video-defect-detection.md) | 8-frame contact-sheet auditing, solving ghosting utensils and unshattered domes with **Start + End Frames**, and trimming dead air |
| [04 — Studio ASMR Audio Mastering & 5-Gate QA](docs/04-audio-mastering-and-5-gate-qa.md) | Ear-first WAV auditing, fixing Veo cartoon bloops & STFT warble, broadband downward expansion, `-18 LUFS / -1.2 dBTP / 6–10 LU` dynamics, and `28 ms` equal-power crossfades |
| [05 — Curiosity-Gap Thumbnails & Opening Hooks](docs/05-curiosity-thumbnails-and-hooks.md) | Never spoiling the final reveal at `0.00s`, building true Peek-a-Boo thumbnails, and pairing elevated luxury vocabulary with curiosity questions |
| [06 — Google Flow Prompt Playbook](docs/06-flow-prompt-playbook.md) | Proven single-action, fixed-camera, explicit-orientation prompt templates and reliability rankings |
| [Pre-Upload Rapid QA Checklist](checklists/pre-upload-qa-checklist.md) | Fast 1-page gate checklist to run before every generation and before every YouTube Shorts upload |

---

## The 13 Highest-Impact Rules (Zero-Rework Summary)

0. **Recipe-First Master Blueprint Gate (BEFORE Generating ANY Frame or Clip!):** NEVER design storyboard frames or Side Recipe Cards ad-hoc! First lock a **100% culinarily authentic, verified Master Recipe & Ingredient-to-Clip Matrix** for every element of the dish: (a) verify every real-world ingredient, quantity, temperature, and physical phase change (e.g., brownies MUST include flour + cocoa sifting; gelato MUST whisk nut paste into milk/cream custard before churning; tempered chocolate shells MUST visibly swirl as wet fluid liquid AND enter a `-18°C` blast chiller before unmolding; hot finishing sauces MUST be poured into their serving pitcher right before the finale), (b) lock the **standardized Side Recipe Card text** directly from that verified recipe so 100% of listed ingredients appear on screen and 100% of on-screen steps match the card, and (c) order hot sauces/coulis right before the final pour so anticipation builds straight into the climax.
1. **Never Spoil the Final Reveal at `0.00s`:** Open on live visual curiosity (molten sugar boiling, brass blowpipe inflation, cryo-smoke) or a veiled Peek-a-Boo partial glimpse + instant `0.05s` crisp sound. Save the full plated reveal and shatter strictly for the finale.
2. **Strictly One Hand, One Tool, One Ingredient Per Shot:** Never put two different ingredients with two hands simultaneously, and never jump to a half-decorated plate. Always reference the previous clip's exact end frame.
3. **Enter Hollow Shells Through the Open Air Gap (Zero Glass Clipping):** Never approach a curved crystal/glass dome from its solid wall side. Enter and withdraw strictly through the open cutout window (`8:30–9:30` or `7:30–8:00`).
4. **Use `Start + End Frames` for Complex Physics:** Whenever a shell must completely shatter/collapse OR an ingredient must land cleanly inside a tight cavity and the utensil must withdraw cleanly, attach **both** a Start Frame and an End Frame in Flow.
5. **Inspect Every Clip on an 8-Frame Contact Sheet + Listen to Decoded WAV By Ear:** Never approve clips from thumbnails or LUFS tables alone—contact sheets catch phasing utensils, and ear listening catches cartoon bloops, STFT musical-noise warble, and room hiss.
6. **Never Use `"Wait for..."` Text Pills or Static Silent Openers:** Text pills trigger instant swipes in the Shorts feed; pair every Short with a **Peek-a-Boo Curiosity-Gap Thumbnail** (`1080×1920`).
7. **Always Start at `0%` Empty Vessel (NEVER Halfway Full!):** For every pan, pot, skillet, or mixing bowl, ALWAYS start with a **100% EMPTY vessel** (setting the empty pan on the burner / empty bowl on the counter) and visibly drop/pour ingredients into it (*clank → drop → clatter → sizzle*). Never start a vessel already 20%–50% filled.
8. **Viewer Anticipation & Connecting-Object Cuts (Zero Abrupt Station Jumps + Progressive Sizing):** Across every scene transition, either **(a) share a connecting object/state** (`End[N] ∩ Start[N+1] ≠ ∅`) OR **(b) place an anticipation cue at `End[N]`** so the viewer naturally expects the next scene (e.g., empty butter pot & brush beside rolled dough before cutting to melting butter). Never teleport object sizes in one clip — use progressive intermediate steps (`Dough Ball → Medium Disc → Exact-Size Sheet`).
9. **Raw-vs-Baked Culinary Physics & Sound Realism Gate:** Raw pastry, dough, and stacked phyllo sheets MUST look **pale ivory/cream, thin (`~2–3 mm`), soft, pliable, and clinging tightly together** before baking — NEVER golden, thick, or pre-separated! Visually show the **puffing, layer separation, and golden-brown crisping happening INSIDE the hot oven**. Match audio to physical state: soft warm low-pass (`1,400–2,200 Hz`) for raw dough/rolling/slicing, reserving bright `>4 kHz` brittle crunch exclusively for AFTER baking.
10. **Knife Blade Orientation & Cut-Geometry Match Rule:** The knife blade's angle and cutting direction MUST **strictly match the exact geometry of the final cut surface**. If the final pieces have straight `90°` perpendicular cross-sections, keep the knife blade aligned **straight `90°` perpendicular** to the log/pastry from poise through slice (never angled diagonally/cross across it).
11. **Locked Object Position Across Sequential Plating Cuts:** When plating multiple items sequentially (e.g., Cigar #1 → Cigar #2), place Item #1 directly in its **exact final resting position and angle** from the first shot — never let an already-plated item shift or rotate on the next cut to make room for Item #2.
12. **Mandatory 11-Frame Dense Clip Audit + Full `End[N] → Start[N+1]` Cut-Transition Pair Grid + Standardized Recipe Card Check:** NEVER sign off from a sparse 5-frame preview! Before presenting ANY film to the user, ALWAYS visually inspect: (a) an **11-frame dense sheet (`every 0.35s`)** per clip catching 3-hand glitches (strictly max 2 hands), erratic hand teleports, wrong physical state (e.g., pre-set liquid chocolate, un-darkened batter), and overly long repetitive chopping/slicing (`1.8–2.2s` max), (b) an **`End[N] → Start[N+1]` Cut-Transition Pair Grid** across every single cut catching skipped steps, and (c) a **side-by-side composite of all Side Recipe Cards** verifying consistent layout, zero border clipping, and 100% ingredient accuracy. Automatically regenerate any flawed clip before presenting the final reel.
