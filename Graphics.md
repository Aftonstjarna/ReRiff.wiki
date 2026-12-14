> [Home](Home) · [ReRiff Features](Home#reriff-features) · Graphics

# Graphics settings

ReRiff manages display resolution, fullscreen modes, antialiasing, UI scale, and the Recent Tracks limit through the launcher and in-game Graphics menu. The beta channel (`1.5.0-beta` and later) adds a free-look chase camera, photo mode, quick HUD/DOF/Bloom toggles, and experimental visual retention.

| At a Glance | Details |
| --- | --- |
| **Category** | Graphics & Camera |
| **Applies To** | Stable `1.4.9`; camera, photo mode, HUD toggles, and retention in Beta `1.5.0-beta`+ (`1.5.0-beta.12`) |
| **Key Config / Tabs / Files** | `client.ini` `[graphics]`, Launcher **Graphics** tab, in-game **Graphics** menu |
| **Status** | Display & Recent Tracks in `1.4.9`; camera/photo/retention in `1.5.0-beta`+ |

**Contents:** [Display and scaling](#display-and-scaling) · [Recent Tracks limit](#recent-tracks-limit) · [Configuration keys](#configuration-keys) · [Beta camera, photo mode and retention](#beta-camera-photo-mode-and-retention) · [Notes and quirks](#notes-and-quirks) · [See also](#see-also)

---

## Display and scaling

![Launcher Graphics tab with resolution, fullscreen mode, antialiasing, UI scale and Recent Tracks limit](https://raw.githubusercontent.com/Aftonstjarna/ReRiff/reriff/experimental-client/docs/images/Launcher-graphics.png)

Choose **Off (Windowed)**, **Borderless**, or **Exclusive** fullscreen. Borderless mode can render above the monitor resolution and scale down to fit the display. **Alt+Enter** switches between windowed mode and the selected fullscreen mode.

**Antialiasing** smooths edges and starts Off. **UI Scale** is independent of render resolution; scroll the menu to reach settings that do not fit on screen.

| UI Scale Value | Preset |
| --- | --- |
| `0` | Auto (uses the game's automatic size) |
| `25` | Small |
| `50` | 1080p reference |
| `75` | Large |
| `100` | Very Large |

Choose **Apply** to save changes. Display changes show a Keep/Revert confirmation dialog and revert after **10 seconds** unless accepted. Backing out with unsaved edits prompts to apply or discard them.

---

## Recent Tracks limit

The launcher's **Recent Tracks limit** controls the recent-song list across its sort tabs: **All tracks** (default), **20** (original), **50**, or **100**. It changes only the displayed list, leaving saved song history and bundled tracks unchanged.

The in-game **Graphics** menu also includes a **Recent Tracks** row after UI scale. Use its native arrows and **Apply**, then restart the game.

---

## Configuration keys

Hover over any launcher control for its explanation. Settings share the `[graphics]` section in `client.ini`:

| Key | Accepted Values | Notes |
| --- | --- | --- |
| `antialiasing` | Off / supported native levels | Starts Off |
| `borderless` / `exclusive_fullscreen` | Legacy boolean keys | Readable for compatibility; saving removes these old keys |
| `fullscreen` | `0` (Windowed), `1` (Borderless), `2` (Exclusive) | With no fullscreen override, the native game setting applies |
| `recent_tracks_limit` | `0` (All tracks), `20`, `50`, `100` | Unsupported values fall back to All tracks |
| `render_height` | Pixel height | Paired with `render_width`; **Current game resolution** keeps the native startup setting |
| `render_width` | Pixel width | Paired with `render_height`; **Current game resolution** keeps the native startup setting |
| `ui_scale` | `0`, `25`, `50`, `75`, `100` | Independent of render resolution |

---

## Beta camera, photo mode and retention

The beta channel (`1.5.0-beta` and later) adds camera, HUD, post-processing, and scenery retention controls.

| Feature / Hotkey | Channel | Behavior |
| --- | --- | --- |
| **Free-look chase camera** (`R3`) | Beta `1.5.0-beta`+ | Look around with the right stick or mouse (right button held); FOV offset, distance, and look inversion are configurable in the **Controls** tab |
| **Full HUD toggle** (`Select/View`) | Beta `1.5.0-beta`+ | Hides or restores the complete HUD; launcher default is on the **Graphics** tab; active only while the race is unpaused and not in photo mode |
| **Depth of field toggle** (`L3+A` / `F10`) | Beta `1.5.0-beta`+ | Toggles DOF; launcher default is on the **Graphics** tab; active only while unpaused and not in photo mode |
| **Bloom toggle** (`L3+X` / `F11`) | Beta `1.5.0-beta`+ | Toggles bloom; launcher default is on the **Graphics** tab; active only while unpaused and not in photo mode |
| **Photo mode** (`L3+R3` / `F9`) | Beta `1.5.0-beta`+ | Pauses the race and music without opening the pause menu, hides the full HUD, and detaches a free camera |
| **Visual retention** (`0–10`) | Beta `1.5.0-beta`+ | Keeps more road, wall, prop, ramp, and building scenery loaded across long tracks; experimental and requires a restart |

![Photo mode with the HUD hidden and a free camera](https://raw.githubusercontent.com/Aftonstjarna/ReRiff/reriff/experimental-client/docs/images/reriff-photo-mode.png)

![Visual retention keeps more road, wall and scenery loaded](https://raw.githubusercontent.com/Aftonstjarna/ReRiff/reriff/experimental-client/docs/images/reriff-retention.png)

---

## Notes and quirks

- **Current game resolution** and **Current game mode** preserve the native startup setting without writing an override.
- Quick toggles for Full HUD, DOF, and Bloom only respond while racing unpaused and do not fire while photo mode is active.
- Visual retention (`0–10`) is experimental and requires a full game restart to take effect.

---

## See also

- [Launcher and in-game settings](Launcher-and-in-game-settings)
- [ReRiff additions](ReRiff-additions)
- [Track strips and rendering research](Research-Track-Strips-and-Rendering)
- [Controller input and manual speed research](Research-Controller-Input-and-Manual-Speed)
