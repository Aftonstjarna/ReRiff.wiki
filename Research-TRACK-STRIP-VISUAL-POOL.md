> [Research notes](Research) · Audio, fonts and rendering
>
> Repository paths refer to `Aftonstjarna/ReRiff` at `reriff/main`.

# gaTrackStrip constructor and visual pool

Original reference: supported 8,635,392-byte `Game.exe`,
SHA-256 `2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`,
image base `0x400000`. RVAs below are from that file. The method bodies were
read directly from the PE with `dnfile`/`dncil` and cross-checked with
`ilspycmd -il` 9.1.0.7988; the decompiler's `Module.cs` was used only as a
readability aid.

## Verified original facts

### Method and fields

- `gaTrackStrip.{ctor}`: MethodDef token `0x060009EA`, row 2538, RVA
  `0x271E78`, file offset `0x271278`.
- Header: 12-byte fat header, flags `0x300B`, maxstack 5, code size `0x1E89`,
  local signature token `0x11000A45`, 94 exception-handler clauses, complete
  body size `0x276C`.
- `gaTrackStrip` is 424 bytes. Relevant fields:
  - `+152`: `std.vector<gaTrackStrip::block>` begin; block stride 88.
  - `+164`: `std.vector<elSSP<elVisual3d>>` begin; element size 4.
  - `+176`: `std.vector<gaTrackStrip::blockPoolFlags>` begin; element size 8.
  - `+188`: `int` next visual-pool index.
  - `+212`: `int` strip type.
- A `gaTrackStrip::block` stores the visual-pool index at `+80`; its `+76`
  float is the segment/progress value used by `tickBlocks`; `+84` and `+85`
  are the two placement flags.
- `gaTrackStrip::blockPoolFlags` is 8 bytes and, for the type 8/9 building
  path, is written as: `+0` bool `isDouble`, `+1` bool `alignToTrack`,
  `+2` bool `forceUp`, `+4` int `isLong` (0 or 2).

### The original pool is 64 slots

The constructor resizes and fills the pool in the branch taken by strip types
8, 9, 10, 11, 12 and 13. The three size sites are:

```text
IL_1340  1f 40              ldc.i4.s 64
IL_1342  28 11 0a 00 06     call 0x06000A11  std.vector<elSSP<elVisual3d>>.resize
IL_1347  11 16              ldloc.s 22
IL_1349  1f 40              ldc.i4.s 64
IL_134B  28 15 0a 00 06     call 0x06000A15  std.vector<blockPoolFlags>.resize
IL_1BF6  1f 40              ldc.i4.s 64
IL_1BF8  3f 55 f7 ff ff     blt  IL_1352    ; fill loop bound
```

So the original pool is **64**, not 127. 127 is only the largest value
encodable by the two-byte `ldc.i4.s` opcode and is a ReRiff patch, not original
behavior.

The fill loop starts at IL_1352 and, for each index:

1. Allocates a 148-byte `elVisual3d` from the fixed allocator
   (`0x0400175A`).
2. Chooses a model token by type:
   - type 10: finish line, tunnel, checkpoint hoops;
   - type 13: distant circular buildings;
   - types 11/12: turbine/billboard entries for the first 32 indices;
   - default (types 8/9): `genre/%s/buildings/%s`, selected by
     `index % array-entry-count`, and writes the four `blockPoolFlags`
     fields from the entry's `isDouble`, `isLong`, `alignToTrack` and
     `forceUp` values.
3. Assigns the shader from `gaTrackManager` field `0x0400097B` (the pool
   shader is element 284 of that singleton).
4. Calls `elVisual.setVisible(visual, false)` and
   `elVisual3d.setCullable(visual, false)`.
5. Registers the visual with `elViewport.addContent` and
   `gaGame.addContentToAll(visual, true)`.

### Pool-index assignment

`gaTrackStrip.spawnNewBlockSegment` (token `0x060009F3`, RVA `0x26F508`)
assigns the block's `+80` index from `strip+188`, then advances:

```text
strip+188 = (index + 1) % visualCount
```

where `visualCount` is `(visualVectorEnd - visualVectorBegin) / 4`.
`gaTrackStrip.tickBlocks` (token `0x060009F4`, RVA `0x26C434`) later uses the
same index to select the visual, set its matrix and toggle visibility. This is
why the pool size directly bounds how many distinct track segments can exist at
once: when the index wraps, two blocks share one visual.

### Original retirement behavior

`gaTrackStrip.tickBlocks` initializes its `num2` local to `-1`, records the
index of the last block that moved behind the current progress, and erases the
range `[begin, begin + num2)` with
`std.vector<gaTrackStrip::block>.erase` (token `0x06000A0E`, RVA `0x26B3A4`).
The guard is at IL_1E4 (RVA `0x26C624`):

```text
IL_1E4  11 08        ldloc.s 8       ; num2, last retired index or -1
IL_1E6  15           ldc.i4.m1
IL_1E7  2e 33        beq.s   IL_21C  ; skip erase when num2 == -1
IL_1E9  ...          erase path
IL_21C  7e 7b 09 00 04  ldsfld gaTrackManager instance
```

This is the original rolling-window behavior; blocks behind the current
progress are intentionally removed.

## ReRiff runtime observations (intentional mod work)

These are not claims about original behavior.

- Original 64-slot pool; ReRiff first raised the three constants to 127 with
  in-place `ldc.i4.s` patches. Live traces then showed the full-track prewarm
  needs **323 blocks for type 9** and **285-289 for type 8**, so 127 still
  overflows and recycles visuals.
- A separate experiment built four extra initialized strips per large strip,
  resized the original vectors to 635 entries and copied the extra
  `elSSP<elVisual3d>` handles plus `blockPoolFlags`. The trace reported
  `pool=635`, but the copied visuals did not render. The extra strips had
  registered their visuals through their own constructors; copying the
  4-byte handles into the original strip's vector did not transfer that
  ownership/registration. Treat "resize the vector and copy handles" as a
  negative result.
- A constructor-body relocation was generated from the original IL: the three
  `ldc.i4.s 64` sites become `ldc.i4 512` (`20 00 02 00 00`), all short
  branches are widened to long form, and all 94 exception clauses are
  remapped. The generated body has code size `0x211D`, total size `0x2A00`,
  SHA-256
  `513761cb80ef79b0d5683fd2024f02f39f829e7c4a26a66f49eefc2d4a9a8368`
  (supersedes the earlier `1d55729b...` body). It is installed by redirecting
  the MethodDef RVA field at file offset `0x62E894` / RVA `0x62FC94` to an
  executable copy. This redirect is pending in-game validation; it only takes
  effect if the CLR has not already JIT-compiled the original constructor.
- **Exception-section correction:** the fat EH section's `DataSize` field
  includes its own 4-byte header. For 94 clauses the field is
  `4 + 94 * 24 = 2260` (`41 D4 08 00`), matching the original body at RVA
  `0x274510`. The first generated body wrote `2256`; that passed `dncil`'s
  loose `size // 24` parse but produced a managed exit at song load before the
  race. The corrected body uses 2260 and re-parses with 94 clauses. Do not
  validate a relocated fat EH section with integer division alone.
- ReRiff's current retention patch replaces the two bytes of `ldloc.s 8` at
  RVA `0x26C624` with `15 00` (`ldc.i4.m1; nop`) so the guard compares
  `-1 == -1`, skips the erase and leaves the IL evaluation stack balanced.
  It is applied before the first race tick. This is a deliberate mod change.
- ReRiff's per-frame strip pass also forces every block visual visible
  (`visual+20 = 1`, visibility mask `visual+128 = 0x0FFF`). That forcing is a
  mod feature, not original culling behavior.

## Validation history

- First 512-slot relocation attempt (blob `1d55729b...`): installed and reached
  `Track ctor relocated: RVA 00271E78 -> ...`, then `Game.exe` exited with
  code 1 during song load, before the leaderboard/race. No managed exception
  text was logged. The EH `DataSize` field was 2256 instead of 2260; that is
  the current primary suspect.
- Corrected body (blob `513761cb...`) writes 2260 and is installed with a
  `[graphics] track_pool_512` switch (default true). Re-testing in-game is
  pending.

## Remaining uncertainty

- Whether 512 slots cover the longest supported tracks; 323/289 are the two
  large observations on the tested track.
- Whether the MethodDef RVA redirect is observed by the CLR on every load, or
  whether the constructor can already be JIT-compiled before the mod's startup
  hook. The mod guards the prewarm by checking the actual vector length and
  skips rather than overflowing a 127-slot pool.
- Whether extending every type 8-13 constructor to 512 visuals has a material
  load-time or memory cost on the largest tracks.
- The exact ownership semantics of `elSSP<elVisual3d>` when handles are copied
  between strips; the 635-slot experiment suggests registration is not carried
  by the handle alone.
- Behavior for strip types 0-7, which do not use the constructor's 64-slot
  branch and were not part of this measurement.

## ReRiff provenance

- Source: `ExperimentalMenu/race_culling.h`,
  `ExperimentalMenu/gaTrackStrip_ctor_blob.h`,
  `ClientConfig/NativeReelBridge.cs`.
- ReRiff commits: `6ec4996` (relocated 512-slot constructor) and `5dbeab3`
  (balanced retention patch), on the experimental livery branch.
- Runtime logs: `logs/ReRiff-game.log`, per-strip lines
  `Culling strip type=... pool=...` and
  `Photo mode visual prewarm: ... pool=...`.
- Original-method extraction: `dnfile` + `dncil` over the hash-verified
  `Game.exe`; the relocation script and blob are build-time research tools,
  not shipped game code.

## November 22 follow-up: relocation, road mesh and detail limits

Further runtime work on the same supported `Game.exe` established these
original-behavior facts and ReRiff boundaries:

- A MethodDef RVA moved outside the mapped image is rejected by the CLR. The
  symptom at song load is `BadImageFormatException: Method has zero rva` from
  `gaTrackManager.load` at the call to `gaTrackStrip.{ctor}`. A relocated
  constructor body must be placed at an in-image zero window. The `.data`
  virtual tail at RVA `0x7C9200..0x7FFFC0` contained usable zero windows on the
  tested image; the body was placed at `0x7FD5B8`. The field is still the
  MethodDef RVA at file offset `0x62E894` / RVA `0x62FC94`.
- The fat EH section's `DataSize` includes its own 4-byte header. For 94
  clauses the value is `4 + 94 * 24 = 2260` (`41 D4 08 00`), not 2256. The
  smaller value survives `dncil`'s integer division parse but fails at CLR
  load.
- `gaTrackStrip+256` is a single `elVisualCustom` road/zone mesh. Its vertex
  vector is at `+156` (40-byte vertices), triangle vector at `+168` (12-byte
  triangles). `elVisual.setContextDirty` (native RVA `0x53580`) must be called
  after prewarming before the mesh is uploaded. The routine walks the visual’s
  `+0xc` chain; a stale entry can fault, so mark only the target visual by
  temporarily clearing `+0xc`.
- `gaTrackStrip.tick` writes two four-float windows into the custom mesh’s
  `elVisualShader` at `+1576/+1580` and `+1584/+1588` (sampled across the
  track), plus a colour near `+1604`. They are live-window/fade controls.
- The constructor’s 2088-vertex road ring is a live-window budget, not the
  full track. The full road has about 4090 blocks (about 36810 vertices and
  65440 triangles on the tested track). Enlarging that single ring to 8192
  made the road disappear because the custom-mesh render context did not cover
  the larger triangle set.
- Splitting the full surface into exact contiguous vertex/triangle slices does
  render the whole surface. Chunk buffers must use the game’s own
  `MSVCR120.dll` `operator new` (`??2@YAPAXI@Z`, IAT RVA `0x52D4B4`) so the
  game’s vector destructor can free them.
- The white edge/lane details are part of the road texture and custom mesh,
  not separate rail geometry. The `misc/scroling_sign/scrolling_base_*` and
  `scrolling_glow_*` models are separate `elVisual3d` objects created eight at
  `+268` and eight at `+300`. They are not updated by `gaTrackStrip.tick`;
  they belong to the manager’s live-window sign/detail state. Extra chunk
  strips therefore do not reproduce them over the far track. The far road’s
  texture pattern also differs by track position, so the full surface exposes
  the game’s actual far-track texture section.
- ReRiff shelved the culling/photo prewarm experiment after this point:
  `client.ini` uses `disable_culling=false` and `track_pool_512=false`, leaving
  the original live-window renderer and culling active until the sign/detail
  state can be recovered further.

The findings above are runtime observations and decompilation evidence. They do
not claim a matching source rebuild or additional matching-byte coverage.

## November 23 follow-up: ahead scrolling signs via side type-6 strips

The padded-vector conversion of `gaTrackStrip+268/+300` was shelved because
those arrays are destroyed as eight inline `elSSP<elVisual3d>` handles and are
read positionally by `gaTrackStrip.tickScoreZone`. Converting them to
`std::vector` control blocks would require coordinated destructor, EH-cleanup
and `tickScoreZone` IL changes. The implemented alternative keeps the original
type-6 strip untouched and adds independent side strips.

### Facts used

- The 8 base and 8 glow signs are created only in the `case 6` branch of
  `gaTrackStrip.{ctor}`. They use the generic `misc/scroling_sign` models, so a
  side strip does not depend on the track's visual config after creation.
- `gaTrackStrip.tick` calls `tickScoreZone` only when the strip type is 6.
- `tickScoreZone` anchors its signs at `gaPaceMarker.getTimeForDisplay()`
  (`paceMarker+8`), then subtracts `2 * gaTrackGen[71]` per sign pair. The
  type-6 sign list is eight slots = four pairs / four zone distances.
- `gaPaceMarker.get()` is `((uint*)gaRaceManager)[1]`; `gaRaceManager` is the
  pointer already used by the pause check at RVA `0x7D6668`.
- `gaTrackGen[71]` is at `gaTrackGen+284`; `gaTrackGen[40]` (song seconds) is
  at `+160` and `gaTrackGen[70]` (track length) is at `+280`.
- The native bridge already exposes `gaTrackStrip.{ctor}` as
  `race_culling_strip_ctor` and `gaTrackStrip.tick` as
  `race_culling_strip_tick` for the visual prewarm.

### Implementation

- `race_culling_sign_create` allocates a 424-byte zeroed strip, calls
  `gaTrackStrip.{ctor}(strip, 6)`, then links the live type-6 strip's spline
  control blocks (`+64`, 72 bytes), `vector<bool>` (`+136`), and spawn state
  (`+216`, 16 bytes). The side strip is never destroyed; the shared control
  blocks are valid while the live strip is loaded.
- The side strip's counters at `+56/+60` are set to `-1` so `tick` skips its
  empty spawn loop.
- Each frame the side strip is ticked with the pace marker time temporarily
  shifted forward. `gaTrackGen[71]` is temporarily set to
  `stepDistance / 6` so the four sign pairs spread across the strip's slice
  of the forward window instead of clustering. Both globals are restored
  immediately after the tick.
- Only the sign visuals remain visible. The side strip's `elVisualCustom` at
  `+256` and the eight `elVisual2d` score-zone elements at `+332` are hidden
  with `elVisual.setVisible`; the signs get visibility mask `0x0FFF`.
- The number of side strips is `ceil(race_window_ahead / 64)` capped at four:
  tier 1 = 1 strip, tiers 2-4 = 2, tiers 5-7 = 3, tiers 8-10 = 4. Each strip
  uses a constant tier-1 slice (`64 * blockDistance`), so higher tiers cover
  more forward distance at the same sign density and with proportionally more
  work. Tier 0 installs no side strips.
- `blockDistance` is `trackLength / measuredBlockTotal`, recorded by the
  prewarm capture (`race_track_block_total`).
- Free look uses the window starting at the car. Photo mode centres the window
  on the camera's projected along-track offset:
  `dot(photoCameraPosition - carPosition, carForward)`, so the signs follow
  the photo camera instead of staying pinned to the car.

### Boundaries

- The side strips add visuals through `gaGame.addContentToAll` at creation.
  This assumes the engine viewports persist across races (the same assumption
  the existing road-chunk strips make). The strips are hidden between races.
- The ahead window is an approximation in world units derived from the
  measured block count; it does not evaluate the spline to invert the camera
  position exactly.
- In-game verification of sign rendering, photo-mode anchoring and per-tier
  cost is still pending.
