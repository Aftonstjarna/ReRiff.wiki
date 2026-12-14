> [Home](Home) · [Client, Menus, Input, and Unicode](Research#client-menus-input-and-unicode) · Controller Input and Manual Speed

# Controller Input and Manual Speed

Binary inspection and Wine execution traces establish how `Game.exe` reads XInput triggers for manual-speed gameplay, and explain why the original keyboard remapping UI in `gaControlsOptions` cannot be reused directly for controller bindings.

| At a Glance | Details |
| :--- | :--- |
| **Category** | [Client, Menus, Input, and Unicode](Research#client-menus-input-and-unicode) |
| **Verified Against** | Supported `Game.exe` (Steam depot 351991, build 1687655, manifest 8951408038967536554, 8,635,392 bytes, SHA-256 `2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`) |
| **Key Addresses / Symbols** | `gaInputManager.tick` (`0x294770`), `tickX360` (`0x29464C`), `tickPC` (`0x294008`), `gaPlayerLocal.tickInput` (`0x212844`), native trigger getter (`0x4F8180`), controller update (`0x4F8260`), `gaControlsOptions` (`0x2E8AE8`–`0x2EAF04`) |
| **Status** | Research evidence; ReRiff controller remapping and virtual keyboard ship via the XInput proxy rather than native `gaControlsOptions` routes |

**Contents:** [Native XInput and Manual-Speed Trigger Path](#native-xinput-and-manual-speed-trigger-path) · [Isolated Native Probe Execution](#isolated-native-probe-execution) · [Original Graphical Keyboard Remapper](#original-graphical-keyboard-remapper) · [Controller Extension Design Constraints](#controller-extension-design-constraints) · [See also](#see-also)

---

## Native XInput and Manual-Speed Trigger Path

In `Game.exe`, controller polling and manual-speed integration span native XInput decoding and managed input/player methods:

- **Native trigger getter (`0x4F8180`):** Reads a trigger float at `this + 0x38 + index * 4`, returns it in x87 `ST0`, and cleans 4 stack bytes (`ret 4`). Exact 14-byte sequence: `55 8b ec 8b 45 08 d9 44 81 38 5d c2 04 00`; vtable entry at `0x9FDB98` holds `80 81 4f 00`.
- **Native controller update (`0x4F8260`–`0x4F8635`, 982 bytes, SHA-256 `561ad476c3f9d01ce146f144a93984e931bb5ecf47bfe02f95ad5b33ada33f8b`):** Receives elapsed time in `XMM1` and object pointer in `ECX`, fetches `XInputGetState` via IAT `0x92D620`, decodes both trigger bytes into offsets `0x38` (LT) and `0x3C` (RT), and mirrors them to its combined-device backing object.
- **Managed input dispatch:** `gaInputManager.tick` calls `tickX360` first, then `tickPC`. `tickX360` uses literal button/axis assignments rather than a configurable binding table: it queries trigger index `1` (RT) through X360 virtual slot `+32`, applies `elMath.deadZone(0.1, 1.0)`, and writes acceleration to `gaInputData + 0`; it reads index `0` (LT) the same way into braking at `gaInputData + 4`. Steering reads the stick separately. `tickPC` overrides acceleration/braking only when the configured keyboard keys are held.
- **Manual-speed vehicle integration:** `gaPlayerLocal.tickInput` copies the 28-byte input record to player offset `560`. When manual speed is active (manager byte `+132` is zero), acceleration and braking compute a target-speed adjustment relative to the pace marker, then feed the original physical throttle/brake calculation (meaning triggers adjust target pace speed rather than bypassing vehicle physics). An apparent sync difference alone does not establish a faster throttle path or higher input cap for stick vs. RT.

### Verified Managed Input and Player Methods

SHA-256 hashes cover complete original fat method headers plus IL code bytes (excluding exception-handler sections):

| Method | Token | RVA | IL Bytes | Complete-Body SHA-256 |
| :--- | :--- | :--- | ---: | :--- |
| `gaPlayerLocal.tickInput` | `0x060005B8` | `0x212844` | 841 | `25349dfe0f532bb2b3574ab24b15ddca97a4eb716828b0d8b19a3904c9fd4804` |
| `gaInputManager.tickPC` | `0x06000C5F` | `0x294008` | 982 | `36a6c8f276531aaa8533c36b52c832d1ed2e6a093f0dc4f6f6c8552ea4e55ad1` |
| `gaInputManager.tickX360` | `0x06000C5E` | `0x29464C` | 292 | `ca0c137204f778bf10387ff10d214e1f975b36e9855c103e3b5eeb7c94068923` |
| `gaInputManager.tick` | `0x06000C5D` | `0x294770` | 563 | `418a54ed84e55d498f75e5d12fa60e6f9e15701196987af218a3a2e4c44773ff` |

---

## Isolated Native Probe Execution

Local probe `build/controller-research/probe.c` (SHA-256 `1b1665f5d0b3558ef9e29e091a34c28fe1eb9ea77cba8ef5da89ef724ca64115`, compiled for x86 Windows with Zig 0.14.1 and run under isolated Proton/Wine) maps original `Game.exe` without starting the CLR, applies PE relocations, substitutes `XInputGetState`, supplies a combined backing device with vibration off, and runs `0x4F8260` + `0x4F8180`:

| Synthetic Input | Original LT Value | Original RT Value |
| :--- | ---: | ---: |
| Neutral | `0` | `0` |
| RT byte `128` | `0` | `0.503467` |
| RT byte `255` | `0` | `1` |
| LT byte `255` | `1` | `0` |
| Left stick Y `32767`, triggers released | `0` | `0` |

This confirms native XInput trigger decoding under Wine; live in-race verification (controller selection, manual-speed flag, focus, and Steam Input configuration) remains separate from this native-only harness.

---

## Original Graphical Keyboard Remapper

The Controls screen (`gaControlsOptions`) implements keyboard-only binding capture and Windows virtual-key persistence:

| Method | Token | RVA | Bytes | Complete-Body SHA-256 | Behavior |
| :--- | :--- | :--- | ---: | :--- | :--- |
| `gaControlsOptions.updateKey` | `0x06001162` | `0x2E8AE8` | 278 | `f13963e8a4df8f805793aa653c4419ecf48c2d74c02fda73804ea807e31797d2` | Updates text via `MapVirtualKeyW`/`GetKeyNameTextW`, saves VK codes to registry, updates input manager |
| `gaControlsOptions.remapKey` | `0x06001163` | `0x2E8C00` | 75 | `f1216237f99af80f84924770c623b651926844f3b8f7ee400145ce200e5be83d` | Checks the 7 bindings and swaps conflicting prior key |
| `gaControlsOptions.updateSelection` | `0x06001160` | `0x2E94DC` | 853 | `108dfb7fa9b38a96d88872b426372b40d02a4c5aec620793898b580ace928135` | Focus/active colours and capture UI state |
| `gaControlsOptions.initScreens` | `0x06001159` | `0x2E9868` | 4,958 | `57b2e68749820af59f67a74568dc6fbd4ee4682924301664b283f99388494d98` | Native text, sprites, selectable rows, navigation IDs |
| `gaControlsOptions.handleScreenInput` | `0x0600115C` | `0x2EAE5C` | — | — | Dispatches IDs `1`–`17` to `updateSelection` |
| `gaControlsOptions.updateFocus` | `0x0600115D` | `0x2EAEE0` | — | — | Updates row visuals and calls base focus handling |
| `gaControlsOptions.tick` | `0x0600115F` | `0x2EAF04` | 135 | `6d216078fe2b8b074b220d93b689c276d55688df99605c2381536b1433579f90` | Polls PC keyboard input during capture |

- **Layout and limits:** Two toggles use IDs `1`–`10`; seven keyboard bindings use IDs `11`–`17`, stored in 20-byte records starting at menu offset `+344` with key codes at `+484`. Active capture state sits at menu offset `+248` (`-1` when inactive).
- **Why it cannot directly host controller bindings:** When capturing, `tick` bypasses the base menu tick, retrieves player 0's PC interface via virtual slot `+84`, and polls interface slot `+68` (PC keys only). Calling `updateKey` for controller IDs would mislabel inputs with `MapVirtualKeyW`/`GetKeyNameTextW` and overwrite keyboard registry entries. An asset entry for `graphics/misc/controllerbuttons/batchTextures.brres` exists in the catalogue, though its usable Windows UI sprite IDs and glyph coverage remain unverified.

---

## Controller Extension Design Constraints

ReRiff currently implements controller remapping and the virtual keyboard through the XInput proxy rather than patching `gaControlsOptions`. Any future native Controls-screen integration must observe five boundaries:

1. Use typed controller bindings (button, trigger, or signed stick axis) preserving analog magnitudes instead of flattening triggers to digital keys.
2. Require control release/neutral before controller capture so the confirm button is not immediately rebound, and retain a cancel/reset route.
3. Persist controller bindings separately from Windows VK codes, keeping original defaults and checking Escape/conflict-swap behavior.
4. Apply remapping at a gameplay-only adapter feeding `gaInputData`/vehicle input rather than globally altering low-level controller getters (which drive menu navigation and confirmation overlays).
5. Display live analog magnitude and dead-zone feedback so partial trigger travel and translation-layer behavior remain diagnosable.

---

## See also

- [Home](Home)
- [Research Index](Research)
- [Client, Menus, UI, and Scroll](Research-Client-Menus-UI-and-Scroll)
- [File Picker and Kana Search](Research-File-Picker-and-Kana-Search)
- [ReRiff Additions](ReRiff-additions)
