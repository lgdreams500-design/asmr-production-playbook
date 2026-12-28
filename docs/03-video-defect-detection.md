# 03 — Video Generation & Post-Flow Contact-Sheet Defect-Detection Gate

**Golden Rule:** Never approve a generated Flow video from its cover thumbnail or a quick glance. **Every downloaded clip MUST pass an 8-frame contact-sheet inspection AND a `0.1s` audio peak timeline check before stitching.**

---

## 1. Mandatory 8-Frame Contact-Sheet Inspection

Before editing, run a 3-second script to extract **8 evenly spaced frames** (`0.1s, 0.5s, 0.9s, 1.3s, 1.7s, 2.2s, 2.8s, 3.5s`) and tile them into a single horizontal contact sheet (`sheet_<clip>.jpg`). Inspect all 8 frames left-to-right for the 5 classic AI video defects:

### Video Defect 1: Utensil Ghosting / Phasing During Withdrawal
- **How it happens:** A Start Frame looks clean, so you assume the clip is clean—then at `t = 1.8s–2.8s`, when the prompt says *"withdraws cleanly out of frame,"* Veo lifts the spoon **straight upward through the solid glass dome** instead of pulling it back out the open window.
- **How to detect:** Inspect frames 5, 6, 7, and 8 on the contact sheet and trace the exact path of the spoon/tweezer shaft.
- **How to fix:**
  1. Specify the **exact withdrawal vector** along the entry angle (e.g., *"pulls straight back out toward the `9 o'clock` / bottom-left corner along its exact entry path without lifting upward"*).
  2. For tight cavities, use **Flow `Start + End Frame`** where the End Frame explicitly shows the item seated inside and the empty utensil pulled cleanly outside at `9 o'clock` in open air.

### Video Defect 2: Object Permanence / Unshattered Dome Ghosting
- **How it happens:** On a Start-Frame-Only shatter clip, Veo preserves the big circular outline of the sugar sphere—so shards puff out, the intact dome arc stays floating in the air, and the scooping spoon phases straight through the unbroken dome wall.
- **How to detect:** Check frames 4–8 of the shatter clip: is any overhead dome arch still standing in the air while the spoon scoops?
- **How to fix (100% Reliable):** Always use **Flow `Start Frame` + `End Frame`** for full-collapse shatters:
  - **Start Frame:** Intact, smooth, uncracked solid upper dome + spoon poised right above the top apex.
  - **End Frame:** **Entire overhead dome 100% shattered and collapsed** into low broken remnants and scattered shards + spoon lifting a loaded bite in unobstructed open air.

### Video Defect 3: Translucent Background Bleed-Through / Interior Morphing
- **How it happens:** When lowering an empty translucent ruby glass sphere in front of green pistachio moss, Veo misreads the green moss visible *through* the back wall and morphs two green sponge cubes *inside* the empty sphere at `t = 1.0s–2.0s`.
- **How to detect:** Compare the interior cavity across frames 1–6 on the contact sheet.
- **How to fix:** Add an explicit spatial constraint in the Flow prompt: *"IMPORTANT: The interior cavity of the translucent ruby sugar-glass sphere remains 100% EMPTY throughout the entire shot (the green pistachio moss stays stationary behind the exterior back wall; zero sponge, zero rose, and zero new objects appear inside)."*

### Video Defect 4: Opposite-Direction Cuts & Hovering Knives
- **How it happens:** Asking Flow to "slice crosswise" without explicit frame-edge geometry causes diagonal/lengthwise cuts, pieces splitting opposite to the blade, or hovering knives.
- **How to fix:** Always show a gloved/chef hand gripping the handle and define explicit frame directions (*"log lies horizontally left-to-right; knife moves straight vertically top-to-bottom in one continuous cut"*).

### Video Defect 5: Hidden Pre-Action Dead Air & `-180 dBFS` Silent Tails
- **How it happens:** Many `4.0s` Flow clips have `0.4–1.5s` of near-silence before the action starts and `0.5–1.0s` of `-50 to -180 dBFS` digital silence after the action ends.
- **How to detect:** Print a `0.1s`-binned peak dBFS timeline for every downloaded clip before choosing trim timestamps.
- **How to fix:** Trim every clip strictly to its active motion window (`t_start` right before the first transient, `t_end` right before the quiet tail), and align `0.00s` of the Short directly onto an active transient (`Peak ≥ -4.0 dBFS` within `50–80 ms`).

### Video Defect 6: Cut-Boundary Process Jumps (Caught ONLY by an `End[N] ↔ Start[N+1]` Transition Grid!)
- **Why single-clip contact sheets miss it:** Inspecting each clip's 8-frame sheet *in isolation* only verifies internal consistency ("Does Clip 0B look good by itself?"). It completely hides **between-clip jumps** across the cut point—such as:
  1. **Abrupt Scale/State Jump:** Liquid syrup boiling in a pot (`End[1]`) cutting abruptly to a glass balloon already blown to full size (`Start[2]`), or a central crumb heap (`End[3]`) cutting to a wide spread-out crumb bed (`Start[4]`).
  2. **Teleporting Garnishes:** An ingredient (e.g., mango quenelle or moss) appearing inside the bowl at `Start[N+1]` that wasn't there at `End[N]`.
  3. **Background / Orientation Flip:** Background props (candles, copper pot, jar) or shell cutout orientation flipping left-to-right across adjacent cuts.
- **Mandatory Detection Tool — Render an `End[N] ↔ Start[N+1]` Cut-Transition Pair Grid & Run the "Shared Visual Anchor" Test:** On every stitched draft (and on every storyboard frame list *before* Flow), tile `[ct - 0.05s | ct + 0.05s]` pairs side-by-side for every cut `ct` and ask across every red cut-line:
  - *"What active foreground object/vessel/substance state is **common** to both frames?"* If `End[N]` shows watery boiling syrup in a pot and `Start[N+1]` shows a solid lump on a blowpipe with zero shared vessel/tool bridge (no molten lump shown in the vessel or gathered onto the pipe), a bridge beat is missing!

---

## 2. Contact-Sheet & Audio-Timeline Diagnostic Snippet

```python
# Extract 8-frame contact sheet + 0.1s peak dBFS map for any downloaded Flow MP4
import os, subprocess, wave, numpy as np, imageio_ffmpeg
from PIL import Image

ffmpeg = imageio_ffmpeg.get_ffmpeg_exe()

def audit_clip(mp4_path, out_dir, tag):
    os.makedirs(out_dir, exist_ok=True)
    wav = os.path.join(out_dir, f"{tag}.wav")
    subprocess.run([ffmpeg, "-y", "-i", mp4_path, "-vn", "-ac", "2", "-ar", "48000", wav], check=True)
    with wave.open(wav, "rb") as w:
        sr = w.getframerate()
        mono = (np.frombuffer(w.readframes(w.getnframes()), dtype=np.int16).astype(np.float32) / 32768.0).reshape(-1, 2).mean(axis=1)
    step = int(sr * 0.1)
    peaks = [f"{i/sr:.1f}:{20*np.log10(np.max(np.abs(mono[i:i+step]))+1e-9):.0f}" for i in range(0, len(mono), step) if len(mono[i:i+step]) >= step//2]
    print(f"{tag:10s}:", " ".join(peaks))

    imgs = []
    for idx, t in enumerate([0.1, 0.5, 0.9, 1.3, 1.7, 2.2, 2.8, 3.5]):
        fp = os.path.join(out_dir, f"{tag}_{idx}.jpg")
        subprocess.run([ffmpeg, "-y", "-ss", f"{t:.2f}", "-i", mp4_path, "-frames:v", "1", "-q:v", "2", fp], check=True)
        imgs.append(Image.open(fp).resize((320, 568)))
    grid = Image.new("RGB", (320 * 8, 568))
    for i, im in enumerate(imgs):
        grid.paste(im, (i * 320, 0))
    grid.save(os.path.join(out_dir, f"sheet_{tag}.jpg"), quality=90)
```
