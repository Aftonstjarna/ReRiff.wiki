> [Home](Home) · [Progression, Prestige, and Multiplayer](Research#progression-prestige-and-multiplayer) · Multiplayer, Singleplayer, and Upstream

# Multiplayer Save Allocation, Singleplayer Ghosts, and Upstream Baseline

Native fresh-save allocation for multiplayer, Singleplayer Friend or Foe (`ID 32`), missing-ghost cache recovery, the Parse wire protocol from `riffapi-local-extended`, and 2026-11-30 security/quality audits.

| At a Glance | Details |
| --- | --- |
| **Category** | Progression, Prestige, and Multiplayer |
| **Verified Against** | Steam depot `351991` / build `1687655` (`Game.exe` SHA-256 `2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`); upstream `riffapi-local-extended` `d6b98d2`/`b1f459c`; ReRiff `01cf5c6`, `1.4.0`–`1.4.9`, `1.5.0-beta.9` |
| **Key Addresses / Symbols** | `gaSaveGame.createSaveFiles2` (`0x2F6020`), local create (`0x1358F0`), `gaResultsVersus.enter` (`0x234260`), `gaGhostSelect.ghostSelected` (`0x332898`), `gaReplayManager.saveGhost` (`0x221E44`), `gaReplay.readFromFile` (`0x220C40`), `addPendingGhostUpload` (`0x2F9154`) |
| **Status** | Multiplayer save allocation, Friend or Foe (`ID 32`), backend ghost-cache import, and song-catalog identity **shipped**; live empty-profile allocation retry pending; native ghost-queue hook **rolled back (failed)** |

**Contents:** [Fresh Multiplayer Save Allocation](#fresh-multiplayer-save-allocation) · [Singleplayer Friend or Foe Extension](#singleplayer-friend-or-foe-extension) · [Native Ghost Cache Recovery](#native-ghost-cache-recovery) · [Upstream Parse Protocol and ReRiff Additions](#upstream-parse-protocol-and-reriff-additions) · [Project Audits Snapshot (2026-11-30)](#project-audits-snapshot-2026-11-30) · [See also](#see-also)

---

## Fresh Multiplayer Save Allocation

### Original Behavior and Failure Mode

`gaSaveGame.save2` (`0x060011EE`, RVA `0x2F5CCC`) opens dirty chunks in mode `3` (update). The native local open handler (RVA `0x135B10`) requires an existing file on disk and does not create `save.bin`; only `gaSaveGame.createSaveFiles2` (`0x06001215`, RVA `0x2F6020`, 188-byte body SHA-256 `2cc1d2fbe07dbf9889157a9bbf78e38fc99caee70d3dc5e4c868830bae6657ca`) reads the file count at `save +172`, filenames at `+64` (stride `32`), and computed byte sizes at `+160` (stride `4`) before calling the active device's create slot (local create RVA `0x1358F0`).

On 2026-11-15 (`07:21:45Z`), a brand-new multiplayer account reached isolated load with zero XP/coins and dirty chunks, failing mode-1 and mode-3 opens because no isolated `save.bin` had been pre-allocated.

### Shipped ReRiff Allocation and Limits

- Before the fresh-profile save callback runs, ReRiff invokes the native device create routine with the game's own computed file size, strictly gated to: an active initializing multiplayer domain, zero prior loads, a single native file named `save.bin` with size `1 B..1 MiB`, ready save flags, and an absent isolated target. Never overwrites existing targets or source saves.
- **Validation:** Cloud-save import (704 bytes -> server generation 1: 61,338,574 XP, 38 achievements, 2,330 coins) followed by manual prestige (generation 2: prestige 1, car `5`/pack `6` retained) passed live; live retry of an empty fresh profile without cloud import remains separate from the synthetic native regressions.

---

## Singleplayer Friend or Foe Extension

### Original Achievement Predicates and Addresses

String bank checks (`strings/tokens.dat` SHA-256 `69fd54fc98331f09fddddcca9b2d42d96d65801996edc689677040104376a05b`; `strings/common/us.str` `0f577c4ffab9b391d8de0da053fb711d98d6293ec20a7d4e4e954713d02ec3c6`) establish storage ID `+ 1` title mapping:
- `ACH_Title33` = **Friend or Foe** ("Beat a friend's ghost", storage **ID 32**).
- `ACH_Title20` = **Can't Touch This** (recommended ghost, storage **ID 19**).

| Symbol | Token | RVA | Details & Guarded Offsets |
| --- | --- | --- | --- |
| `gaResultsVersus.enter` | `0x06000765` | `0x234260` | Reads `gaPlayerManager` (`0x040005A0`) `+48` -> player `0` -> `getScoreManager`; at `+0x464` checks `gaRaceConfig` (`0x040010B6`) `+304` ghost kind (`1` = friend -> ID `32`, `2` = recommended -> ID `19`, `0` = none) against `+308` target score via `ble.un` (strict win, skips ties/NaNs). Contiguous 111-byte scoring/award tail starts at RVA `0x2346C2`. |
| `gaResultsVersus` vtable | `0x04000770` | `0x7A4048` | Entry slot `2` thunk RVA `0x2347E0` (`FF 25 C8 40 BA 00`, fixup `0x7A40C8`). |
| `gaPlayerLocal.getScoreManager` | `0x060005D4` | `0x2114F8` | Reads `player +608`. |
| `gaScoreManager.getScore` | `0x060007AC` | `0x23A18C` | Applies `System.Math.Floor` to `scoreManager +4` (raw float comparisons would yield false wins near integer boundaries). |
| `gaGhostSelect.ghostSelected` | `0x0600143E` | `0x332898` | Writes recommended ghost kind `2` at `+0x300`/`+0x30B` and **Leader** ghost kind `3` at `+0x297`/`+0x2A3`. |
| `gaAchievements.setAchieved` / `isAchieved` | `0x06000E80` / `0x06000E81` | `0x2B4B38` / — | Singleton `0x04000DB1`; used unchanged after checking existing completion. |

### Shipped ReRiff Policy (`1.4.1-beta.2`, `1.4.9`)

The initial candidate hooked only `gaResultsVersus.enter` and accepted only kind `2`, failing live when racing a Leader ghost (kind `3`). The shipped policy runs at the completed-race `gaResultsTokens` boundary (before coin scoping) whenever the active endpoint is internal Singleplayer (with or without prestige isolation) and awards missing **ID 32** for strict wins against **kind `2` (Recommended)** or **kind `3` (Leader)** ghosts using the native floored score getter. `ID 19` and multiplayer rules remain unchanged.

---

## Native Ghost Cache Recovery

### Original Replay Format and Queue Methods

| Method | Token | RVA | Size / SHA-256 | Notes |
| --- | --- | --- | --- | --- |
| `gaReplayManager.saveGhost` | `0x060006AF` | `0x221E44` | 360B (`8d2fe32e18c6347416580c73a08568185fbca2bbce55149196ef861243689b4`) | Compares cached score at `+0x47..+0x68` and rejects lower new scores; checks local-song fields `+152/+128` (`+0xEF..+0x107`) before queuing upload (`+0x112`). Thus a new server can have a `Score` row with zero `ghost_v18` rows when a better local `.ghost` already exists on disk. |
| `gaReplay.readFromFile` | `0x06000690` | `0x220C40` | 403B (`96157b9677cf9b0750271dbbd6e7c96b36292211a9ea4729088f26ecc0ee977e`) | Header order: `int32` version (`18`), `int32` stream count, `float` duration (`+116`), length-prefixed `user` (`+64`), `float` score (`+8`), `song` (`+12`), `car` (`+36`), `int32` pack (`+60`), then payload size & streams. |
| `calcLocalGhostFilename` / `calcGhostFilename` | `0x060006AD` / `0x060006AE` | `0x221AD8` / `0x22193C` | — | Calls `getUniqueOnlineID` and formats `%s-%s.ghost`. |
| `gaSaveGame.addPendingGhostUpload` / `savePendingGhostUploads` | `0x06001209` / `0x06001207` | `0x2F9154` / `0x2F6354` | 59B (`1279ddce53ef92829f1276fe49c1ac6d43b73c080f6208ac02af4e3f6d9540bc`) / — | Serializes 24B native string vector into `pendingGhostUploads.bin` via `elSaveDevice`. |
| `gaOnline.getUniqueOnlineID` | `0x060012F3` | `0x30A774` | 166B (`30e4470f44962df826d87e9750c46e8d9e48f6ab58e2258933aa1a42a7ddf233`) | Uses network user singleton; save singleton `0x0400126f`, online singleton `0x040013b6`. |
| Native char-string ctor / `_Tidy` | `0x06000023` / `0x06000034` | `0x1D4ACC` / `0x1D406C` | 53B (`a7ede8e3...`) / 49B (`bb3de963...`) | Allocates/frees 24B native string elements. |

### Rolled-Back Native Queue vs Shipped Backend Import

- **Rolled-back experiment:** Calling `addPendingGhostUpload` from the main-menu tick exited before the main menu with code `1`; those bindings were removed and must not be treated as a working call context.
- **Shipped backend repair (`1.4.1-beta.2`, `1.4.9`):** When Singleplayer queries a `ghost_v18` song with zero rows, the storage layer checks valid local `.ghost` headers matching the profile's `SystemID` (or sole non-seed profile) and imports `ghost_v18` + `FileData` + exact payload bytes without touching source `.ghost` files or scores.
- **Live validation & Recommended quirk:** Confirmed download of a `205,332`-byte replay, Leader win (`147,420` vs `93,128`), and one-time `ID 32` award. In the same trace, Recommended queried `skip=1&limit=1` after seeing zero higher scores, so a sole own record appears in **Leader** but not **Recommended**.

---

## Upstream Parse Protocol and ReRiff Additions

### Inherited Upstream Foundation (`riffapi-local-extended` `d6b98d2` / `rebane2001/riffapi-local`)

`Game.exe` is a 32-bit (`Machine: 0x14c`) mixed-mode C++/CLI assembly built on Parse .NET SDK 1.7 (`Parse.dll`, `Parse.NetFx45.dll`, `ParseOctane.dll` patched byte-for-byte from `https://parseapi.back4app.com` to `http://127.000000000.0.1:5144`). Local client files reside in `%APPDATA%\Octane\DAT` (`save.bin`, `cache.bin`, `online.bin` 32B leaderboard records, `library.bin`, `pendingGhostUploads.bin`, `<objectId>_v18` `0GNS` track files, `%s-%s.ghost`).

Upstream `riffapi-local-extended` implemented JSON-file storage (`classes/<Class>/<objectId>.json`, `files/<name>`), `/login` auto-registration, `/users/me`, `/logout`, Parse REST queries (`$in`, `$nin`, `$ne`, `$lt`, `$lte`, `$gt`, `$gte`, `$exists`, `$regex`, `$all`, `limit`, `skip`, `count=1`, `keys`, `include`), atomic `__op` (`Increment`, `Add`, `AddUnique`, `Remove`, `Delete`), `/batch`, `_Installation` upsert, raw `/files/` host-matched serving, canned boot responses (`Configuration`, `News`, `Version`, `Profile_Steam`), and `admin.html` (kept byte-identical in ReRiff).

### ReRiff Additions and Unfixed Inherited Issues

| Area | ReRiff Contribution (through `01cf5c6`) |
| --- | --- |
| Exact-source song identity | Launcher hashes source audio -> `POST /reriff/songs/register` (`ServerSync/catalog.cpp`, `song-catalog.json`) joins equivalent song IDs across `Score`, `ghost_v18`, `FileData`, and track filenames while keeping best score per player. (`Server-Restoration` later shifted to artist/title identity with hashes as evidence.) |
| Client routing & launcher | `server.ini` preferred/fallback endpoints, `/classes/Version` startup probe, offline SDK gate, Win32 launcher (`--skip-launcher`), Proton/Python bridge, ownership-checked server stop, non-focus toast notification. |
| Installers & auto-updater | Update-only installers, DLL hash checks, backup/rollback, verified GitHub download -> preflight -> temporary updater handoff (`updater.c`, private portable Python on Windows, completion markers under Wine). |
| Diagnostics & Docker | Redacted JSONL traces (`trace-server.py`, streamed admin response fix), Waitress non-root container (`ghcr.io/aftonstjarna/reriff`), read-only rootfs Compose, healthcheck, `RERIFF_PUBLIC_URL`. |

**Unfixed in the 2026-10-31 baseline:** Canned `RiffApiLocalProfile` fallback can return 404 on updates; canned `News` JSON can contain unescaped newlines; `/login` remains permissive and `/admin` is unhardened for untrusted public exposure; `ParseOctane.dll` still requires Windows/.NET/Proton.

---

## Project Audits Snapshot (2026-11-30)

| Repository (Audited Tag) | Fixed and Committed | Open / Worth Revisiting |
| --- | --- | --- |
| **ReRiff** (`1.5.0-beta.9`, `codex/audit-fixes`) | `safe_name`/`safe_path` traversal/symlink refusal, 400 on bad batch queries, `_User` pointer redaction; `secrets` tokens, logout revocation, admin token gating, rotated/redacted traces; `MAX_CONTENT_LENGTH`, `nosniff`/CSP attachment headers; 64 KiB streaming ZIP limits; split stop token vs `/reriff-local/status`. | Tag-pinned GitHub Actions, broad `packages: write`, force-moved release tags; unpinned Docker/pip digests and unhardened `.so` flags; `NativeLauncher` `WCHAR[32768]` stack buffers, `GetTempFileNameW` TOCTOU, unqualified `powershell.exe` / cross-volume `Move-Item`; hardcoded C test lists in CI. |
| **RiffRacer-Customs** (`0.3.6`, `audit-fixes`) | EADB material name bounds check, HUD offset widening/checks, paint record validation; preview non-finite/dimension guards; updater zip-entry/digest env hardening; `rememberFolder()` INI preservation, `0700` `mkdtemp`; `validate_package.py` modern export support & Makefile test targets. | Tag-pinned CI actions; `origin/main` lagging `rr-customs/main`; `origin.txt`/3D validation parity with `LiveryMaker`; shared `NativeLauncher` stack/temp-file items. |
| **ReRiff-DAT** (private) | Fixed half-tempo/octave bug (205 BPM -> ~102.5) and 110->130 BPM ramp (39/39 beats within 60 ms), 13-tempo sweep; idle Codex automation & `--add-dir` `.git` fix. | Build C/C++ for ReRiff/Customs inside the `development` container via `env -u CXX -u CXXFLAGS -u LDFLAGS make CXX=g++`; keep `.nuget`/`.dotnet`/`.cache`/`.codex` out of git. |

---

## See also

- [Research](Research)
- [Servers-and-singleplayer](Servers-and-singleplayer)
- [Leaderboards-and-ghosts](Leaderboards-and-ghosts)
- [Progression-and-balance](Progression-and-balance)
- [Project-memory](Project-memory)
- [Research-Prestige-and-Progression-Boundaries](Research-Prestige-and-Progression-Boundaries)
