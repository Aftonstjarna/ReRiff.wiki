> [Home](Home) · [Client, Menus, Input, and Unicode](Research#client-menus-input-and-unicode) · Client Menus, UI, and Scroll

# Client Menus, UI, and Scroll

Engineering notes for ReRiff's native menu integrations (`ExperimentalMenu`), `elUIItem` colour/flag mechanics, `gaOptionsMenu` / `gaGraphicsOptions` scroll and display-mode extensions, Windows PE relocation and D3D9 hooks, and launcher/updater performance optimizations.

| At a Glance | Details |
| :--- | :--- |
| **Category** | [Client, Menus, Input, and Unicode](Research#client-menus-input-and-unicode) |
| **Verified Against** | Supported `Game.exe` (Steam depot 351991, build 1687655, manifest 8951408038967536554, 8,635,392 bytes, SHA-256 `2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`); ReRiff commit `7e7c441184d3cf80d0873b7a6bf9669e820b2a3c`; RiffRacer checkout `f375e465e075446f2a269921a43bef261c40eeff` |
| **Key Addresses / Symbols** | `gaOptionsMenu` vtable (`0x00BA5A7C`), `gaMainMenu` vtable (`RVA 0x7A7470`), `gaGraphicsConfirm` (`RVA 0x7A5918`), `elUIItem.setColour` (`0x448500`–`0x4486A1`), `elUIItem.setAsMenuItem` (`0x44B530`), `elUI.createButtonSprite` (`RVA 0x222C0`), `wsGraphicsDevice` (`RVA 0x5FBF44`), `ExperimentalMenu/game_layouts.h` |
| **Status** | Native Settings > Servers, grey toggle thumbs, Windows relocation guards, and launcher performance caches shipped; display/borderless/UI-scale paths depend on branch configuration and live driver validation |

**Contents:** [Shared Canonical C99 Layouts](#shared-canonical-c99-layouts) · [Settings and Servers Menu Integration](#settings-and-servers-menu-integration) · [Toggle Artwork Colour and Scroll Resets](#toggle-artwork-colour-and-scroll-resets) · [Menu Consistency Audit](#menu-consistency-audit) · [Graphics, Display Modes, and Antialiasing](#graphics-display-modes-and-antialiasing) · [Windows Relocation and Direct3D Table Guards](#windows-relocation-and-direct3d-table-guards) · [Main-Menu Branding, News, and Search Lifecycle](#main-menu-branding-news-and-search-lifecycle) · [Launcher and Updater Performance](#launcher-and-updater-performance) · [See also](#see-also)

---

## Shared Canonical C99 Layouts

`ExperimentalMenu/game_layouts.h` centralizes 32-bit C99 struct layouts and `_Static_assert` offset guards (`RR_LAYOUT_ASSERT`) derived from `RiffRacerDecomp/Decomp/recovered/subsystems/` for the hash-pinned `Game.exe`:

| Struct / Constant | Size / RVA | Key Verified Offsets & Fields |
| :--- | :--- | :--- |
| `RrInlineNarrowText` | `0x18` bytes | `storage` union (`+0x00`, inline `char[16]` vs `heap_ptr` when `capacity >= 16`), `length` (`+0x10`), `capacity` (`+0x14`) |
| `RrUiItem` (`elUIItem`) | prefix to `+0x178` | `vtable` (`+0x00`), `ref_count` (`+0x04`), `id` (`+0x08`), `state` (`+0x10`), `parent` (`+0x18`), `x/y` (`+0x20/+0x24`), `result_x/y` (`+0x28/+0x2C`), `width/height` (`+0x30/+0x34`), `anchor` (`+0x38`), `priority` (`+0x3C`), `shortcut_mask` (`+0x40`), `confirm_mask` (`+0x48`), `input_mask` (`+0x4C`), `nav_enabled` (`+0x98`), `nav_up/down/left/right` (`+0x9C/+0xA0/+0xA4/+0xA8`), `scale_x/y` (`+0xAC/+0xB0`), `dirty_flags` (`+0x170`), `flags` (`+0x174`) |
| `RrUiScreen` (`elUIScreen`) | prefix to `+0x38` | `root_item` (`+0x0C`), `focused_item` (`+0x14`), `input_mask` (`+0x28`), `repeat_dir` (`+0x2C`), `repeat_countdown` (`+0x30`), `repeat_item_id` (`+0x34`) |
| `RrUiMenu` (`gaMenu`) | prefix to `+0xBC` | `vtable` (`+0x00`), `focus_id` (`+0x2C`), `screen` (`+0xB8`) |
| `RrGraphicsBackend` | prefix to `+0xB94` | `presentation_interval` (`+0x1EC`), `multisample_count` (`+0x250`), `active_buffer_index` (`+0x488`), `frame_interval_ms` (`+0x4B4`), `last_frame_qpc_lo` (`+0x4C0`), `frame_counter` (`+0x4C4`), `frame_ticks` (`+0x4C8`), `elapsed_time` (`+0x4CC`), `frame_steps[2]` (`+0x4D0`), `last_frame_steps` (`+0x4D8`), `last_frame_ms` (`+0xB90`) |
| `RrGraphicsDevice` | prefix to `+0x2CD4` | `frame_number` (`+0x28`), `fps` (`+0x2C`), `active_slot` (`+0x2CD0`) |
| `RrResetRequest` | prefix to `+0x1C` | `multisample_count` (`+0x18`) |
| `RrDecodeWorkerThread` | `0x24C` bytes | Worker thread events (`+0x14/+0x18`), `stop` (`+0x1C`), `path` (`+0x20`), PCM/buffer fields (`+0x38..+0x48`), `title`/`artist` (`+0x4C`/`+0x14C`) |
| `RrAudioDecoderVtbl` | `40` bytes (`0x00A008A4`) | 10 `__thiscall` streaming decoder slots (`scalar_dtor` through `seek_seconds`) |
| Graphics & UI RVAs | — | Backend ptr `0x7FCC44`, vsync period vslot `0x5FBF58` / fn `0x92A50`, case2 `0xA1CD0` / sample cmp `0xA1D22`, pace site `0xA1528` / resume `0xA17C5`, device fps `0x91B44`, anim fps `0x1153A0`, `ui_screen_tick` `0x8EC40`, dir repeat `0x8F10E`, item repeat `0x8F3E2` |

---

## Settings and Servers Menu Integration

`ExperimentalMenu` hooks `gaOptionsMenu` callbacks to insert **Servers** (ID `1500`; 10 child rows IDs `1501`–`1510`, later simplified to 9 visible rows by removing redundant Use Singleplayer / Use Configured Servers actions while retaining internal IDs `9, 10, 8, 11` for Return without saving, Save and return, Save and restart, Save and exit) before vanilla options without patching the main-menu vtable, altering Friends, or replacing Audio sliders.

### Verified `gaOptionsMenu` and UI Engine Entry Points

| Original Entry | VA (preferred `0x400000`) | Metadata Token / Evidence |
| :--- | :--- | :--- |
| `gaOptionsMenu` vtable | `0x00BA5A7C` | Original table bytes and ILSpy field |
| `gaOptionsMenu.tick` (slot 3) | `0x006F10A4` | Fixup `0x00BA5AFC`; `0x0600119A` |
| `gaOptionsMenu.initScreens` (slot 15) | `0x006EFF50` | Fixup `0x00BA5AEC`; `0x06001195` |
| `gaOptionsMenu.cleanup` (slot 16) | `0x006F0408` | Fixup `0x00BA5AF0`; `0x06001196` |
| `gaOptionsMenu.handleScreenInput` (slot 24) | `0x006F08E3` | Fixup `0x00BA5AF8`; `0x06001199` |
| `gaOptionsMenu.updateItemColour` (slot 26) | `0x006EF1E0` | Fixup `0x00BA5AE8`; `0x06001198` |
| `elUIItemText.createRaw` | `0x00450AF0` | `0x0600169C` (`__cdecl`, `ret`) |
| `elUIItem.add` | `0x00443800` | `0x06001699` (`__thiscall`, consumes SSP value on stack) |
| `elUIScreen.add` / `remove` | `0x0048E8D0` / `0x0048E9D0` | `0x0600169F` / `0x060016A0` |
| `elUIScreen.setFocus(int)` | `0x0048F580` | `0x060016FE` (`__thiscall`, `ret 4`) |
| `elUIItem.setAsMenuItem` | `0x0044B530` | `0x060016AA` (also assigns materials and flags) |
| `elUIItem.enableInput` | `0x0044B4A0` | `0x060016D7` (clears interaction latch at `+356` when `TRUE`) |
| Text raw / localized | `0x00450930` / `0x004508A0` | `0x060016A2` / `0x06001769` |

- **Menu offsets (from `Module.cs`):** Settings state at `+248`, main/audio groups `+268`/`+332`, five original setting text pointers `+272`, title `+144`, screen `+184`, row interval `+264`, arrow refs `+292`, divider refs `+312`. Text-item pos `+32/+36`, extents `+48/+52`, visibility bit 0 at `+372`, enable mask `+76`, interaction latch `+356`. `add`/`remove` consume an SSP value on the stack rather than a pointer to a local SSP, matching the original `toItem` refcount increment.
- **Scrolling and `gaMenuReel` bridge:** `settings_scroll.h` preserves the `+264` row interval, divider sprite `51` (`+half-gap +50×scale`, width `1650×scale`), and sprite `52` arrow. `ClientConfig/NativeReelBridge.cs` wraps the seven managed `gaMenuReel` methods via rooted `cdecl` delegates with owning SSP indirection (tested on Mono and Windows CLR). Empty spacer options establish scroll range while retaining row ownership; hidden rows get zero input masks, and active masks preserve press/release latches.
- **Root vs. Servers navigation:** Root Up (`64`) and Down (`128`) match `gaFileSelectInterface.tickInput` with `250` ms initial repeat accelerating to `20` ms and deferred focus updates. The Servers page uses native direction slot `28` (`0x448E70` -> `0x44AA60`, mode 1 IDs) over a closed 10-row (or 9-row) loop via a private copy of the 48-method `elUIItemText` vtable (retaining RTTI) that reveals hidden targets before chaining the original direction method.
- **Toggle graphics:** Skip Launcher, Primary Server Only, and Singleplayer (inverse of `networking_enabled`) reuse fullscreen switch sprites `73` (bar) and `74`/`75` (on/off thumb), using `gaGraphicsOptions.setTogglebarVars` (`0x0600117D`) right/left origins and `25×scale` inset.

---

## Toggle Artwork Colour and Scroll Resets

Investigation of white-washed toggle thumbs in the Servers menu isolated both a destructive vertex-colour behaviour in `elUIItem.setColour` and a constructor flag difference:

- **`elUIItem.setColour` (vtable slot 4, VA `0x448500`–`0x4486A1`, RVA `0x48500`, 418 bytes, SHA-256 `d9496c98fa2e35e537c426b8e3b69b002de3dac3b7a7268566e72dafade98cef`):** Copies RGBA into item offsets `+0x54..+0x60`. When a mesh visual is present (`visual + 0x12C != 0`), it walks the 36-byte-stride vertex vector at `+0x120/+0x124` and **overwrites** each packed vertex colour at `+8` (e.g., `89 54 03 E4` at `0x4485E6`) rather than multiplying it. Executing the original function under Wine on four `0xFF888888` vertices confirmed a white RGBA call overwrites all vertices to `0xFFFFFFFF`.
- **Vanilla vs. custom construction:** Original `gaGraphicsOptions` `updateItemColour` (RVA `0x2EC6D4`, 9 CIL bytes) delegates to `gaMenu.updateItemColour`, and `setTogglebarVars` (RVA `0x2ECA18`) updates sprite defs `74`/`75`, origin, and position without resetting thumb colour. Original `initScreens` (`IL +0x0720`) creates the bar via `elUI.createButtonSprite(ui, 73, 4, 0, position, Origin5)` (native RVA `0x222C0`) and the standalone thumb (`ID -1`) via `elUI.createSprite(ui, 74, position, Origin0, -1)` (native RVA `0x22030`), setting bar `+72 = 0` and `+152/+156/+160 = 1` without writing `100` to item `+60`. `createButtonSprite` wraps `createSprite`, ORs item `+372` with `6`, and writes the input mask at `+64`.
- **Resolution:** Switching Servers bars to `createButtonSprite`, preserving constructor `+60` defaults, and stopping explicit white colour calls to standalone thumbs resolved the issue; the user confirmed after a full restart that all three thumbs remain grey across focus moves and scrolling.

---

## Menu Consistency Audit

Audited `2026-11-11` against `Game.exe` and `Decomp/native/UI-MATRIX.md` / `PE-MENU-RELOCATIONS.md`:

| Check | Original Evidence & Token / VA | Verified Integration Rule |
| :--- | :--- | :--- |
| **UI scale** | `elMatrix.scaleBy` (`0x06001651`, VA `0x458810`) leaves translation unchanged | Retain physical coordinates; scale fonts/menu sizing rather than using matrix transforms to reposition menus |
| **Graphics arrows** | `elUI.createButtonSprite` (`0x060016E5`, VA `0x4222C0`), sprites `59`/`60`, origins `3`/`5` | Reuse original button-sprite factory and origins |
| **UI Scale input** | Audio masks `256`/`512`; mode-1 Left/Right links `-1` ignored by `0x44AA60` | Keep shortcut mask `0` so Audio-style polling owns Left/Right without double activation |
| **Apply button** | ID `3`; `initScreens` clears bit 1 at `+372` (`IL 0x0ABD..0x0AD4`, `AND 253`); `setAsMenuItem` (`0x060016AA`, VA `0x44B530`) | Call `setAsMenuItem` rather than flipping a single flag bit, preserving materials/flags, and restore on cleanup |
| **Save / discard** | `gaQuitConfirmMenu` overlay state `9`, `setOverlayState`/`popOverlayState` (`0x0600129B`/`0x0600129C`) | Intercept quit selection (`2` applies, `1` discards, Back keeps editing) and defer callbacks until overlay exits |
| **Scroll + resolution text** | `gaGraphicsOptions.showResolutionText` (`0x06001177`, IL RVA `0x2EC76C`) returns early if index `+300` unchanged | Layout explicitly restores only the active entry from `+280/+284` when revealed; zero masks hide off-viewport rows |

- **Reproduced overlay defect (`aa_graphics_tick`):** During an active confirmation overlay, `aa_graphics_tick` ran input reconciliation (revealing hidden rows like UI Scale behind the dialog) without re-applying `graphics_layout`. Running `graphics_layout` after the original Graphics tick in the overlay branch keeps off-viewport rows hidden and masks disabled without ticking the reel.

---

## Graphics, Display Modes, and Antialiasing

- **Graphics menu layout (`graphics_aa_menu.h`):** Extends `gaGraphicsOptions` to four rows (Resolution, Fullscreen Mode cycling `OFF`/`BORDERLESS`/`EXCLUSIVE`, `ANTIALIASING` ID `1601`, and `UI SCALE`), plus selectable `Apply` (ID `3`) in a closed Up/Down loop. An `elUI.createBlankButton` (RVA `0x222F0`, ID `1604`) makes resolution text hoverable/focusable without altering selection. Dynamic AA thumbs recompute X after scroll layout (`gaGraphicsOptions.setTogglebarVars` `0x0600117D`) so scrolling does not revert thumb position.
- **Display modes (`display_modes.h`) and pointer scaling:** Extends PC interface slots `0`/`1`/`2`/`5` with render presets up to `7680×4320` (bounded by device texture limits). Borderless keeps content and render dimensions equal in a windowed reset while sizing the HWND to its monitor via a private message posted to the HWND owner thread (avoiding deadlocks from synchronous `SetWindowLong`/`SetWindowPos` on the worker thread). The PC pointer getter (`vtable RVA 0x5FDC00`, slot `11`, fn `RVA 0x0F8780`, polling at `RVA 0x15B940`) scales coordinates by back-buffer/client size while passing sentinels and relative mode unchanged. Alt+Enter toggles borderless/windowed on the owner thread without a device reset (ignoring held repeat).
- **Apply confirmation (`gaGraphicsConfirm`):** Reuses table `RVA 0x7A5918` (state `26`), entry thunk `RVA 0x2EB814` (fixup `RVA 0x7A598C`, slot `2`), and previous mode/fullscreen globals (`RVA 0x7EC1F8`, `RVA 0x7EBF04`), feeding whole seconds from a monotonic 10 s deadline started at screen entry so truncation cannot revert at 9 s. Managed callbacks invoke `gaStateManager.rescaleMenus` (`0x060012A5`) and `gaGame.onResolutionAdjusted` (`0x060010DC`).
- **Renderer backend & post-process AA (`antialiasing.h`):** `wsGraphicsDevice` (primary vtable `RVA 0x5FBF44`, singleton `RVA 0x80D408`) forwards via `+0x18` (vtable `RVA 0x5FC178`) to a non-polymorphic `0xBBC`-byte backend allocated by `0x5CFB60` / constructed by `0x49FD30` and stored at `0xBFCC44` (`RVA 0x7FCC44`), holding D3D9 device pointers at `+0x78` and optional Ex at `+0x7C`. `antialiasing.h` patches only `Present`/`Reset` and `PresentEx`/`ResetEx` in-place on the native COM table (replacing an earlier 119/134-entry copied table that caused `0xC0000005` at `0x00000001`), running an SM 3.0 edge-directed filter with state-block save/restore on the render thread.
- **UI Scale (`ui_scale.h`, unreleased):** Uses Audio slider sprites `51`/`54` (`0`=Auto, `25`=Small, `50`=1080p ref, `75`=Large, `100`=Very Large; `[graphics] ui_scale`), extending `gaUI.setupFontScale` (`0x060012C0`) and `gaMenu.setupMenuScale` to adjust font sizing while keeping physical coordinates.
- **Stable holdbacks (as of `1.2.2` / `2026-11-01`):** Display-mode, borderless, and confirmation hooks stayed on the experimental branch due to live reports of lost keyboard/mouse input after borderless apply, occasional freeze on revert, and Save-and-restart leaving audio playing or timing out after 15 s (`Save and restart: game did not close; request canceled.`).

---

## Windows Relocation and Direct3D Table Guards

Windows ASLR relocates `Game.exe` from preferred base `0x00400000` (e.g., observed at `0x00C30000`) and may unmap `.reloc` (`0x42000040`, `IMAGE_SCN_MEM_DISCARDABLE`) or alter live headers during CLR `CorValidateImage`:

- **Relocation-aware prologue guards:** All nine guarded prologue RVAs and 32-bit absolute operand offsets—`50AF0+6`, `43800+6`, `8E8D0+6`, `4B530+9` (all 13 bytes checked), `8F580+6`, `8E9D0+6`, `22030+6`, `48830+4`, `482B0+6`—require a matching original PE `HIGHLOW` entry, compare the exact relocated operand, and compare all remaining bytes unchanged.
- **File-backed `.reloc` and metadata:** `200,596` relocation bytes, preferred `ImageBase`, and directory bounds are read from the SHA-256-verified on-disk `Game.exe` handle rather than live memory (verified under `PAGE_NOACCESS` `.reloc` and mutated live-header fixtures in `test_engine.c`).
- **In-place COM slot patching (`test_antialiasing.c`):** Preserving the native D3D9 device vtable pointer and atomically patching only `Present`/`Reset`/`PresentEx`/`ResetEx` avoids breaking internal runtime dispatch entries outside the public COM interface.

---

## Main-Menu Branding, News, and Search Lifecycle

- **Main-menu watermark (`main_branding.h`):** Guards `gaMainMenu` vtable (`RVA 0x7A7470`, init/tick/cleanup), places a right-aligned, ID-less text item using `elUI.getResolution` (`RVA 0x1FA50`) at half the main-menu font height (derived from row interval at menu `+292`). Unpublished builds show `ReRiff development build` / `ReRiff Launcher — development build` unless `--release` is built on a clean exact `VERSION` tag.
- **Update & server toasts:** Unattended installer completion stages `localserver/update-notification.ini`; the main menu consumes it once queued, stacking non-activating click-through update and server toasts vertically.
- **Client News preview:** Formats at most 3 entries (48 chars each, word-bounded) plus a single exact-version GitHub release URL so `gaNewsMenu.initScreens` (`0x060014A7`) extracts the intended Visit URL target.
- **Save vs. Play & Search lifecycle:** Launcher `Play` (`--skip` / `--skip-launcher`) launches from on-disk INI without saving dirty fields and reloads saved INI after game exit. The picker attaches the window hook on entry independently of Settings, opens Steam keyboards only on manual request, preserves the inline editor across `WM_KILLFOCUS`, suppresses controller `A` while a Steam keyboard request is pending, and allows `B` to cancel.

---

## Launcher and Updater Performance

- **Song hash sidecar (`%APPDATA%/Octane/DAT/ReRiff-song-hashes.bin`):** Bounded (`10,000` entries), versioned cache storing path hashes (no filenames) alongside file identity, size, creation time, and last-write time; expires after `24` hours, writes atomically via temp file, and leaves `Game.exe` caches untouched.
- **Update check cache & streaming verification:** Negative update checks (`no update`) are cached for **15 minutes** (keyed by channel, version, and launcher EXE size/time; bypassed by manual updates/reinstalls). Private Python setup on Windows is deferred until an update needs installation. Checksum verification streams fixed chunks; Linux updater extraction locates the payload in `64 KiB` chunks and streams gzip tar / ZIP members in `1 MiB` chunks within a `512 MiB` expanded-size limit (peak Python allocations on a 32 MiB fixture: `2.4 MiB` stored ZIP, `4.5 MiB` Linux).
- **Search index reuse & directory enumeration:** Partial snapshots reuse prior normalized literal/Kana keys when full text matches (`100,000` synthetic entries: `1,217 ms -> 554 ms`; `10,000` entries: `117 ms -> 54 ms`), with worker cancellation every `256` entries. Single-pass `DirectoryInfo.EnumerateFileSystemInfos` enumerated `6,620` tracks in `448 ms` (nested reparse points excluded).
- **HTTP connection reuse & diagnostic context:** Song identity probe and registration share one WinINet session with persistent-connection requests. Logs use UTC millisecond timestamps (`[YYYY-MM-DDTHH:MM:SS.mmmZ] [component]`) and session identity headers reading `localserver/diagnostic-client-id.txt` and `localserver/diagnostic-context.ini` (PID + process creation time, display name, ReRiff account/server UUIDs; zero credentials/API keys/tickets). Steam account reuse across installs remains unimplemented and would require server-side `ISteamUserAuth#AuthenticateUserTicket` verification.

---

## See also

- [Home](Home)
- [Research Index](Research)
- [Controller Input and Manual Speed](Research-Controller-Input-and-Manual-Speed)
- [File Picker and Kana Search](Research-File-Picker-and-Kana-Search)
- [Fonts, CJK, Latin, and Unicode](Research-Fonts-CJK-Latin-and-Unicode)
- [Graphics](Graphics)
- [ReRiff Additions](ReRiff-additions)
