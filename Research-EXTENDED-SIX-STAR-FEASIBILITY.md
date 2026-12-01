> [Research notes](Research) · Audio, fonts and rendering
>
> Repository paths refer to `Aftonstjarna/ReRiff` at `reriff/main`.

# Extending confirmed high-tempo tracks to six stars

Investigated November 13, 2026. Feasibility and original-byte findings; no
six-star UI, tempo override, generation patch or installed-game change is
implemented by this note. This research earns zero reconstruction credit.

## Scope

The player's request combines recognizing genuine 200+ BPM, correcting half-time
detection, making harder tracks and displaying a sixth difficulty tier. These
need coordinated behavior. A sixth star alone does not change beat positions,
road geometry, pace speed or vehicle physics.

Reference: unmodified Steam depot 351991, build 1687655, manifest
8951408038967536554. Original Game.exe: 8,635,392 bytes, SHA256
`2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`.
RiffRacerDecomp and the hash-identified original IL survey were consulted.
See BPM-200-DIFFICULTY-DISCONTINUITY.md for the correction/rating method hashes.

## Original constraints established

- `gaAudioAnalysis.analyse_rhythm_2013`, token 0x06000EAF, RVA 0x2C5124,
  requests Degara minTempo 80, maxTempo 208. This does not provide unrestricted
  fast-tempo detection. Increasing the configured limit requires checking the
  actual embedded tracker's supported bounds, not assuming modern source limits.
- `adjustBpm`, token 0x06000EC6, RVA 0x2C1450, doubles only values below 100 and
  inserts intermediate beat positions. Thus a 200 BPM song detected at 100 can
  remain one star. That conditional failure must be handled before assigning a
  trustworthy high-tempo rating.
- `gaTrackSummary.initScreens`, token 0x0600088F, RVA 0x24741C, clamps the tempo
  contribution at 180 and computes a maximum five-star score, also weighted by
  a normalized section-derived value. Its complete preserved-body SHA256 is
  `81ac29f5931d811170b5d8dfbca0336e6d9a47471d3c6c74cccd3a3c7fc9ce10`.
- That same summary allocates filled/empty star controls using original sprite
  IDs 89/90. The five consecutive owning item pointers start at object +476.
  Original body +0x15C2 contains the integer 476, and +0x1684 is `ldc.i4.5`
  controlling the loop. These constants were independently checked in depot
  bytes after verifying the complete body hash. The loop advances its item
  pointer by four bytes each iteration. Do not assume another owning pointer
  slot is available just by raising the bound to six.
- `gaSaveGame.updateSongDifficulty`, token 0x06001204, RVA 0x2F73E8, accepts an
  integer and writes it with `stind.i4` at body +0xBC into record +192, stride
  200, then calls the original song-cache writer. Six is representable at this
  write point. That fact alone does not validate every cache reader, renderer,
  filter, sorting path or server consumer for six-star values.

## Recommended experimental behavior

Keep extended difficulty opt-in, retaining the original policy for existing
ordinary tracks. Resolve tempo independently from stars. Offer a trusted
per-track tempo or normal/double-time correction for ambiguous songs; reuse
the original native analysis and beat-adjustment lifecycle. Automatic candidate
selection can follow after affected-song tests. Do not globally double all
100–150 BPM detections, since many belong to genuinely slower songs.

Keep legacy one-to-five ratings stable and reserve six for confirmed 200+ BPM
tracks with a sufficiently high original section/intensity score. The precise
intensity threshold is a mod policy to document and validate, not an original
game fact. Fast BPM alone is not a guarantee of technical driving difficulty;
a future geometry-based rating would need original curve/jump/pace evidence.

Reuse native filled/empty star artwork and spacing. Extend UI ownership safely,
including cleanup/re-entry; do not overwrite the game's fixed five-item storage.
Audit summary and track-list presentation, sorting and any five-tier assumptions.
At every supported resolution and UI scale, ensure six stars fit at native size
without encroaching on text or other controls. Reuse original scrolling if a
new setting needs space rather than compressing existing menu entries.

Regenerate analysis and the road through the existing game generator when beat
positions change. Preserve original road safety/spacing and physical behavior;
do not promise that doubling beats necessarily doubles speed or obstacle count.
Keep altered generation distinguishable in cache/track identity so shared ghosts
and scores are not interpreted against different geometry. A rating-only
reclassification and a regenerated track have different compatibility effects.

## Required validation before enabling

Confirm an affected file's decoded sample rate, raw/final BPM, beat grid and saved
rating; verify full-time 200+ recognition separately from half-time correction.
Compare unmodified sub-200 tracks with extended mode off and on. Check saved
values after restart, native summary/list controls at relevant UI scales, and
repeated menu cleanup. Test short beat intervals through track generation and
an actual race, then verify cache/ghost/leaderboard identity handling. Do not
publish a six-star capability based only on a formula or UI fixture.
