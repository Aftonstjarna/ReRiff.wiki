> [Home](Home) · [Mods, Custom Cars, Liveries, and VFS](Research#mods-custom-cars-liveries-and-vfs) · Mods VFS & Loose Cache

# Mods VFS, Override Precedence, and Loose Cache

Native discovery, mount precedence, and loose-asset archive caching built around the original Windows virtual filesystem (`vfs.dat` / `vfs.zip`) without modifying `Game.exe` on disk.

| At a Glance | Details |
| --- | --- |
| **Category** | Mods, Custom Cars, Liveries, and VFS |
| **Verified Against** | Steam depot `351991` / build `1687655` (`Game.exe` SHA-256 `2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`); ReRiff `1.4.0-beta.11`–`1.4.9`, `1.4.1-beta.2`; standalone `LiveryMaker` (`81f66dc5...`) |
| **Key Addresses / Symbols** | `0x55E130` (scanner), `0x55E740` (initial loader), `0x55ED80` (secondary loader), `0x55EDE7` (patched call), `0x55F0F4..0x55F12F` (descending ID insert), `0x560230` (lookup), `0x5614E0` (vector push move), `0x44F6F0` (string move), `0x44F9B0` (string assign), `0xBFCD2C` (file manager) |
| **Status** | Named mod folders & loose `assets/` cache **shipped** (`1.4.x`); automatic >31 overflow merging (`mods/.reriff-merged-<hash>`) **in development / fixture-tested** |

**Contents:** [Original VFS Architecture and Addresses](#original-vfs-architecture-and-addresses) · [Override Precedence Correction](#override-precedence-correction) · [Native String Ownership and Loose Cache](#native-string-ownership-and-loose-cache) · [Shipped ReRiff Behavior vs Development Work](#shipped-reriff-behavior-vs-development-work) · [Provenance and Verification Summary](#provenance-and-verification-summary) · [See also](#see-also)

---

## Original VFS Architecture and Addresses

Original `Game.exe` addresses use preferred image base `0x400000` (RVAs equal `VA - 0x400000`). The file manager instance is stored at global `0xBFCD2C`.

### Native Function and Global Reference

| VA | RVA | Observed Size / Bytes | Role & Verified Behavior |
| --- | --- | --- | --- |
| `0x44F6F0` | `0x4F6F0` | 106 bytes (`ddddfd16...`) | Wide-string move; transfers long-string pointer, clears source pointer and length, and resets capacity to `7`. |
| `0x44F9B0` | `0x4F9B0` | 10-byte guard (`eac69ef9...`) | Wide-string assign (`thiscall`, path + char count on stack); guard `55 8b ec 53 8b 5d 08 56 8b f1`. |
| `0x52C610` | `0x12C610` | — | Initial vector insertion called from `0x55EAA1`. |
| `0x55E130` | `0x15E130` | — | Directory scanner (`ECX` = native wide-string dir, `EDX` = output vector); uses `FindFirstFileW`/`FindNextFileW`, skips subdirectories, non-recursive. |
| `0x55E740` | `0x15E740` | — | Static initial loader; scans path at object `+0x18` for stock archives, then calls secondary loader at `0x55ECBE`. |
| `0x55ED80` | `0x15ED80` | — | Secondary loader; calls scanner at `0x55EDE7` (original bytes `E8 44 F3 FF FF`) with dir string via `0xBFCD08 + 0x14`. |
| `0x55F0F4..0x55F12F` | `0x15F0F4..0x15F12F` | — | Descending volume-ID insertion search before calling vector insert `0x561960`. |
| `0x560230` | `0x160230` | — | Resource lookup; scans mounted vector (`+0x48`, `+0x4C`, `+0x50`) from index `0`, returning the first match via `0x598D50`. |
| `0x560780` | `0x160780` | — | Native `.dat` index loader. |
| `0x560CB0` | `0x160CB0` | — | Native archive checksum validator. |
| `0x5614E0` | `0x1614E0` | 150 bytes (`fbe2ff8b...`) | Vector push move (`ret 4`, guard `55 8b ec 56 8b f1 57 8b 7d 08`); **moves** the 28-byte entry rather than copying a borrowed buffer. |
| `0x561960` | `0x161960` | — | Native vector insertion called at `0x55F12F` (`E8 2C 28 00 00`). |
| `0x597940` / `0x597C00` / `0x597B60` | `0x197940` / `0x197C00` / `0x197B60` | — | Archive stream constructor, read, and destructor. |
| `0x598420` | `0x198420` | — | Native ZIP opener. |
| `0x598D50` | `0x198D50` | — | Index-tree path lookup called per mounted archive record (`record + 8`). |
| `0xBFCD08` | `0x7FCD08` | — | Global pointer whose `+0x14` supplies the secondary directory path. |
| `0xBFCD2C` | `0x7FCD2C` | — | Global file manager singleton pointer (`mods_manager`). |

### Native Struct Layouts

| Structure | Size | Field Layout |
| --- | --- | --- |
| MSVC native wide string | 24 bytes | `+0`: 16-byte inline buffer / heap pointer union; `+16`: length; `+20`: capacity (`< 8` selects inline buffer). |
| Discovery entry | 28 bytes | `+0`: `DWORD` volume ID; `+4`: 24-byte MSVC wide string holding full archive stem (without `.dat`/`.zip`). |
| Mounted archive record | 20 bytes | Stored in mounted vector at file manager `+0x48` (begin), `+0x4C` (end), `+0x50` (capacity); `+8`: index-tree pointer; `+12`: `DWORD` volume ID. |

### Native Discovery and Path Normalization Constraints

- `0x55E130` accepts numbered hexadecimal volume suffixes and assigns base-volume ID `0` to unnumbered stems (such as stock `vfs`). It is not an arbitrary filename scanner on its own.
- When entries are inserted directly into the discovery vector (bypassing filename filtering), the mount pass accepts any stem and appends `.dat` and `.zip`. No `vfs` prefix or numeric suffix is required by the archive format itself.
- Low-level index lookup (`0x598D50`) requires **lowercase, backslash-separated** paths. In native fixture reads against the original stock archive, `graphics\vehicles\decals\alf_01\batchtextures.brres` succeeded (even though the original ZIP member spelling uses an uppercase `T`), whereas mixed-case `batchTextures.brres` failed against generated lowercase indexes.

---

## Override Precedence Correction

An early beta assumption held that secondary loading appends records to the end of the mounted vector, which would have caused stock archive ID `0` to shadow mod archives. Direct disassembly and native execution of `0x55ED80` disproved that premise:

| Address | Instruction Bytes | Effect |
| --- | --- | --- |
| `0x55F0F4` | `8B 95 68 FF FF FF` | Loads incoming volume ID into `EDX`. |
| `0x55F0FA` | `83 C0 0C` | Addresses existing mounted record's volume ID (`+12`). |
| `0x55F100` | `39 10 76 0A` | Compares existing ID against incoming ID (`unsigned <=` branches past increment). |
| `0x55F104` | `46 83 C0 14` | Advances insertion index (`ESI`) and 20-byte record pointer. |
| `0x55F10E` | `8B FE` | Selects computed insertion slot. |
| `0x55F110..0x55F124` | — | Computes `begin + position * 20` for insertion. |
| `0x55F12F` | `E8 2C 28 00 00` | Calls vector insertion `0x561960`. |

Because `0x560230` returns the **first** matching mounted record from index `0`, inserting in **descending** volume ID order places higher IDs ahead of lower IDs (and inserts equal IDs before existing peers). Named mod folders receive increasing free IDs in ordinal folder order (`mods/a/` < `mods/b/`), so later ordinal folders win duplicate paths over earlier folders and over stock ID `0`. Legacy numbered archives participate by their native IDs without requiring a separate lookup hook.

---

## Native String Ownership and Loose Cache

Passing a borrowed stack/heap buffer inside a 28-byte entry to `0x1614E0` causes a reproducible mount failure once the caller's temporary buffer is freed: `0x1614E0` moves the string through `0x4F6F0`, transferring ownership of any long-string buffer and resetting the source string's capacity to `7`.

ReRiff's cache adapter resolves this by:
1. Initializing an empty 24-byte native string with capacity `7`.
2. Calling original assign RVA `0x4F9B0` (`thiscall`, string pointer and character count on stack) so the game's own allocator owns long strings.
3. Moving the entry with RVA `0x1614E0`, leaving the native vector destructor to release the allocation.

Because the mount pass accepts arbitrary stems, overflow caches can be mounted directly from `mods/.reriff-merged-<hash>` without being rediscovered by ordinary `vfs*.dat` scanning.

---

## Shipped ReRiff Behavior vs Development Work

| Component / Feature | Status | Details & Constraints |
| --- | --- | --- |
| Secondary discovery hook (`ExperimentalMenu/mods_vfs.h`) | **Shipped (`1.4.0-beta.11`, stable `1.4.9`)** | Redirects only RVA `0x15EDE7` after verifying EXE hash and instruction guards; leaves `Game.exe` unchanged on disk. Marker `mods/.reriff-vfs` enables `mods/` scanning after migration. Full game restart required for mod changes (no hot-reload). |
| Named mod folders & font split | **Shipped (`1.4.0-beta.11`, `1.4.9`)** | Scans immediate `mods/<name>/` subfolders sorted ordinally, assigning free IDs in `1..31`. Refreshes `mods_manager` pointer from `0xBFCD2C` at discovery time so existing mounted IDs stay reserved. CJK/Latin font packs split by `graphics/fonts/reriff/cjk/` and `graphics/fonts/reriff/latin/` with loose metrics in each mod folder. |
| Migration planner (`1..31`) | **Shipped** | Moves root extra `vfs*.dat`/`.zip` pairs into `mods/` without modifying stock `vfs.dat`/`vfs.zip`; refuses symlinks, aliases, incomplete pairs, and conflicting same-name files. Higher-ID packs (>31) are kept with an error rather than moved or discarded without warning. |
| Loose `assets/` packages & cache (`ClientConfig/ModArchiveCache.cs`) | **Shipped (`1.4.1-beta.2`)** | Generates stored-ZIP pairs inside each mod folder from `assets/<lowercase-resource-path>` using the `packaging/native_archive.py` format. Live-verified with Pulse Test (`33` extracted files; extracting into `vfs/` instead of `assets/` caused mod count to drop 5 -> 4 and fall back to stock Pulse until renamed to `assets/`). |
| RiffRacer Customs loose export (`$LIVERY_TOOL`) | **Shipped in standalone tool** | Exports `assets/` + `livery-maker.json` (`reriff-livery-maker-v2`, `loose-v1`) with no `vfs.dat`/`vfs.zip`. Migrates hash-verified v1 archives on re-export; discards only complete, hash-verified loader cache pairs; refuses changed assets, unknown files, symlinks, and unsafe paths. |
| Overflow cache merging (`mods/.reriff-merged-<hash>`) | **Development / fixture-tested** | When >31 active mods exhaust IDs `1..31`, earlier mods retain slots and later mods merge in ordinal order into root-level `mods/.reriff-merged-<hash>`. Covered by `ModArchiveCacheSmoke.cs` and `test_mod_overrides.py --cache-smoke`, pending owner-confirmed over-limit live rendering test. |

---

## Provenance and Verification Summary

### Verified Reference and Probe Hashes

| File / Artifact | Bytes | SHA-256 |
| --- | --- | --- |
| Original `Game.exe` (depot `351991`, build `1687655`) | 8,635,392 | `2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2` |
| Original `graphics/vehicles/decals/alf_01/batchTextures.brres` | 1,398,315 | `7805bdcc802a85f5d22e47053a08a50ccc37b158a76312a82d83cded684d26f0` |
| `Game.exe` RVA `0x1614E0` (vector push move) | 150 | `fbe2ff8b37eaa23a5059c7b64d5497d7c06e591175edd1c56b4aa70e1a27557b` |
| `Game.exe` RVA `0x4F6F0` (wide-string move) | 106 | `ddddfd168f6985e222b5e14483be7861e8cf4aacd11466a3137f4cfeba853060` |
| `Game.exe` RVA `0x4F9B0` (wide-string assign guard) | 10 | `eac69ef9b884a24e8e9007d1252396fc04dd14e1da1c59e68cca33565eecc1fa` |

### Standalone `LiveryMaker` Source Snapshot Provenance

Recorded against standalone HEAD `81f66dc5aaa871a22b0bc9e5e2203ae6e862b2bc` (with local uncommitted loose-export edits):

| File | SHA-256 |
| --- | --- |
| `LiveryMaker/core.hpp` | `e1ff0e06b140fcb0c0f5f0529cbe3d2f43d5da75ce85357d170c0cdf5e91a177` |
| `LiveryMaker/main.cpp` | `1253b94cbb5ab93e2c70633def7034985d7f29456adc7e36148b9f73534af5b3` |
| `LiveryMaker/native_paint_check.py` | `6e44c5b11071338d367ec3627d86c6962d3c9519aebe1c7e57d2cb27b2b2956a` |
| `LiveryMaker/test.cpp` | `bf55735540e41410d6085da0743ec37c4cec50acf426ff6b436f59d08d6f25fd` |
| `LiveryMaker/validate_package.py` | `7283a2ce17e4036e67299b9ea35d4435c3d733bd608ef7892be0751e2ae8fe33` |

### Native Fixture and Test Coverage

- `ExperimentalMenu/test_mods_vfs.c` / `scripts/test_mod_overrides.py`: private relocated Wine mapping of hash-pinned `Game.exe` verified early and late hook installation, byte-for-byte read of all `1,398,315` bytes of stock `alf_01`, duplicate-path override by later ordinal folder, stock fallback, missing-resource null return, descending unique IDs, and `--cache-smoke` merged-cache mounting.
- `ClientConfig/Tests/ModArchiveCacheSmoke.cs`: cache reuse, content changes with unchanged size/mtime, source additions/removals, `.disabled` folders, root overflow cache placement, mixed archive/loose mods, >31 named mods, reserved slots, invalid paths, and corruption recovery.
- `test_language_component.py` / `test_font_packs.py`: CJK/Latin font splitting, legacy layout migration, conflict refusal, and rollback.

---

## See also

- [Research](Research)
- [Modding](Modding)
- [Mods](Mods)
- [Mod-loader](Mod-loader)
- [Research-Car-Capacity-Slots-and-Save-Migration](Research-Car-Capacity-Slots-and-Save-Migration)
- [Research-Car-Geometry-Liveries-and-Paint](Research-Car-Geometry-Liveries-and-Paint)
