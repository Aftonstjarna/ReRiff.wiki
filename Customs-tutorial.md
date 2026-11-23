# Riff Racer Customs tutorial

[Riff Racer Customs](https://github.com/Aftonstjarna/RiffRacer-Customs) is a
separate Windows/Linux authoring tool for paint and livery edits, HUD and
booster placement, and importing complete 3D cars. It does not replace ReRiff:
ReRiff loads the mod folders that Customs exports.

This tutorial uses Customs **0.3.4**. The app's editor guide has the detailed
reference; this page is the task-oriented path from install to a tested mod.

## 1. Install Customs

Download the current stable release from
[Customs releases](https://github.com/Aftonstjarna/RiffRacer-Customs/releases).

- **Windows:** extract the whole ZIP and run `RiffRacer-Customs.exe`. Keep the
  DLLs, `lib` and `share` folders beside it.
- **Linux:** download the `anylinux-x86_64.AppImage`, make it executable, and
  open it. FUSE is optional; the AppImage can extract and run when unavailable.
  It needs an x86-64 desktop (X11 or Wayland).

**Updates…** opens the updater. **Stable** is the default channel and follows
non-prerelease builds. **Beta** is opt-in and follows prereleases only. Export
pending edits before installing an update: the app closes to replace itself.

## 2. Open the game

Click **Open game folder** and choose the folder containing the game's
`vfs.zip`. On later starts the remembered folder is opened automatically.

Use **Stock cars / new mod** to return to the stock source. **Import mod
folder** and **Import mod ZIP** open an existing package for editing; export a
copy when finished.

## 3. Paint and livery

1. Select a car and paint in the toolbar.
2. **Paint** tab: edit the six body, highlight and wheel colors, the pack name,
   price and default pack. Changes apply to the selected paint only.
3. **Livery** tab: **Import PNG** adds or replaces the decal for that paint.
   **Add livery template** creates a blank layout, **Save UV template** exports
   the car's UV map, and **Remove livery** returns the paint to a plain color.
4. Use the preview selector to check **Painted + Livery**, **Car preview**,
   **Texture preview**, **Original artwork** and **UV template**.
5. **Export paint/livery mod** writes a standalone package. Leave **Include
   paint configuration** checked when colors, names or prices changed; uncheck
   it for a texture-only livery.

A paint/livery export contains `assets/` plus `livery-maker.json`, and no
`origin.txt` or runtime cache. It is not a complete car mod.

## 4. HUD and boosters

The **HUD** tab controls the car's in-world HUD anchors and artwork.

- **Multiplier brackets** picks four brackets or the two-bracket Pulse style.
- **Boost meter shape** lists distinct stock meter artwork.
- **Keep imported / original** restores only that artwork.
- **Show car HUD** draws a static preview in the car view. The preview is
  depth-tested to expose clipping; it does not simulate track tint or animation.
- Imported custom cars use their donor's HUD atlas until you choose a style, so
  the preview and both style lists stay available.

Placement uses the markers in the preview. Choose **Multiplier**, **Boost
meter** or a **Boost outlet** in the node list, then:

- Drag with the left mouse button, or **G** to move, **R** to rotate, **S** to
  scale. **X**, **Y**, **Z** constrain an axis; **Shift** is fine adjustment.
- **Space** snaps the selected element to the nearest exposed body surface.
  **Ctrl+Space** also follows the local curvature.
- **Ctrl+Z** undoes the last change; **Ctrl+Shift+Z** resets the element;
  `~` cancels an active adjustment or resets the view.
- Middle-drag pans, the wheel zooms, and right-drag orbits around the point
  under the pointer.

**Link booster / NOS movement** moves all outlets, or the selected outlet plus
a partner, together. Numeric edits, dragging and **G** preserve spacing.
Snapping also moves the linked outlets by the same offset. Rotation and scale
still affect only the selected outlet. Ctrl+Z restores the whole group.

Chrome wheel-arch trim in a source model stays part of the body; it does not
spin with the wheels. Imported wheels keep the donor's wheel pivots. Verify
wheel alignment, HUD clipping and animation in game.

## 5. Import a complete car

Use **Import 3D model** and choose an embedded GLB:

- glTF 2.0 binary, no skins or animations.
- Embedded buffer and embedded PNG textures.
- No required extensions, external URIs or downloads.
- Maximum 256 MiB.

The Simple view asks for the car name, donor, export mode and detail level.
**Add as a new car** leaves the stock car unchanged and generates the authored
ID; **Replace donor car** keeps the donor's ID.

**Advanced options** expose source scale, orientation, Z-up correction, donor
re-ranking, the authored ID, fitting, collision, effect shells, the neutral
paint mask, shadow/garage box and every part role. The initial scale is fitted
to a typical car length; **Suggest donor by width** compares collision widths.

Part roles are suggested from source materials before names:

- Wheel and tire materials become rolling wheels.
- Chrome and metal wheel-arch trim stays on the body.
- Glass and window names keep priority.

If wheels are assigned, they must cover all four corners. **Fit to donor** uses
the wheelbase and track, or body length when no wheels are assigned. Review
roles in Advanced when a model is unusual.

Preview the conversion, then choose **Import and edit**. The car opens as an
**unsaved working copy**; there is no save dialog at import. Edit paint, HUD and
attachments first, then use **Export mod** and choose the final folder.

`model-import.json` records source, donor and output hashes, options and
limitations. Include the model author's attribution and license when you share
the mod; the importer does not grant usage rights.

## 6. Save and rebuild with templates

Car templates are the safe way to reproduce a custom car at another quality.

- **Save car template…** (Paint tab) stores the import recipe and appearance
  changes: paint, livery, unlocks, names, HUD artwork/placement, boosters and
  attachments. It stores the source GLB hash and title, never the GLB path or
  the file.
- **Apply appearance template…** reapplies those changes to the same authored
  car without the source model.
- **Rebuild car from template** asks for the source GLB, verifies its SHA-256,
  lets you choose a new detail level, and reapplies the saved appearance.

Templates are same-car-ID only. Rebuilding an older template also corrects the
wheel-arch trim roles from pre-0.3.4 exports. A rebuilt car still needs to be
installed to replace the old package.

## 7. Merge livery mods

Two livery-only mods for the same car normally conflict: each contains a full
paint configuration, so the later folder replaces the earlier one.

Use **Merge livery mods** in the main window:

1. Select each livery-only mod folder.
2. Choose a new output folder.
3. Install only the merged package; disable or remove the originals.

The merge keeps each mod's selected paint pack and decal, rebuilds one paint
configuration/Lua from the stock tables, combines names, and refuses two mods
that target the same paint or a changed resource.

## 8. Install the export in ReRiff

A complete car mod has this shape:

```text
Riff Racer/
  Game.exe
  vfs.dat
  vfs.zip
  mods/
    my-custom-car/
      assets/
        graphics/...
        scripts/config/...
        strings/...
      origin.txt
      model-import.json
```

Paint/livery-only exports use `assets/` plus `livery-maker.json` and no
`origin.txt`.

**Loose `assets/` loading is a development-loader feature.** Use a ReRiff build
with the loose-asset loader (the current development/beta line), or pack the
loose tree into a named VFS pair for stable ReRiff 1.4.0. From a ReRiff
checkout, run:

```sh
python scripts/package-loose-mod.py /path/to/assets my-mod.zip --name my-mod
```

See [How the mod loader works](Mod-loader) and [Mods and asset overrides](Mods)
for the archive layout, load order and slot limits.

Installation rules:

- Copy the exported folder into the game's `mods` directory. Do not unpack it
  into the game root or replace the stock `vfs.dat`/`vfs.zip`.
- Use either `assets/` or `vfs.dat`/`vfs.zip` in one mod folder, never both.
- Fully restart the game after adding, changing or removing a mod.
- Disable an old copy by moving its folder into `mods/.disabled/`; do not keep
  two packages claiming the same donor or authored car.
- Stable ReRiff 1.4.0 does not merge loose mods. The development loader merges
  later folders when named mods exceed the 31 native slots.

`origin.txt` controls the car slot. Complete-car imports default to **Add as a
new car** (`overwrite=0`), which allocates a custom slot from the donor.
Stock-car editor exports default to replacing the donor (`overwrite=1`). Keep
the package ID stable across updates. See [How the mod loader works](Mod-loader)
for fallback donors and car-slot details.

## 9. Troubleshooting

- **The mod does not appear:** confirm ReRiff is installed, the folder is an
  immediate child of `mods/`, and the game was fully restarted. Stable 1.4.0
  needs a VFS pair, not loose `assets/`.
- **HUD style lists are greyed out and the preview is empty:** update Customs to
  0.3.4 or newer and reopen the working copy. Imported custom cars need the
  donor HUD fallback.
- **Plain paints show cyan/black patches:** the package predates the 0.3.4 paint
  mask fix. Rebuild or re-export the car.
- **A plain paint keeps the previous decal:** re-export with 0.3.4 or newer;
  older packages can write an invalid negative livery value.
- **Chrome pieces spin with the wheels:** re-export or rebuild with 0.3.4 or
  newer so wheel-arch trim stays on the body.
- **The game still shows an old car after rebuilding:** replace the installed
  package with the new export, disable the old folder, and restart.
- **A custom car disappeared after disabling its mod:** use the declared
  `[fallbacks]` donor in `origin.txt` or re-enable the package. See the mod
  loader guide.

Always test the final package in game. The editor validates file structure,
textures, configuration and reimport, but does not simulate driving, collision
handling, decal shaders, HUD clipping or animation.

## See also

- [How the mod loader works](Mod-loader)
- [Mods and asset overrides](Mods)
- [Customs editor guide](https://github.com/Aftonstjarna/RiffRacer-Customs/blob/rr-customs/main/LiveryMaker/README.md)
- [Customs release notes](https://github.com/Aftonstjarna/RiffRacer-Customs/releases)
