> [Home](Home) · [Modding and Custom Cars](Home#modding-and-custom-cars) · Mods & Overrides

# Additional VFS archives

ReRiff discovers named mod subfolders inside `mods/` and mounts their native VFS archives at runtime without modifying the stock `vfs.dat` and `vfs.zip` beside `Game.exe`. For full discovery rules and limits, see [How the mod loader works](Mod-loader); to author cars and liveries, see the [Riff Racer Customs tutorial](Customs-tutorial).

| At a Glance | Details |
| --- | --- |
| **Category** | Modding & Overrides |
| **Applies To** | Stable `1.4.9` and Beta `1.5.0-beta.12` (Launcher **Mods** tab in Beta) |
| **Key Config / Tabs / Files** | `mods/<mod-name>/vfs.dat`, `mods/<mod-name>/vfs.zip`, `.reriff-vfs` |
| **Status** | Shipped (`1.4.x`+ named folders; beta launcher **Mods** tab) |

**Contents:** [Folder layout and bundled packs](#folder-layout-and-bundled-packs) · [Discovery and slot assignment](#discovery-and-slot-assignment) · [Replacing original assets](#replacing-original-assets) · [Notes and quirks](#notes-and-quirks) · [See also](#see-also)

---

## Folder layout and bundled packs

![Launcher Mods tab listing mod folders with enable checkboxes](https://raw.githubusercontent.com/Aftonstjarna/ReRiff/reriff/experimental-client/docs/images/Launcher-mods.png)

The beta launcher's **Mods** tab lists discovered mod folders with an enable checkbox for each; **Delete** removes the selected mod. Changes apply on the next game start.

Keep the original `vfs.dat` and `vfs.zip` beside `Game.exe`. Each mod goes in its own immediate subfolder under `mods/`:

```text
Riff Racer/
  Game.exe
  vfs.dat
  vfs.zip
  mods/
    reriff-assets/
      vfs.dat
      vfs.zip
    noto-cjk-font/
      vfs.dat
      vfs.zip
      noto-cjk/
        OFL.txt
        jp.rrcf
        jp64.rrcf
        jp96.rrcf
        ...
    noto-latin-font/
      vfs.dat
      vfs.zip
      noto-latin/
        OFL.txt
        latin32.rrcf
        latin64.rrcf
        latin96.rrcf
```

| Bundled Folder | Contents | Installer Behavior |
| --- | --- | --- |
| `mods/noto-cjk-font/` | Noto CJK font archive, metrics, license, and ownership record | Installed independently; disabling keeps files on disk |
| `mods/noto-latin-font/` | Noto Latin/European font archive, metrics, license, and ownership record | Installed independently; updating leaves CJK unchanged |
| `mods/reriff-assets/` | Bundled ReRiff artwork | Updates reuse this folder and migrate hash-verified older numbered artwork pairs |

If the entire `mods/` directory is removed, setup recreates it and reinstalls any font packs selected by existing checkboxes, clears stale records for unselected packs, and restores bundled artwork. Partial or modified installations still undergo integrity checks and are not overwritten without confirmation. The installer also splits older shared font archives after verifying ownership hashes, preserving and reporting modified or conflicting files instead of overwriting them.

---

## Discovery and slot assignment

ReRiff discovers immediate mod subfolders in ordinal name order and assigns unused native volume IDs (`1`–`31`) at runtime without renumbering or rewriting archive contents. Resource paths inside each archive remain the game's original lookup paths, handled by the game's index parser, ZIP reader, checksums, and resource lookup.

- Each folder must contain a `vfs.dat` and `vfs.zip` pair (or an `assets/` folder in supported builds).
- Linked folders, linked files, and deeper nested folders are skipped.
- Existing numbered volumes reserve their IDs before named folders receive remaining slots.
- When more than 31 eligible named folders exist, none of those named folders load; if remaining free slots run out mid-scan, later folders are skipped and logged.
- Legacy numbered pairs in `mods/` remain supported; keep the `.reriff-vfs` marker when using that older layout.

Native evidence and test scope are documented in [Mods VFS and loose cache research](Research-Mods-VFS-and-Loose-Cache).

---

## Replacing original assets

Named mods override duplicate stock resource paths (`beta.11` and later, including `1.4.9`). Place a valid `vfs.dat` and `vfs.zip` pair in `mods/<your-mod>/` containing the target original resource path; no extra override flag or manifest is required.

For example, ALF livery 1 uses `graphics/vehicles/decals/alf_01/batchtextures.brres`. Use the archive writer's lowercase resource names and make sure the native index matches the ZIP contents (an archive pair is required rather than loose textures alone unless using the loose `assets/` format).

The secondary loader inserts archives in descending volume-ID order and returns the first matching path:

- Named folders receive increasing free IDs in ordinal folder-name order, so the **later folder wins** when two named mods supply the same path.
- Numbered archives retain their native ID priority, so a higher-ID legacy archive can override a named mod.
- Missing paths fall back to lower-priority volumes, down to stock volume `0`.

Fully restart the game after adding, changing, or removing any asset mod; already-loaded textures do not hot-reload.

---

## Notes and quirks

- Named-folder support is absent in `beta.10` and earlier; keep migration backups if reverting to older builds.
- Native mount and read regressions verify bytes against original ALF assets, though garage/race rendering and decal shader semantics still require visual testing in-game.
- Discovery refreshes the file-manager pointer at scan time (shipped in `1.4.0`), reserving already-mounted volume IDs accurately.
- Automatic archive consolidation near the 31-volume limit remains a development feature; stable `1.4.x` does not merge mods automatically.

---

## See also

- [Modding](Modding)
- [How the mod loader works](Mod-loader)
- [Language fonts](Language-fonts)
- [Mods VFS and loose cache research](Research-Mods-VFS-and-Loose-Cache)
