> [Home](Home) · [Engine Internals, Rendering, and Decomp Tiers](Research#engine-internals-rendering-and-decomp-tiers) · Track Strips and Rendering

# Track Strips and Rendering

IL inspection and runtime experiments on `gaTrackStrip` document the original 64-slot building visual pool, rolling-window retirement, road-mesh vertex ring limits, and ReRiff's shelved 512-slot pool vs. side type-6 scrolling sign strips.

| At a Glance | Details |
| :--- | :--- |
| **Category** | [Engine Internals, Rendering, and Decomp Tiers](Research#engine-internals-rendering-and-decomp-tiers) |
| **Verified Against** | Supported `Game.exe` (Steam depot 351991, build 1687655, manifest 8951408038967536554, 8,635,392 bytes, SHA-256 `2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`); `dnfile`/`dncil`/`ilspycmd -il` `9.1.0.7988` |
| **Key Addresses / Symbols** | `gaTrackStrip.{ctor}` (`0x060009EA`, RVA `0x271E78`), `spawnNewBlockSegment` (`0x060009F3`, RVA `0x26F508`), `tickBlocks` (`0x060009F4`, RVA `0x26C434`), `block::erase` (`0x06000A0E`, RVA `0x26B3A4`), `elVisual.setContextDirty` (`RVA 0x53580`), `gaRaceManager` (`RVA 0x7D6668`) |
| **Status** | Culling/photo prewarm (`disable_culling=false`, `track_pool_512=false`) shelved; side type-6 ahead-sign strips implemented in `ExperimentalMenu/race_culling.h` with live sign/photo-mode verification pending |

**Contents:** [Verified `gaTrackStrip` Layout and Methods](#verified-gatrackstrip-layout-and-methods) · [Original 64-Slot Visual Pool and Retirement](#original-64-slot-visual-pool-and-retirement) · [Constructor Relocation, Road Mesh, and Culling Limits](#constructor-relocation-road-mesh-and-culling-limits) · [Side Type-6 Scrolling Sign Strips](#side-type-6-scrolling-sign-strips) · [See also](#see-also)

---

## Verified `gaTrackStrip` Layout and Methods

`gaTrackStrip` is `424` bytes. `gaTrackStrip.{ctor}` (`MethodDef 0x060009EA`, row `2538`, RVA `0x271E78`, file offset `0x271278`) has a 12-byte fat header (`flags 0x300B`, `maxstack 5`, code size `0x1E89`, local sig `0x11000A45`, `94` EH clauses, complete body size `0x276C`).

| Struct / Field Offset | Type / Size | Meaning |
| :--- | :--- | :--- |
| `gaTrackStrip + 56 / +60` | `int` | Spawn loop counters (set to `-1` on side strips to skip spawn loop) |
| `gaTrackStrip + 64` | `72` bytes | Spline control blocks |
| `gaTrackStrip + 136` | `vector<bool>` | Strip boolean flags vector |
| `gaTrackStrip + 152` | `std.vector<gaTrackStrip::block>` | Active track blocks (`88`-byte stride) |
| `gaTrackStrip + 164` | `std.vector<elSSP<elVisual3d>>` | Pooled visual handles (`4`-byte elements) |
| `gaTrackStrip + 176` | `std.vector<gaTrackStrip::blockPoolFlags>` | Pool metadata (`8`-byte elements) |
| `gaTrackStrip + 188` | `int` | Next visual-pool index |
| `gaTrackStrip + 212` | `int` | Strip type (`6`, `8`–`13`, etc.) |
| `gaTrackStrip + 216` | `16` bytes | Spawn state |
| `gaTrackStrip + 256` | `elVisualCustom *` | Road/zone mesh (`+156` 40-byte vertex vector, `+168` 12-byte triangle vector; shader window floats at `+1576/+1580`, `+1584/+1588`, colour near `+1604`) |
| `gaTrackStrip + 268` / `+300` | `elSSP<elVisual3d>[8]` each | Inline arrays of 8 base + 8 glow `misc/scroling_sign` visuals (type `6` only) |
| `gaTrackStrip + 332` | `elVisual2d[8]` | Score-zone 2D visuals (type `6` only) |
| `block + 76 / +80 / +84 / +85` | `float` / `int` / `bool` / `bool` | Segment progress (`tickBlocks`), visual-pool index, two placement flags |
| `blockPoolFlags + 0/+1/+2/+4` | `bool/bool/bool/int` | `isDouble`, `alignToTrack`, `forceUp`, `isLong` (`0` or `2`) for types `8`/`9` |

---

## Original 64-Slot Visual Pool and Retirement

- **64-slot pool bound:** For strip types `8`–`13`, `gaTrackStrip.{ctor}` sizes both vectors to `64` and fills `64` visuals (`127` was an earlier ReRiff `ldc.i4.s` in-place patch, not original behavior):
  - `IL_1340` (`1f 40`): `ldc.i4.s 64` -> `std.vector<elSSP<elVisual3d>>.resize` (`0x06000A11`)
  - `IL_1349` (`1f 40`): `ldc.i4.s 64` -> `std.vector<blockPoolFlags>.resize` (`0x06000A15`)
  - `IL_1BF6` (`1f 40`): `ldc.i4.s 64` -> `blt IL_1352` fill-loop bound
- **Pool fill loop (`IL_1352`):** Allocates a `148`-byte `elVisual3d` (`0x0400175A`), selects model tokens (type `10`: finish/tunnel/checkpoint hoops; type `13`: distant circular buildings; types `11`/`12`: turbine/billboard for first `32` indices; types `8`/`9`: `genre/%s/buildings/%s` mod entry count + `blockPoolFlags`), assigns pool shader from `gaTrackManager` field `0x0400097B` (element `284`), hides/disables culling (`setVisible(..., false)`, `setCullable(..., false)`), and registers via `elViewport.addContent` + `gaGame.addContentToAll(visual, true)`.
- **Wraparound and retirement:** `spawnNewBlockSegment` (`0x060009F3`, RVA `0x26F508`) sets `block+80 = strip+188` and advances `strip+188 = (index + 1) % visualCount`. `tickBlocks` (`0x060009F4`, RVA `0x26C434`) moves/toggles each block's visual and erases retired blocks behind current progress (`[begin, begin + num2)`) via `std.vector<block>.erase` (`0x06000A0E`, RVA `0x26B3A4`) when `num2 != -1` at `IL_1E4` (RVA `0x26C624`).

---

## Constructor Relocation, Road Mesh, and Culling Limits

- **Full-track demand & negative handle-copy result:** Live traces showed full-track prewarm requires `323` blocks for type `9` and `285`–`289` for type `8`, overflowing `127`-slot pools. Resizing vectors to `635` and copying handles from four auxiliary strips failed to render because `elSSP<elVisual3d>` handle copies do not transfer constructor viewport registration.
- **512-slot constructor relocation:** ReRiff widened the three `ldc.i4.s 64` sites to `ldc.i4 512` (`20 00 02 00 00`) and long branches (`code 0x211D`, total `0x2A00`, SHA-256 `513761cb80ef79b0d5683fd2024f02f39f829e7c4a26a66f49eefc2d4a9a8368`, in `ExperimentalMenu/gaTrackStrip_ctor_blob.h`), redirecting MethodDef RVA (`file 0x62E894` / `RVA 0x62FC94`) into the `.data` zero tail (`RVA 0x7FD5B8` inside `0x7C9200..0x7FFFC0`; out-of-image RVAs throw `BadImageFormatException: Method has zero rva`).
  - **EH `DataSize` fix:** Fat EH `DataSize` includes its 4-byte header (`4 + 94 * 24 = 2260`, `41 D4 08 00` at original RVA `0x274510`). An earlier build (`1d55729b...`) wrote `2256`, passing `dncil` integer-division checks but causing `Game.exe` to exit with code `1` at song load.
- **Retention & road-mesh findings:** Replacing `ldloc.s 8` at RVA `0x26C624` with `15 00` (`ldc.i4.m1; nop`) skips `erase` while balancing the IL stack, and setting `visual+20 = 1` / `visual+128 = 0x0FFF` forces blocks visible. On `gaTrackStrip + 256`, the constructor's `2,088`-vertex road ring is a live-window budget (~`4,090` blocks / `36,810` vertices / `65,440` triangles on the tested full track); enlarging one ring to `8,192` made the road vanish, whereas splitting into contiguous vertex/triangle chunks allocated via `MSVCR120.dll` `operator new` (IAT `RVA 0x52D4B4`) and calling `elVisual.setContextDirty` (`RVA 0x53580` with `+0xc` cleared) rendered the full surface. White lane lines are baked into the road texture/mesh, while scrolling signs belong to manager state, so ReRiff shelved `disable_culling=false` and `track_pool_512=false` in `client.ini`.

---

## Side Type-6 Scrolling Sign Strips

To extend ahead scrolling signs without modifying `gaTrackStrip + 268/+300`'s inline `elSSP` destructors or `tickScoreZone` IL, `ExperimentalMenu/race_culling.h` adds independent side type-6 strips (`race_culling_sign_create`):

- **How it works:** Allocates a `424`-byte zeroed strip, calls `gaTrackStrip.{ctor}(strip, 6)` (`race_culling_strip_ctor`), links the live type-6 strip's spline (`+64`), `vector<bool>` (`+136`), and spawn state (`+216`), sets `+56/+60 = -1`, hides `+256` and `+332` while setting sign masks to `0x0FFF`, and ticks each frame (`race_culling_strip_tick`) with temporarily shifted `gaPaceMarker.getTimeForDisplay()` (`((uint*)gaRaceManager)[1] + 8`, `gaRaceManager` `RVA 0x7D6668`) and `gaTrackGen[71]` (`+284`, set to `stepDistance / 6`, restored immediately; `gaTrackGen[40]` = `+160`, `[70]` = `+280`).
- **Tier scaling & camera:** Installs `ceil(race_window_ahead / 64)` strips capped at `4` (tier `0`: `0`; tier `1`: `1`; `2`–`4`: `2`; `5`–`7`: `3`; `8`–`10`: `4`), each covering `64 * (trackLength / measuredBlockTotal)`. Photo mode centres the window on `dot(photoCameraPosition - carPosition, carForward)`.
- **Boundaries:** Side strips persist across races on `gaGame.addContentToAll` (hidden between races), approximate forward distance linearly rather than inverting the spline, and await live in-game verification of sign rendering, photo-mode anchoring, and per-tier cost.

---

## See also

- [Home](Home)
- [Research Index](Research)
- [BPM, Difficulty, and Track Generation](Research-BPM-Difficulty-and-Track-Generation)
- [Engine Startup, Frame, and Workers](Research-Engine-Startup-Frame-and-Workers)
- [Graphics](Graphics)
- [ReRiff Additions](ReRiff-additions)
