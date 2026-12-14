> [Home](Home) · [Modding and Custom Cars](Home#modding-and-custom-cars) · Modding Overview

# Modding ReRiff

ReRiff extends Riff Racer's original virtual file system (VFS) to load additional native asset archives, custom cars, liveries, and font packs. It loads data assets only and does not execute scripts or arbitrary DLL plugins.

| At a Glance | Details |
| --- | --- |
| **Category** | Modding Overview |
| **Applies To** | Stable `1.4.9` and Beta `1.5.0-beta.12` (multi-livery merging in `1.5.0-beta`+) |
| **Key Config / Tabs / Files** | `mods/`, `vfs.dat`, `vfs.zip`, `assets/`, `origin.txt` |
| **Status** | Shipped (`1.4.x` VFS loader; multi-livery merging in `1.5.0-beta`+) |

**Contents:** [Asset packs](#asset-packs) · [Custom cars and liveries](#custom-cars-and-liveries) · [Authoring](#authoring) · [Limits](#limits) · [Troubleshooting](#troubleshooting) · [See also](#see-also)

---

## Asset packs

| Mod Type | Layout | Availability | Guide |
| --- | --- | --- | --- |
| Bundled font and artwork packs | `mods/reriff-assets/`, `mods/noto-cjk-font/`, `mods/noto-latin-font/` | Stable `1.4.9` | [Language fonts](Language-fonts) |
| Custom car packages | `origin.txt` beside `assets/` or `vfs.dat`/`vfs.zip` | Stable `1.4.9` | [Mod loader](Mod-loader#car-donors-and-missing-car-fallback) |
| Loose asset trees | `mods/<mod-name>/assets/` | Shipped in `1.4.1`+ | [Mod loader](Mod-loader#development-loose-assets-and-overflow-merge) |
| Multi-livery merging per car | Merged paint/decal package from Customs | Beta `1.5.0-beta`+ | [Customs tutorial](Customs-tutorial) |
| Named VFS archive packs | `mods/<mod-name>/vfs.dat` + `vfs.zip` | Stable `1.4.9` | [Mods](Mods) |

- [Mods and asset overrides](Mods) — mod folder layout, bundled packs, replacing original assets, and disabling mods.
- [How the mod loader works](Mod-loader) — discovery, load order, the 31-volume limit, troubleshooting, and native evidence.
- [Language fonts](Language-fonts) — optional CJK and Latin/European font packs.

---

## Custom cars and liveries

- [Riff Racer Customs tutorial](Customs-tutorial) — install the editor, paint, import a complete car, merge liveries, and install the result in ReRiff.
- [Car donors and missing-car fallback](Mod-loader#car-donors-and-missing-car-fallback) — `origin.txt`, `overwrite`, spare slots, and generated `car-slots.ini` state.
- [RiffRacer-Customs](https://github.com/Aftonstjarna/RiffRacer-Customs) — editor source repository and releases.

Multi-livery merging (combining several livery mods for different paints of the same car at once, each with its own paint name) is available in the beta channel (`1.5.0-beta` and later).

---

## Authoring

- [Development loose assets and overflow merge](Mod-loader#development-loose-assets-and-overflow-merge) — the `assets/` format and cache/merge behavior.
- Package a loose tree into a VFS archive pair with:

```sh
python scripts/package-loose-mod.py /path/to/assets my-mod.zip --name my-mod
```

- Each mod folder uses either `assets/` or `vfs.dat`/`vfs.zip`, not both.
- Always keep the stock `vfs.dat` and `vfs.zip` beside `Game.exe`.

---

## Limits

- The original engine supports **31 extra volume IDs**. Named mods are discovered only in immediate `mods/` subfolders, and later sorted folder names override earlier ones.
- Stable releases do not merge archives automatically when slots fill up; overflow consolidation remains a development loader feature.
- Restart the game after adding, changing, or removing any mod; there is no hot reload.
- Native mount and fixture tests do not replace an in-game rendering check. Use a separate game copy when testing mods in parallel.

---

## Troubleshooting

- [Mod loader troubleshooting](Mod-loader#troubleshooting) — skipped folders, the 31-volume limit, discovery log messages, and missing assets.
- [Mods and installer ownership](Mod-loader#bundled-mods-and-installer-ownership) — keep bundled packs separate from custom mod folders.

---

## See also

- [Mods](Mods)
- [Mod loader](Mod-loader)
- [Customs tutorial](Customs-tutorial)
- [Language fonts](Language-fonts)
