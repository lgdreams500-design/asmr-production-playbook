# 04 — Studio ASMR Audio Mastering & Mandatory 5-Gate QA

**Golden Rule:** Never declare a Short "ready to upload" from LUFS/RMS tables alone. **Decode the final AAC track FROM the rendered MP4 back to `.wav` and listen to every single second by ear.**

---

## 1. The 5 Mandatory First-Pass Audio Gates

| Gate | Requirement | Pass Criteria |
|---|---|---|
| **Gate 1 — Ear Audit** | Listen directly to the final decoded `.wav` from the MP4 | Zero cartoon water-drop `"bloop/plip"` chimes, zero motor hum, zero room-tone hiss, zero STFT underwater warble, zero scratchy texture mismatch |
| **Gate 2 — Instant Hook Transient** | Loud crisp culinary transient right at `0.00s` | Peak **`≥ -4.0 dBFS`** within the first **`50–80 ms`** (zero `150–200 ms` `-40 dBFS` ramp-up) |
| **Gate 3 — Zero Rumble & Zero Hiss** | Clean spectral balance & quiet noise floors | `<160 Hz` energy `< 1%` on quiet/prep beats (`highpass 120–175 Hz`); quiet beat `Floor15%` **`≤ -42 dBFS`** |
| **Gate 4 — Natural Climax Dynamics & Exact Sync** | Cinema-grade dynamics, crossfades & zero silent tail | **`-17.0` to `-18.5 LUFS`**, **`-1.0` to `-1.6 dBTP`** (verified *after* AAC encoding), **`LRA 6.0–10.0 LU`**, **`28 ms` equal-power (`sin/cos`) crossfades**, exact `audio == video` frame duration, final `100 ms` **`≥ -30 dBFS`** |
| **Gate 5 — Metadata & Retention Check** | Clean Shorts metadata & zero text-pill friction | All titles **`≤ 100 chars`**, **`4–5` `#hashtags` max**, zero `"Wait for..."` on-screen text pills |

---

## 2. Audio Pitfalls We Hit & Their Exact Engineering Fixes

### Pitfall A: Veo Cartoon Water-Drop `"Bloop / Plip"` Chimes
- **Where it happens:** Precision squeeze-bottle gel drops or chutney drips often trigger synthetic `600–1300 Hz` sine `"bloop!"` drops.
- **Fix:** Never keep cartoon bloops. Replace that beat's audio with natural soft pneumatic squeeze-puff + real crumble-edge drop settle sliced from clean un-gated culinary recordings.

### Pitfall B: STFT "Musical Noise" (Underwater Bubbly Warbling)
- **Where it happens:** Running STFT `spectral_gate` or aggressive `afftdn` on `-55 dB` room noise and multiplying by `5–6×` (`+25 dB` gain) creates random FFT bin chirps that sound like underwater warbling.
- **Fix:** **Never apply STFT spectral gating to quiet room noise.** Use **broadband time-domain soft downward expansion** (`18 ms` RMS envelope follower + `15 ms` gain smoothing, `ratio 2.2–2.6`, `thresh -42 to -48 dBFS`). Transients stay 100% pure while quiet gaps drop cleanly below `-44 dBFS` with zero FFT artifacts.

### Pitfall C: Texture Mismatch (Crunchy Gravel Bleed on Soft Gel / Sorbet)
- **Where it happens:** Layering crunchy glass/crumble scoop slices underneath a soft white sorbet quenelle or mango gel drop (or over-normalizing soft plating steps to `-21 dBFS` RMS) makes soft cream sound like scraping gravel and crushes `LRA` down to `3.5 LU`.
- **Fix:** Match foley timbre to the visual texture (`-28 to -31.5 dBFS` RMS for delicate gel/rose/sorbet beats with clean `≤ -44 dBFS` floors, vs `-19 to -22 dBFS` RMS for crumble/siphon/shatter), preserving **`LRA 6.5–9.0 LU`** so the finale shatter hits with massive 3D contrast.

### Pitfall D: `atempo` Time-Stretch Smear on Speed-Ramped Cuts
- **Where it happens:** Running FFmpeg `atempo=1.9` on fast `2×` crumb pours smears crisp dry transients (WSOLA artifacts).
- **Fix:** Keep foley at **`1.0×` native sample rate** and increase event density naturally (e.g., overlap two crisp `1.0×` nut-crumble bursts inside a `1.10s` fast pour so twice as many nuts hit the bowl per second with 100% natural acoustic timbre).

### Pitfall E: Internal `s16` Filter Clipping & AAC True-Peak Overshoots
- **Where it happens:** Running FFmpeg `treble` directly on `pcm_s16le` causes internal integer clipping warnings (`Channel 0 clipping 33 times`), and limiting at `48 kHz` before `256 kbps` AAC can leave `+0.5` to `+4.9 dBTP` inter-sample overshoots.
- **Fix:** Always run the entire FFmpeg mastering chain in **32-bit float** with **4× oversampled True-Peak limiting**:
  ```text
  aformat=sample_fmts=fltp,highpass=f=60,treble=g=1.0:f=6500,aresample=192000,alimiter=limit=0.81:attack=0.8:release=30:level=false,aresample=48000
  ```
  Always verify `Input True Peak` **directly on the final `.mp4` (after AAC encoding)**, not just the pre-mux WAV!

### Pitfall F: Cut-Boundary V-Dips & `-180 dBFS` Silent End Tails
- **Where it happens:** Fading each clip to `0` before concatenating creates `35 ms` volume dips at every cut; Flow clips that go digitally silent at `t = 3.0s` leave `-180 dBFS` dead air in the final `100 ms`.
- **Fix:** Use **`28 ms` equal-power (`sin/cos`) overlapping crossfades** centered strictly on each exact cut timestamp (`0.000 ms` A/V drift), and extend active scoop/shard foley all the way to the final frame (with only a tiny `15 ms` click-free end taper).
