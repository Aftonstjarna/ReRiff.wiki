> [Home](Home) · Modding

# Modding ReRiff

ReRiff extends Riff Racer's original virtual file system. It loads additional
native asset archives and supports custom cars; it does not load scripts or
arbitrary DLLs.

## Asset packs

- [Mods and asset overrides](Mods) — mod folder layout, bundled packs,
  replacing original assets and disabling mods.
- [How the mod loader works](Mod-loader) — discovery, load order, the 31-volume
  limit, troubleshooting and native evidence.
- [Language fonts](Language-fonts) — bundled CJK and Latin/European font packs.

## Custom cars and liveries

- [Riff Racer Customs tutorial](Customs-tutorial) — install the editor, paint,
  import a complete car, merge liveries and install the result in ReRiff.
- [Car donors and missing-car fallback](Mod-loader#car-donors-and-missing-car-fallback)
  — `origin.txt`, `overwrite`, spare slots and the generated `car-origins.ini`.
- [RiffRacer-Customs](https://github.com/Aftonstjarna/RiffRacer-Customs) — the
  editor source and releases.

Multi-livery merging (several livery mods for different paints of the same car
at once, each with its own paint name) is a beta-channel feature
(`1.5.0-beta` and later).

## Authoring

- [Development loose assets and overflow merge](Mod-loader#development-loose-assets-and-overflow-merge)
  — the unreleased `assets/` format and cache/merge behavior.
- Package a loose tree with
  `python scripts/package-loose-mod.py /path/to/assets my-mod.zip --name my-mod`.
- A mod uses either `assets/` or `vfs.dat`/`vfs.zip`, not both.
- Keep the original `vfs.dat` and `vfs.zip` beside `Game.exe`.

## Limits

- The original engine supports 31 extra volume IDs. Named mods are discovered
  only in immediate `mods/` subfolders; later sorted names win over earlier ones.
- Stable releases do not merge archives automatically. The development loader
  can merge overflow; see the authoring section.
- Restart the game after adding, changing or removing a mod. There is no hot
  reload.
- Native mount and fixture tests do not replace a live rendering check. Use a
  separate game installation when testing mods in parallel.

## Troubleshooting

- [Mod loader troubleshooting](Mod-loader#troubleshooting) — skipped folders,
  the 31-volume limit, discovery messages and missing assets.
- [Mods and installer ownership](Mod-loader#bundled-mods-and-installer-ownership)
  — keep bundled packs separate from your own mod folders.
