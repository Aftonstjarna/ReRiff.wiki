> [Home](Home) · [Client, Menus, Input, and Unicode](Research#client-menus-input-and-unicode) · File Picker and Kana Search

# File Picker and Kana Search

Native inspection of `gaFileSelectInterface`, `gaQuitConfirmMenu`, and `gaRecentTracksMenu` documents how ReRiff's whole-library search, kana/romaji matching, text-entry overlay, and Steamworks keyboard integration operate—alongside the abandoned 2026-11-13 file-picker wraparound experiment.

| At a Glance | Details |
| :--- | :--- |
| **Category** | [Client, Menus, Input, and Unicode](Research#client-menus-input-and-unicode) |
| **Verified Against** | Supported `Game.exe` (Steam depot 351991, build 1687655, manifest 8951408038967536554, 8,635,392 bytes, SHA-256 `2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`) |
| **Key Addresses / Symbols** | `gaFileSelectInterface` vtable (`RVA 0x7A54BC`, methods `0x2CC7FC`–`0x2D5814`), `gaQuitConfirmMenu` vtable (`0x7A7900`), `gaRecentTracksMenu` (`0x363878`, `0x36394C`), `elUIScreen.setFocus` (`0x48F580`), original `WNDPROC` (`0x48C6E0`), SteamUtils (`005` -> `010`) |
| **Status** | Picker search, kana/romaji matching, and text entry shipped in `1.4.1-beta.2`; file-picker wraparound prototype abandoned on `2026-11-13` |

**Contents:** [Native File Picker Structure and Wraparound Postmortem](#native-file-picker-structure-and-wraparound-postmortem) · [Verified Picker and String/Vector Bindings](#verified-picker-and-stringvector-bindings) · [Confirmation Overlay and Shared Text Editor](#confirmation-overlay-and-shared-text-editor) · [Whole-Library Search and Kana/Romaji Matching](#whole-library-search-and-kanaromaji-matching) · [Steamworks Virtual Keyboard and Window Entry](#steamworks-virtual-keyboard-and-window-entry) · [See also](#see-also)

---

## Native File Picker Structure and Wraparound Postmortem

In `gaFileSelectInterface`, file rows sit in an `elSSP` vector at `+324/+328`, preceded in navigation by fixed rows at `+340` and `+336`; the scrolling reel sits at `+248` and the screen at `+184`. Rows outside the current viewport can be hidden.

- **Original boundary navigation:** `tickInput` owns direction (`+376`), repeat countdown (`+380`), and repeat period (`+384`), calling `changeSelection` on accepted Up/Down inputs (incrementing attempt counter `0x04000F39` at `RVA 0x7E96C4`) and re-arming its countdown at boundaries. At `IL 0016`–`0042`, `tickInput` also reads device vtable slot `1` with logical button `2` (Back), checks if the path vector at menu `+264` is empty, and invokes `gaStateManager.popOverlayState(..., true)` directly without going through row callbacks. Held directions read device slot `0` (`IL 008B`–`0091`), and favourites (`X`) read X360 slot `3` with mask `0x4000` (`IL 022B`–`024A`).
- **Abandoned wraparound prototype (`2026-11-13`):** An early prototype observed the attempt counter around `tick` and tried to wrap across top/bottom edges via zero-duration reel moves, `updateVisibility`, and `elUIScreen.setFocus(-1)` followed by `changeSelection`. On the first live test, it crashed with `0xC0000005` because `elUIScreen.setFocus(int)` (VA `0x48F580`, tracking focused SSP at screen `+20`) delegates to `elUIItem::setFocus(id)` on the item tree, where `-1` is not guaranteed absent and cannot safely act as a clear-focus API. Observation-only tests confirmed edge detection and reel vtable layout without crashing, after which all wraparound hooks and tests were removed at user request.

---

## Verified Picker and String/Vector Bindings

All bindings below were verified against the hash-pinned `Game.exe` metadata and IL; the picker vtable at `RVA 0x7A54BC` routes input slot `24` to `RVA 0x2D6940` (`ff 25 2c 55 ba 00`, relocated target `image+0x7A552C`):

| Function / Field | Token | RVA | Code Bytes / Notes |
| :--- | :--- | :--- | :--- |
| `gaFileSelectInterface.updateVisibility` | `0x06001056` | `0x2CC7FC` | `974` bytes; refreshes clipping |
| `gaFileSelectInterface.onFileSelected` | `0x0600104F` | `0x2CEBD4` | Sets chosen filename, pops picker overlay, requests state `18` |
| `gaFileSelectInterface.changeSelection` | `0x06001054` | `0x2CF4A0` | `1,606` bytes; increments `0x04000F39` (`RVA 0x7E96C4`) |
| `gaFileSelectInterface.tickInput` | `0x06001055` | `0x2CFC00` | `763` bytes; owns `+376`/`+380`/`+384` |
| `gaFileSelectInterface.tick` | `0x06001057` | `0x2CFF08` | `1,579` bytes; calls `tickInput` at `IL 0045` |
| `gaFileSelectInterface.setupDirectoryList` | `0x0600105B` | `0x2D2574` | Builds native rows and owns reel/scrollbar |
| `gaFileSelectInterface.setupDirectoryContents` | `0x0600104A` | `0x2D5814` | Destroys and rebuilds native `28`-byte `dirEntry` vector |
| `gaFileSelectInterface.setupBasePaths` | `0x0600105C` | — | Copies `gaSaveGame + 348` `libraryShortcut` vector (stride `48`, path first at `IL +010A..0151`, `+01D9..01E1`) |
| `getSystemShortFilename` | `0x0600105D` | `0x2D0C14` | Preserves `hst:` prefix |
| `wchar_t` string from `wchar_t *` | `0x06001060` | `0x2CEF28` | Native `std::wstring` ctor |
| `wchar_t` string destructor | `0x06000985` | `0x25BBFC` | Native `std::wstring` dtor |
| `char` string from `char *` / destructor | `0x06000023` / `0x06000024` | `0x1D4ACC` / `0x1D43C0` | Native `std::string` ctor / dtor |
| `dirEntry` vector swap / push_back / dtor | `0x0600109F` / `0x06001074` / `0x06001071` | `0x2CE000` / `0x2D5410` / `0x2D43D4` | Preserves native `wstring` ownership during search swaps |
| `gaRecentTracksMenu.applySongListFilter` | `0x0600159E` | `0x363878` | Sorts by last played, caps non-bundled list at `20` (`stride 200`, `IL +0057..00C6`) |
| `gaRecentTracksMenu.setupRecentTracksList` | `0x060015A0` | `0x36394C` | Copies `gaSaveGame + 176` `localSong` vector before filtering/dedup |

---

## Confirmation Overlay and Shared Text Editor

Inspection found no complete editable text widget in `Game.exe`'s existing UI constructors. ReRiff implements a thread-safe shared UTF-16 editor (`WM_CHAR`/key/clipboard handled on the window hook, UI updates confined to the menu thread) and reuses two native presentation hosts:

- **Server address editor (`gaQuitConfirmMenu`, state `9`):** Vtable at `image + 0x7A7900`; ReRiff guards all four slots before patching: slot `3` tick thunk at `RVA 0x360BC1` (`ff 25 74 79 ba 00` -> `image + 0x7A7974`) and slots `2`/`15`/`24` at RVAs `0x361068` / `0x361B88` / `0x360B60` (`image + 0x7A7978`/`0x7A7980`/`0x7A796C`). `gaQuitConfirmMenu.enter` (`0x06001589`, `RVA 0x360BC8`) sets panel height at menu `+256` (`resHeight * 0.7`) and width at `+252` (`height * 1.3272727272727274`); `initScreens` (`0x0600158B`, `RVA 0x3610AC`) passes `+252` to `elUIItemText.create` and stores the message item at `+264`.
- **Viewport, caret, and undo/redo:** The address viewport was widened to 48 UTF-16 units without splitting surrogate pairs (so `https://official-na-east.reriff.online` fits whole), uses `GetCaretBlinkTime` (honoring disabled blink), and supports bounded per-field undo/redo (`750` ms typing coalescing; Ctrl+Z, Ctrl+Y, Ctrl+Shift+Z).
- **Inline picker search field:** Because native overlay ownership already belongs to the picker (`manager + 44 == picker`, first observed directory row `y = 286`, `height = 40` on an 11-entry trace), opening a second confirmation overlay is unsafe. Search instead places an inline field above the picker viewport (shortening the viewport without scaling rows, or reusing the path header if vertical space is tight), opened by click, `Ctrl+F`, or Xbox `Y` (`0x8000` with release-before-press gating). Logical Back cancels editing or clears active search results before `tickInput` can pop the picker.

---

## Whole-Library Search and Kana/Romaji Matching

`KanaSearch` builds derived search keys via NFKC normalization, kana script folding, and kana-to-romaji mapping (digraphs, voiced forms, small-*tsu* consonant doubling, prolonged vowels, and literal kanji matching without kanji reading inference), while keeping original display strings and file paths untouched.

- **Roots and bounds (`NativePickerSearch`):** Collects roots from Windows `My Music`, `gaSaveGame + 348` shortcuts, current picker folder, and cached song folders, merging metadata from `%APPDATA%/Octane/DAT/cache.bin` (v19 format). Scans are bounded at `100,000` audio files (excluding nested reparse points to prevent symlink cycles) and display up to `200` matches via native `dirEntry` vector swap + `setupDirectoryList` + `updateVisibility`. Result selection runs `getSystemShortFilename` and `onFileSelected`.
- **Non-fatal cache parse fix (`2026-11-15`):** On a live v19 catalogue (magic `1128350512`, version `19`, `70` records, `recordVersion 18`), strict UTF-8 decoding failed at zero-based record `24`, field `3`, byte offset `3181`. Treating optional catalogue errors as fatal—and clearing `Failed` on subsequent queries without restarting the worker—left search stuck on `Searching`. ReRiff now treats invalid optional catalogue records as non-fatal and continues filesystem scanning with progressive snapshots so cached and partial results publish immediately.

---

## Steamworks Virtual Keyboard and Window Entry

- **Steamworks contract:** `steam_api.dll` exposes `SteamUtils005` by default; ReRiff requests `SteamUtils010` via `ISteamClient`/pipe without replacing the DLL. Automatic keyboard requests require a connected `XINPUT1_3` device (also catching Steam Input's emulated Xbox pads; current default behavior keeps keyboard opening manual).
- **Floating vs. fallback overlay:** Prefers floating single-line keyboard (`GamepadTextInputDismissed_t` callback `714`, `12`-byte struct; floating dismissal `738`, `1`-byte empty struct) via a 3-slot, 12-byte x86 `CCallbackBase` adapter pumped by the game's `SteamAPI_RunCallbacks`. While Steam owns typing, game confirm/focus-loss cancellation is suppressed (`B` cancels, `A` is suppressed). If both Steamworks APIs return false on a connected controller, ReRiff dispatches `steam://open/keyboard` as a desktop-client fallback.
- **Direct `WNDPROC` detour (`VA 0x0048C6E0`, `RVA 0x0008C6E0`):** Guards the seven position-independent entry bytes `55 8B EC 53 8B 5D 0C` (`push ebp; mov ebp,esp; push ebx; mov ebx,[ebp+0x0c]`) so Unicode `WM_CHAR`/key messages are captured even when callers bypass `SetWindowLongPtr` subclasses.

---

## See also

- [Home](Home)
- [Research Index](Research)
- [Client, Menus, UI, and Scroll](Research-Client-Menus-UI-and-Scroll)
- [Controller Input and Manual Speed](Research-Controller-Input-and-Manual-Speed)
- [Fonts, CJK, Latin, and Unicode](Research-Fonts-CJK-Latin-and-Unicode)
- [Music Search and Beta Features](Music-search-and-beta-features)
- [ReRiff Additions](ReRiff-additions)
