> [Home](Home) · [Progression, Prestige, and Multiplayer](Research#progression-prestige-and-multiplayer) · Prestige & Progression Boundaries

# Prestige, Progression Boundaries, Save Layout, and Reward Audits

Original `Game.exe` save chunk bit layout, `gaBitWriter` checksum recurrence, achievement/Rank boundaries, all nine `incTokens` coin sites, Profile UI hooks, and extended main-level mechanics.

| At a Glance | Details |
| --- | --- |
| **Category** | Progression, Prestige, and Multiplayer |
| **Verified Against** | Steam depot `351991` / build `1687655` (`Game.exe` 8,635,392 bytes, SHA-256 `2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`); ReRiff `1.4.0`–`1.4.9` |
| **Key Addresses / Symbols** | `gaSaveGameChunkProgression` (`0x2FC230`..`0x2FC948`), `gaBitWriter.writeBit` (`0x2F55DC`), `gaDriverLevel` (`0x1E1514`, `0x2CBCFC`..`0x2CBEA4`), `gaAchievements` (`0x2B4A88`..`0x2B4B38`), `gaDriverProfileMenu` (`0x322998`..`0x32D1F4`), `gaResultsTokens` (`0x22E880`), `gaResultsVersus` (`0x232CEC`), `gaResultsXP` (`0x235758`), `gaTrackCreatorScreen` (`0x367F50`..`0x36837C`) |
| **Status** | Opt-in prestige, save isolation, Rank recheck (`ProgressionRank.cs`), First Prestige row (slot 18), extended levels, star badge, and coin quotes **shipped (`1.4.x`)**; `getPackPrice` discount hook **trace-only (not active)** |

**Contents:** [Save Chunk Layout and Checksum](#save-chunk-layout-and-checksum) · [Native Globals, Vtables, and Method Reference](#native-globals-vtables-and-method-reference) · [Achievements, Hidden Slot 18, and Rank Recheck](#achievements-hidden-slot-18-and-rank-recheck) · [Coin Sources, Messages, and Reward Quotes](#coin-sources-messages-and-reward-quotes) · [Extended Main Levels and Profile Star Badge](#extended-main-levels-and-profile-star-badge) · [Shipped ReRiff Behavior vs Unimplemented Scope](#shipped-reriff-behavior-vs-unimplemented-scope) · [See also](#see-also)

---

## Save Chunk Layout and Checksum

### Native Progression, Settings, and Save Object Offsets

| Object | Byte Offset | Type / Size | Meaning & Notes |
| --- | --- | --- | --- |
| `gaSaveGame` | `+13` / `+14` | `byte` / `byte` | `+13` nonzero inhibits `save2` / `doSave`; `+14` marks save corruption. |
| `gaSaveGame` | `+16` / `+32` | `ptr` / `ptr` | `+16` points to `gaSaveGameChunkSettings`; `+32` points to `gaSaveGameChunkProgression`. |
| `gaSaveGameChunkSettings` | `+4` / `+5` | `byte` / `byte` | `+4` dirty flag; `+5` enabled flag. |
| `gaSaveGameChunkSettings` | `+236` / `+324` | `int32[22]` / `int32` | `+236 + 4*car` chosen pack index; `+324` chosen car index. |
| `gaSaveGameChunkProgression` | `+4` / `+5` / `+8` | `byte` / `byte` / `int32` | `+4` dirty flag; `+5` enabled flag; `+8` set to `-1` on reset. |
| `gaSaveGameChunkProgression` | `+12` / `+53` / `+56` | `byte[39]` / `byte[3]` / `uint16[22]` | `+12`: 39 local achievement flags; `+53`: 3B car ownership; `+56`: 22 × 2B pack masks. |
| `gaSaveGameChunkProgression` | `+188` / `+276` | `int32[22]` / `int32` | `+188`: 22 car-use counters; `+276` set to `-1` on reset. |
| `gaSaveGameChunkProgression` | `+280` / `+284` / `+288` | `int32` / `int32` / `int64` | `+280`: XP (capped at 2B in `addPlayerExperience`); `+284`: coins (clamped `>= 0` in `incTokens`); `+288`: cleared on reset. |

### Progression Version-6 Bitstream and `gaBitWriter` Checksum

`gaSaveGameChunkProgression.load` (`0x2FC2B4`, 528 bytes) accepts versions `5` and `6`. `save` (`0x2FC4D8`, 451 bytes) emits an `820`-bit version-6 body followed by a 32-bit checksum at chunk-relative bit `820`:

| Bit Offset (Chunk-Relative) | Bit Width | Field |
| --- | ---: | --- |
| `0` | — | Version `6` header bits followed by `39` achievement flags + `1` flag. |
| `56` | `572` (`22 × 26`) | 22 car groups; each 26-bit group = car ownership (`+0`, 1 bit), per-car 16-bit counter (`+1`, 16 bits), 9 pack unlock flags (`+17`, 9 bits). |
| `628` | `32` | Object `+280` (XP). |
| `660` | `32` | Object `+284` (coins). |
| `692` | `64` | Object `+288` (64-bit value). |
| `756` | `32` | Object `+276` (`int32`). |
| `788` | `32` | Object `+8` (`int32`). |
| `820` | `32` | Stored checksum (LSB-first per byte). |

`gaBitWriter.writeBit` (RVA `0x2F55DC`, 75 bytes) packs bits **least-significant-first** within each byte. In `gaSaveGame.save2`, the checksum accumulator initializes to `1`; for each emitted bit: `acc = ((acc << 1) | bit) & 0xFFFFFFFF`, then if bit 31 (prior high bit after shift, per native step) is set, `acc ^= 0x04C11DB7`. `load2` compares the accumulator before reading the 32 stored checksum bits. Standalone `RiffRacer-SaveEditor` implements this exact recurrence to edit coins/car/pack flags on v6 saves (in-game acceptance of manually edited flags remains untested).

---

## Native Globals, Vtables, and Method Reference

### Static Fields, Globals, Vtables, and Native Device VAs

| Symbol / Role | Token / Address | Details & Exact Bytes |
| --- | --- | --- |
| `Save` singleton & `s_useCloud` | `0x0400126F` / RVA `0x7ED7B8`, `0x7ED7BC` | `s_useCloud` (`0x7ED7BC`) starts at `0` in `.data` tail; `gaSaveGame.{ctor}` (`0x060011E3`, RVA `0x2FBA98`) writes `1` at body `+0xFC`. |
| `DriverLevel` global | RVA `0x7E9428` | First native vector holds 41 increasing `int32` XP thresholds (`0` to `1,000,000,000`; level 39 = `750,000,000`, final interval `250,000,000`). |
| `Achievements` / `VehiclePaintManager` / `OnlineTuneables` | `0x04000DB1` / `0x0400147D` / `0x04001013` | `OnlineTuneables` at RVA `0x7EB8F0`; `TrackCreator` reads have bytes `7E 13 10 00 04 1F 14 58 4A` at RVAs `0x368362`, `0x3685A0`. |
| `gaResultsTokens.s_tokensBeatOpponentGhost` | `0x04000747` / RVA `0x5301D0` | Initial `int32 = 100`; `Assembly \| Static \| HasFieldRVA`, `modopt(IsConst)`, not `Literal`/`InitOnly`. |
| `gaDriverProfileMenu` vtable & friend ID | `0x040014ED` (RVA `0x7A6F94`) / `0x040014FB` (RVA `0x7A6F2C`) | Slot 3 tick thunk RVA `0x32C53C` (`ff 25 04 70 ba 00`, fixup `0x7A7004`); slot 16 cleanup thunk RVA `0x328AA8` (`FF 25 00 70 BA 00`, fixup `0x7A7000`). |
| `gaResultsVersus` / `gaResultsTokens` / `gaTrackCreatorScreen` vtables | RVAs `0x7A4048` / `0x7A3F10` / `0x7A7B74` | `ResultsVersus` slot 15 thunk `0x2333DC` (`ff 25 c0 40 ba 00`, fixup `0x7A40C0`); `ResultsTokens` slot 2 thunk `0x22ECEC` (`FF 25 90 3F BA 00`, fixup `0x7A3F90`); `TrackCreatorScreen` slot 2 thunk `0x368374` (`FF 25 E0 7B BA 00`, fixup `0x7A7BE0`), slot 15 thunk `0x368970` (`FF 25 E4 7B BA 00`, fixup `0x7A7BE4`). |
| Cloud & local file devices | VAs `0x56CA20`..`0x56CA59`, `0x535C20`..`0x535C45`, RVA `0x16FC50`, `0x135B10` | Cloud getter `0x16FC50` (`a1 30 cd bf 00 c3` -> `0xBFCD30`). Cloud enable (`55 8b ec 33 c0`, 58B `ret 4`) switches active device at `0xBFCB4C` between cloud `this+4` (primary `0xA00EB4`, file `0xA00EC8`) and local `0xBFCD08` (table `0x9FFE2C`). Local open `0x135B10` (mode 1 read, 2/3 update; read args `offset, buf, count, outRead`; write `offset, buf, count`, cf. `0x56CCC0`). Local close `0x535C20` calls `fclose` `0x92D470`, always returns `AL = 1` (`b0 01 5e c3`). |
| Network user singleton | VA `0xBFB610`, `0x4150E0` | `object+4` vtable `0x999D50` slot `+124` (`8b 81 d4 01 00 00 c3`, reads `[secondary+0x1D4]` / `object+0x1D8`) used by `getUniqueOnlineID`. |

### Managed CIL Method Inventory

| Method | Token | RVA | Size / Bytes / Guard Notes |
| --- | --- | --- | --- |
| `elUI.createSprite` / `elUIItemSprite.setDefinition` | — / — | `0x22030` / `0x48830` | `createSprite` indexes 100B descriptors at `UI+12` (count `UI+16`); `setDefinition` (`RET 4`) swaps descriptor ID preserving geometry. |
| `elUIItemText.replaceTextRaw` / `getFontSize` | — / `0x06001742` | `0x50930` / `0x51110` | `replaceTextRaw` writes extents at `+0x30`, `+0x34`; `getFontSize` (`8B 81 CC 01 00 00 8B 40 64 C3`) reads `font +0x64` via `text +0x1CC`. |
| `gaResultsTokens.enter` | `0x06000752` | `0x22E880` | 970B (`c59f4553...`); base `+388`, bonus `+392`, prior `+396`; ghost win embeds `ldc.i4.s 100` (`1f 64` at `+0xAD`); calls `incTokens` `+0xE7`, `gaMenu.enter` `+0x11C`. |
| `gaResultsVersus.initScreens` | `0x06000769` | `0x232CEC` | 1,541B (`7458430b...`); `+0x511` `RESULTS_VSBeatOpponent`, `+0x52B` (RVA `0x233223`: `7e 47 07 00 04`) reads `s_tokensBeatOpponentGhost`, `+0x530` `c99_snprintf` -> `menu +292`. |
| `gaResultsXP.tick` | `0x06000785` | `0x235758` | 705B (`0a3a1a81...`, header `03300600c102000084070011`, locals `0x11000784`); `+0x1E4` field `0x04000796`, `+0x1E9` 12 bytes `11 11 7e 96 07 00 04 28 34 10 00 06`, `+0x1F5` `0x0a000018`, StandAloneSig `0x11000854`. |
| `gaTrackSummary.initScreens` | `0x0600088F` | `0x24741C` | Difficulty stars (`+0x14EC..+0x15DD`) use filled sprite `89`, outline `90`. |
| `gaAchievements.getNextPendingAchievement` / `setAchieved` / `isAchieved` / `reset` | `0x06000E7F..0x06000E82` | `0x2B4B00` / `0x2B4B38` / — / `0x2B4A88` | `getNextPendingAchievement` reads `+40/+44` pending vector; `setAchieved` checks 28-entry `s_ingameAchievements` and can send network transaction; `reset` zeroes only first 39 bytes. |
| `gaDriverLevel.getTokenRewardAtLevel` | `0x06001034` | `0x1E1514` | Complete 11B CIL `031a5a021f0c584a584a2a`; reads level-indexed `int32` table at `driver +12`. |
| `gaDriverLevel.getDriverProfileLevel` / `getPlayerXP` | `0x06001036` / `0x06001037` | `0x2CBCFC` / `0x2CBCC4` | `getDriverProfileLevel` accepts optional XP pointer (else reads progression `+280`) and clamps at final threshold (`count - 1`). |
| `gaDriverLevel.addPlayerXP` / `checkLevelsAchievements` | `0x06001038` / `0x06001039` | `0x2CBEA4` / `0x2CBDAC` | `checkLevelsAchievements` (160B `b87e6da4...`, header `03 30 03 00 A0 00 00 00 00 00 00 00`) tests IDs `10..13` against levels `5, 10, 15, 20` at `+0x10, +0x37, +0x5F, +0x87`. `addPlayerXP` calls it at `+0x1E`. |
| `gaOnlineTuneables.searchParse` / `unpackParseData` | `0x0600114B` / `0x0600114D` | `0x2E68F0` / `0x2E6E68` | Parses `OnTrackCoinValue`, `ShareScoreCoinReward`, `TrackCreatorCoinReward`; calls `setPackPrice` at `+0xC5D`. |
| `gaOptionsMenu.handleScreenInput` / `gaCredits.{ctor}` | `0x06001199` / `0x060013B5` | `0x2F0794` / `0x31D660` | 5-entry switch at `+0xA1` (RVA `0x2F0841`: `45 05 00 00 00 ... 82 00 00 00`); action `3` targets `+0x100` (`02 1F 2C`, state `44` = Credits). |
| `gaSaveGame.reset` / `load` / `save` | `0x060011E9` / `0x060011EB` / `0x060011ED` | `0x2F56A8` / `0x2F6138` / `0x2F6160` | `load`/`save` wrap `load2`/`save2` with `enableCloud(s_useCloud)` / disable; `reset` clears all 3 chunks. |
| `gaSaveGameChunkProgression`: `reset` / `setAchieved` / `setCarUnlocked` / `setPackUnlocked` / `addPlayerExperience` / `incTokens` | `0x06001254`, `1259`, `125B`, `125E`, `1262`, `1263` | `0x2FC230`, `0x2FC770`, `0x2FC7BC`, `0x2FC818`, `0x2FC8F8`, `0x2FC948` | Save-only setters (`1259`/`125B`/`125E`) do not trigger achievements or network; `addPlayerExperience` clamps at `2,000,000,000` after unchecked add; `incTokens` (56B, header `03 30 03 00 38 00 00 00 15 00 00 11`) clamps `< 0` to `0`. |
| `gaUnlockManager.unlockPack` / `unlockCar` | `0x060012D8` / `0x060012D2` | `0x308A9C` / `0x308F4C` | `unlockPack` evaluates and awards achievement IDs `20..23`. |
| `gaOnline.getUniqueOnlineID` / `gaLoadSaveScreen.doSave` | `0x060012F3` / `0x06001372` | `0x30A774` / `0x314680` | `getUniqueOnlineID` formats `%u`; `doSave` checks save `+13`. |
| `gaVehiclePaintManager.getPackPrice` / `setPackPrice` | `0x0600138D` / `0x0600138F` | `0x3196C8` / `0x319708` | `getPackPrice` 20B body (`04 20 b0 00 00 00 5a 03 1f 0c 5a 02 58 4a 58 1f 24 58 4a 2a`, header `03 30 03 00 14 00 00 00 00 00 00 00`). |
| `gaCustomise.handleScreenInput` | `0x060013CD` | `0x320F3C` | Calls `getPackPrice` (`+0xE9`) -> `showPackPurchase` `0x06001578` (`+0x177`); negates `ms_tokenCost` `0x040016BF` before `incTokens`. |
| `gaDriverProfileMenu.getMenuTitle` / `setupDriverLevelWindow` / `setupAchievementsList` / `setFillbarFactor` / `handleScreenInput` / `updateSelection` | `0x060013D6`, `13E6`, `13EA`, `13EC`, `13ED`, `13EE` | `0x32D1F4`, `0x324080`, `0x325BBC`, `0x322998`, `0x32502C`, `0x322EFC` | `setupDriverLevelWindow` uses `+272` caption, `+276` text item, `level / 40` fill; `setupAchievementsList` (2,095B `8e6d7403...`) skips slot `18` (`071f123b1d050000` at `+0x1B3`), renders 38 rows into `+472` on reel `+420`; `handleScreenInput` treats `300..1999` as analytics; `updateSelection` switches panel `+384` via `+404`. |
| `gaNewTrackScreen`: `enter` / `checkParse` / `goRace` / `tickPlaylistCheck` / `tickPlaylistCheck2` | `0x060014CC`, `14E0`, `14E9`, `14F4`, `14F5` | `0x35113C`, `0x34F650`, `0x34B110`, `0x34B644`, `0x34C3D4` | `self+1272` flag cleared in `enter`, set on new track metadata commit (`checkParse`, `tickPlaylistCheck`, `tickPlaylistCheck2`), branches `goRace` to state `63` (`gaTrackCreatorScreen`, else state `12`). |
| `gaPurchaseMenu.tick` | `0x06001585` | `0x35CFA8` | Credits purchased coins from `self+356` at `+0x168`. |
| `gaTrackCreatorScreen`: `{ctor}` / `enter` / `initScreens` / `tick` | `0x060015C2`, `15C5`, `15C7`, `15C9` | `0x367FCC`, `0x368314`, `0x36837C`, `0x367F50` | State `63`; `enter` credits `OnlineTuneables +20` at `+0x42/+0x4B`; `initScreens` formats `NEWTRACK_CreatorLine3` at `+0x218..+0x23E`; `tick` waits 5 s -> state `12`. |

---

## Achievements, Hidden Slot 18, and Rank Recheck

### Achievement Slot Layout and ReRiff First Prestige

- **39 storage flags vs 38 displayed achievements:** `gaDriverProfileMenu.setupAchievementsList` iterates `0..38`, but at CIL `+0x1B3` (`07 1F 12 3B 1D 05 00 00`) skips index `18`. Only **38 rows** render (`0..38` excluding `18`), and a hash-guarded CIL scan confirmed every `gaAchievements.setAchieved` call site uses constant IDs covering `0..38` except `18` (`IDs 10..13` = Rank levels 5/10/15/20; `IDs 20..23` = pack unlock milestones).
- **Eligibility and reset:** Prestige eligibility checks all 38 displayed flags (`0..38` except `18`). Reset clears all 39 bytes via `gaSaveGameChunkProgression.reset` and `gaAchievements.reset` (waiting for `getNextPendingAchievement` queue to drain first) without touching Steam achievements, retains equipped car/pack ownership via save-only setters (`setCarUnlocked`/`setPackUnlocked`), and sets hidden slot `18` via save-only `gaSaveGameChunkProgression.setAchieved` (`0x2FC770`) + local manager byte `+18`.
- **First Prestige row and artwork:** In isolated Singleplayer only, ReRiff NOPs the 8-byte skip at `+0x1B3` before Profile JIT so row 39 (analytics action ID `338`, inside `300..1999`) displays First Prestige. Custom circular artwork (`images/reriff-prestige-achievement.png`, 64×64 RGBA, SHA-256 `f53247ad8ad0e614c483f7b8d244ad36f16424cd0e4d40f79b0f0e554ccaa3b7`) is BC2/DXT3-encoded with explicit 4-bit alpha packing into `packaging/core/graphics/reriff/achievements/batchtextures.brres` (TABT SHA-256 `7861b6fc07d9e6b70ece0849d3bca38f96f429a8e996b8652131ebbcd9e9d789`; resource `reriff/achievements`, texture `first_prestige`) and bound into unused sprite descriptor slots `148`/`187` (fallback borrowed sprites `147`/`186` from Stuck in a Loop; legacy RGB badge `prestige-reriff.png` `510c8fa4...`, legacy TABT `31310570...`).

### Post-Race Rank Recheck (`ClientConfig/ProgressionRank.cs`)

In isolated post-prestige profiles (`prestige >= 1`), `gaResultsTokens.enter` runs a re-emitted copy of `gaDriverLevel.checkLevelsAchievements` (RVA `0x2CBDAC`) before coin scoping, passing permanent XP (main level saturated at `40` so no extra Rank is invented) to the four level checks (`10..13` for levels `5, 10, 15, 20`). Live testing confirmed a prestige-1 player at permanent level 33 / cycle level 0 earned all four Rank achievements after a completed race.

---

## Coin Sources, Messages, and Reward Quotes

All nine managed-CIL call sites of `gaSaveGameChunkProgression.incTokens` (`0x06001263`, RVA `0x2FC948`) were audited:

| Call Site / Message | Native Behavior | ReRiff Policy & Scoping |
| --- | --- | --- |
| `gaResultsTokens.enter` (collected / bonus / new balance) | Credits `+388` + `+392` (includes level & ghost `100` coin bonuses). | **Scoped coin multiplier** applied once to combined quote before credit/display; bounded by `INT_MAX - current`. |
| `gaResultsVersus.initScreens` (`RESULTS_VSBeatOpponent`) | Reads mutable static `s_tokensBeatOpponentGhost` (`100`, RVA `0x5301D0`), while `ResultsTokens` separately embeds `ldc.i4.s 100`. | Wrapper temporarily writes race-quoted ghost bonus into `s_tokensBeatOpponentGhost`, then restores `100` and page protection (live-confirmed `200` at prestige 1). |
| `gaTrackCreatorScreen` (`enter` & `initScreens`, `NEWTRACK_CreatorLine3`) | Credits and displays `OnlineTuneables +20` once on newly generated track (`self+1272`). | **Scoped creator-rate quote** shared between payout and `initScreens` text. |
| `gaResultsXP.tick` (`RESULTS_XPLevelledUp`) | Calls `getTokenRewardAtLevel` (`0x06001034`) via 12-byte CIL at `+0x1E9`. | Replaces only the 12-byte producer with `dup; ldc.i4 callback; conv.i; calli 0x11000854` to display nominal quoted level-up reward. |
| `gaResultsShare.giveReward` | Uses sharing tuneable `+16`. | **Unmultiplied** (keep text/payment paired if enabled later). |
| `gaResultsTokens.onResume` | Legacy resumed-award path. | **Unmultiplied**. |
| `gaDriverLevel.addPlayerXP` | Optional immediate level-award path outside `ResultsTokens`. | **Unmultiplied**. |
| `AdOverlay.tick` / `RetentionPopup.handleScreenInput` | Legacy ad/retention promotions (`AD_Query`, `AD_Thanks`, `PURCHASE_AdText`, `RETENT_Level1`). | **Unmultiplied** (no ad service restored). |
| `gaPurchaseMenu.handleScreenInput` & `tick` | Purchases (`self+356`) and spending (`-ms_tokenCost`). | **Never multiplied** (debits and purchased currency remain untouched). |

---

## Extended Main Levels and Profile Star Badge

- **Extended main levels (`1.4.x`):** Permanent XP is stored as `uint64` in the checkpoint store while cycle XP stays native. Below the original final threshold (`1,000,000,000`, level `40`), ReRiff calls original `getDriverProfileLevel` (`0x2CBCFC`) with explicit permanent XP. Above level `40`, `main_level_cap` (`0` = uncapped), `main_level_xp_step` (`0` = native final interval `250,000,000`), and `main_level_xp_growth` (`1` = linear) compute extra levels via bounded decimal geometric sums and binary search (`int32` display cap, `uint64` XP preserved if cap is lowered).
- **Profile star badge:** Reuses filled difficulty star sprite `89` on Profile section `0` only (`updateSelection`, `+404 == 0`, attached as siblings under panel `+384[0]` so switching sections hides the star and native cleanup releases it). Sizes and centers against actual digit ink metrics from `text +0x1CC` (`font +0x28/+0x2C`, stride `44`, glyph height `+0x18 * font +0x14`, vertical offset `+0x20`).

---

## Shipped ReRiff Behavior vs Unimplemented Scope

| Feature | State | Notes & Remaining Checks |
| --- | --- | --- |
| Save domain isolation + 2-slot checkpointing | **Shipped** | Singleplayer seeds once from Steam/local save on first exact `save.bin` access; multiplayer domains separate by server/anticheat. |
| Opt-in First Prestige reset & Rank recheck | **Shipped (`1.4.0` / `1.4.1-beta.2`)** | Credits menu uses action `3` (fixed from earlier action-2 error); live confirmed at prestige 1 and permanent level 33. |
| Extended main levels & Profile star badge | **Shipped (`1.4.x`)** | 3,598 curve checks + 99 Rank + 5-scale badge regressions passed; real in-game level-41 promotion in a user save remains untested. |
| Scoped coin quotes (`ResultsTokens`, `ResultsVersus`, `TrackCreator`, `ResultsXP`) | **Shipped (`1.4.x`)** | Level-up text (`ResultsXP`) live retest pending after restart; creator deduplication across cache deletion/prestige reset not claimed. |
| Garage pack-price discount hook (`getPackPrice`, `ProgressionEconomy.cs`) | **Trace-only / Deferred** | Startup wrapper fits 20-byte `getPackPrice` (MaxStack 3 -> 4) via `0x1100050D`, forwarding original prices until caller classification and real quote/payment tracing are completed. |
| Standalone `RiffRacer-SaveEditor` | **Prototype** | Edits v6 coins/car/pack flags and recalculates `gaBitWriter` checksum; in-game acceptance of edited flags untested. |

---

## See also

- [Research](Research)
- [Progression-and-balance](Progression-and-balance)
- [Servers-and-singleplayer](Servers-and-singleplayer)
- [Leaderboards-and-ghosts](Leaderboards-and-ghosts)
- [Research-Car-Capacity-Slots-and-Save-Migration](Research-Car-Capacity-Slots-and-Save-Migration)
- [Research-Multiplayer-Singleplayer-and-Upstream](Research-Multiplayer-Singleplayer-and-Upstream)
