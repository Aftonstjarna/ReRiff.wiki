> [Home](Home) · [Modding and Custom Cars](Home#modding-and-custom-cars) · Customs Tutorial

# Riff Racer Customs tutorial

[Riff Racer Customs](https://github.com/Aftonstjarna/RiffRacer-Customs) is a standalone Windows and Linux editor for paint and livery customization, HUD and booster attachment placement, and importing static 3D glTF 2.0 cars into ReRiff. Examples below reference Customs **0.3.7**; see the [Customs editor guide](https://github.com/Aftonstjarna/RiffRacer-Customs/blob/rr-customs/main/LiveryMaker/README.md) for the full control reference.

| At a Glance | Details |
| --- | --- |
| **Category** | Custom Cars & Liveries |
| **Applies To** | Riff Racer Customs `0.3.7` with ReRiff `1.4.9` / `1.5.0-beta.12` |
| **Key Config / Tabs / Files** | `assets/`, `origin.txt`, `model-import.json`, `livery-maker.json` |
| **Status** | Shipped (Customs `0.3.7`) |

**Contents:** [Install](#install) · [Open the game](#open-the-game) · [Paint, livery and HUD](#paint-livery-and-hud) · [Import a complete car](#import-a-complete-car) · [Templates and livery merging](#templates-and-livery-merging) · [Install in ReRiff](#install-in-reriff) · [Troubleshooting](#troubleshooting) · [Notes and quirks](#notes-and-quirks) · [See also](#see-also)

---

![Riff Racer Customs editor: Pulse car in the Arctic paint with a livery preview](images/customs-current.png)

## Install

Download the latest stable release from [Customs releases](https://github.com/Aftonstjarna/RiffRacer-Customs/releases):

- **Linux:** make `anylinux-x86_64.AppImage` executable and launch it (supports glibc and musl desktops and can extract and run without FUSE).
- **Windows:** extract the entire ZIP archive and run `RiffRacer-Customs.exe`, keeping the DLLs, `lib`, and `share` folders beside it.

**Updates…** tracks **Stable** by default, with **Beta** opt-in. Export any pending edits before updating.

---

## Open the game

Click **Open game folder** and select the directory containing `vfs.zip`; future launches remember that folder. Use **Stock cars / new mod** to return to stock sources, or **Import mod folder** / **Import mod ZIP** to edit an existing package.

---

## Paint, livery and HUD

Select a car and paint slot in the toolbar:

- **Paint** edits body, highlight, and wheel colors, pack name, price, and default pack for the selected paint only.
- **Livery** imports a PNG decal, generates a blank livery template, saves the UV template, builds a test livery, or clears decoration.
- **Export paint/livery mod** writes a standalone package with `assets/` and `livery-maker.json` (no `origin.txt`). Include paint configuration when colors, names, or prices changed; uncheck it for texture-only liveries.

The preview selector switches between painted + livery, car, texture, original artwork, and UV views.

The **HUD** tab selects multiplier and boost meter artwork and positions the Multiplier, Boost meter, and boost outlets on the car. Imported custom cars inherit their donor's HUD artwork until a style is selected.

| Hotkey / Input | Action in HUD Tab |
| --- | --- |
| **Ctrl+Space** | Snap element while following local body curvature |
| **Ctrl+Shift+Z** | Reset selected HUD/booster element |
| **Ctrl+Z** | Undo last edit |
| **G** / **R** / **S** | Grab (move), rotate, or scale (or drag directly) |
| **Space** | Snap element to the car body |
| **X** / **Y** / **Z** | Constrain transform to a single axis |

Linked booster movement keeps selected outlets together, moving the linked group by the same snap offset.

---

## Import a complete car

**Import 3D model** accepts a static glTF 2.0 binary (`.glb`) up to **256 MiB** with an embedded buffer, embedded PNG textures, no skins or animations, and no required extensions.

Choose the car name, donor, export mode (**Add as a new car** leaves the stock donor unchanged; **Replace donor car** keeps the donor's ID), and detail level. Advanced options expose scale, orientation, fitting, collision and effect rebuilds, neutral paint mask, shadow, and part roles.

Role assignment inspects source materials before part names: wheel and tire materials roll, chrome and metal wheel-arch trim remains on the body, and glass/window names keep priority. Fitted wheels must cover all four corners; review unusual parts in Advanced.

**Import and edit** opens an unsaved working copy without prompting for an export folder. Adjust paint, HUD, and attachments, then run **Export mod** to write the package. Include the source model's attribution and license when distributing mods.

---

## Templates and livery merging

- **Save car template…** exports the import recipe and appearance tweaks without the source path or `.glb` binary.
- **Apply appearance template…** reapplies paint, livery, unlocks, names, HUD, and attachment edits onto the same authored car ID.
- **Rebuild car from template** prompts for the source `.glb`, verifies its SHA-256 hash, lets you pick a new detail level, and reapplies saved appearance edits.
- **Merge livery mods** combines selected paints, decals, and names from two conflicting livery-only packages for the same car into one package (install only the merged package and disable the originals).

---

## Install in ReRiff

- Complete car exports contain `assets/`, `origin.txt`, and `model-import.json` (defaulting to **Add as a new car**, `overwrite=0`).
- Paint/livery exports contain `assets/` and `livery-maker.json` with no `origin.txt` (stock-car editor exports default to `overwrite=1`).

Loose `assets/` folders load directly in `1.4.1` and current development/beta builds. For ReRiff `1.4.0` or manual VFS packing, pack the loose tree from a ReRiff checkout:

```sh
python scripts/package-loose-mod.py /path/to/assets my-mod.zip --name my-mod
```

Copy the mod folder into `mods/` (using either `assets/` or `vfs.dat`/`vfs.zip`, never both), move superseded copies into `mods/.disabled/`, avoid having two enabled packages claim the same donor or authored car, and restart the game completely. Keep the package `id` in `origin.txt` stable across updates.

---

## Troubleshooting

| Symptom | Resolution |
| --- | --- |
| Custom car vanished after disabling its mod | Re-enable the package or declare a `[fallbacks]` donor in `origin.txt` |
| HUD options are greyed out | Update Customs to `0.3.4` or newer and reopen the working copy so donor HUD fallback applies |
| Mod does not appear in-game | Confirm ReRiff is installed, the mod is an immediate child of `mods/`, and the game was fully restarted (`1.4.0` requires a VFS pair rather than loose `assets/`) |
| Old car remains visible after rebuild | Replace the installed package, move the old folder to `mods/.disabled/`, and restart |
| Plain paints show UV patches, old decals, or spinning chrome | Package predates `0.3.4` fixes; rebuild or re-export it in current Customs |

---

## Notes and quirks

- Always test exported packages in the actual game: the editor validates structure, textures, configuration, and reimport, while driving, collision handling, decal shaders, and HUD animations require an in-game check.
- Reference links: [Customs editor guide](https://github.com/Aftonstjarna/RiffRacer-Customs/blob/rr-customs/main/LiveryMaker/README.md) and [Customs release notes](https://github.com/Aftonstjarna/RiffRacer-Customs/releases).

---

## See also

- [Modding](Modding)
- [How the mod loader works](Mod-loader)
- [Mods and asset overrides](Mods)
- [Car geometry, liveries and paint research](Research-Car-Geometry-Liveries-and-Paint)
