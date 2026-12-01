> [Research notes](Research) · Audio, fonts and rendering
>
> Repository paths refer to `Aftonstjarna/ReRiff` at `reriff/main`.

# Half-time correction explains a possible 199-to-200 BPM star discontinuity

Investigated November 13, 2026. Original-byte inspection and an arithmetic
boundary model, not a runtime reproduction of a specific affected song. No
installed files or saved tracks changed; no matching reconstruction credit.

## Finding

The original game doubles detected tempo only when it is below 100 BPM. If a
song is detected at half its intended musical tempo, this creates the reported
boundary naturally: 199/2 = 99.5 is doubled to 199, whereas 200/2 = 100 is left
at 100. The original rating maps 100 BPM to one star. This is a discontinuous
tempo correction, not evidence of integer overflow or modulo arithmetic.

The distinction is conditional: no evidence here proves that every song above
199 is detected at half-time, or that any particular user's file takes this
path. A correctly detected 200 BPM signal does not become 100 in adjustBpm.

## Original provenance and byte checks

Reference: configured unmodified Steam depot 351991/build 1687655/manifest
8951408038967536554, Game.exe 8,635,392 bytes, SHA256
`2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`.
The RiffRacerDecomp project and ReRiff's hash-identified original IL survey
were consulted. Original full method bodies were rehashed against the existing
preservation inventory, with critical threshold constants independently checked
in depot EXE bytes. Offsets below include the fat method header.

| Method | Token | RVA | Original complete-body SHA256 |
| --- | --- | --- | --- |
| gaAudioAnalysis.adjustBpm | 0x06000EC6 | 0x2C1450 | c2fd77bcf026aeef29eea8133c1227dee27f7c16b83379d8f7099cc3571e3396 |
| gaTrackSummary.initScreens | 0x0600088F | 0x24741C | 81ac29f5931d811170b5d8dfbca0336e6d9a47471d3c6c74cccd3a3c7fc9ce10 |
| gaSaveGame.updateSongDifficulty | 0x06001204 | 0x2F73E8 | 0a0d917caf81f3a3207bb72501e463e9b63f11b540b7a65fa580aaa55bfc27a1 |

`adjustBpm` first recomputes BPM as `(beatCount-1)*60/(last-first)` when there
are at least two beats. It compares against double 100 at body +0x86, branches
around correction for BPM >=100, and multiplies by float 2 at +0x9A..+0x9F
otherwise. Its original correction also doubles the beat vector by inserting
intermediate beat positions; it does more than change a displayed BPM value.

`initScreens` reads gaTrackGen +180, clamps the tempo to 100..180, and computes
`T=(clampedTempo-100)/80`. Checked constants are at body +0x130D (100), +0x1323
(180) and +0x133F (80). It averages the per-record value at +8 in the vector
at gaTrackGen +240 (24-byte stride), passes that through deadZone(0.2,0.8),
then calculates the rating. For finite ordinary values and normalized result
`L` in [0,1], the formula is:

```text
stars = round_half_up(1 + 4*T*(0.75 + 0.25*L))
```

The saving method accepts/stores an integer difficulty; this inspected path
does not establish a byte-sized star overflow at 200 BPM.

## Arithmetic boundary results

Assuming half-time detection, with normalized volume ranging from 0 to 1:

| Intended BPM | Assumed detected BPM | Original corrected BPM | Star range |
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

The original rating also depends on the volume-derived term: even a correctly
recognized high tempo does not guarantee five stars in every case. Raising
tempo above 180 saturates the tempo term rather than wrapping it downward.

The separate original rhythm configuration requests Degara minTempo 80 and
maxTempo 208, as byte-checked in LOUDNESS-AND-TEMPO-CLAIM.md. That search range
can encourage alternative tempo interpretations above its maximum, but it does
not itself prove an exact 200 BPM algorithm limit.

## ReRiff correction design

An opt-in per-track half/normal/double tempo correction is a controlled first
intervention. Reuse the original beat-adjustment behavior for confirmed
half-time detections, regenerate through the native analysis/track pipeline,
and save the resulting difficulty through the original cache update path.
Changing only the star label would leave the underlying beat grid/track intact.

Automatic improvement requires evaluating normal/double/half candidates with
rhythmic evidence or a trusted per-song BPM override. Blindly raising the
100-BPM correction threshold would wrongly double genuinely slower songs.
Blindly changing maxTempo also does not resolve metrical ambiguity; supported
bounds of the embedded tracker need separate verification. Reusing the original
beat insertion code requires a guarded integration preserving its allocation,
ABI, lifecycle and exception behavior, not a guessed call into its middle.

Track/analysis identity must distinguish an intentionally regenerated beat grid
where existing cache/leaderboard/ghost data would otherwise refer to different
geometry. This note implements no such patch and makes no compatibility claim.

For confirmation, capture one affected file's raw tracker BPM, final adjusted
BPM, beat intervals and stored stars from a fresh scan. A 200+ musical BPM file
ending around 100–120 BPM would support this mechanism. If the game actually
stores 200+ while displaying one star, investigate a separate rating/data path.

Local ignored evidence: `build/bpm-200-discontinuity/evidence.json` contains the
full method hashes and model rows. The model validates the arithmetic consequence
of the inspected branches, not actual-song behavior or full reconstruction.
