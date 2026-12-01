> [Research notes](Research) · Mods, cars and saves
>
> Repository paths refer to `Aftonstjarna/ReRiff` at `reriff/main`.

# Native car unlock rules and paint prices — 2026-11-19

## Provenance

Reference: `<game-dir>/`.
Original `Game.exe` SHA-256:
`2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`.
Original metadata was inspected using dnlib and the recovered Module.cs. Native
script execution used a privately mapped copy of that EXE; disk bytes were not
changed. These are behavioral findings, not matching-byte reconstruction credit.

Original VFS entries:

| Resource under scripts/config | Bytes | SHA-256 |
| --- | ---: | --- |
| unlocks_PC.cfg | 2767 | 4a7e34b7a1c61f6489aca1ce81cc69ac834ee3537b6b171681c76de4a30e1c40 |
| unlocks_PC.luac | 812 | dc893eb01d1e25d0dea98bee1e2106ae44e5bcf4204f1a2d60276542a0945bd7 |
| unlocks.cfg | 2767 | 4a7e34b7a1c61f6489aca1ce81cc69ac834ee3537b6b171681c76de4a30e1c40 |
| unlocks.luac | 840 | d86305a6103866aa0c0d2619cfb71e6ef306e7b8c7d70e629112896b90bbc758 |
| paint_PC.cfg | 135984 | f8eb834de8c2cd1a97e0a353257da95a4a63d5137d5ba9b4098bc4fd2474e4f6 |
| paint_PC.luac | 28289 | f61490352dfdabcb80d53832ce7b3dfa0be16ee0fd4ae5785403cfe741d9105d |

## Original behavior

`gaUnlockManager.{ctor}` (`060012D0`, RVA `308C04`) first loads
`config/unlocks_PC`, falling back to `config/unlocks`. Its 22-entry loop reads
`playsUnlock`, `purchaseUnlock`, `achievementUnlock`, `unlockedAtStart`, and
`iapUnlock`. It does **not** evaluate the artist/title fields.

The CFG contains `carNames` and `carUnlocks` arrays with an empty index-zero
sentinel. The corresponding actual Lua keys for named cars start at 1, e.g.
`alf=1`. Native getter array indexing is distinct from those Lua indices; do not
use a zero-based vehicle model index as a Lua assignment key. The native Lua
runtime verified the fifteen populated unlock CFG scalar fields against the
original scripts, including false boolean values.

`gaTrackSummary.enter` (`0600088B`, RVA `24CAE4`) copies artist and title from
`gaTrackGen` offsets 16 and 40, lowercases them using the original string
transformation, and then performs hard-coded substring tests:

- Artist contains `the police`: look up `pl1` and call native `unlockCar`.
- Otherwise artist contains `fleetwood mac` and title contains `chain`:
  look up `f1r` and call native `unlockCar`.

This happens on entering Track Summary, not only after completing a race.
Changing `artistUnlock` / `songUnlock` in configuration alone cannot replace
those executable predicates. The original else-if ordering also matters when
both artists occur in a metadata string.

Relevant native methods:

- `gaVehiclePaintManager.getCarIndexFromVisName`: `06001391`, RVA `3197D0`.
- `gaUnlockManager.unlockCar`: `060012D2`, RVA `308F4C`. Keeps native ownership
  and pending-unlock notification behavior. Unlocks packs with price <= 0;
  when the car has only one pack, unlocks that pack regardless of its price.
- `gaUnlockManager.playedTrack`: `060012D3`, RVA `308FC4`. Tests whether
  `playsUnlock > 0`; it does not count up to arbitrary configured thresholds.
- `gaVehiclePaintManager.getPackPrice`: `0600138D`, RVA `3196C8`. Native paint
  definitions read `packPrice`; a PNG livery does not have a separate price.

## Intentional Customs/ReRiff extension

The editor now writes existing `purchaseUnlock` and `packPrice` fields and can
insert missing prices. It writes validated GFCF v3 records and appends targeted
assignments before the original Lua chunk's final RETURN. Original dofile calls,
functions, constant indices, unrelated values, and nil array holes are retained.
`unlockedAtStart` is emitted as a Lua boolean, not numeric zero (which is truthy).
The chosen unlock mode replaces conflicting fields for that car only.

The experimental client replaces only IL `0448..04E5` in `0600088B`, exactly
157 original bytes at RVA `24CF38`. Its original block bytes are recorded in
`ExperimentalMenu/customs_unlocks.h` on branch `codex/customs-unlocks`.
The full original EXE hash and that block's bytes are guarded. The original
exception-region boundaries and following menu code remain in place.

The replacement passes addresses of original locals 42 (artist) and 38 (title)
through existing StandAloneSig `1100050C`, a cdecl void(pointer,pointer) signature.
The registered managed adapter evaluates configured artist and optional title
substrings and calls the two original methods above. It does not serialize saves
or replace ownership handling. With no active Customs manifest it preserves the
original Police/Monaco rules and their else-if precedence.

Rules are loaded using the same prepared mod-volume plan as native assets.
`scripts/config/customs_unlocks.txt` carries the SHA-256 of the exact exported
CFG/Lua pair. A partial override or disabled mod cannot leave its custom music
rules active. Full configuration mods still have normal override precedence;
this extension does not merge independently authored unlock configurations.

## Validation and remaining boundary

- Editor tests passed: artist/combo/shop modes, conflicting-field removal,
  invalid-input rejection, appearance-reset price retention, export/reimport,
  and actual GTK Apply controls with car switching.
- Original game Lua runtime executed original dependencies and exported chunks.
  It verified Pulse's new artist/title rule, Police's shop price and removal of
  its artist predicate, false booleans, missing default-paint price insertion,
  edited paint price, and deep equality of all untouched unlock/paint values.
- Native guard test passed: altered original bytes refused, only the 157-byte
  block rewritten, surrounding bytes preserved, correct local operands and
  calli signature emitted.
- Client tests passed: native defaults, custom case-insensitive matching,
  wrong-artist/title rejection, shop override, malformed CFG rejection,
  active/disabled/merged mod precedence, and manifest mismatch rejection.
- Matching native DLL and managed helper compile. An interactive in-game test
  of the new callback, unlock notification, and shop UI remains necessary.

Test artifacts are under `build/customs-client-test/`; source is isolated in
`build/customs-unlock-client/`. No original game file or save was changed.
