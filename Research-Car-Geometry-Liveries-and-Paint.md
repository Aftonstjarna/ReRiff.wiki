> [Home](Home) · [Mods, Custom Cars, Liveries, and VFS](Research#mods-custom-cars-liveries-and-vfs) · Car Geometry, Liveries, and Paint

# Car Geometry, Decals, Paint Colors, and HUD Brackets

Native runtime consumers, TABT/DDS batch specifications, `.luac` paint color overrides, decal allocation, HUD multiplier atlas layouts, and the 1967 Impala EADB geometry experiment.

| At a Glance | Details |
| --- | --- |
| **Category** | Mods, Custom Cars, Liveries, and VFS |
| **Verified Against** | Steam depot `351991` / build `1687655` (`Game.exe` SHA-256 `2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`, `vfs.dat` `62d1beb2...`, `vfs.zip` `f0904bb0...`) |
| **Key Addresses / Symbols** | `0x41CA90` (`elScriptManager.loadScript`), `0x453150` (`luac` loader), `0x441750` (Lua exec), `0x5249A0` (EADB v38), `0x5D0766` (GFCF v3), `gaVehiclePaintManager` (`init` / `applyChosenPaintPack`), `gaVehicleVisNode` (`0x2AD3F8`, `0x2AD948`) |
| **Status** | Paint `.luac` colors & added decals **owner-validated (Pulse Arctic/Carmine)**; HUD multiplier swap & Impala EADB geometry **built/rendered in test runs**; Impala effects/HUD placement **pending live visual check** |

**Contents:** [Native Paint, Decal, and Script Consumers](#native-paint-decal-and-script-consumers) · [Original Decal and HUD Atlas Specifications](#original-decal-and-hud-atlas-specifications) · [Paint Color and Added-Decal Authoring](#paint-color-and-added-decal-authoring) · [Impala 1967 EADB Geometry, Collision, and Effects](#impala-1967-eadb-geometry-collision-and-effects) · [Provenance and Verification Summary](#provenance-and-verification-summary) · [See also](#see-also)

---

## Native Paint, Decal, and Script Consumers

### Runtime Script, Model, and Shader Address Table

| Address / Symbol | Token / RVA | Verified Native Behavior |
| --- | --- | --- |
| `elScriptManager.loadScript` | `0x06001749` / VA `0x41CA90` | Calls script execution `0x441750` at VA `0x41CB6B`. |
| `elScript.create` loader (`0x452FF2` -> `0x453150`) | vtable `0x9FA538` (`+0x14`) | Formats `scripts/%s.%s` (`0x9FA4B0`) using extension at `0x9F8D64` -> `0x9FA4A8` (`6C 75 61 63 00`, `luac`). Runtime consumes **`paint_PC.luac`**, rather than `.cfg`. |
| Lua state helpers | VA `0x4853F0` / `0x441750` / `0x485550` | Native Lua state creation, script execution, and close. |
| `batchTextures.brres` formatters | VA `0x494DC8`, `0x50766C` | Formats `graphics/%s/batchTextures.brres` (`0x9FC274`). |
| EADB model loader | VA `0x5249A0` (`0x5249D6..0x524A15`) | Checks `EADB` version `38`; binds file-relative table offsets `0x44, 0x48, 0x54, 0x4C, 0x58, 0x5C, 0x60`; `0x20` holds vertex payload `DWORD` count, `0x40` holds index count. |
| VFS lookup & open | VA `0x560230..0x5602A9`, `0x59797B..0x597A0A` | Scans mounted vector from `0` (`33 F6`, `E8 EC 8A 03 00` to `0x598D50`, `75 31` first hit, `43 F7 E9 83 C6 14` stride 20); used by `0x55FC45`, `0x55FDEA`, `0x5979A8`. |
| Native GFCF v3 loader | VA `0x5D0766..0x5D0801` | Appends `.cfg` (`0xA06390`), checks magic/version bytes `81 7C 24 14 47 46 43 46 75 57 83 7C 24 18 03 75 50` (`0x5D07CE..0x5D07DD`), reads 20-byte header, 32-byte records (`0x5D07EB..0x5D0801`), and string pool. |
| `gaVehiclePaintManager.init` / `applyChosenPaintPack` | `Module.cs` ~257689 / ~257864 | Reads `col0, col1, col2, specCol, alloysCol0, alloysCol1` via `asColour255` into `PaintDef` offsets `44, 60, 76, 92, 108, 124`, then copies to shader offsets `376, 392, 408, 424, 508, 524`. Reads `livery` into `PaintDef +0` -> shader `+480`, sets `+484` (`!= -1`), formats `vehicles/decals/%s_%02d`. (`relfFalloff` existence check differs in spelling from `reflFalloff` read.) |
| `gaVehiclePhysBase.init` / `loadHzascCollision` | `Module.cs` ~147717 / ~147944 | Uses `.bullet` physics shape if present (none exists for Pulse); otherwise parses `collision.hzc` vertices (`20B` header, 24 `FLOAT3`, 44 `uint16` tris; `572`=`126` offsets -> grid `(7,1,18)` at `1080`, origin at `1092`, extent at `1104`). |
| `gaVehicleSelectVisCallback.setup` | `Module.cs` ~148305 / ~172748 | Binds `electric`, `zone_front`, `zone_back` effect nodes and copies `node_window` / `node_backpanel` matrices to HUD state. |
| `gaVehicleVisNode.tickWindowHud` | `0x06000E34` / RVA `0x2AD3F8` | Divides attachment X/Y by `96`, centers 96×96 children at `(-48, -48)` over 384×288 atlas (`1/4 × 1/3` UV cells): frame `0`, glow `1`, numeric `multiplier + 1` (`15 -> 5`, `11 -> 6` before increment; `x4` = col 1, row 1). |
| `gaVehicleVisNode.tickPanelHud` | `0x06000E35` / RVA `0x2AD948` | Divides attachment X by `256`, Y by `64`, centers at `(-128, -32)` over 512×768 atlas (`1/2 × 1/12` UV cells): frame `0`, glow `1`, 10 charge segments (`num8 = 0, 2..18`; solid `num8+2`, glow `num8+3`). |

---

## Original Decal and HUD Atlas Specifications

### Original 30 Decal Batches

All 30 stock decal `batchTextures.brres` files use TABT v4 (marker `0xFFEE`), single texture, flags `0x2`, and payload size equal to `128`-byte DDS header + compressed blocks (`16` bytes per `4×4` block). A `0` DDS mip-count field stores **1 level** in these assets.

| Dimensions | DDS Format | DDS Mip-Count Field | Batch Count & Notes |
| --- | --- | ---: | --- |
| `1024×1024` | `DXT5` | `11` | 7 batches (includes `alf_01`: 1,398,315B batch / 59B payload offset / 7B name pool / 1,398,256B DDS, caps2 `0`). |
| `1024×1024` | `DXT5` | `0` | 21 batches (1 stored mip level). |
| `1024×1024` | `DXT3` | `0` | 1 batch (`bui_02`). |
| `2048×2048` | `DXT5` | `12` | 1 batch (`rs1_01`). |

*ALF decal slot sharing:* In stock `paint_PC.cfg`, ALF packs `0..5` share livery `0`, pack `6` (`alfPack7`, price `7500`) uses livery `1`, and packs `7..8` (`alfPack8`, `alfPack9`) share livery `2`. Replacing `alf_02` therefore affects two paints unless a separate decal ID is allocated.

### Original HUD Multiplier Bracket Variants

Both stock HUD batches are 504,161-byte TABT v4 containers holding `car_meter` (`512×768`) and `multiplier` (`384×288`, second record at byte `52`, flags `2`, `110,720`-byte DDS at payload-relative offset `393,344`).

| Car | Archive Member | Batch SHA-256 | Multiplier DDS SHA-256 | Visual Bracket Style |
| --- | --- | --- | --- | --- |
| `alf` (Pulse) | `graphics/be/hud/car/alf/batchTextures.brres` | `084801b9133d7a7927375cbfb7e64645576c861fe69140f7687977e57912cc3c` | `816b42b6e720687019d0c0e9de21ee0b4bad2866699131619d2e4e3719c681e0` | Upper 2 corner brackets (`96×96` cell 0 + glow cell 1). |
| `mot` (Harrington) | `graphics/be/hud/car/mot/batchTextures.brres` | `0b6c8d0e7c81b2cd8a3c15a4f91a23d5d8e710468cf99e415e66ef4156d39e1c` | `45308b85f397c556f6152b3bf2fe1b0ea85b0122dfb7a94c5daea1a905d0be91` | All 4 corner brackets (also seen on Rocket and Havana). |

---

## Paint Color and Added-Decal Authoring

### Runtime Lua Correction for Paint Colors

Early CFG-only tests changed `scripts/config/paint_pc.cfg` (`2d573267...` for `col0`, `c874c66c...` for `col0..col2` `(25.5, 229.5, 51)`), which passed native VFS stream reads yet rendered unchanged blue in-game because `elScript.create` loads `scripts/config/paint_pc.luac`.

The fixed exporter writes **both** `.cfg` and stripped 32-bit/float32 Lua 5.1 `.luac` (inserting field assignments and new constants before the final `RETURN` without mutating existing stock instructions; no-op resets retain original bytes). Executed in the native Lua runtime (`0x4853F0` / `0x441750`), it passed 3,373 scalar equality checks against the CFG, and owner screenshots/race testing confirmed bright green body/spoiler rendering on Pulse / Arctic (`paint_pc.luac` SHA-256 `7b29cca98921fdb091840e3d4cfed31c65dfb098d03f5363cb017e9b619a1291`). Removal of the paint-color mod and non-body color controls (`specCol`, `alloysCol0`, `alloysCol1`) remain to be visually checked separately.

### Adding New Decals (`livery` ID Allocation)

Cloning a same-car single-texture TABT template, updating its 6-byte texture name in the pool, reserving an unused numeric ID (`1..9` in the prototype), and appending `Paints.alf[1].livery = 3` (8 instructions before final `RETURN`) isolates the decal to a single paint.

- **Pulse Arctic test (`alf_03`):** `alf_01` layout template -> `graphics/vehicles/decals/alf_03/batchtextures.brres` (`a1246bf6973b10cafc9cde007cbf90978ee833f71d86cfdb4ea8d277b43792ee`), `paint_pc.cfg` (`75d74fa82d87362fc58dc4712a9d919ea14a1948baf02791d2022f2e57df5989`), `paint_pc.luac` (`bff984a72e9a1776958cfd9acfeef1d34afeb8a98f51ce061fcbe299ca81f32d`).
- **Owner validation (2026-11-18):** Screenshots and 20.43 s paint-switching video confirmed garage/race rendering on Arctic, visual isolation from Carmine/Glacier/Cobalt, and clean restoration after mod removal.

### HUD Multiplier Bracket Selector

Customs copies a verified `multiplier` DDS payload into the target car's HUD batch without recompression or touching `car_meter`, per car (not per paint). Its static 3D preview renders `x4` and 70% charge (7 solid segment pairs) on the attachment footprints; live in-game confirmation of the editor selector remains pending.

---

## Impala 1967 EADB Geometry, Collision, and Effects

A three-stage local authoring test replaced stock `alf` geometry on custom slot `15` (`dod`) with a 1967 Chevrolet Impala (Eques_inferno, CC BY 4.0, user GLB `a12bf92c...`):

| Stage & Script | Key Measurements & Changes | Output Hashes | Owner / Validation Status |
| --- | --- | --- | --- |
| **1. Model geometry** (`scripts/build-impala-test.py`) | Imported 56,834 tris -> 58,665 total tris, 38,399 verts, 17 meshes, 9 nodes; 36B paint verts (`UV0` +20, dup `UV` +24, `HALF4` tangent +28); wheelbase/track fitted to Pulse. | `lod0_livery.bdae`: `40aef7f39eab9cd699fc7d5a6d2c7a739d142ff12bcfee2e9ad7a15dd2b6b905` | **Owner video (42.23 s):** Rendered cleanly in Garage and during turns/boosts in a race (expected Pulse texture/UV mismatch visible). |
| **2. Collision fit** (`scripts/fit-impala-collision.py`) | Affine transform of 24 HZC verts: scale `(0.869144980, 1.085103329, 0.975729015)`, translation `(0, -0.005010488, -0.306332328)` -> width `1.653748631`, length `4.410496473`, bottom Y `0.058875348`, roof Y `1.624153614`. Grid origin `(-0.970392525, 0.044450194, -2.124775410)`, extent `(1.940785050, 1.471365690, 4.610610485)` transformed preserving normalized coords (`1e-6`). | `collision.hzc`: `f105cf94ef5eece618c96852d8fccc715b404a9b6997dd06693539518b95cbe5` | **Owner video (102.59 s):** Completed BEAT ROLL, jumps, drifts, and checkered finish without geometry explosion; exact wall clearance not measured. |
| **3. Effects & HUD fit** (`scripts/fit-impala-effects.py`) | Replaced `electric`, `zone_front`, `zone_back` with `0.012` normal-offset Impala surfaces (3,204 verts / 4,860 tris each); moved `nos01..04` behind rear bumper; `node_backpanel` Y `1.774..2.213`, `node_window` Y `2.313..2.582` above roof `1.624`; 46,988 verts / 71,416 tris total. | `lod0_livery.bdae`: `0a67c3b2175a5d27d162ac99692dbd194f1d9bb72c9975de10c16b9feaf56551`<br>`nodes.bdae`: `1d2ce45f25e55485cee2bc26589da5cc1a5df495f6d3a9971c7b19c9d5044c17` | Independent C++ `decodeModel` & CRC checks pass; live race effect/HUD readability pending owner visual test. |

---

## Provenance and Verification Summary

| Original / Baseline File | Bytes | SHA-256 |
| --- | ---: | --- |
| `Game.exe` (depot `351991`, build `1687655`) | 8,635,392 | `2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2` |
| `vfs.dat` | — | `62d1beb2cc5536f42952af06e6bbb54f8cbf3f9655bad55092b402d544e7f6ee` |
| `vfs.zip` | — | `f0904bb0198f81bef4c4520c3ad15d6e3ba2dc3a7d69ebbce6d3ebf715908a1d` |
| `graphics/vehicles/alf/lod0_livery.bdae` | — | `df8c1a46b0c98bbd09f81fe8fdd58657ca974806d454c0ee1e1bcc18a6b08561` |
| `graphics/vehicles/decals/alf_01/batchTextures.brres` | 1,398,315 | `7805bdcc802a85f5d22e47053a08a50ccc37b158a76312a82d83cded684d26f0` |
| `alf_01` embedded DDS | 1,398,256 | `ebb628479c75d192b8bb770e8f2cb21537f76a64a8cc09b7093e7cc6fbf3de41` |
| `scripts/config/paint_PC.luac` | 28,289 | `f61490352dfdabcb80d532ce7b3dfa0be16ee0fd4ae5785403cfe741d9105d` |
| Impala 1967 user GLB input | — | `a12bf92cf775110ad7c844af51c3237e1d7424fdac4b931883facc8c5a4a7867` |

---

## See also

- [Research](Research)
- [Customs-tutorial](Customs-tutorial)
- [Modding](Modding)
- [Mods](Mods)
- [Research-Mods-VFS-and-Loose-Cache](Research-Mods-VFS-and-Loose-Cache)
- [Research-Car-Capacity-Slots-and-Save-Migration](Research-Car-Capacity-Slots-and-Save-Migration)
