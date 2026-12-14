> [Home](Home) · [Engine Internals, Rendering, and Decomp Tiers](Research#engine-internals-rendering-and-decomp-tiers) · Engine Startup, Frame, and Workers

# Engine Startup, Frame, and Workers

Assembly-level recovery of `Game.exe` startup, CRT initialization, `WinMain`/application entry, window message loop, worker synchronization, graphics settings (`graphics.dat`), `wsSaveDevice`, and the D3D9 render-thread frame and device-loss pipeline.

| At a Glance | Details |
| :--- | :--- |
| **Category** | [Engine Internals, Rendering, and Decomp Tiers](Research#engine-internals-rendering-and-decomp-tiers) |
| **Verified Against** | Supported `Game.exe` (Steam depot 351991, build 1687655, manifest 8951408038967536554, 8,635,392 bytes, SHA-256 `2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`) |
| **Key Addresses / Symbols** | PE entry (`0x4FD6D0`), `_WinMainCRTStartup` (`0x4F8A84`), `application_entry` (`0x5CFC90`), `application_worker` (`0x5282E0`), `application_frame` (`0x4A0AF0`), `request_dispatch` (`0x4A1900`), `load_graphics` (`0x4A2460`), `wsSaveDevice` (`0x535710`) |
| **Status** | `64` registered Tier-2 assembly fragments (`30,522` bytes = `0.35345240%` of `Game.exe`) rebuilt and byte-matched in `Decomp`; ELF intermediates only (not a linked Windows PE or Tier-1 C++ source) |

**Contents:** [Recovered Startup and Frame Span Inventory](#recovered-startup-and-frame-span-inventory) · [CRT and Application Entry](#crt-and-application-entry) · [Message Loop, Worker Lifecycle, and Request Dispatch](#message-loop-worker-lifecycle-and-request-dispatch) · [Graphics Settings File and Save Device](#graphics-settings-file-and-save-device) · [Application Frame, Targets, and Device Lifetime](#application-frame-targets-and-device-lifetime) · [Capabilities, Display Modes, and Command-Line Options](#capabilities-display-modes-and-command-line-options) · [See also](#see-also)

---

## Recovered Startup and Frame Span Inventory

These `64` fragments total `30,522` bytes (`30,295` bytes of code, `87` bytes of instruction padding, `28` bytes of exception scope data, and `112` bytes of jump tables), reconstructed from assembly mnemonics, symbols, and data fields without binary blob inclusion or byte masking (`make -C Decomp OUT=../build/decomp-container coverage test-draft -j2`). All addresses refer to preferred image base `0x00400000`.

| Block | RVA | Bytes | Source / VA Range (Exclusive End) |
| :--- | :--- | ---: | :--- |
| Float floor wrapper | `0x026D20` | 53 | `floor_float.S` (`0x426D20..0x426D55`) |
| Secondary window frame adjustment | `0x08CAB0` | 123 | `window_frame.S` (`0x48CAB0..0x48CB2B`) |
| Main window mode/position | `0x08CB30` | 315 | `window_mode.S` (`0x48CB30..0x48CC6B`) |
| Secondary window lifecycle | `0x08CC70` | 411 | `secondary_window.S` (`0x48CC70..0x48CE0B`) |
| Message pump | `0x08CE10` | 85 | `message_pump.S` (3-byte `lea` padding) |
| Worker deleting destructor | `0x08DB80` | 44 | `worker_thread.S` |
| Worker destructor | `0x08DBB0` | 16 | `worker_thread.S` |
| Worker start | `0x08DBC0` | 130 | `worker_thread.S` |
| Worker virtual dispatch | `0x08DC50` | 15 | `worker_thread.S` (`0x48DC50`) |
| Graphics startup | `0xA0480` | 1,110 | `graphics_startup.S` (`0x4A0480..0x4A08D6`) |
| Graphics shutdown | `0xA08E0` | 513 | `graphics_shutdown.S` (`0x4A08E0..0x4A0AE1`) |
| Application frame | `0xA0AF0` | 3,441 | `application_frame.S` (`0x4A0AF0..0x4A1861`; 12B padding) |
| Synchronous worker request | `0x0A1870` | 135 | `worker_request.S` (`0x4A1870`) |
| Request dispatcher, padding, and tables | `0x0A1900` | 696 | `request_dispatch.S` (`0x4A1900..0x4A1BB8`; 642B code + 2B pad + 52B tables) |
| Request resource cleanup | `0x0A1BC0` | 111 | `request_cleanup.S` (`0x4A1BC0..0x4A1C2F`) |
| Fit viewport dimensions | `0x0A1C30` | 159 | `fit_dimensions.S` (`0x4A1C30..0x4A1CCF`) |
| Request case 2 and table | `0x0A1CD0` | 1,112 | `request_case2.S` (`0x4A1CD0..0x4A2128`; 1,052B code + 60B table) |
| Request case 3 | `0x0A2130` | 319 | `request_case3.S` (`0x4A2130..0x4A226F`) |
| Viewport dimensions and centering | `0x0A22E0` | 212 | `viewport_size.S` (`0x4A22E0..0x4A23B4`) |
| Synchronized pointer removal | `0x0A23C0` | 148 | `remove_registered.S` (`0x4A23C0..0x4A2454`) |
| Original graphics settings loader | `0x0A2460` | 474 | `load_graphics.S` (`0x4A2460..0x4A263A`) |
| Original graphics settings saver | `0x0A2640` | 394 | `save_graphics.S` (`0x4A2640..0x4A27CA`) |
| Graphics options | `0xA27D0` | 502 | `graphics_options.S` (`0x4A27D0..0x4A29C6`) |
| Display modes | `0xA29D0` | 520 | `display_modes.S` (`0x4A29D0..0x4A2BD8`; 15B padding) |
| Graphics capabilities | `0xA2BE0` | 2,063 | `graphics_capabilities.S` (`0x4A2BE0..0x4A33EF`; 24B padding) |
| Presentation parameters | `0xA33F0` | 575 | `presentation_parameters.S` (`0x4A33F0..0x4A362F`; 3B padding) |
| Device creation | `0xA3630` | 1,027 | `device_create.S` (`0x4A3630..0x4A3A33`; 6B padding) |
| Vertex declarations | `0xA3A40` | 4,611 | `vertex_declarations.S` (`0x4A3A40..0x4A4C43`) |
| Query resource creation | `0xA4C50` | 201 | `query_create.S` (`0x4A4C50..0x4A4D19`) |
| Query resource release | `0xA4D20` | 83 | `query_release.S` (`0x4A4D20..0x4A4D73`; 3B padding) |
| Colour/depth targets | `0xA5240` | 752 | `colour_targets.S` (`0x4A5240..0x4A5530`) |
| Effect target | `0xA5530` | 397 | `effect_target.S` (`0x4A5530..0x4A56BD`) |
| Auxiliary target A | `0xA56C0` | 393 | `aux_target_a.S` (`0x4A56C0..0x4A5849`) |
| Auxiliary target B | `0xA5850` | 393 | `aux_target_b.S` (`0x4A5850..0x4A59D9`) |
| Minimum capabilities | `0xA59E0` | 281 | `minimum_caps.S` (`0x4A59E0..0x4A5AF9`) |
| Device teardown | `0xA5C40` | 566 | `device_destroy.S` (`0x4A5C40..0x4A5E76`; 4B padding) |
| Device state defaults | `0xA5E80` | 1,194 | `device_defaults.S` (`0x4A5E80..0x4A632A`; 1B padding) |
| Device resource release | `0xA6330` | 545 | `device_release.S` (`0x4A6330..0x4A6551`) |
| Device resource restoration | `0xA6560` | 319 | `device_restore.S` (`0x4A6560..0x4A669F`) |
| Application worker body | `0x1282E0` | 1,611 | `application_worker.S` (`0x5282E0..0x52892B`) |
| Worker queue processing | `0x128930` | 417 | `worker_queue.S` (`0x528930..0x528AD1`; 8B padding) |
| Graphics resource resize and fallback | `0x128F80` | 299 | `resize_resources.S` (`0x528F80..0x5290AB`; 9B padding) |
| Save-device constructor | `0x135710` | 81 | `save_device_ctor.S` (`0x535710`) |
| Save-device existence check | `0x135810` | 212 | `save_device_exists.S` (`0x535810..0x5358E4`) |
| Save-device create | `0x1358F0` | 533 | `save_device_create.S` (`0x5358F0..0x535B05`) |
| Save-device open | `0x135B10` | 267 | `save_device_open.S` (`0x535B10..0x535C1B`) |
| Save-device close | `0x135C20` | 38 | `save_device_close.S` (`0x535C20`) |
| Save-device size query | `0x135C50` | 99 | `save_device_size.S` (`0x535C50..0x535CB3`) |
| Save-device delete | `0x135CC0` | 189 | `save_device_delete.S` (`0x535CC0`) |
| Save-device read | `0x135D80` | 92 | `save_device_io.S` (`0x535D80..0x535DDC`) |
| Save-device write | `0x135DE0` | 70 | `save_device_io.S` (`0x535DE0..0x535E26`) |
| Scratch buffer allocation | `0x1429A0` | 155 | `buffer_allocate.S` (`0x5429A0..0x542A3B`) |
| Startup object at `0xBFCCFC` | `0x1CFB10` | 72 | `startup_objects.S` (`0x14`-byte alloc) |
| Startup object at `0xBFCC44` | `0x1CFB60` | 121 | `startup_objects.S` (`0xBBC`-byte alloc) |
| Startup object at `0xBFCD2C` | `0x1CFBE0` | 121 | `startup_objects.S` (`0xF4`-byte alloc) |
| Startup object at `0xBFCD08` | `0x1CFC60` | 45 | `startup_objects.S` (`0x44`-byte alloc) |
| Application entry | `0x1CFC90` | 922 | `application_entry.S` (`0x005CFC90..0x005D002A`, SHA-256 `e7d8fe...0065b8b`) |
| Security-cookie verification | `0x4F8958` | 15 | `cookie_check.S` (`0x8F8958..0x8F8967`) |
| `_WinMainCRTStartup` wrapper | `0x4F8A84` | 10 | `crt_entry.S` (token `0x0600161B`, SHA-256 `c478c0...5a17ab`) |
| CRT common startup, filter, handler | `0x4F8A8E` | 436 | `crt_startup.S` |
| Security-cookie initializer | `0x4F9B78` | 156 | `crt_entry.S` (`0x008F9B78..0x008F9C13`, SHA-256 `e67f4c...65a8e24`) |
| SEH frame prologue and epilogue | `0x4F9C90` | 89 | `crt_startup.S` (`fs:[0]`) |
| PE entry jump | `0x4FD6D0` | 6 | `exe-entry.S` (`jmp [mscoree!_CorExeMain]` at `0x0092D690`) |
| CRT exception scope table (data) | `0x79E5C0` | 28 | `crt_startup.S` (`.rdata`, not code) |

---

## CRT and Application Entry

- **PE and CRT startup (`crt_entry.S`, `crt_startup.S`):** OS entry (`0x4FD6D0`) jumps via `mscoree!_CorExeMain` (`0x0092D690`) to CLR-tagged `_WinMainCRTStartup` (`0x0600161B`, `0x4F8A84`), which calls the security-cookie initializer (`0x008F9B78`) and tail-jumps (`5`-byte near jump) to `0x008F8A8E`. The cookie initializer checks `0x00BAABC0` against default `0xBB40E64E` and nonzero high word, updating complement `0x00BAABC4`, or XORs `GetSystemTimeAsFileTime` (`0x0092D040`), `GetCurrentThreadId` (`0x0092D0EC`), `GetCurrentProcessId` (`0x0092D044`), `QueryPerformanceCounter` (`0x0092D0F4`), and stack pointer (fallback `0xBB40E64F`, high word `0x4711`). CRT common startup uses `__crtGetShowWindowMode`, `_acmdln`, `_ismbblead`, `_initterm_e`, `_initterm`, `exit`, `_exit`, `_cexit`, installs `fs:[0]` SEH (`0x4F9C90`) with the 28-byte scope table at `0x79E5C0`, and calls `0x005CFC90`. External exception dispatch at `0x008F9CE9`, callback validation, and initializer tables remain unresolved.
- **Application entry (`application_entry.S`, `0x005CFC90..0x005D002A`, 922 bytes, SHA-256 `e7d8feda0a875bb65344826b2c4af0857bfe0eecb4593cccf32cd8c500065b8b`):**
  - Creates mutex `OCTANE`; `GetLastError() == 0xB7` closes handle and returns `-2`.
  - Queries `QueryPerformanceFrequency` (error dialog and `-1` on failure), records thread ID, calls `CoInitializeEx(0, 0)` (ignoring return value), lowercases command line via `tolower`, calls startup helpers (including `0x00560310` and `MessageBoxW` error path returning `-1`) and `SetDllDirectoryW`.
  - Enters main-thread loop at `0x005CFF90` (with 7-byte `lea esp,[esp+0]` alignment) while stop flag is clear: calls message pump (`0x0048CE10`), polls handle at object `+8` (`WaitForSingleObject(..., 0)`), and runs `0x004A0AF0` (frame). On exit, sets byte `+0xBA0` on the backend object, signals `+0x460`/`+0x464`, waits infinitely on worker handle `+8`, calls `0x004A08E0` (graphics shutdown), frees command string, and returns `0` (`ret 0x10`).
- **Lazy startup allocations (`startup_objects.S`):** Allocates `0x14` (`0xBFCCFC`; priority `1`, vtable `0x9FE634`, `+0x10` ptr), `0xBBC` (`0xBFCC44`, graphics backend with SEH), `0xF4` (`0xBFCD2C` with SEH), and `0x44` (`0xBFCD08`) bytes.

---

## Message Loop, Worker Lifecycle, and Request Dispatch

- **Message pump (`0x08CE10`) & worker threads (`worker_thread.S`):** `message_pump.S` drains `PeekMessageA` (`0x92D55C`, `PM_REMOVE`) via `TranslateMessage` (`0x92D59C`) and `DispatchMessageA` (`0x92D57C`). `worker_thread.S` invokes `_beginthreadex` (`0x92D37C`, testing handle against `-1` rather than `0`, suspended flag `4`), maps priorities `0/1/2` to `-1/0/+1`, dispatches virtual slot `8` at `0x48DC50` (running `0x5282E0` on the application worker), and tears down via `vtable 0x9FBE20` + `CloseHandle` (`0x92D0D4`) + `operator delete` (`0x92D4B0`).
- **Synchronous request handoff (`0x4A1870` & `0x4A1900`):** `worker_request.S` exits if `+0xBA0` is set, waits (`WaitForMultipleObjects` `0x92D0C8`) on completion events `+0x460/+0x464`, publishes request pointer at `+0xBA4`, clears `+0xBA8`, sets `+0x50`, resets the completion event at index `+0x488`, signals work event `+0x458/+0x45C`, waits (`WaitForSingleObject` `0x92D124`), clears `+0x50`, and returns `+0xBA8`. On the frame thread, `request_dispatch.S` routes IDs `0`–`7`: case `6` sets `+0xBA0` (shutdown); case `1` (`0x4A1BC0`) calls slot `8` and zeroes `+0x440, +0x43C, +0x448, +0x444`; case `4` runs a 16-iteration loop; case `5` tail-calls using a 5-entry float table.
- **Display requests, windows, and viewport helpers:**
  - `request_case2.S` (`0x4A1CD0`) maps values `2`–`16` through a 15-entry jump table, calls device slot `0x40` on `+0x78` (D3D9 `Reset`), rolls back saved presentation fields on failure or failed `0x4A6560` restore, and applies `window_mode.S` (`0x48CB30`, styles `0xCF0000` / `0x80000000`, `MonitorFromPoint`/`GetMonitorInfoA`/`SetWindowLongA`/`AdjustWindowRect`/`SetWindowPos`).
  - `request_case3.S` (`0x4A2130`) updates secondary window (`0x48CC70`), calling `window_frame.S` (`0x48CAB0`, dynamic `dwmapi.dll` `DwmGetWindowAttribute` attr `9` top-frame offset).
  - `viewport_size.S` (`0x4A22E0`) and `fit_dimensions.S` (`0x4A1C30`, using `floor_float.S` `0x426D20` -> `0x8F8F40`) compute fitted extents and half-difference offsets; `remove_registered.S` (`0x4A23C0`) removes pointers from `+0xA78/+0xA7C` under critical section `+0xA84`. `cookie_check.S` (`0x8F8958`) jumps to `0x8F956B` on mismatch.
- **Application worker (`0x5282E0..0x52892B`, SEH `0x9052D4`) and queue (`0x528930..0x528AD1`, SEH `0x90530C`):** Checks `-steamreset`, `-modelviewer`, `.bdae`, `-scenelink`, `-mutesound`, `-nosound`; ticks input, game updates, fader/audio, `networkParseTick`, `SteamAPI_RunCallbacks`, `0x528930`, and `0x492860` (updating `EDI`); shuts down via request `6` and `SteamAPI_Shutdown`. `worker_queue.S` indexes a 3-entry 24-byte array (checking `0x168` on index `0` and gate `0xBFCBBB`), walks 40-byte entries (SSO threshold `16`) calling `0x499120`, and clears strings on completion.

---

## Graphics Settings File and Save Device

`load_graphics.S` (`0x4A2460`) reads the 36-byte `graphics.dat` (`0x9FC2E8`) unless both Shift and Control (`0x10`/`0x11` via `GetAsyncKeyState`) are held. Both dimensions must be `<= 30,000` (unsigned; `0` is not rejected here). Failed reads or invalid dimensions close via slot `0xC` and delete the file via slot `0x14`.

| `graphics.dat` Offset | Observed Use (`load_graphics.S` / `save_graphics.S`) |
| :--- | :--- |
| `0x00`, `0x04` | Width and height passed to `0x4A22E0` (saved from `+0x1B8`/`+0x1BC`) |
| `0x08` | Bits `0, 1, 2` -> `+0x4BF` (`+0x1D8 == 0`), `+0x4BA`, `+0xA5D` |
| `0x0C` | Stored at object `+0x9A4` |
| `0x10` | Stored at global object `+0x260` |
| `0x14` | Float passed in `XMM1` to `resize_resources.S` (`0x528F80`, `0x8F8F50`, slot `0x5C`) from resource `+0x40` |
| `0x18..0x23` | 12 bytes expanded/packed across fields `+0xA2C..+0xA58` |

`wsSaveDevice` / `elSaveDevicePC` (`0x535710`, primary vtable `0x9FFE2C`) implements close (`0xC`, `0x535C20`, returns true even on `fclose` error), delete (`0x14`, `0x535CC0`, `DeleteFileW`), read (`0x535D80`, `fread` checks `ferror == 0` so short EOF reads return true), write (`0x535DE0`, requires full `fwrite` count), open (`0x535B10`, mode `1` = `rb`, `2/3` = `r+b`, returns `AL`), exists (`0x535810`, tests by opening `rb`), create (`0x5358F0`, creates parent dirs from index `2` via `CreateDirectoryW` and writes 4,096-byte zero chunks), and size (`0x535C50`, `ftell`/seek end).

---

## Application Frame, Targets, and Device Lifetime

- **Frame handoff (`0x4A0AF0`):** Exits if `+0xBA0` is set; otherwise waits on event `+0x458[+0x488]`. Handles pending `+0xBA4` requests first without advancing `+0x488`. Reads work buffer `+0x468` (buffer `+0x91` skips rendering; `+0x92` triggers `0x4A22E0`). Calls device slot `+0x0C`: `0x88760868` (`D3DERR_DEVICELOST`) or foreground mismatch releases resources when `+0xA74 == 0` and sleeps `50` ms; `0x88760869` (`D3DERR_DEVICENOTRESET`) releases, calls device `+0x40` (`Reset`), and invokes `0x4A6560` without checking `AL`! Frame pacing uses `QueryPerformanceCounter`, `ceil`/`fmod`, and `Sleep(1)`, then flips `+0x488` modulo `2` and signals completion.
- **Release (`0x4A6330`) & restoration (`0x4A6560`):** Both skip if `+0x7C != 0` and guard with critical section `+0xA84` and SEH `0x902B88`. Release calls `0x4ADD20`, registered `+0xA78..+0xA7C` slot `+4`, global `+4`, `0x4A4D20`, releases COM targets (`+0x420/+0x428` interleaved), and sets `+0xA74`. Restoration runs global `+8`, registered `+8`, `0x4A4C50`, targets `0x4A5240`, `0x4A5530`, `0x4A56C0`, `0x4A5850`, scratch `0x5429A0` (`+0x214`, bit `0` of `+0x9E`, `0x1000000`/`0x60000`), clears `+0xA74`, and calls `0x4A5E80`.
- **Query (`0x4A4C50`/`0x4A4D20`) & render targets:** Query creation calls device `+0x1D8` for types `10, 10, 12` across two 3-pointer groups at `+0x470` (using inline loop on first failure, `0x4A4D20` on second/third). Colour targets (`0x4A5240`) create two `+0x23C x +0x240` textures (`+0x1F8`) at `+0x420/+0x424`, surfaces `+0x428/+0x42C`, and depth `+0x430` (`+0x1E0`) without freeing prior allocations on later failure. Optional targets skip if enable byte is zero: Effect (`+0x4BC`, `+0x434/+0x438`, format `+0x1FC`), Aux A (`+0xA5E`, `+0x43C/+0x440`, `0x15`), Aux B (`+0xA5F`, `+0x444/+0x448`, `0x15`).
- **State defaults (`0x4A5E80`):** 16-iteration loop initializes 8 DWORD arrays at `+0x824, +0x864, +0x8A4, +0x8E4, +0x924, +0x964, +0x9AC, +0x9EC` to `1, 1, 0, 1, 1, 1, 0, 0`, clears `+0xA68/+0xA6C/+0xA70`, and sets `+0xA64 = 0xFFFFFFFF`.
- **Scratch (`0x5429A0`), device create (`0x4A3630`), & teardown (`0x4A5C40`):** Scratch uses usage `0x248`/`0x228` via slots `+0x68`/`+0x6C` (4x count, format `0x66`). Device creation uses primary slot `+0x40` (or alternate `+0x50` storing into `+0x7C/+0x78`), falls back recursively to `1280x720` with `+0x4BF` cleared, loads three embedded D3DX images (`0xBAAF88` 21B, `0xBAAFA0` 6,208B, `0xBAACC8` 704B), and runs `0x4A3A40` (33 vertex declarations at `+0x298..+0x318`, strides `+0x31C`, slot `+0x158`). Teardown releases queries, 3 images, 33 declarations, scratch buffers, targets, devices, and factories.
- **Presentation parameters (`0x4A33F0`):** Walks 24-byte mode records at `+0x27C..+0x280`; sets `+0x23C/+0x240`, `+0x244/+0x248`, `+0x1B8/+0x1BC`, windowed `+0x1D8 = !(+0x4BF)`, and `+0x1E8 = 0`. Graphics startup (`0x4A0480`) creates two event pairs (auto-reset unsignalled work, manual-reset signalled completion); shutdown (`0x4A08E0`) sets `+0x50`, tears down singletons/device/window, closes events, and clears `+0xBA0`.

---

## Capabilities, Display Modes, and Command-Line Options

- **Capabilities (`0x4A2BE0`) & minimums (`0x4A59E0`):** Uses `Direct3DCreate9(0x20)`, adapter `0`, `D3DDEVTYPE_HAL` (`1`). Requires pixel shader `>= 0xFFFF0300`, no power-of-two/square-only texture restrictions, dimensions `>= 4096x4096`, and `>= 3` simultaneous render targets; vertex shader `< 0xFFFE0300` flags software vertex processing (behavior flags `0x20`, `0x40`, or `0x50`).
- **Display modes (`0x4A29D0`):** Tests `15` multisample levels x 4 checks (2 formats, windowed/fullscreen, `ROL` bitmask at `+0x288`), enumerating format `0x16` into 24-byte records.
- **Command-line options (`0x4A27D0`):** Substring checks (not tokenized): `-fullscreen` sets `+0x4BF`, `-windowpos` parses `atoi` coordinates into `+0x20C/+0x210`, and `-window` clears `+0x4BF` (also matching `-windowpos`).

---

## See also

- [Home](Home)
- [Research Index](Research)
- [Decomp Overview](Developer-Decomp)
- [Decomp Recovery Tiers](Research-Decomp-Recovery-Tiers)
- [Client, Menus, UI, and Scroll](Research-Client-Menus-UI-and-Scroll)
- [Track Strips and Rendering](Research-Track-Strips-and-Rendering)
