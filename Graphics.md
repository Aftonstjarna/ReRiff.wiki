> [Home](Home) · ReRiff additions

# Graphics settings

![Launcher Graphics tab with resolution, fullscreen mode, antialiasing, UI scale and Recent Tracks limit](https://raw.githubusercontent.com/Aftonstjarna/ReRiff/reriff/experimental-client/docs/images/Launcher-graphics.png)

Choose **Off (Windowed)**, **Borderless** or **Exclusive** fullscreen. Borderless
can render above the monitor resolution and scale down to fit the display.
**Alt+Enter** switches between windowed and the selected fullscreen mode.

**Antialiasing** smooths edges and starts Off. **UI Scale** is independent of
render resolution: **0 (Auto)** uses the game's automatic size, **25** is Small,
**50** the 1080p reference, **75** Large and **100** Very Large. Scroll to reach
settings that do not fit on screen.

Choose **Apply** to save changes. Display changes show a Keep/Revert confirmation
and revert after **10 seconds** unless accepted. Backing out with unsaved edits
prompts to apply or discard them.

## Recent Tracks limit

The launcher's **Recent Tracks limit** controls the recent-song list across its
sort tabs: **All tracks** (default), **20** (original), **50** or **100**. It
changes the displayed list, not saved song history; bundled tracks are
unaffected. The in-game **Graphics** menu also has a **Recent Tracks** row after
UI scale. Use its native arrows and **Apply**, then restart the game.

Hover over a launcher control for its explanation. Settings share the existing
`client.ini` `[graphics]` keys: `render_width`, `render_height`, `fullscreen`,
`antialiasing`, `ui_scale` and `recent_tracks_limit`. A limit of `0` means All
tracks; supported finite limits are 20, 50 and 100, and unsupported values fall
back to All tracks.

`fullscreen=0` selects Windowed, `fullscreen=1` Borderless and `fullscreen=2`
Exclusive fullscreen. Existing `borderless` and `exclusive_fullscreen` values
remain readable for compatibility; saving removes those old keys. With no
fullscreen override, the native game setting applies. **Current game
resolution** and **Current game mode** keep the native startup setting.

## Beta camera, photo mode and retention

The beta channel (**1.5.0-beta** and later) adds:

- **Free-look chase camera** — press **R3** to look around with the right stick
  or mouse (right button held); configurable FOV offset, distance and look
  inversion in the Controls tab.
- **Photo mode** — press **L3+R3** or **F9** to pause the race and music without
  opening the pause menu, hide the full HUD and detach a free camera.
- **Full HUD / DOF / Bloom** — **Select/View** hides the complete HUD,
  **L3+A** / **F10** toggles depth of field and **L3+X** / **F11** toggles
  bloom; launcher defaults are on the Graphics tab. These quick toggles only
  work while the race is unpaused — not while photo mode is active.
- **Visual retention 0–10** — keeps more road, wall, prop, ramp and building
  scenery loaded across long tracks; restart required and experimental.

![Photo mode with the HUD hidden and a free camera](https://raw.githubusercontent.com/Aftonstjarna/ReRiff/reriff/experimental-client/docs/images/reriff-photo-mode.png)

![Visual retention keeps more road, wall and scenery loaded](https://raw.githubusercontent.com/Aftonstjarna/ReRiff/reriff/experimental-client/docs/images/reriff-retention.png)
