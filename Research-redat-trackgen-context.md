> [Research notes](Research) · Research
>
> Repository paths refer to `Aftonstjarna/ReRiff` at `reriff/main`.

# ReDAT and track-generation recovery context (2026-12-01)

Durable context for ReRiff and its sister projects. This page is an index and
status record, not a matching-byte claim. Original reference throughout:
Steam depot 351991, build 1687655, `Game.exe` SHA-256
`2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`.

## Repositories and boundaries

- **ReRiff** — modding, integration and native-port project. The client helper
  build and the analysis-dump diagnostic live here.
- **ReRiff-DAT (ReDAT)** — standalone Rust engine producing Riff Racer `.dat`
  analyses. `/var/home/afton/.dev/ReRiff-DAT`.
- **RiffRacer decomp** — original-EXE recovery, branch `decomp`.
  `/var/home/afton/.dev/RiffRacer`.
- **agent-coordinator** — recovery queue, research inbox and certification.
  `/var/home/afton/.dev/agent-coordinator`.

Derived captures, feature matrices and commercial audio stay outside every
repository. The wiki is the durable index for the details below.

## ReDAT status: two separate values

`reriff-dat status` reads the tracked `status.json` ledger. The values are
deliberately independent:

**Byte exactness**
- Stock DAT whole-file equality: **0 / 25** (0.0000%) on the bundled stock set.
- DAT codec decode/encode round-trip: **425 / 425** (100.0000%) on the stock
  and user cache copy. The codec is byte-exact even when analysis values differ.

**Behavior-validated reimplementation**
- **6 validated, 4 partial, 0 unresolved of 10** defined stages.
- Strict: **60.0000%**; weighted with `partial = 0.5`: **80.0000%**.
- Validated: volume/RMS/trim, feature matrix, SBic sections, beat volumes,
  section loudness, DAT serialization.
- Partial: decode/resample, beat tracker, `adjustBpm`, bar grid/snap.
- `reriff-dat status --json` prints the ledger. `tests/status_ledger.rs` keeps
  counts and percentages consistent.

These are not the decompilation project's byte ledger and not an overall
port-completion percentage.

## What the track-generation recovery established

### Volume, RMS and trim (exact)
The game uses `FrameCutter(frameSize = sampleRate/4, hop = 256)` in centred
mode: each 11025-sample frame spans `center ± frameSize/2`, with the first and
last halves zero-padded. RMS is compared with
`float(sqrt(double(float(10^-5))))`; time accumulates through f32; the trailing
PCM is cut at `int(double(end) * float(sampleRate))`. FadeDetection parameters
are `cutoffLow 0.2`, `cutoffHigh 0.85`, `minLength 3.0`; its spans are not used
by the DAT path.

The recovered model reproduces captured `+164` (start) and `+168` (end) with
**0.0 float difference** on three generations. ReDAT now uses centred frames;
the previous start-aligned frames caused a ~0.127 s trim offset.

### Feature matrix (exact on capture)
`generateFeatureMatrix` (token `0x06000EA8`, RVA `0x2c6d8c`):
FrameCutter 2048/1024 zero-centred, `blackmanharris62` window normalized by
`2/sum(abs)`, power spectrum, 40 Slaney mel bands 0..11000 Hz each divided by
its sum, `20*log10` clamped at -180, orthonormal DCT-II keeping 8 coefficients,
and a matrix preallocated to `(samples >> 10) + 5` frames with a zero tail.
The captured 8x8080 matrix is reproduced with maximum absolute error
**0.000366** over the analysed frames.

### SBic sections (exact on capture)
Native SBic functions and the managed wrapper:
- `0x85D730` change search, `0x85DB60` compute, `0x85E610` configure,
  `0x85E870` delta BIC, `0x85EA70` log determinant, `0x85EC50` subarray.
- `analyse_sections` token `0x06000EAE`, RVA `0x2c753c`.
- Parameters: `size1=300`, `inc1=60`, `size2=160`, `inc2=16`, `minLength=258`.
- The log determinant is a per-feature log-variance sum with a `-5.0` floor,
  not a full covariance determinant.
- Retry: `num8=int(end/180*10)`, `num9=int(end/180*6)`; start `cpw=5`,
  multiply by 2 above `num8` (`down=0.75`), by `down` below `num9`
  (`up=1.5`), at most three computes.
- Post-process: `start = index*1024/sr`; drop `<12.5 s`; drop `> end-10 s`;
  subtract `first_beat`; insert a section at zero; snap to bars; measure
  loudness.
- All 8 captured calls and all three retry sequences reproduce exactly.
- Clean-room source: `Decomp/recovered/managed/sbic_sections.cpp`; ReDAT:
  `src/dsp/sbic.rs`.

### Rhythm (partial)
`analyse_rhythm_2013` creates `RhythmExtractor2013` with `method=degara`,
`minTempo=80`, `maxTempo=208`; ticks are normalized to the first surviving
beat. `adjustBpm` recomputes from first/last beat and doubles below 100,
inserting midpoint beats. Native tracker/onset entry points are unresolved.
ReDAT uses an independent Davies/Degara implementation.

### Bars, snapping and loudness (validated where stated)
Bar selection is every `time_signature`-th beat from `first_bar`; all 25
bundled DATs validate (phases 0-3, signature 4). Snapping chooses the nearest
bar with strict-`<` tie behaviour. Section loudness and beat-span volumes use
the `(max, 0.3)` floor and rank scaling. Captured LiSA loudness and beatVols
match the DAT to ~5e-7. `estimateBarGrid` phase estimation is still not
oracle-validated.

### Serialization (byte-exact codec)
425/425 stock and user blobs decode and re-encode byte-identically; version 18
envelope, zlib streams, JSON key order and `%f` six-decimal formatting.

## Parity after the volume recovery

- **Bundled 25:** 25/25 within 2 BPM; median beat F@50 ms **1.000**; median
  beat-volume correlation **1.000**.
- **User 282:** 274 within 2 BPM, 281 within 5; median span delta **0.012 s**,
  median F@50 ms **1.000**, median volume correlation **1.000**.
- `5iRYYlaREP` sits on the 100 BPM doubling boundary (stock 100.082, compat
  199.93).
- The remap from 276 to 274 within 2 BPM is metrical-decision noise, not the
  volume path.
- A minority retain a native 2.0.1 beat-phase offset (F50 ≈0.003) despite
  correct tempo and span.

## Analysis-dump diagnostic (ReRiff client)

Branch `codex/analysis-dump` in the `stabilization` worktree, based on
`codex/stabilization` at `88cdce3`:
- `3d3d6e2` adds `SectionTrace.cs` and `TempoTrace.cs`, wiring, and the build
  list.
- `dfb1b17` adds `reports/ANALYSIS-DUMP-HANDOFF.md`.
- Installed helper: `2ef0e30c3bb8903c15f43772a8ec32fe65da1c0dda663dda009388fa4717cfe9`.
- Pre-diagnostic helper: `6d1effbed761cc0de1c66e1659d235aa4e128bcd84fb767b5787e5e2f4417323`.
- Backup: `.bak/analysis-dump-20261130T224327Z/`.
- Build uses `/delaysign+` because Fedora OpenSSL refuses SHA-1 strong-name
  signing; CLR 4 does not verify strong names for full-trust assemblies.
- Native calls must use explicit x86 thunks (`mov ecx,[esp+4]`), not ThisCall
  delegate marshaling; the latter crashed inside `SBic::compute`.
- Dumps: `section-*.txt/.f32`, `segments-*.txt`, `final-*.txt` in
  `<game>/analysis-dump/`.

## Captured oracle (local only)

Three generations: LiSA - REALiZE (`DMLLSlzAhN`), Cult of Luna - Disharmonia
(`SaCoRLuRZ7`), Kansas - What's on My Mind (`1D6oCx3OyU`). The local bundle
`/tmp/opencode/redat-sbic-vectors/` holds the feature matrices, expected
segments, retry sequences and final sections. The consistency harness and
report are `/tmp/opencode/redat-consistency/`. None of this is committed.

## Decomp byte ledger (kept separate)

From `verification/source-coverage.json` and `verification/coverage.json`:
- Compiler-built matching high-level source: **5,374 / 8,635,392 bytes**
  (0.0622%); `.text` 5,374 / 5,421,056 (0.0991%).
- Assembly-level byte matches: **177,964 / 8,635,392 bytes** (2.0609%);
  `.text` 177,936 / 5,421,056 (3.2823%).
- The two rows overlap and must not be added. `whole_executable_compared` is
  false. Assembly is reference evidence, not certified source.
- The ledger contains **0 blocks** in the SBic range `0x85D700-0x85EF00` and
  **0** in the Degara lead range `0x7F2000-0x890000`. The level-generation
  analysis has no byte-matched spans yet.
- `gaTrackGen` and entity placement exist only as IL decompilation; no
  validated recovered source.

## Merged recovery commits

Decomp (`decomp`):
- `c4efc60` feature matrix, `b92a588` SBic sections, `7c3a2f7` rhythm,
  `03da536` volume/bars (first campaign).
- `d4c2c2d` volume/trim, `1448f62` Degara map, `61dbb5b` bars validation
  (focused campaign).

ReDAT:
- `cb1d55c` SBic + exact MFCC front end.
- `251f75b` centred-frame volume/trim.
- `462e7c3` parity documentation.
- `6802b81` `status` command and the two-value ledger.
- `050d4ef` ignore stream build directories.

## Open gaps, highest value first

1. Native Degara/onset tracker and its exact beat phase (the F50 tail).
2. MP3/Ogg decoder and resampler parity (dominates bundled section-start
   residuals at ~1 s).
3. `estimateBarGrid` phase and tie behaviour against original inputs.
4. `adjustBpm` midpoint records: the original clears the non-time fields;
   ReDAT copies them. No final-DAT effect because later stages overwrite.
5. Native SBic/MFCC ABI and byte-level assembly; current evidence is
   behavior-validated only.
6. Procedural level generation (`gaTrackGen`, entity placement, difficulty)
   is not recovered; only IL evidence exists.

Keep new findings in this wiki, not as untracked notes in the repositories.
