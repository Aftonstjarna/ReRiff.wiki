> [Home](Home) · Modding

# Riff Racer Customs tutorial

[Riff Racer Customs](https://github.com/Aftonstjarna/RiffRacer-Customs) is a
separate Windows/Linux authoring tool for paint and livery edits, HUD and
booster placement, and importing complete 3D cars. It does not replace ReRiff:
ReRiff loads the mod folders that Customs exports.

![Riff Racer Customs editor: Pulse car in the Arctic paint with a livery preview](images/customs-current.png)

This page is the task path from install to an installed mod. The
[Customs editor guide](https://github.com/Aftonstjarna/RiffRacer-Customs/blob/rr-customs/main/LiveryMaker/README.md)
has the detailed controls and reference. The examples use Customs **0.3.7**.

## Install

Download the current stable release from
[Customs releases](https://github.com/Aftonstjarna/RiffRacer-Customs/releases).

- **Windows:** extract the whole ZIP and run `RiffRacer-Customs.exe`. Keep the
  DLLs, `lib` and `share` folders beside it.
- **Linux:** make the `anylinux-x86_64.AppImage` executable and open it. It
  supports glibc and musl desktops and can extract and run when FUSE is not
  available.

**Updates…** follows **Stable** by default; **Beta** is opt-in. Export pending
edits before installing an update.

## Open the game

Click **Open game folder** and choose the folder containing `vfs.zip`. Later
starts reuse the remembered folder.

**Stock cars / new mod** returns to the stock source. **Import mod folder** and
**Import mod ZIP** open an existing package for editing.

## Paint, livery and HUD

Select a car and paint in the toolbar.

- **Paint** edits the body, highlight and wheel colors, pack name, price and
  default pack. Changes apply to the selected paint only.
- **Livery** imports a PNG decal, creates a blank livery template, saves the UV
  template, makes a test livery, or removes the decoration.
- **Export paint/livery mod** writes a standalone package containing `assets/`
  and `livery-maker.json`, with no `origin.txt`. Include the paint
  configuration when colors, names or prices changed; uncheck it for a
  texture-only livery.

The preview selector offers painted + livery, car, texture, original artwork
and UV views.

The **HUD** tab chooses the multiplier and boost meter artwork, and places the
Multiplier, Boost meter and boost outlets on the car. Drag or use **G/R/S**,
constrain with **X/Y/Z**, and press **Space** to snap to the body.
**Ctrl+Space** follows the local curvature. **Ctrl+Z** undoes; **Ctrl+Shift+Z**
resets the element. Linked booster movement keeps the selected outlets together,
and snapping moves the linked group by the same offset. Imported custom cars use
their donor's HUD artwork until a style is chosen.

Check the [editor guide](https://github.com/Aftonstjarna/RiffRacer-Customs/blob/rr-customs/main/LiveryMaker/README.md)
for the full control list and the HUD preview limits.

## Import a complete car

**Import 3D model** accepts a static glTF 2.0 binary with an embedded buffer
and embedded PNG textures, no skins or animations, and no required extensions.
The file limit is 256 MiB.

Choose the car name, donor, export mode and detail level. **Add as a new car**
leaves the stock car unchanged; **Replace donor car** keeps the donor's ID.
Advanced options expose scale, orientation, fitting, collision and effect
rebuilds, the neutral paint mask, shadow, and every part role.

Roles are suggested from source materials before names: wheel and tire
materials roll, chrome and metal wheel-arch trim stays on the body, and glass
and window names keep priority. Wheels must cover all four corners when fitted.
Review unusual roles in Advanced.

**Import and edit** opens an unsaved working copy; importing does not prompt for
a folder. Edit paint, HUD and attachments, then use **Export mod** to save the
final folder. Include the source model's attribution and license when sharing
the mod.

## Templates and livery merging

**Save car template…** stores the import recipe and appearance changes without
the source path or GLB. **Apply appearance template…** reapplies paint, livery,
unlocks, names, HUD and attachment changes to the same authored car.
**Rebuild car from template** asks for the source GLB, verifies its SHA-256,
lets you choose a new detail level, and reapplies the saved appearance.
Templates are same-car-ID only.

Two livery-only mods for the same car normally conflict because each contains a
full paint configuration. **Merge livery mods** combines their selected paints,
decals and names into one package. Install only the merged package and disable
the originals.

## Install in ReRiff

A complete car export contains `assets/`, `origin.txt` and
`model-import.json`. A paint/livery export contains `assets/` and
`livery-maker.json`, with no `origin.txt`.

Loose `assets/` loading requires a ReRiff build with the development loader
(the current development/beta line). For stable ReRiff 1.4.0, pack the loose
tree into a named VFS pair from a ReRiff checkout:

```sh
python scripts/package-loose-mod.py /path/to/assets my-mod.zip --name my-mod
```

Copy the folder into the game's `mods` directory, use either `assets/` or a
`vfs.dat`/`vfs.zip` pair in one folder, and fully restart the game. Disable old
copies in `mods/.disabled/`; do not keep two packages claiming the same donor or
authored car.

Complete-car imports default to **Add as a new car** (`overwrite=0`). Stock-car
editor exports default to replacing the donor (`overwrite=1`). Keep the package
ID stable across updates. See [How the mod loader works](Mod-loader) and
[Mods and asset overrides](Mods) for load order, slot limits and fallback
donors.

## Troubleshooting

- **The mod does not appear:** confirm ReRiff is installed, the folder is an
  immediate child of `mods/`, and the game was fully restarted. Stable 1.4.0
  needs a VFS pair, not loose `assets/`.
- **HUD options are greyed out:** update Customs to 0.3.4 or newer and reopen
  the working copy so the donor HUD fallback applies.
- **Plain paints show UV-island patches, keep an old decal, or chrome spins with
  the wheels:** the package predates the 0.3.4 fixes. Rebuild or re-export it.
- **An old car stays visible after a rebuild:** replace the installed package,
  disable the old folder, and restart.
- **A custom car disappeared after disabling its mod:** declare a `[fallbacks]`
  donor in `origin.txt` or re-enable the package.

Always test the final package in game. The editor validates structure, textures,
configuration and reimport; it does not simulate driving, collision handling,
decal shaders or HUD animation.

## See also

- [How the mod loader works](Mod-loader)
- [Mods and asset overrides](Mods)
- [Customs editor guide](https://github.com/Aftonstjarna/RiffRacer-Customs/blob/rr-customs/main/LiveryMaker/README.md)
- [Customs release notes](https://github.com/Aftonstjarna/RiffRacer-Customs/releases)
- [Reproducible asset pipelines](Developer-Reproducible-assets) — the Astra-to-Customs history and the general body, clothing and hair template pattern
