> [Home](Home) · [Research Encyclopedia](Home#research-encyclopedia) · Master Index

# Research master index

Complete categorized catalog of verified disassembly notes, CIL/IL inspection, native C++ subsystem recovery, and implementation boundaries across *Riff Racer* and ReRiff.

**Categories:** [Audio, Analysis, and Track Generation](#audio-analysis-and-track-generation) · [Client, Menus, Input, and Unicode](#client-menus-input-and-unicode) · [Engine Internals, Rendering, and Decomp Tiers](#engine-internals-rendering-and-decomp-tiers) · [Mods, Custom Cars, Liveries, and VFS](#mods-custom-cars-liveries-and-vfs) · [Progression, Prestige, and Multiplayer](#progression-prestige-and-multiplayer) · [Verification methodology](#verification-methodology)

---

## Audio, Analysis, and Track Generation

| Article | Scope | Key Sources / Symbols |
| --- | --- | --- |
| [Audio analysis, M4A, and FLAC](Research-Audio-Analysis-M4A-and-FLAC) | FLAC high-rate resampling via Ogg resampler, `decode_worker_dispatch` vs. `wsAudioVoice::openDecoder` playback split, removed M4A class comparison, and Last.fm in-race detection | `0x48d9c0`, `0x5a2960`, `0x4f9080`, `0x5623e0`, `audio_decode_dispatch.h` |
| [BPM difficulty cliff, loudness, and trackgen](Research-BPM-Difficulty-and-Track-Generation) | `adjustBpm` `<100` doubling cliff (`199` vs. `200` BPM), 6-star difficulty boundaries, volume-normalization claims vs. RMS gating, and `ReRiff-DAT` ↔ `libsubsystems.a` parity oracle | `gaAudioAnalysis`, `0x06000EC6`, `trackgen::*`, `parity_oracle.cpp`, `decomp_parity.rs` |

---

## Client, Menus, Input, and Unicode

| Article | Scope | Key Sources / Symbols |
| --- | --- | --- |
| [Client menus, UI, and scroll](Research-Client-Menus-UI-and-Scroll) | Native **Servers** menu hooks, canonical `game_layouts.h` structs, sprite/knob vertex color propagation, Settings/Root scroll coupling, menu consistency audit, and launcher performance profiling | `gaMenu`, `elUIItem`, `0x7a5a7c`, `0x8ec40`, `ExperimentalMenu/game_layouts.h` |
| [Controller input and manual speed](Research-Controller-Input-and-Manual-Speed) | Dual native/managed input paths (`DInput`/`XInput`), graphical binding remapper vs. native masks, and `manual_speed_offset` trigger paths | `gaPlayerLocal::tickInput`, `elInputManager`, `Controls` tab |
| [File picker and kana search](Research-File-Picker-and-Kana-Search) | Music picker LT/RT A–Z group jumps, post-race focus preservation, in-game Win32 text entry overlay, and romaji/kana search matching | `gaTrackSelect`, `picker_search.h`, `KanaSearch.cs` |
| [Fonts, CJK, Latin, and Unicode](Research-Fonts-CJK-Latin-and-Unicode) | DirectWrite CJK & Latin glyph atlases, Polish diacritics fallback, UTF-8 metadata transport for filenames/friends, and `unicode_trace` font probes | `cjk_fonts.h`, `font_builder.py`, `friend_utf8.h`, `unicode_trace.h` |

---

## Engine Internals, Rendering, and Decomp Tiers

| Article | Scope | Key Sources / Symbols |
| --- | --- | --- |
| [Decomp recovery tiers](Research-Decomp-Recovery-Tiers) | Definitions, verification gates, and audit rules for Tier 1 (byte-identical MSVC), Tier 2 (matching x86 assembly), and Tier 3 (integrated portable C++17) | `Decomp/recovered/subsystems/`, `libsubsystems.a` |
| [Engine startup, frame loop, and workers](Research-Engine-Startup-Frame-and-Workers) | Native `WinMain` / CRT startup, D3D9 device creation and `Present` frame pacing (`vsync.h`), message pump, and `DecodeWorkerThread` lifecycle | `0x48d9c0`, `0xa1528`, `0xa1cd0`, `render.hpp`, `decode_worker.hpp` |
| [Track strips and rendering](Research-Track-Strips-and-Rendering) | Procedural `gaTrackStrip` constructor geometry pools, visual retention ring buffers, and exact model-bounds scenery occluder | `gaTrackStrip`, `race_culling*.h`, `getModelExtents` |

---

## Mods, Custom Cars, Liveries, and VFS

| Article | Scope | Key Sources / Symbols |
| --- | --- | --- |
| [Car capacity, slots, and save migration](Research-Car-Capacity-Slots-and-Save-Migration) | Fixed 22-slot `gaVehiclePaintManager` layout (796 B), 9-pack bitmask cap, `RRCAR001` save envelope, donor replacement fallback (`origin.txt`), and unlock/pricing tables | `0x2D7260`, `0x31ABD4`, `CarSlotRegistry.cs`, `CarSaveEnvelope.cs` |
| [Car geometry, liveries, and paint](Research-Car-Geometry-Liveries-and-Paint) | EADB model/skeleton/collision authoring (`1967-impala`), decal `batchtextures.brres` wiring, paint RGB export, multiplier bracket atlases, and `LiveryModComposer` stacking | `LiveryModComposer.cs`, `CarModComposer.cs`, `RiffRacer-Customs` |
| [Mods VFS and loose cache](Research-Mods-VFS-and-Loose-Cache) | Secondary archive discovery in `mods/`, 31-volume descending lookup order, `.reriff-cars-*` loose asset cache generation, and overflow merging | `mods_vfs.h`, `ModArchiveCache.cs`, `native_archive.py` |

---

## Progression, Prestige, and Multiplayer

| Article | Scope | Key Sources / Symbols |
| --- | --- | --- |
| [Multiplayer, singleplayer, and upstream](Research-Multiplayer-Singleplayer-and-Upstream) | Fresh save allocation before serialization, Singleplayer Friend-or-Foe leaderboard mixing, missing local ghost cache fixes, upstream `riffapi-local-extended` diff, and 2026-11-30 repo audits | `Singleplayer.cs`, `ProgressionRemote.cs`, `ServerSync/` |
| [Prestige and progression boundaries](Research-Prestige-and-Progression-Boundaries) | Native achievement IDs, 30-level vs. extended-level curves, XP/coin fields (`0x2FC...`), rank/ghost prestige banners, and `gaUnlockManager` boundaries | `progression_*.h`, `ProgressionDomain.cs`, `Prestige` |

---

## Verification methodology

Findings across this encyclopedia distinguish original vanilla game behavior, shipped ReRiff modifications, and unshipped research/decomp artifacts.

| Layer | Verified Reference / Tooling |
| --- | --- |
| **Original Win32 / CIL Executable** | Steam depot `351991` / build `1687655` `Game.exe` (SHA-256 `2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`, 8,635,392 bytes), `Parse.dll`, `ParseOctane.dll`, `Parse.NetFx45.dll` |
| **Stock Archives & Config** | `vfs.dat` / `vfs.zip` (volume `0`), GFCF `20`-byte header / `32`-byte record format, Lua 5.1 `.luac` / `.luac64` bytecode |
| **C++17 Decompilation** | `RiffRacerDecomp` (`decomp` branch) — 11 integrated subsystems (`libsubsystems.a`) built with `-std=c++17 -Wall -Wextra -Wpedantic -Werror` |
| **DSP & Trackgen Parity** | `ReRiff-DAT` (`decomp_parity.rs` ↔ `trackgen-oracle`) comparing MFCC features, SBic segmentation, `adjustBpm`, bar grid, loudness, and Q15 resampling |
| **Runtime Checks** | Zig `0.14.1` (`-target x86-windows-gnu`), `.NET 8` smoke suites, Python `check_repo_rules.py`, and Proton `11.0` Wine headless checks |
