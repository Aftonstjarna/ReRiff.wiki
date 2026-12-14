> [Home](Home) · [Audio, Analysis, and Track Generation](Research#audio-analysis-and-track-generation) · BPM, Difficulty, and Track Generation

# BPM, Difficulty, and Track Generation

Investigation of `Game.exe` audio analysis and difficulty rating explains the 199-to-200 BPM star drop, defines constraints for six-star extensions, tests gain-attenuation claims against upstream Essentia, and records the recovery status of the standalone `ReRiff-DAT` (`ReDAT`) track-generation pipeline.

| At a Glance | Details |
| :--- | :--- |
| **Category** | [Audio, Analysis, and Track Generation](Research#audio-analysis-and-track-generation) |
| **Verified Against** | Supported `Game.exe` (Steam depot 351991, build 1687655, manifest 8951408038967536554, 8,635,392 bytes, SHA-256 `2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`); upstream PyPI Essentia `2.1b6.dev1438` (`2.1-beta6-dev`) + NumPy `2.5.4` |
| **Key Addresses / Symbols** | `gaAudioAnalysis.analyse` (`0x2C7C74`), `analyse_volume` (`0x2C566C`), `analyse_rhythm_2013` (`0x2C5124`), `adjustBpm` (`0x2C1450`), `normaliseBeatVols` (`0x2BE440`), `generateFeatureMatrix` (`0x2C6D8C`), `analyse_sections` (`0x2C753C`), native SBic (`0x85D730`–`0x85EC50`), `gaTrackSummary.initScreens` (`0x24741C`), `gaSaveGame.updateSongDifficulty` (`0x2F73E8`) |
| **Status** | Research and `ReRiff-DAT` pipeline recovery; no six-star UI, automatic gain patch, or BPM override shipped |

**Contents:** [Verified Analysis and Rating Methods](#verified-analysis-and-rating-methods) · [199-to-200 BPM Half-Time Discontinuity](#199-to-200-bpm-half-time-discontinuity) · [Six-Star Difficulty Feasibility](#six-star-difficulty-feasibility) · [Mastered Volume Attenuation vs. Tempo Detection](#mastered-volume-attenuation-vs-tempo-detection) · [ReDAT Track-Generation Recovery Status](#redat-track-generation-recovery-status) · [See also](#see-also)

---

## Verified Analysis and Rating Methods

Method bodies below were extracted from the unmodified depot `Game.exe` PE sections and hashed including their 12-byte fat method headers (excluding exception-handler sections).

| Method | Token | RVA | Body Bytes | Complete-Body SHA-256 |
| :--- | :--- | :--- | ---: | :--- |
| `gaAudioAnalysis.normaliseBeatVols` | `0x06000EBE` | `0x2BE440` | 320 | `33e0db38c9dda274064676fa5949208fdb0555013fcb92715bb4c53b6f5a622f` |
| `gaAudioAnalysis.adjustBpm` | `0x06000EC6` | `0x2C1450` | 488 | `c2fd77bcf026aeef29eea8133c1227dee27f7c16b83379d8f7099cc3571e3396` |
| `gaAudioAnalysis.analyse_rhythm_2013` | `0x06000EAF` | `0x2C5124` | 1,352 | `13de58e38cdfd00def9bb7f6c9548c05dbe1939678e761e6b7fb1397235413fc` |
| `gaAudioAnalysis.analyse_volume` | `0x06000EB2` | `0x2C566C` | 2,888 | `06824618e9af3b2fe58718dd24921935e1ebcfc779c569407444b98ab026fc42` |
| `gaAudioAnalysis.generateFeatureMatrix` | `0x06000EA8` | `0x2C6D8C` | — | — |
| `gaAudioAnalysis.analyse_sections` | `0x06000EAE` | `0x2C753C` | — | — |
| `gaAudioAnalysis.analyse` | `0x06000EC9` | `0x2C7C74` | 960 | `42f5dfa719f2202fa83cc0f7e248028d4205547aed6473292b198a26fc4177a0` |
| `gaTrackSummary.initScreens` | `0x0600088F` | `0x24741C` | — | `81ac29f5931d811170b5d8dfbca0336e6d9a47471d3c6c74cccd3a3c7fc9ce10` |
| `gaSaveGame.updateSongDifficulty` | `0x06001204` | `0x2F73E8` | — | `0a0d917caf81f3a3207bb72501e463e9b63f11b540b7a65fa580aaa55bfc27a1` |

- **`analyse`:** Copies input samples into a vector and calls `analyse_volume` (`+0xCC`), `analyse_rhythm_2013` (`+0x125`), and `adjustBpm` (`+0x17C`). No standalone peak-normalization pass on incoming PCM was found in this sequence.
- **`analyse_volume`:** At body `+0x3D1`, loads `10.0` and `-5.0`, calls `Pow`, then calls `Sqrt` at `+0x3EE`, yielding an RMS threshold of `sqrt(10^-5) ≈ 0.00316228` (`-50` dB relative to amplitude `1.0`). Frame RMS determines start/end crossings stored at `+164`/`+168`; a vector erase at `+0x58F` trims raw PCM after `+168` before rhythm extraction.
- **`analyse_rhythm_2013`:** Configures Essentia `RhythmExtractor2013` with method `degara`, `minTempo = 80`, and `maxTempo = 208` (constants verified at body `+0x46` / `+0x61`), normalizing ticks to the first surviving beat.
- **`normaliseBeatVols`:** Subtracts the minimum beat transient volume, divides by range when positive, and clamps to `[0, 1]`.

---

## 199-to-200 BPM Half-Time Discontinuity

`gaAudioAnalysis.adjustBpm` recomputes BPM as `(beatCount - 1) * 60 / (last - first)` when at least two beats exist, compares against double `100` at body `+0x86`, and multiplies by float `2` (`+0x9A..+0x9F`) **only when BPM is below 100**, inserting intermediate midpoint beat positions. It leaves values `>= 100` unchanged.

`gaTrackSummary.initScreens` reads `gaTrackGen + 180`, clamps tempo to `[100, 180]` (constants verified at body `+0x130D` `100`, `+0x1323` `180`, `+0x133F` `80`), computes `T = (clampedTempo - 100) / 80`, averages the per-record value at `+8` in the 24-byte-stride vector at `gaTrackGen + 240`, passes it through `deadZone(0.2, 0.8)` to get normalized intensity `L` in `[0, 1]`, and scores stars via:

```text
stars = round_half_up(1 + 4 * T * (0.75 + 0.25 * L))
```

### Arithmetic Boundary Model (Assuming Half-Time Detection)

If a song is detected at half its musical tempo (for example due to `maxTempo = 208` favoring sub-octave candidates), crossing 200 musical BPM pushes the raw estimate across the 100 BPM threshold:

| Intended BPM | Assumed Detected BPM | Original Corrected BPM | Star Range (`L` in `[0, 1]`) |
| ---: | ---: | ---: | ---: |
| 190 | 95 | 190 | 4–5 |
| 199 | 99.5 | 199 | 4–5 |
| 199.9 | 99.95 | 199.9 | 4–5 |
| 200 | 100 | 100 | 1 |
| 201 | 100.5 | 100.5 | 1 |
| 208 | 104 | 104 | 1 |
| 210 | 105 | 105 | 1 |
| 220 | 110 | 110 | 1–2 |
| 240 | 120 | 120 | 2 |

- **Caveats:** A correctly detected 200 BPM signal stays 200 BPM in `adjustBpm` and saturates `T = 1` in `initScreens` (no integer overflow or modulo wrap occurs; `updateSongDifficulty` stores an `int32`). Even above 180 BPM, low section/volume score `L` can still yield 4 stars rather than 5.
- **Design constraints:** Raising the 100 BPM threshold globally would falsely double genuinely slower 100–150 BPM tracks; changing only the star label would leave the beat grid and track geometry unchanged. A controlled intervention requires opt-in per-track half/normal/double overrides regenerating through the native analysis pipeline and distinguishing modified beat grids in cache/ghost/leaderboard identity.

---

## Six-Star Difficulty Feasibility

Extending confirmed 200+ BPM tracks to a sixth star requires coordinated changes across detection, rating, UI ownership, and track identity rather than a visual label change alone:

- **Tracker bounds:** `analyse_rhythm_2013` caps `maxTempo` at `208`; embedded tracker support above 208 BPM is unverified.
- **UI storage limit:** `gaTrackSummary.initScreens` allocates filled/empty star controls using sprite IDs `89` / `90`. Five consecutive owning pointers start at object `+476` (body `+0x15C2` = `476`, `+0x1684` = `ldc.i4.5`, advancing `+4` bytes per iteration). Raising the loop bound to 6 without allocating separate storage would overwrite adjacent fields.
- **Save storage:** `gaSaveGame.updateSongDifficulty` writes an integer via `stind.i4` at body `+0xBC` into record `+192` (stride `200`) before calling the song-cache writer. Six is representable at write time, though downstream cache readers, sorters, filters, and server consumers have not been audited for values > 5.
- **Gameplay distinction:** A sixth star alone does not alter beat positions, road geometry, pace speed, or vehicle physics. Legacy 1–5 star ratings should remain stable, reserving 6 stars for opt-in confirmed 200+ BPM tracks meeting a documented intensity threshold and re-tested across UI scales, menu cleanup, and track generation.

---

## Mastered Volume Attenuation vs. Tempo Detection

Player anecdotes suggest lowering a mastered track's volume in an audio editor improves Riff Racer BPM detection. Inspection of `Game.exe` and controlled upstream Essentia tests show that **gain attenuation does not fix dynamic compression or clipping**, though `Game.exe` does contain an amplitude-sensitive trim step:

- **Upstream Essentia invariance:** Public `BeatTrackerDegara` computes complex spectral differences and `TempoTapDegara` normalizes onset strengths by their maximum, so positive constant gain cancels out in ideal linear arithmetic. [Audacity Amplify](https://manual.audacityteam.org/man/amplify.html) scales samples without restoring transients lost to mastering compression or clipping (unlike [Compressor](https://manual.audacityteam.org/man/compressor.html) or [Clip Fix](https://manual.audacityteam.org/man/clip_fix.html)).
- **Game-side amplitude trim:** Because `analyse_volume` trims raw PCM at the fixed `-50` dB (`~0.00316228`) RMS threshold before invoking `analyse_rhythm_2013`, attenuating a track can shift start/end trim points (and an editor export to 44.1 kHz can accidentally bypass the historical high-rate FLAC bug, or alter sample rate, channel selection, lossy compression, and cache ID).

### Controlled Upstream Essentia Results (`2.1b6.dev1438` / NumPy `2.5.4`)

Mono float32 at 44,100 Hz; `RhythmExtractor2013(method="degara", minTempo=80, maxTempo=208)`; 36-second segments tested across five power-of-two gains (`1, 1/2, 1/4, 1/8, 1/32`; 20 runs) and six dB steps (`0, -3, -6, -12, -18, -30` dB; 24 runs):

| Input (44.1 kHz Mono) | Unattenuated BPM | Beat Count | Max Tick Shift Across Exact-dB Gains | Notes |
| :--- | ---: | ---: | ---: | :--- |
| Synthetic 120 BPM kick/hat/tone | `119.997597` | 71 | `0` s | Peak/RMS preserved under attenuation |
| Synthetic hard-clipped (`clip(6*x, -0.98, 0.98)`) | `119.990150` | 71 | `0` s | Peak/RMS dropped from `18.8369` dB to `6.7078` dB; attenuation did not restore transients |
| Bundled `17sjwbbsrv.mp3` (10 s+36 s, SHA-256 `ae7cfff2...8188759ff0`) | `130.027420` | 77 | `0` s | All 11 gain runs identical |
| Bundled `2dtfp983bd.mp3` (10 s+36 s, SHA-256 `869533e5...265a0f390`) | `125.589973` | 60 | `0.011610` s | Max BPM delta `0.0000152588`; no tempo repair |

*Artifact hashes (excluded from distribution):* results power-of-two `1e21e2644de29b13f19450fd85b695c3b86ac77aacf008ac0ac63b1b39000de0`, exact-dB `0f72f917ae87204849332011d4b905126810d53ced52ed137a1c1666b41d5963`; probe scripts `b19a83bce0d0e0afc6d13a420fcff88ad9bc3221d941d17ab67b06e558d1133a` and `eaf900d29dca0c0c2a723d6d4698f12e771a763ecf1003be74b73bd60b8e8e43`.

---

## ReDAT Track-Generation Recovery Status

`ReRiff-DAT` (`ReDAT`) is a standalone Rust engine generating Riff Racer `.dat` analysis caches, coordinated alongside the `RiffRacer` (`decomp` branch) and `ReRiff` repositories. Its two ledgers are strictly separate from `RiffRacer` byte-matching coverage (`5,374 / 8,635,392` Tier-1 bytes; `177,964 / 8,635,392` legacy assembly ledger in that report, with `0` matched blocks in SBic `0x85D700`–`0x85EF00` or Degara `0x7F2000`–`0x890000`):

- **Byte exactness:** `0 / 25` (`0.0000%`) whole-file equality on the bundled stock DAT set; `425 / 425` (`100.0000%`) byte-identical decode/encode round-trip across stock and user caches (v18 envelope, zlib streams, JSON key order, `%f` six-decimal formatting).
- **Behavior-validated reimplementation (`reriff-dat status`):** **6 validated, 4 partial, 0 unresolved of 10** stages (`60.0000%` strict; `80.0000%` weighted with `partial = 0.5`).

### Pipeline Stages Recovered vs. Open Gaps

| Stage | Status | Recovered Details & Parity |
| :--- | :--- | :--- |
| **Volume, RMS, and trim** | Validated (exact) | Centred `FrameCutter(frameSize = sampleRate/4, hop = 256)` (`11,025`-sample centred frames, zero-padded ends); `sqrt(double(float(10^-5)))` RMS threshold; `f32` time accumulation; trailing cut `int(double(end) * float(sampleRate))`. `FadeDetection` (`cutoffLow 0.2`, `cutoffHigh 0.85`, `minLength 3.0`) unused by DAT path. Reproduces `+164`/`+168` to `0.0` float difference across 3 captured generations (`DMLLSlzAhN`, `SaCoRLuRZ7`, `1D6oCx3OyU`). |
| **Feature matrix** | Validated (exact on capture) | `generateFeatureMatrix` (`0x06000EA8`, RVA `0x2C6D8C`): zero-centred 2048/1024 `FrameCutter`, `blackmanharris62` normalized by `2/sum(abs)`, power spectrum, 40 Slaney mel bands `0..11000` Hz normalized per band, `20*log10` clamped at `-180`, orthonormal DCT-II keeping 8 coefficients, preallocated `(samples >> 10) + 5` matrix with zero tail. Max error `0.000366` on captured `8x8080` matrix. |
| **SBic sections** | Validated (exact on capture) | `analyse_sections` (`0x06000EAE`, RVA `0x2C753C`) and native SBic (`0x85D730` change search, `0x85DB60` compute, `0x85E610` configure, `0x85E870` delta BIC, `0x85EA70` log determinant, `0x85EC50` subarray). Params: `size1=300, inc1=60, size2=160, inc2=16, minLength=258`. Log determinant is a per-feature log-variance sum with `-5.0` floor. Retry (`num8=int(end/180*10)`, `num9=int(end/180*6)`, initial `cpw=5`, `*2` if above `num8`, `*0.75` if below `num9`, `up=1.5`, max 3 computes); post-process (`index*1024/sr`, drop `<12.5` s and `>end-10` s, subtract `first_beat`, prepend `0`, snap to bars). All 8 calls and 3 retry sequences match (`Decomp/recovered/managed/sbic_sections.cpp`, ReDAT `src/dsp/sbic.rs`). |
| **Rhythm & `adjustBpm`** | Partial | `analyse_rhythm_2013` (`degara`, `80`–`208`); ReDAT uses independent Davies/Degara implementation. Native Degara/onset entry points remain unresolved. `adjustBpm` midpoint record copy vs. native clearing has no final DAT effect because later stages overwrite. |
| **Bars, snapping, loudness** | Validated / Partial | Bar selection every `time_signature`-th beat from `first_bar` (validated on all 25 bundled DATs, phases 0–3, signature 4); nearest-bar snap with strict-`<` tie behavior; section loudness and beat-span volumes use `(max, 0.3)` floor + rank scaling (within `~5e-7` on captured *LiSA* DAT). `estimateBarGrid` phase/tie behavior remains unvalidated against an oracle. |
| **Serialization** | Validated | Byte-exact codec on `425 / 425` blobs. |
| **Procedural level gen (`gaTrackGen`)** | Unresolved | IL decompilation only; no validated recovered source for entity placement or difficulty rules. |

- **Corpus parity after centred-frame volume recovery:** Bundled 25 tracks: `25/25` within 2 BPM, median beat F@50 ms `1.000`, median beat-volume correlation `1.000`. User 282 tracks: `274` within 2 BPM, `281` within 5 BPM, median span delta `0.012` s, median F@50 ms `1.000`, median volume correlation `1.000`. Song `5iRYYlaREP` straddles the 100 BPM doubling threshold (stock `100.082`, compat `199.93`), and a minority retain a native 2.0.1 beat-phase offset (`F50 ≈ 0.003`).
- **Analysis-dump diagnostic (`codex/analysis-dump`):** ReRiff commits `3d3d6e2` (`SectionTrace.cs`, `TempoTrace.cs`) and `dfb1b17` (`reports/ANALYSIS-DUMP-HANDOFF.md`) on `codex/stabilization` (`88cdce3`), installed helper SHA-256 `2ef0e30c...17cfe9` (pre-diagnostic `6d1effbe...17323`), built with `/delaysign+`. Native calls require explicit x86 `mov ecx,[esp+4]` thunks rather than `ThisCall` delegate marshaling (which crashed inside `SBic::compute`); dumps write `section-*.txt/.f32`, `segments-*.txt`, and `final-*.txt` under `<game>/analysis-dump/`.
- **Merged recovery commits:** `decomp` campaign 1 (`c4efc60` feature matrix, `b92a588` SBic, `7c3a2f7` rhythm, `03da536` volume/bars) and focused campaign (`d4c2c2d` volume/trim, `1448f62` Degara map, `61dbb5b` bars validation); ReDAT (`cb1d55c` SBic + MFCC, `251f75b` centred frames, `462e7c3` parity docs, `6802b81` `status` ledger, `050d4ef` ignore build dirs).
- **Highest-value open gaps:** (1) native Degara/onset tracker and beat phase, (2) MP3/Ogg decoder and resampler parity (~1 s bundled section-start residual), (3) `estimateBarGrid` phase/tie validation, (4) `adjustBpm` midpoint fields, (5) native SBic/MFCC ABI and assembly, (6) `gaTrackGen` procedural placement.

---

## See also

- [Home](Home)
- [Research Index](Research)
- [Decomp Overview](Developer-Decomp)
- [Decomp Recovery Tiers](Research-Decomp-Recovery-Tiers)
- [Audio Analysis, M4A, and FLAC](Research-Audio-Analysis-M4A-and-FLAC)
- [Track Strips and Rendering](Research-Track-Strips-and-Rendering)
