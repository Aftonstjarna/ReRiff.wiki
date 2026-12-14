> [Home](Home) · [Audio, Analysis, and Track Generation](Research#audio-analysis-and-track-generation) · Audio Analysis, M4A, and FLAC

# Audio Analysis, M4A, and FLAC

Native audio research in `Game.exe` establishes a strict split between the offline track-analysis worker and the real-time race playback factory, explains the 44.1 kHz FLAC resampling fix, documents the removed M4A path, and records the playback/metadata hooks used for Last.fm scrobbling.

| At a Glance | Details |
| :--- | :--- |
| **Category** | [Audio, Analysis, and Track Generation](Research#audio-analysis-and-track-generation) |
| **Verified Against** | Supported `Game.exe` (Steam depot 351991, build 1687655, manifest 8951408038967536554, 8,635,392 bytes, SHA-256 `2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`); supplied older `Game.exe` (8,756,736 bytes, PE linker timestamp `2017-02-07 12:41:06` UTC, SHA-256 `ba9913af9c788b68f30defd311edfa5b9c0dc07d19edf4b34c4123f23bdb98ce`) |
| **Key Addresses / Symbols** | `decode_worker_dispatch` (`0x48D9C0` / RVA `0x8D9C0`), `wsAudioVoice::openDecoder` (`0x5A2960`), `wsAudioDecoder` vtable (`0x00A008A4`), FLAC/MP3/Ogg wrappers (`0x4F9080`, `0x4F87E0`, `0x4F8A90`), Ogg resampler (`0x5623E0`, `0x562630`), `gaRace` vtable (`0x7A399C`), `gaAudioManager` |
| **Status** | 44.1 kHz FLAC resampling shipped (`1.4.1-beta.2` / stable `1.4.9`); pluggable worker dispatch (`ExperimentalMenu/audio_decode_dispatch.h`) implemented and pending human testing; Last.fm scrobbling shipped (`1.4.0`); M4A/AAC playback and analysis remain unimplemented |

**Contents:** [Audio Decoder Split](#audio-decoder-split) · [High-Rate FLAC Analysis Resampling](#high-rate-flac-analysis-resampling) · [M4A Removal and Older EXE Comparison](#m4a-removal-and-older-exe-comparison) · [Tempo, Sections, and Leaderboard Compatibility](#tempo-sections-and-leaderboard-compatibility) · [Last.fm Race Playback Observation](#lastfm-race-playback-observation) · [See also](#see-also)

---

## Audio Decoder Split

`Game.exe` separates audio decoding into two distinct native subsystems:

1. **Analysis worker dispatch (`decode_worker_dispatch`, VA `0x48D9C0`, RVA `0x8D9C0`):** Decodes an entire in-memory audio buffer into mono float PCM and title/artist strings on `RrDecodeWorkerThread` (`0x24C` bytes) before track generation runs.
2. **Real-time race playback factory (`wsAudioVoice::openDecoder`, VA `0x5A2960`):** Instantiates streaming decoders (`wsAudioDecoderMP3`, `wsAudioDecoderOgg`, `wsAudioDecoderFLAC`) implementing the 10-slot (`40`-byte) `wsAudioDecoder` base vtable at VA `0x00A008A4` for live race audio playback.

In `ExperimentalMenu/audio_decode_dispatch.h`, ReRiff replaces the earlier single call-site hook at RVA `0x8DB0B` (`ExperimentalMenu/flac_sample_rate.h`) with a full `decode_worker_dispatch` detour at RVA `0x8D9C0`. This hook uses canonical 32-bit layouts from `ExperimentalMenu/game_layouts.h` and dispatches by extension across a 16-slot registry (`RR_AUDIO_DECODE_MAX_HANDLERS`, seeded with `.flac`, `.fla`, `.mp3`, and `.ogg`), while preserving original buffer ownership and Ogg resampling for high-rate FLAC. This `audio_decode_dispatch.h` hook is implemented and pending human testing; M4A/AAC playback and analysis remain unimplemented across both the analysis worker and `wsAudioVoice::openDecoder`.

### Verified Native Audio Addresses and Guards

| Symbol / Role | VA (base `0x400000`) | RVA | Verified Guard / Prologue Bytes | Notes / ABI |
| :--- | :--- | :--- | :--- | :--- |
| `decode_worker_dispatch` | `0x48D9C0` | `0x8D9C0` | `55 8B EC 83 E4 F8 83 EC 0C 53 56 57 8B F9` | `__thiscall` worker loop (`RrDecodeWorkerThread *`); replaces `0x8DB0B` call-site patch (`E8 70 B5 06 00 83 C4 1C`) |
| `decode_mp3_buffer` | `0x4F87E0` | `0xF87E0` | `55 8B EC 83 E4 F8 83 EC 1C` | `ECX=input, EDX=bytes`, 7 stack args (caller-popped 28 bytes) |
| `decode_ogg_buffer` | `0x4F8A90` | `0xF8A90` | `55 8B EC 81 EC 18 03 00 00` | `ECX=input, EDX=bytes`, 3 stack args (caller-popped 12 bytes) |
| `decode_flac_buffer` | `0x4F9080` | `0xF9080` | `55 8B EC 6A FF` | `ECX=input, EDX=bytes`, 7 stack args (caller-popped 28 bytes) |
| `ogg_resample_create` | `0x5623E0` | `0x1623E0` | `55 8B EC 83 EC 18 66 0F 28 C1` | Ratio passed in `XMM1` / `XMM2` |
| `ogg_resample_process` | `0x562630` | `0x162630` | `55 8B EC 83 EC 28 F2 0F 10 4D 1C` | 7 stack args; 5-pointer state cleanup matches VA `0x004F8D65` (`p[11]`, `p[16]`, `p[0]`, `p[1]`, `state`) |
| `wsAudioVoice::openDecoder` | `0x5A2960` | `0x1A2960` | — | Real-time race playback factory instantiating `wsAudioDecoderMP3`/`Ogg`/`FLAC` |
| `wsAudioDecoder` base vtable | `0x00A008A4` | `0x6008A4` | — | 40 bytes (`RrAudioDecoderVtbl`): `scalar_dtor`, `open`, `close`, `has_error`, `slot_10`, `get_sample_rate`, `get_channels`, `get_total_samples`, `read_pcm`, `seek_seconds` |
| `operator new[]` | `0x8F87C8` | `0x4F87C8` | — | Game CRT array allocator (`AudioNewFn`) |
| `IAT operator delete[]` | `0x92D4A0` | `0x52D4A0` | — | Game CRT array free (`AudioFreeFn`) |
| `IAT free` | `0x92D3A4` | `0x52D3A4` | — | Game CRT heap free (`AudioFreeFn`) |

### `RrDecodeWorkerThread` Struct Layout (`0x24C` Bytes)

| Offset | Type | Field | Notes |
| :--- | :--- | :--- | :--- |
| `+0x00` | `void *` | `vtable` | Worker vtable pointer |
| `+0x04` | `uint32_t` | `priority` | Thread priority |
| `+0x08` | `void *` | `thread_handle` | Win32 thread handle |
| `+0x0C` | `uint32_t` | `thread_id` | Win32 thread ID |
| `+0x10` | `uint8_t` | `unknown_10` | Unknown state byte (`+0x11..+0x13` padding) |
| `+0x14` | `void *` | `request_event` | Auto-reset decode request event |
| `+0x18` | `void *` | `idle_event` | Worker idle completion event |
| `+0x1C` | `uint8_t` | `stop` | Stop flag (`+0x1D..+0x1F` padding) |
| `+0x20` | `RrInlineNarrowText` | `path` | `0x18`-byte inline/heap narrow string (`+0x00` union, `+0x10` length, `+0x14` capacity >= 16 heap) |
| `+0x38` | `uint32_t` | `target_rate` | Target sample rate (`44100`) |
| `+0x3C` | `float *` | `out_samples` | Decoded mono float PCM buffer (`operator new[]`) |
| `+0x40` | `int32_t` | `out_count` | Output frame count |
| `+0x44` | `uint8_t *` | `input_buf` | Raw file buffer (`operator delete[]` freed by dispatch) |
| `+0x48` | `uint32_t` | `input_size` | Raw file buffer byte length |
| `+0x4C` | `char[256]` | `title` | Extracted track title |
| `+0x14C` | `char[256]` | `artist` | Extracted track artist |

---

## High-Rate FLAC Analysis Resampling

Original `Game.exe` decodes FLAC at the stream's native rate without resampling, while the track analyser assumes a 44,100 Hz time base. A controlled comparison using original `Game.exe` and the moylien offline backend replacement (three DLL SHA-256 hashes matching commit `d07b0cac1751b348c86525d0cd33c782973e900b`) on *FLOW — GET BACK* (stereo 24-bit FLAC, 96,000 Hz, 195.386667 s, versus a 44,100 Hz / 24-bit stereo conversion) established the exact scaling defect:

| Input | Offline-Patch Song ID | Analysis Span (s) | Beats | Packed `_v18` SHA-256 |
| :--- | :--- | ---: | ---: | :--- |
| 44.1 kHz / 24-bit | `9WOzeJjKoq` | `192.069656` | `640` | `7e2093c28cc3d933b61181dc22b728604b8477532eab0b7bafa67900433508f5` |
| 96 kHz / 24-bit | `XCCPVwwEo0` | `418.150757` | `1282` | `58601692ce28ab7bda436ddb76f9f6f5f33415cb79a87c9973f8ec3a925ac5c9` |

- **Historical ReRiff caches:** Prior ReRiff 96 kHz cache `eXFoJ1V4AX_v18` (SHA-256 `2af3d3a0de0fb8f9baed881f095d580782ced552aab4a08450f8f23574e7478c`) matched the offline-patch 96 kHz decoded analysis across all bars, beats, beat volumes, sections, and track fields. Earlier ReRiff 44.1 kHz cache `5tIhK47VDu_v18` (SHA-256 `5cd09378ccac1280c7d736f05ecb58e509c0f1776f66146dd961ea85bdc29528`) had `192.069656` s, `640` beats, first beat `0.615329`, and tempo `199.634537`. (Packed hashes differ because profile data embeds the song ID.)
- **Time-base arithmetic:** `418.150757 * 44100 / 96000 = 192.088004` s, within `0.018348` s of the 44.1 kHz analysis span. A beat span is shorter than the container duration, so `192.07` s vs `195.39` s is expected. The observed audio-free extended race and late audio restart match the inflated analysis span, though the exact audio restart trigger was not traced.
- **Shipped fix and implementation details:** Shipped in `1.4.1-beta.2` (stable `1.4.9`); cached analyses generated before the fix must be regenerated. The handler parses ID3-skipped `fLaC` `STREAMINFO` (block type 0, length 34) for stream sample rate (`8000`–`384000` Hz) and 36-bit declared sample count, computes `(double)(44100.f / (float)rate)` matching the Ogg path's float-then-double precision, resamples 32,768-frame chunks through `ogg_resample_create` / `ogg_resample_process`, frees the 5-pointer state via `0x52D3A4`, and refuses track analysis if resampling fails rather than writing a corrupt span.

---

## M4A Removal and Older EXE Comparison

Comparison between the supplied older `Game.exe` and the current supported Windows `Game.exe` using Ghidra and ILSpy confirmed that the `.m4a` worker dispatch branch and decoder class were removed before the March 2017 build, while file-picker filter strings were left behind.

| Build | Bytes | PE Linker Timestamp (UTC) | SHA-256 |
| :--- | ---: | :--- | :--- |
| Supplied older `Game.exe` | 8,756,736 | `2017-02-07 12:41:06` | `ba9913af9c788b68f30defd311edfa5b9c0dc07d19edf4b34c4123f23bdb98ce` |
| Current supported `Game.exe` | 8,635,392 | `2017-03-13 14:00:12` | `2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2` |

### Verified Binary Differences

- **File-picker strings:** Both executables retain `Audio files (*.mp3, *.ogg, *.wav, *.m4a, *.FLAC)` and `*.mp3;*.ogg;*.wav;*.m4a;*.FLAC`. Showing an extension in the dialog does not establish decoding support; changing the filter or renaming an `.m4a` file cannot restore decoding.
- **Decoder RTTI and constants:** The older build includes RTTI `wsAudioDecoderM4A` and an isolated `.m4a` string constant at `0x00A1912C`. The current build lacks both while retaining MP3, Ogg, and FLAC decoder class markers.
- **Worker dispatch (`0x0048D9C0`):** In the older EXE, `0x0048DA5F` pushes `.m4a` (`0x00A1912C`), runs a case-insensitive check, branches to `0x0048DB29`, and at `0x0048DB45` invokes the M4A wrapper at `0x004F91F0`. In the current EXE, dispatch starts by comparing `.flac` (`0x009FBE0C`), then `.fla`, `.mp3`, and `.ogg`; unmatched extensions exit through the completion path without calling an M4A decoder.
- **Old wrapper and channel policy (`0x004F91F0`, `0x004F94B0`):** The older wrapper checks for an MP4 `ftyp` header, opens the in-memory container, selects a compatible audio track, and decodes packets. Its conversion loop at `0x004F94B0` reads signed 16-bit samples from **channel 0 only**, steps by channel count, and multiplies by the float constant at `0x00A23780` (`1 / 32768`), returning mono float PCM, frame count, and artist/title metadata. It does not average stereo channels.
- **Imports and context:** Both executables share identical DLL import names (so removal was not a missing newly introduced external codec DLL). Some AAC-related strings remain elsewhere in the current EXE. In a March 22, 2017 Steam thread, FOAM acknowledged the issue and stated an update was in progress; later comments attributing removal to licensing are player speculation rather than developer confirmation.

### Implementation Requirements for Future M4A Support

1. Verify the current `Game.exe` hash and prologue bytes (`decode_worker_dispatch` in `audio_decode_dispatch.h`) and keep `Game.exe` unmodified on disk.
2. Preserve worker event synchronization, `operator new[]` / `delete[]` CRT ownership, and caller-popped 28-byte x86 stack/register ABI (`ECX=input, EDX=bytes`). Copying raw bytes from the older EXE fails because internal calls, data tables, and imports reference the older image layout.
3. Match channel-0 extraction and `1 / 32768` normalization, validate AAC encoder delay, sample counts, and metadata against the older EXE, and implement matching streaming support in `wsAudioVoice::openDecoder` (`0x5A2960`). Both M4A playback and analysis remain unimplemented.

---

## Tempo, Sections, and Leaderboard Compatibility

- **Observed rhythm outputs:** Live development traces for *Master of Puppets* (~105 BPM) and *ROUTE 666* (~102 BPM) already returned those values directly from the rhythm analyser rather than showing a later game-side divide-by-two step. See [BPM, Difficulty, and Track Generation](Research-BPM-Difficulty-and-Track-Generation) for the `adjustBpm` `< 100` BPM doubling rule and track-generation recovery.
- **Musical sections:** FOAM's 2016 post-mortem describes detecting musical sections, "moments", and genre-dependent driving behavior; upstream Essentia `SBic` is a confirmed component of the section pipeline (`Research-BPM-Difficulty-and-Track-Generation`).
- **Leaderboard identity:** Stable links cached song IDs using identical source-file hashes. Remasters and original masters are not automatically equivalent even when title and BPM match; course-fingerprint aliasing remains an unreleased experiment.

---

## Last.fm Race Playback Observation

ReRiff's Last.fm scrobbling integration (`1.4.0`, verified by `scripts/test_lastfm_binding.py`) reads playback state and structured metadata from existing game objects without modifying audio decoding or adding native account storage in the game binary.

### Verified Original Methods and Vtable Entries

`gaRace` vtable at RVA `0x7A399C` routes slot 2 (enter) to thunk `0x21EF04` (`ff 25` + relocated `0x7A39F8`) and slot 3 (tick) to thunk `0x21F01F` (`ff 25` + relocated `0x7A39FC`). `gaRace.exit` (RVA `0x21ECF0`, 21 CIL bytes) calls `gaAudioManager.pauseMusic`.

| Original Method | RVA | CIL Bytes | CIL SHA-256 |
| :--- | :--- | ---: | :--- |
| `gaRace.enter` | `0x21EDE0` | 280 | `4521db221be8afca6d23b986d90c017a06e15b7695dbff2606c77c98b8266286` |
| `gaRace.tick` | `0x21EF88` | 139 | `4500257b516c84c81b5ee38a85b93246925539479c7a3250018430262c990ef1` |
| `gaAudioManager.getMusicFileDuration` | `0x2C8DC0` | 28 | `3c98c9c4f27e4aa12c24f622fd02104670edec280c4d588b69c60c664d48abb2` |
| `gaRaceManager.setPaused` | `0x21F3D4` | 23 | `f99cc9dd54ac5527ee0828120158450a51709f801354326a5794f9f5754f733d` |
| `gaRaceManager.onNode0Hit` | `0x21F358` | 112 | `fe33f61dcff3e75caa8cf5df11e7f386babecac65c48aa0c393a4709be28e079` |
| `gaSaveGame.writeSongCache` | `0x2F6F18` | 722 | `52358576c6786b8e468afb8137477a2893c4def6f2b1e08364a367ce9de3bd06` |

### Object Offsets and Scrobbler Integration

- **`gaRaceManager` & `gaRace.enter`:** `gaRace.enter` invokes `gaRaceManager.restart(true)` only for prior state IDs `45` and `50`; other entry paths include return flows that preserve race progress. `setPaused` writes byte `+12`; `onNode0Hit` sets byte `+33` (`reset` clears it); tick stores previous race time at `+24`.
- **`gaAudioManager`:** Owns music source pointer at `+100` (duration getter invokes vtable slot 5, returning 0 if null). Estimated music position is float `+160`. `tickMusic` (`0x2C9030`) advances `+160` only while playing and `+164` is false; `playMusic` (`0x2C95B4`) sets `+164` from its `_silently` parameter; `pauseMusic` (`0x2C8E28`) sets `+109`; `resumeMusic` (`0x2C8EA4`) clears `+109`; `stopMusic` (`0x2C8F08`) zeroes position and `+0`.
- **Structured metadata:** `gaRaceConfig` stores the chosen `SongID` narrow string at `+216`. `gaSaveGame` local song vector occupies `+176/+180/+184` (stride `200`). `writeSongCache` serializes narrow strings (inline buffer for capacity < 16, else heap pointer; length `+16`, capacity `+20`) at offsets `+0, +24, +112` (title), `+136` (artist), `+160, +88, +48`, followed by 29 scalar bytes. The scrobbler reads structured cache metadata rather than parsing filenames.
- **ReRiff policy & limits:** `lastfm_scrobbler.h` guards the `gaRace` vtable and thunks, samples at most 4 Hz on the game thread, reuses the guarded `gaResultsTokens.enter` boundary in `progression_rewards.h` (independent of progression eligibility), and excludes paused intervals, stalls > 2 s, and jumps exceeding elapsed wall time + 0.5 s. Live validation on 2026-11-15 logged an accepted scrobble at `22:34:07` UTC before race completion at `22:34:57` UTC at the 80% threshold; a hard process exit before the worker persists a newly eligible track can drop it, and an ambiguous network acknowledgement can retry with the original timestamp.

---

## See also

- [Home](Home)
- [Research Index](Research)
- [BPM, Difficulty, and Track Generation](Research-BPM-Difficulty-and-Track-Generation)
- [Client, Menus, UI, and Scroll](Research-Client-Menus-UI-and-Scroll)
- [Last.fm](Last.fm)
- [Music Search and Beta Features](Music-search-and-beta-features)
- [ReRiff Additions](ReRiff-additions)
