> [Home](Home) · [Client, Menus, Input, and Unicode](Research#client-menus-input-and-unicode) · Fonts, CJK, Latin, and Unicode

# Fonts, CJK, Latin, and Unicode

Research into `Game.exe` VFS archives, native UTF-16 glyph lookup and visual splitting, Unicode tracing, `ParseOctane.dll` serialization, Last.fm metadata decoding, and friend-list UTF-8 widening establishes how non-ASCII filenames, CJK/Polish glyphs, and song metadata flow through the client.

| At a Glance | Details |
| :--- | :--- |
| **Category** | [Client, Menus, Input, and Unicode](Research#client-menus-input-and-unicode) |
| **Verified Against** | Supported `Game.exe` (`2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`); `vfs.dat` (`62d1beb2...44e7f6ee`); `vfs.zip` (`f0904bb0...715908a1d`); `Parse.NetFx45.dll` (`4e2f6514...eab678522`); `Parse.dll` (`21757cde...cf86ccb`); `ParseOctane.dll` (`d661606d...8e62e4`) |
| **Key Addresses / Symbols** | VFS (`0x560CB0`, `0x560780`, `0x55E130`, `0x598420`), font/text (`0x450340`, `0x450930`, `0x450C40`, `0x4551B0`, `0x455520`, `0x456E60`, `0x442F50`), `elVisual2d` (`0x442BD0`, `0x41E3B0`, `0x41E730`), `ParseOctane` (`060000DE`/`FC`/`F0`/`F4`/`F2`/`F3`), `gaNewTrackScreen.updateEssentiaLastFM` (`060014DE`), `gaOnline.getFriendsList` (`06001325`) |
| **Status** | CJK and Latin font packs (`1.4.0-beta.11` / `1.4.1-beta.3`), Unicode metadata/Last.fm patches, and friend-list UTF-8 decoding shipped; supplementary-plane (`> U+FFFF`) glyph shaping and `elJSON` `\uXXXX` escapes remain open |

**Contents:** [Native VFS Archive Format and Checksums](#native-vfs-archive-format-and-checksums) · [Native Font Rendering, Paged Atlases, and Polish Coverage](#native-font-rendering-paged-atlases-and-polish-coverage) · [Shared Unicode Text and Glyph Traces](#shared-unicode-text-and-glyph-traces) · [Metadata Transport, ParseOctane, and Last.fm UTF-8](#metadata-transport-parseoctane-and-lastfm-utf-8) · [Friend-List UTF-8 Decoding](#friend-list-utf-8-decoding) · [See also](#see-also)

---

## Native VFS Archive Format and Checksums

Modifying the original `vfs.dat` (`62d1beb2cc5536f42952af06e6bbb54f8cbf3f9655bad55092b402d544e7f6ee`) / `vfs.zip` (`f0904bb0198f81bef4c4520c3ad15d6e3ba2dc3a7d69ebbce6d3ebf715908a1d`) without updating the checksum fails with `vfs.dat is corrupt`. ReRiff packages fonts in separate numbered volumes (`vfs*.dat` / `.zip`).

| Function / Structure | VA (base `0x400000`) | Details & Verified Layout |
| :--- | :--- | :--- |
| VFS discovery | `0x55E130` | Enumerates `vfs*.dat`, parses nonempty hex suffix, maps matching `.zip` (`1`–`31` in current writer) |
| Index loader | `0x560780` | 5-DWORD header: magic `0x0300FFEE`, node count, file count, string-pool bytes, member-CRC32 sum |
| Checksum validator | `0x560CB0` | Stack arg record (`+0x00` ZIP ctx, `+0x10` expected sum); adds member CRC32 into `EBX` (`0x560D2B`), compares mod-2^32 sum (`0x560D79`); returns `BYTE`, `ret 4` |
| ZIP open | `0x598420` | Filename in `ECX` (`ExperimentalMenu/test_native_archive.c` validates against original EXE) |
| Texture dimensions | `0x494D60` | Constructs `graphics/<token>/batchTextures.brres` (probe confirmed `found=1 width=8192 height=8192` for `fonts/reriff/cjk/jp`) |

- **Original index metrics:** `903` nodes (`4` WORDs each after 4-WORD root: name offset, next sibling, first child, flags; `0xFFFF` = none, `0x3FFF` = dir, else file index), `686` file records (`7` DWORDs each: source `2`, method, compressed, uncompressed, name length, local-header offset, CD-relative offset), `8,790`-byte ASCII string pool, `35,250` bytes total, member-CRC32 sum `0x2CD14455` (sum, not whole-ZIP CRC or XOR).
- **Consolidated schema-2 CJK volume (`vfs3`):** Single volume merging base and HD resource groups: `36` nodes, `15` files, `401`-byte name pool, member-CRC32 sum `0xD108AF6F` (`scripts/test_cjk_consolidation.py`).

---

## Native Font Rendering, Paged Atlases, and Polish Coverage

Original `Game.exe` already uses UTF-16 code units in `generateVisual` and supports one alternate fallback font at font `+0x68`, but misses non-Latin glyph coverage and assumes special single-glyph artwork for alternate-atlas coordinates.

### Verified Native Font, Visual, and Glyph Functions

| Role | Address / RVA | Guard / Prologue Bytes | Verified Behavior & Offsets |
| :--- | :--- | :--- | :--- |
| `elUIItemText` ctor | `0x450340` | `55 8B EC 6A FF` | Receives pos in `XMM2`/`XMM3`; tests font `+0x68` at `0x450568` and creates second `elVisual2d` only if present |
| Text setter | `0x450930` | Calls `0x455520` at `0x450994` (`E8 87 4B 00 00`) | Passes output ptr and UTF-16 text to layout |
| `elUIItemText` colour (vtable `0x9FA270`, slot 4) | `0x450C40` | `55 8B EC 56 FF 75 08` | Calls `0x448500`; unless item `+0x10 == 3`, calls `0x442F50` on primary `+0x1C4` only (skips alternate `+0x1C8`) |
| `elVisual2d` colour setter | `0x442F50` | — | Writes RGBA at `+0x90..+0x9C`; sets dirty bit `0x100` at `+0x170` on change |
| `elVisual2d` fixed allocator | `0x442BD0` | Pool `0xBBCF74` | `380`-byte stride (`elUIItemText` also calls at `0x4504FB`/`0x450584`) |
| `elVisual2d` ctor / scalar dtor | `0x41E3B0` / `0x41E730` | `ret 4` (dtor) | Virtual-base `0x999EFC`, ref subobject at `+0x174` (vtable `0x999EF8`, count `+0x178`); dtor receives **`+0x174`** in `ECX` and subtracts `0x174` |
| `elVisual2d` textured ctor / setters | `RVA 0x1E7F0` / `0x54F90` / `0x55010` / `0x1EEF0` | `55 8B EC 53 8B 5D 08` | Used for paged atlas extra visuals; child/glyph ctor `0x41EE00`, list `0x41EEF0` |
| `elViewport.addContent` / `removeContent` | `0x457BB0` / `0x457CE0` | `ret 4` | `ECX` = viewport; SSP vector `+0x1B0/+0x1B4/+0x1B8`; `gaGame.ms_pInstance` (`RVA 0x7E9D24`, 12 slots `+20`, lower `+68`) |
| `setVisibleCached` / `setContextDirty` | `0x4535E0` / `0x453580` | `__cdecl` | `setVisibleCached(visual, bool)` skips `+0x14`; `setContextDirty` references relocated `RVA 0x7FCC0C` |
| Font ctor / dtor | `0x4551B0` / `0x455090` | — | Converts `36`-byte raw glyph records to `44`-byte records; line height `+0x20` (`0x455428..0x4554DF`) |
| `generateVisual` | `0x455520` | `55 8B EC 83 E4 F8` | `0x455790` (`0F B7 04 41`) reads 16-bit code unit -> calls `0x456E60` (`0x455797`) |
| Glyph lookup | `0x456E60` | `55 8B EC 56 57`, `ret 8` | `ECX` = font, `[EBP+8]` = `uint16_t` char, `[EBP+0xC]` = `bool *isAlt`. Vector `+0x28/+0x2C`, alt `+0x68`, default `+0x34`, CR/LF `+0x38` |
| String width | `0x456450` | `55 8B EC 51 53` | Hooked before measurement to attach owned fallback |

- **CJK fallback fixes:**
  1. *Consecutive fallback drift:* Native `generateVisual` replaces relative Y with raw bearing (`0x455881`: `8B 41 20 89 47 18`) and switches pen update (`0x4558EC`: `80 7C 24 0E 00`). ReRiff restricts those branches to foreign fallbacks so owned fallback records advance normally.
  2. *Mixed-script split (`0x455F43..0x456232`, `0x456001`):* Hook at `0x455FDF` (`F3 0F 10 46 04`) canonicalizes owned alternate glyphs (`+0x18/+0x1C` matching `+8/+0x0C`) to computed world X/Y (`XMM4`/`XMM3`) before native extraction removes them from the primary chain.
  3. *Text colour (`0x450C40`):* Forwards `0x442F50` to `+0x1C4` and `+0x1C8` when owned Noto tokens match, restoring cyan highlight and white reset.
  4. *Direct drawing (`diagnostics.cjk_direct_probe=1`):* Pause/NowPlaying and leaderboard layouts pass a null alternate visual to `0x455520`. ReRiff maintains a 64-entry weak-primary/strong-alternate `elVisual2d` map (transform `+0x28` 64B, pos `+0x68/+0x6C`, scale `+0x70/+0x74`, atlas `+0x78`, UVs `+0x80`). Animated race text (e.g., `gaTrackManager.tickScrollingText`) can update inline outside menu ticks.
  5. *Centred pause alignment (`0x455D3C..0x455ED3`):* Detours `0x455D90` (`F3 0F 10 05 18 66 A0 00`, limit `2` -> `3` for owned CJK) and `0x455DD6` (`F3 0F 59 40 10`, multiplying by alternate font texture width instead of primary `+0x10`).
  6. *Paged HD atlases (32/64/96 px):* Keeps canonical `32` px `RRCF` v1 layout metrics (`U+0000..U+FFFF` BMP lookup active; Noto CJK `f8d157532fbfaeda587e826d4cd5b21a49186f7c` has `44,810` codepoints = `42,220` BMP + `2,590` supplementary) and selects `8192x8192` DXT3 pages (~`64 MiB` decoded each: `1` page at `<= 32` px, `3` at `<= 64` px, `7` at `> 64` px), splitting extra pages post-vertical alignment at `RVA 0x563D9` (`8B 75 08 F3 0F 10 44 24 24`) via `page * 2` tags on `Umin`, syncing rotation (`+0xC4`) and pivot (`+0xD4/+0xD8/+0xDC`).
- **Polish / Latin coverage (`packaging/fonts/noto-latin.json`):** Trace on `Dawid Podsiadło` showed `U+0142` intact at `FindNextFileW` and layout caller `RVA 0x5063A`, turning into `U+003F` at glyph lookup `RVA 0x56E60`. Noto Sans (`29b4ec6df2522a8aee279414b78a07910b065874`, SHA-256 `bfb7bb691513f12e734dc346c03a03f784912432d7e3fa8e56efcf906fe86b3d`) adds `U+00A0`–`U+024F` behind native primary and CJK fallback priority using canonical `32` px layout across `32/64/96` px textures.

---

## Shared Unicode Text and Glyph Traces

`ExperimentalMenu/unicode_trace.h` (`[diagnostics] unicode_trace=1` -> `logs/ReRiff-unicode.log`, 4 MiB / 4,096 records max) intercepts `FindFirstFileW` (IAT `0x0092D078`), `FindNextFileW` (`0x0092D068`), `MultiByteToWideChar` (`0x0092D10C`), shared layout (`0x00455520`), and glyph lookup (`0x00456E60`).

- **Proton trace 1 (`BUCK‐TICK - くちづけ.mp3`, `049732d3...259cdf`, 58 lines):** ID3v2.4 UTF-8 `TIT2`/`TPE1`/`TALB` held `U+304F U+3061 U+3065 U+3051` and artist `U+2010`. Filename `FindNextFileW` (line 26) and layout (line 28) kept all units intact, returning `U+003F` glyphs across picker, Now Playing, and song-info paths. Artist labels at layout already carried literal `U+003F` despite `U+2010` surviving in filenames and TPE1.
- **Proton trace 2 (`BUCK‐TICK - 月下麗人.mp3`, `BUCK‐TICK - ドレス.mp3`, `ab36580c...1c76a52`, 84 lines):** Katakana `U+30C9 U+30EC U+30B9` and kanji `U+6708 U+4E0B U+9E97 U+4EBA` survived enumeration and layout across picker, Now Playing, and song-info before hitting `U+003F` at glyph lookup; artist again carried literal `?`.

---

## Metadata Transport, ParseOctane, and Last.fm UTF-8

Tracing `Parse.Internal.HttpClient.ExecuteAsync` (`NewsHeaders/MetadataTrace.cs`, `metadata_trace=1` -> `logs/ReRiff-metadata.log`) alongside native probes (`metadata_source_trace=1`) isolated two distinct client-side loss sites:

1. **`ParseOctane.dll` ANSI string conversions:**
   - `wsNetworkParseImpl.updateObject(int, sbyte*, sbyte*)` (`0x060000DE`, IL `000D`/`0013`) constructed managed keys and values via `String(sbyte*)` (interpreting UTF-8 bytes as Windows-1252, e.g., sending `あさひなぐ` mangled to `/classes/Track`).
   - `wsNetworkParseImpl.refreshObjectFromString` (`0x060000FC`, IL `002E`) called `Marshal.StringToHGlobalAnsi`, `strncpy` (`4095` bytes into a `4096`-byte buffer), and `Marshal.FreeHGlobal`.
   - Equality and range query builders `findAllObjectsTypeWhere` (`0x060000F0`, 4 sites), `findSortedObjectsTypeWhere` (`0x060000F4`, 1 site), and `findAllObjectsTypeWhereRange` (`0x060000F2` 2 sites, `0x060000F3` 1 site; width bounds `value ± range * 0.5`) used the same `String(sbyte*)` conversion.
   - **Patch (`Patcher --metadata-utf8`, `--metadata-query-utf8`, `--metadata-range-query-utf8`):** Replaces value decode/alloc sites with `ReRiff.MetadataText.DecodeValue(value, key)` (max 65,536-byte terminator scan) and `AllocateValue(value, key)` (max 4,094 UTF-8 data bytes + NUL on scalar boundaries), scoped strictly to `Title`, `Artist`, `Album`, `Genre` and `SongName`/`SongTitle`/`ArtistName`/`AlbumName` aliases behind `[diagnostics] metadata_utf8_probe=1`. All `240` unrelated managed methods and `25` native RVAs (first 16 bytes) remain unchanged (`Managed/MetadataTextSmoke.cs`, `MetadataQuerySmoke.cs`, `LastFmPatchVerify.cs`).
2. **Last.fm JSON response conversion (`BUCK?TICK`):**
   - Native source probe verified MP3 ID3v2 decoder `0x4F87E0` -> `0x4F89E8` (`0x4F8A09` `+4` title, `0x4F8A51` `+8` artist, v1 `+3/+0x21`, post-copy `0x4F8A5A` `8B 45 0C 8B 4C 24 10`) -> worker `+0x4C/+0x14C` -> `wsSystem elSystemPC` (`0x9FA1A8`) slots `+40` (`0x44F0C0`, `ECX+0x16C` `8D 81 6C 01 00 00`) and `+44` (`0x44F0D0`, `ECX+0x26C` `8D 81 6C 02 00 00`) all retained valid UTF-8 `42-55-43-4B-E2-80-90-54-49-43-4B` (`BUCK‐TICK`).
   - `gaNewTrackScreen.updateEssentiaLastFM` (`0x060014DE`, RVA `0x34FE9C`, 12-byte header `0B 30 08 00 22 06 00 00 4A 14 00 11`, `0x622` code bytes) called `elCodec.UTF8ToWindows1252` (`0x06001802`, native `RVA 0x1C2500`, `55 8B EC 83 EC 0C`) at `IL_00BF` on the entire HTTP body before reading `artist/name` (`IL_021F..02F6`) and overwriting artist `+480` (`IL_0323`).
   - **Patch (`ExperimentalMenu/lastfm_utf8.h`, `[diagnostics] lastfm_utf8_probe=1`):** Replaces the 31-byte CIL block at `RVA 0x34FF4E` (`IL_00A6..IL_00C4`) with `ldloca.s 47; ldloca.s 48; call 0x06000631; pop` + NOPs (`12 2F 12 30 28 31 06 00 06 26 ...`), copying raw UTF-8 via `std::basic_string::operator=` while leaving `0x06001802` untouched for all other callers. Native `elJSON.parse` (`RVA 0x1D0B00`), `getValueAsString` (`0x1D0E90`), and dtor (`0x1D0AD0`) handle raw UTF-8, though `elJSON` drops `\uXXXX` escapes (e.g., `BUCK\u2010TICK` becomes `BUCKTICK`).
   - **Live validation:** Fresh runs confirmed end-to-end UTF-8 retention for `あさひなぐ` (`E3-81-82-E3-81-95-E3-81-B2-E3-81-AA-E3-81-90`) and `BUCK‐TICK` (`U+2010`) across native source, range-query predicate, `/classes/Track` upload/response, and Now Playing/leaderboard/pause rendering (final bridge SHA-256 `096b323a...d5a48850eefa3bbf1db2ea280`; Notify `351cc6fa...ab5c9c74`). Pre-existing damaged server/cache records are not rewritten.

---

## Friend-List UTF-8 Decoding

A local Unicode trace captured `HungryShark\u00E2\u0084\u00A2` (`E2 84 A2` UTF-8 bytes widened individually as Latin-1) at font layout instead of `HungryShark™` (`U+2122`).

| Original Method | Token | RVA | Layout / Guard SHA-256 |
| :--- | :--- | :--- | :--- |
| `gaOnline.getFriendsList` | `0x06001325` | `0x30D81C` | `12`-byte header + `675`-byte body; `aeff41b5d6c74ff0232a6f9d226e7303a37c1d13fd7a6e41ad332ba22b1a62d9` |
| `elStringManager.strncpyChar` | `0x060016E8` | `RVA 0x025C40` | Byte-widening copy into 1024-byte buffer |
| `gaFriendsMenu.setupFriendList` | — | `0x32F970` | Clips at `IL_0265` and creates native text at `IL_02D3` |
| `util.utf8towcs` | `0x060012EA` | `0x30A294` | `12`-byte header + `359`-byte body; arg 3 = UTF-16 word capacity incl. NUL; `d4252a387606004d3a141fb564e07ce53a08f0c4e534e82a96864fc130c15e5f` |

- **10-byte patch (`0x30D81C + 12 + 0x01B4`):** Replaces `20 00 04 00 00 28 E8 16 00 06` (`ldc.i4 1024; call strncpyChar`) with `18 1E 62 28 EA 12 00 06 26 00` (`ldc.i4.2; ldc.i4.s 8; shl` -> `512` UTF-16 words; `call util.utf8towcs; pop; nop`), preserving the 1024-byte buffer, branch targets, exception regions, and account-ID handling (`FriendUtf8Smoke` verified under x86 .NET Framework; supplementary-plane behavior in `util.utf8towcs` unchanged).

---

## See also

- [Home](Home)
- [Research Index](Research)
- [Client, Menus, UI, and Scroll](Research-Client-Menus-UI-and-Scroll)
- [File Picker and Kana Search](Research-File-Picker-and-Kana-Search)
- [Language Fonts](Language-fonts)
- [Last.fm](Last.fm)
- [ReRiff Additions](ReRiff-additions)
