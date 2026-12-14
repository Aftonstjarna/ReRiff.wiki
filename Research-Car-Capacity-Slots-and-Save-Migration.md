> [Home](Home) · [Mods, Custom Cars, Liveries, and VFS](Research#mods-custom-cars-liveries-and-vfs) · Car Capacity, Slots, and Save Migration

# Car Capacity, Slot Identity, Save Migration, and Unlocks

Native 22-slot vehicle storage limits, save chunk offsets, slot identity migration (`RRCAR001`), stock collision mesh widths, unlock predicates, and canonical ghost fallback behavior.

| At a Glance | Details |
| --- | --- |
| **Category** | Mods, Custom Cars, Liveries, and VFS |
| **Verified Against** | Steam depot `351991` / build `1687655` (`Game.exe` SHA-256 `2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`); `Module.cs` (`56de7e8e...`); ReRiff `1.4.x` / `1.5.0-beta.2` |
| **Key Addresses / Symbols** | `gaVehiclePaintManager` (`0x2D7260`, `0x31ABD4`, `0x319684`), `PackedUnlocks` (`0x2FC128`, `0x2FC18C`), `gaSaveGame` (`0x2F5A84`, `0x2F5CCC`), `gaSaveGameChunkSettings` (`0x2FCBB8`, `0x2FD360`..`0x2FD39C`), `gaUnlockManager` (`0x308C04`, `0x3089FC`, `0x308F4C`), `gaTrackSummary.enter` (`0x24CAE4`), `elStringManager` (`0x24EF0`, `0x25370`) |
| **Status** | Slot allocation, `RRCAR001` save migration, fallback, and localization refresh **shipped** (`1.4.x`); Customs music unlock hook **experimental (`codex/customs-unlocks`)**; custom-car ghost trailer **deferred** |

**Contents:** [Native 22-Slot Limits and Struct Offsets](#native-22-slot-limits-and-struct-offsets) · [Stock Garage Roster and Collision Mesh Widths](#stock-garage-roster-and-collision-mesh-widths) · [Save Lifecycle and Slot Identity Migration](#save-lifecycle-and-slot-identity-migration) · [Car Unlocks, Paint Prices, and Default Appearance](#car-unlocks-paint-prices-and-default-appearance) · [Localization Refresh and Ghost Canonicalization](#localization-refresh-and-ghost-canonicalization) · [Provenance and Verification Summary](#provenance-and-verification-summary) · [See also](#see-also)

---

## Native 22-Slot Limits and Struct Offsets

Original `Game.exe` hardcodes a fixed **22-car** and **9-pack-per-car** storage architecture across paint, settings, and progression chunks. Appending past index `21` or exceeding 9 packs overflows adjacent fields without bounds checks.

### Vehicle, Settings, and Progression Method Reference

| Method / Field | Metadata Token | RVA | Verified Behavior & Bounds |
| --- | --- | --- | --- |
| `gaVehiclePaintManager.create` | — | `0x2D7260` | Allocates `796` bytes (matches metadata struct size). |
| `gaVehiclePaintManager.{ctor}` | — | `0x31ABD4` | Constructs 22 × 12-byte vectors at `+0` (`1F 0C 1F 16`), 22 × 24-byte narrow strings at `+264` (`20 08 01 00 00 58 1F 18 1F 16`); count at `+792`. |
| `gaVehiclePaintManager.setupCarNames` | — | `0x31A038` | Writes `carNames` count to `+792` and strings from `+264` (stride 24) without clamping to 22; a 23rd name overwrites `+792` and the allocation tail. |
| `gaVehiclePaintManager.getNumPacksForCar` | — | `0x319684` | Addresses `carIndex * 12` and divides `(end - begin)` by `176` (`PaintDef` size) without bounds check; index 22 reads `+264`. |
| `gaVehiclePaintManager.getPackPrice` | `0x0600138D` | `0x3196C8` | Reads `packPrice` from native paint definitions; PNG liveries have no separate price. |
| `gaVehiclePaintManager.getCarIndexFromVisName` | `0x06001391` | `0x3197D0` | Resolves internal car ID to runtime slot index. |
| `gaSaveGameChunkSettings.reset` | `0x06001272` | `0x2FCBB8` | Clears 88 bytes at `+236`, resetting all 22 car pack selections to `0` (no separate `defaultPaint` scalar exists in `paint_PC.cfg`). |
| `gaSaveGameChunkSettings.save` / `load` | — | `0x2FCD08` / `0x2FD450` | 941-byte `save` and 1,249-byte `load`; serializes 22 pack indices followed by chosen car. |
| `gaSaveGameChunkSettings.getChosenPackIndexForCar` | `0x0600127A` | `0x2FD360` | Returns `int32` at `+236 + 4 * car` (no bounds check). |
| `gaSaveGameChunkSettings.setChosenPackIndexForCar` | `0x0600127B` | `0x2FD37C` | Stores `int32` at `+236 + 4 * car` and marks dirty (`+4`). |
| `gaSaveGameChunkSettings.setChosenCar` | `0x0600127C` | `0x2FD39C` | 26-byte CIL (`03 02 20 44 01 00 00 58 4A 2E 0E 02 20 44 01 00 00 58 03 54 02 1A 58 17 52 2A`); updates `+324` and sets dirty byte `+4` only when changed. |
| `PackedUnlocks.getCarUnlockState` / setter | — | `0x2FC128` / `0x2FC154` | Rejects unsigned car indices `> 21` (22-car cap). |
| `PackedUnlocks.getCarPackUnlockState` / setter | — | `0x2FC18C` / `0x2FC1C4` | Rejects pack indices `> 8` (9-pack cap, even though 2 physical bytes are allocated per car). |
| `gaSaveGameChunkProgression.incCarDriven` | — | `0x2FC844` | Increments `int32` counter at `+188 + 4 * car` without bounds check; index 22 overflows into `+276`. |
| `gaSaveGame.load2` / `save2` | `0x060011EC` / `0x060011EE` | `0x2F5A84` / `0x2F5CCC` | `load2` reads declared chunk lengths and checks corruption without requiring immediate EOF; `save2` skips I/O if `+13 != 0` and uses `+14` for corruption. |
| `gaLoaderFE.load` -> `checkPackUnlocks` | `0x0600147B` -> `0x060012DA` | `0x33BE38` -> `0x309024` | Startup frontend load runs unlock check (`gaUnlockManager` singleton `0x04001342`, `?ms_pInstance@gaUnlockManager@@0PAV1@A`). |
| `gaVehiclePhys.initFromParams` / `phys_interpolateParams` | — | `0x289058` / `0x2829B0` | Reads shared `s_paramsBase` / fast profiles and calls `gaVehicleParams.setFromLerp` (no separate per-stock-car tuning tables in `vehicles_PC.cfg`). |
| `gaVehiclePhysBase.init` | — | `0x28ADA4` | Formats `Vehicles/%s/collision` from visual model token `+152` and calls `elPhysBody.setShape_file` or `loadHzascCollision`. |

### Live Capacity Diagnostics

`ReRiff.Notify.dll` exposes read-only diagnostics (`[diagnostics]` `logging_enabled = true`, `log_game = true`, `car_capacity_trace = 1`, `car_save_trace = 1`) sampling via `ReadProcessMemory` every 500 ms (up to 30 min) into `logs/ReRiff-game.log`. It flags counts outside `0..22` as `UNSAFE_COUNT` and cars with `> 9` loaded packs as `UNSAVABLE_PACKS`.

---

## Stock Garage Roster and Collision Mesh Widths

Although `scripts/config/vehicleSelect.cfg` lists 16 `carNames` (`"", alf, bui, cor, rs1, vau, fab, hon, cad, rol, mer, mot, pha, che, f1r, pl1`), live tracing (2026-11-19 UTC) established that the leading empty string is a serialized sentinel rather than runtime slot `0`. Stock runtime uses **15 occupied slots (`0..14`)** and **7 unused valid slots (`15..21`)**; `dod` is defined in config/localization (`car_dod` -> Goliath) but unloaded at stock runtime.

Sorted by runtime slot index (with paint counts from live trace and unscaled `collision.hzc` mesh width `max(X) - min(X)` from depot `vfs.zip`):

| Runtime Slot | Internal ID | Stock US Name | Loaded Paints | HZC Mesh Width | Original `collision.hzc` SHA-256 |
| --- | --- | --- | ---: | ---: | --- |
| `0` | `alf` | Pulse | 9 | 1.902730 | `2024a534830bcf4d62a37705a1e98ee34d2fb2c1cb321e32042f97fba549a564` |
| `1` | `bui` | — | 8 | 2.157183 | `9ba235d94842c79ab9904c0ca19f539bc8439f7ea67eed09804a8b33e1dd9a7c` |
| `2` | `cor` | — | 8 | 2.081879 | `b13e709daddce1032176ce3a52470191a1db36166159e836ca67d210b3689449` |
| `3` | `rs1` | Comet | 7 | 1.965159 | `b635e44956591dee01a793627c62306d5fdb5b53b1b0110f978c280a77f58d5c` |
| `4` | `vau` | — | 9 | 2.197418 | `54effceedc2de59f1aac7f78e21daa76e025098cae8ebf50128e83e28c867023` |
| `5` | `fab` | Photon | 9 | 2.052179 | `be15102cb9af2919e6ba700a5a54417d730ad7ff4ae3f1bdee7edf8aab148bef` |
| `6` | `hon` | — | 9 | 2.422241 | `eb60489878e6f7016765c89bc6918c0c4a2282cd0b19aa5fc0f67375123d0daf` |
| `7` | `cad` | — | 9 | 2.220668 | `28caa313e45c4bef13dc1f0ecc732d03e176409ce3faf3460d9c12a1949518f9` |
| `8` | `rol` | — | 7 | 2.032395 | `225486c328f767576bd2fcec722c191ef0f6cf1d5089ed373d303fd5c5261d1d` |
| `9` | `mer` | — | 7 | 2.220668 | `8a4b55d7afe3a7fc826aa4e0f95bfc4346b6a850c0d1b13df71e7e238ebd0a89` |
| `10` | `mot` | Harrington | 9 | 1.892506 | `2bac0d0c537bef64ec0f885c82f0300c8c1d9247877013086536e1827420c75a` |
| `11` | `pha` | — | 8 | 2.049212 | `8b1c59a379b6c4467f30d40e806c357644e82552bda309f7a60aa27f3aaa4f20` |
| `12` | `che` | — | 9 | 2.186788 | `81b5f349e8ef0161598810c6abca2a41354454f75624f506e5670bc8b383d948` |
| `13` | `f1r` | Monaco | 1 | 2.055439 | `d91503dbe8a28aa64ed45bda355e8c8b2a52bad786e268c6f99549df38ee9faa` |
| `14` | `pl1` | Police | 1 | 2.115412 | `ebd1c788d1dc2390e49e6fbaf9b65a160e531cb2aef4af79fae7f4755906ee76` |
| `15..21` | *(unused)* | — | 0 | — | Empty name, empty valid PaintDef vectors (7 candidate slots). |

*Note:* `collision.hzc` stores `uint16` vertex count at `+2`, `uint32` triangle count at `+4`, packed `FLOAT3` vertices at `+20`, and `uint16` triangle indices afterward.

---

## Save Lifecycle and Slot Identity Migration

### Shipped ReRiff Behavior (`1.4.x` / `1.5.0-beta.2`)

- **Slot allocation (`origin.txt` and `mods/car-slots.ini`):** Slots `0..14` remain stock; slots `15..21` are allocated to stable package/source identities (or donor replacement when opted in) and can be reused if a car mod is removed. `mods/car-slots.ini` records current assignments, stock donors, and historical inactive entries.
- **Per-save identity trailer (`RRCAR001`):** Appends a SHA-256-checked `RRCAR001` (schema 1) trailer to `save.bin` after native save-close so remotely synced or server-checkpointed saves remain self-describing even without a matching local `car-slots.ini`.
- **In-memory migration (`CarSaveRuntime.Apply`):** Runs after native file close/load observation and before `gaUnlockManager.checkPackUnlocks`. Moves custom car ownership, selected paint index, pack unlock mask, usage counter, and chosen car by stable identity, preserving stock slots `0..14` and retaining removed-car state in the trailer for later reinstallation. Never calls `save` recursively inside `load2`; a later main-menu tick commits pending migration through the original native save path.
- **Missing-mod fallback (`ClientConfig/CarFallback.cs`, `ExperimentalMenu/car_fallback.h`):** If a save selects an inactive custom slot (`15..21`), the main-menu tick checks `car-origins.ini` / donor metadata and invokes `setChosenCar` (`0x0600127C`, RVA `0x2FD39C`) to fall back to its stock donor (e.g., `dod` slot `15` -> `alf` slot `0`) without touching paint choices or ownership. Refuses active, reused, malformed, or duplicate-origin entries.

### Authoring and Lua Serialization Rules Established by the Pulse Clone (`dod`) Test

Testing a 16th car (`dod`, Pulse Test) in `scripts/build-car-clone-test.py` established three strict Lua 5.1 compiler rules for `vehicleSelect.luac`, `unlocks_PC.luac`, and `paint_PC.luac`:
1. **`default` array in `vehicleSelect.luac`:** Must be a 1-based numeric sequence (`NEWTABLE`, `GETGLOBAL` per car ID, `SETLIST`, `SETGLOBAL default`), never a name-keyed map. Emitting a name-keyed table left `gaVehicleSelect.initScreens` (`IL_0fb7`, `self+324` `vector<elVec2>`) empty and caused a `NullReferenceException` in `gaMenu.createTextBacking` (`IL_01c5`).
2. **Non-sentinel arrays in `paint_PC.luac`:** `carNames`/`carUnlocks` in GFCF carry an empty index-0 sentinel, whereas unnamed paint-pack (`1..9`) and RGB (`1..3`) Lua tables use `SETLIST` starting at index `1`.
3. **Boolean encoding:** `unlockedAtStart = false` must be emitted with Lua `LOADBOOL`, never float `0` (which Lua evaluates as truthy).

---

## Car Unlocks, Paint Prices, and Default Appearance

### Original Behavior

- `gaUnlockManager.{ctor}` (`0x060012D0`, RVA `0x308C04`) reads `config/unlocks_PC` (fallback `config/unlocks`), parsing `playsUnlock`, `purchaseUnlock`, `achievementUnlock`, `unlockedAtStart`, and `iapUnlock` across 22 entries. It **ignores** `artistUnlock` and `songUnlock`.
- `gaTrackSummary.enter` (`0x0600088B`, RVA `0x24CAE4`) copies artist and title from `gaTrackGen` offsets `+16` and `+40`, lowercases them, and evaluates hard-coded `else-if` substring checks:
  - Artist contains `the police` -> unlock `pl1` via `unlockCar` (`0x060012D2`, RVA `0x308F4C`).
  - Else artist contains `fleetwood mac` and title contains `chain` -> unlock `f1r`.
- `gaUnlockManager.unlockCar` (`0x308F4C`) unlocks any pack with `price <= 0`, or the sole pack if a car has only one pack regardless of price.
- `gaUnlockManager.playedTrack` (`0x060012D3`, RVA `0x308FC4`) only tests `playsUnlock > 0` (does not count arbitrary thresholds).

### Shipped vs Experimental Customs Behavior

- **Customs unlock & price export (shipped in Customs tool):** Writes `purchaseUnlock` and `packPrice` in validated GFCF v3 and appends targeted Lua assignments before the original chunk's final `RETURN`. Its **Use this paint as default** action copies numeric appearance fields into pack `0` while keeping pack name/price and cloning any decal to an unused per-car ID.
- **Music-unlock client hook (`ExperimentalMenu/customs_unlocks.h`, branch `codex/customs-unlocks`, pending in-game live test):** Replaces exactly 157 bytes (`IL_0448..04E5`, RVA `0x24CF38`) in `0600088B` using StandAloneSig `1100050C` (`cdecl void(pointer, pointer)` on locals `42` and `38`) to evaluate `scripts/config/customs_unlocks.txt` (SHA-256 verified against the exported CFG/Lua pair). Falls back to the original Police/Monaco `else-if` rules when no active manifest is present.

---

## Localization Refresh and Ghost Canonicalization

### Startup Localization Refresh (`ExperimentalMenu/mod_localization.h`)

Fresh startups initially displayed **Goliath** (`car_dod`) in Garage until entering pre-race selection, because `elStringManager.load` (`0x060016BF`, RVA `0x24EF0`; `83 FF 14 75 1A 8B 3B` at `0x24F2F`) skips reloading when the active language (`self+0`) and bank mask (`self+12`, skip check `0x24F51..0x24F58`, per-bank `0x24FB7..0x24FBE`) are already marked loaded.

When `[diagnostics] mod_localization_refresh=1` is enabled and the mounted archive count increases on the late-mount path (with save-manager `base+0x7ED7B8` still null), ReRiff invokes `elStringManager.unload` (`0x060016C0`, RVA `0x25370`, `8B 45 08 F7 D0 21 47 0C` at `0x2543C`) followed by `elStringManager.load` on singleton `base+0x7FCB34` using the active language and mask (native callers: `gaLoadSaveScreen.enter` `0x3147DC` uses mask `1`/lang `20`; `gaStateBoot.tick` `0x2FDEE4` uses mask `3` + `getIPLLanguage`). Live retest confirmed this fixes the startup car name.

### Ghost Car Canonicalization vs Deferred Sharing

- **Original replay format:** `gaReplay.writeToFile` (`0x0600068F`, RVA `0x21FE00`, body SHA-256 `0f19584f...`) and `readFromFile` (`0x06000690`, RVA `0x220C40`, body SHA-256 `96157b96...`) read/write declared payload sizes without reading trailing bytes.
- **Deferred sharing experiment (`RRGCAR1`, 92-byte trailer):** Live testing with `car_ghost_test=1` revealed that the low-level read overlay applied to upload/cache reads as well as rendering, mutating bytes `47..49` back to `dod` in a second server copy and appending a nested second 92-byte trailer. Custom-car model sharing was **deferred** (snapshot kept locally in `build/ghost-fallback-only/deferred-sharing/`).
- **Shipped fallback-only behavior:** Custom-car ghost headers are canonicalized to their stock donor (`dod` -> `alf`, paint `0`, no `RRGCAR1` trailer) before publication, preserving all movement/scoring payload bytes. Live validation (2026-11-19) produced byte-identical local and server ghosts (26,900 score / 61,644 bytes, SHA-256 `fb98f1007cde781fb32fda98a4f806cb7dd8e76c39cc992f916373e877e4a10a`; 115,057 score / 172,294 bytes, SHA-256 `bed460900cede6ece18f2dda1b24d4d17c01d4ac296033695597e656533d1448`).

---

## Provenance and Verification Summary

| Asset / Artifact | Bytes | SHA-256 |
| --- | ---: | --- |
| Original `Game.exe` (depot `351991`, build `1687655`) | 8,635,392 | `2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2` |
| `analysis/native-port/decompiled/Module.cs` | — | `56de7e8eb460608ad99d20627c61bd7c497e260c234812a9b5bf4e94711315fb` |
| `scripts/config/vehicleSelect.cfg` | — | `10bc4a00de3a14435df8d34c8de240000ac8ea584dcbefc349dcf32b149c2825` |
| `scripts/config/unlocks_PC.cfg` & `unlocks.cfg` | 2,767 | `4a7e34b7a1c61f6489aca1ce81cc69ac834ee3537b6b171681c76de4a30e1c40` |
| `scripts/config/unlocks_PC.luac` | 812 | `dc893eb01d1e25d0dea98bee1e2106ae44e5bcf4204f1a2d60276542a0945bd` |
| `scripts/config/unlocks.luac` | 840 | `d86305a6103866aa0c0d2619cfb71e6ef306e7b8c7d70e629112896b90bbc758` |
| `scripts/config/paint_PC.cfg` | 135,984 | `f8eb834de8c2cd1a97e0a53257da95a4a63d5137d5ba9b4098bc4fd2474e4f6` |
| `scripts/config/paint_PC.luac` | 28,289 | `f61490352dfdabcb80d532ce7b3dfa0be16ee0fd4ae5785403cfe741d9105d` |

---

## See also

- [Research](Research)
- [Modding](Modding)
- [Mods](Mods)
- [Mod-loader](Mod-loader)
- [Customs-tutorial](Customs-tutorial)
- [Leaderboards-and-ghosts](Leaderboards-and-ghosts)
- [Research-Mods-VFS-and-Loose-Cache](Research-Mods-VFS-and-Loose-Cache)
- [Research-Car-Geometry-Liveries-and-Paint](Research-Car-Geometry-Liveries-and-Paint)
- [Research-Prestige-and-Progression-Boundaries](Research-Prestige-and-Progression-Boundaries)
