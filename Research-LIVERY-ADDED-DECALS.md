> [Research notes](Research) · Mods, cars and saves
>
> Repository paths refer to `Aftonstjarna/ReRiff` at `reriff/main`.

# Assigning new decal textures to existing paints

Date: 2026-11-18. Intentional RiffRacer Customs authoring extension, not an
original reconstruction or a claim of matching bytes. Visual in-game test pending.

## Original evidence

Reference: Steam depot 351991/build 1687655, unmodified Game.exe SHA-256
`2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`.
Consulted recovery project `RiffRacer/Decomp/native/SHADERS.md` and the prior
LIVERY-MAKER-REQUIREMENTS.md and LIVERY-PAINT-COLORS.md reports.
Local ILSpy `analysis/native-port/decompiled/Module.cs`:
- Line 257689: paint initialization checks `livery`, reads its numeric value,
  and stores it in the first word of PaintDef.
- Method `gaVehiclePaintManager.applyChosenPaintPack` starting line 257864:
  copies that word to shader offset 480, sets offset 484 based on != -1,
  formats `vehicles/decals/%s_%02d`, and requests the texture resource.
These are decompiler observations; no new native instruction address or metadata
mapping is asserted. Original bytes and archives are unchanged.

## Authoring extension and verified tests

Customs clones a same-car single-texture TABT container, changes its six-byte
texture name in the name pool, and writes encoded PNG DDS/mips to that container.
It reserves a numeric ID absent from stock textures, all stock paint assignments,
and other new session decals. The prototype supports IDs 1–9 and refuses cars
without a stock same-car template. This is a tooling bound, not a proven game bound.

For Pulse Arctic, stock `alf_01` is the layout template and new `alf_03` is the
resource. Only Arctic's existing `livery` scalar changes in CFG; Lua appends
`Paints.alf[1].livery = 3` as eight instructions before the original final RETURN.
Original instructions/constants remain untouched. Body/wheel colors, names,
prices and unlock fields remain unchanged. No save changes or added garage slots.

Tests pass: 82 eligible stock paint selections, collision avoidance, refusal on
already decorated paints, scalar-only CFG byte changes, Lua preservation/reset,
GUI creation/reselection/reset, and independent native archive/ZIP/texture checks.
The existing original-code native-probe.exe read the mod's Lua via original VFS,
executed it with the original Lua runtime, and compared all 3,373 values against
the exported CFG. All passed. The fixture requires a trailing separator on its
mods directory argument; an initial invocation without one failed before loading.

Test resource SHA-256:
- `graphics/vehicles/decals/alf_03/batchtextures.brres`:
  `a1246bf6973b10cafc9cde007cbf90978ee833f71d86cfdb4ea8d277b43792ee`
- `scripts/config/paint_pc.cfg`:
  `75d74fa82d87362fc58dc4712a9d919ea14a1948baf02791d2022f2e57df5989`
- `scripts/config/paint_pc.luac`:
  `bff984a72e9a1776958cfd9acfeef1d34afeb8a98f51ce061fcbe299ca81f32d`

## Remaining verification

User should select/apply Pulse Arctic, inspect garage and race rendering, compare
Carmine/Glacier/Cobalt for unintended changes, and remove the mod/restart to verify
restoration. Native script/VFS tests do not establish rendered decal appearance,
shader blending, or support for cars with no original decal template.

## User visual evidence, 2026-11-18

The user supplied two screenshots following the Arctic test-mod instructions:
`<clipboard>` (garage,
Pulse selected) and `<clipboard>`
(active race). Both show the diagnostic decal, including the yellow rear strip,
white accents and magenta marks, on the blue Pulse body. This confirms visible
rendering in both contexts for this test. Neither image displays the paint name;
identification as Arctic relies on the preceding test-mod workflow. This does
not establish removal/restoration, isolation from other paints, or other cars.

## Paint-switching video, 2026-11-18

User video: `<media>/Videos/Gameplay/Riff Racer/Video_2026-11-18_21-11-13.mp4`
(duration 20.4265 seconds). Reviewed sampled frames across the video and at
half-second intervals from 14 seconds onward. Arctic is explicitly named and
shows the diagnostic markings near 4 seconds and again near 18–20 seconds.
Carmine near 10–14 seconds, Glacier near 15–16 seconds, and Cobalt near
16.5–17 seconds show their distinct designs without the added diagnostic
magenta/green/yellow marks. This supports visual isolation to Arctic during
garage paint switching; it is not a pixelwise stock comparison. The video does
not show removal of the mod or a restart, so restoration remains unverified.

## Restoration screenshot, 2026-11-18

Following the request to remove the test mod and restart, the user supplied
`<clipboard>`.
It shows Pulse in the garage with the plain blue appearance and no diagnostic
white stripes or magenta/green/yellow marks. In the context of the preceding
removal-test request this supports successful visual restoration. The image
itself does not show filesystem deletion, the restart, or the paint name.
Together with the prior screenshots/video, the Pulse Arctic test now has user
visual evidence for garage/race rendering, isolation during paint switching,
and restoration after the requested removal procedure. Other cars remain
untested visually; no broader compatibility claim is made.
