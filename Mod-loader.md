> [Home](Home) · [Modding and Custom Cars](Home#modding-and-custom-cars) · Mod Loader

# How the ReRiff mod loader works

ReRiff hooks Riff Racer's secondary VFS scan in memory to mount immediate subfolders of `mods/`, assign free volume IDs, build loose-asset caches, and manage custom car slots. For bundled pack installation, see [Mods](Mods) and [Language fonts](Language-fonts).

| At a Glance | Details |
| --- | --- |
| **Category** | Mod Loader Reference |
| **Applies To** | Stable `1.4.9` and Beta `1.5.0-beta.12` (overflow merge in development loader) |
| **Key Config / Tabs / Files** | `mods/`, `vfs.dat`, `vfs.zip`, `assets/`, `origin.txt`, `mods/car-slots.ini`, `client.ini` |
| **Status** | Shipped (`1.4.x`+); overflow consolidation remains development-only |

**Contents:** [What it loads](#what-it-loads) · [Discovery and mounting](#discovery-and-mounting) · [Overrides and load order](#overrides-and-load-order) · [The 31-volume limit](#the-31-volume-limit) · [Bundled mods and installer ownership](#bundled-mods-and-installer-ownership) · [Development loose assets and overflow merge](#development-loose-assets-and-overflow-merge) · [Disabling mods](#disabling-mods) · [Car donors and missing-car fallback](#car-donors-and-missing-car-fallback) · [Troubleshooting](#troubleshooting) · [Implementation and evidence](#implementation-and-evidence) · [See also](#see-also)

---

## What it loads

ReRiff extends Riff Racer's original virtual file system (VFS) by discovering additional native archives and routing them through the game's index parser, ZIP reader, and resource lookup. It is an **asset archive loader** rather than a script or arbitrary DLL plugin loader.

The stock `vfs.dat` and `vfs.zip` stay beside `Game.exe`, with named mods placed in immediate subfolders under `mods/`:

```text
Riff Racer/
  Game.exe
  vfs.dat
  vfs.zip
  mods/
    my-livery/
      vfs.dat
      vfs.zip
    another-mod/
      vfs.dat
      vfs.zip
```

`vfs.dat` holds the native resource index and `vfs.zip` holds its data; both must match. Renaming a plain ZIP or dropping loose textures directly into a folder without `assets/` or a VFS pair does not load. Resource paths inside the archive must match the lowercase paths requested by the game, and supporting files such as licenses can also be placed in the folder.

---

## Discovery and mounting

1. ReRiff checks `mods/` relative to the running game executable. A missing folder means no extra mods are scanned, and a linked or reparse-point `mods/` directory is ignored.
2. It hooks the original secondary archive scan while preserving stock discovery and legacy numbered archives in `mods/`.
3. It collects occupied volume IDs from discovered entries and already-mounted volumes, reserving stock volume `0`.
4. It scans **immediate subfolders** of `mods/` and sorts eligible folder paths using case-sensitive ordinal wide-string comparison (`wcscmp`), where `10-example` sorts before `2-example`.
5. Each named folder receives the lowest unused ID from `1` through `31` in memory without renumbering or rewriting files on disk.
6. The game's secondary loader mounts the resulting volumes (or invokes the same loader directly if initial mounting ran before ReRiff initialized).

Discovery runs once per process. Close and restart the game completely after adding, editing, renaming, or removing any mod.

### Folder eligibility

| Folder / File Condition | Loader Behavior |
| --- | --- |
| Additional `vfs*.dat` index (such as `vfs2.dat`) | Skipped |
| Deeper nested directories (e.g., `mods/category/my-livery/`) | Not discovered |
| Directories in place of `vfs.dat` or `vfs.zip` | Skipped |
| Dot-prefixed, linked, or reparse-point folders/files | Skipped |
| Missing either `vfs.dat` or `vfs.zip` (when not using `assets/`) | Skipped |
| Paths exceeding Windows `MAX_PATH` buffers | Skipped |

Passing discovery checks does not guarantee valid native parsing or resource decoding.

---

## Overrides and load order

The secondary loader inserts volumes in **descending volume-ID order**, and resource lookup returns the first matching path:

- Higher-ID volumes override the same path in lower-ID volumes.
- Named folders receive increasing free IDs in sorted order, so the **later sorted named folder wins** on duplicate paths.
- Legacy numbered archives retain their numeric IDs and can override named mods if their ID is higher.
- Any path absent from higher-priority volumes falls back down the stack, including stock volume `0`.

For example, with no numbered archives reserving slots, `10-base` receives ID `1` and `20-replacement` receives ID `2`. On duplicate paths, `20-replacement` wins while unique assets from `10-base` remain accessible. Use zero-padded prefixes to control named-mod ordering.

For a stock example, ALF's first livery uses:

```text
graphics/vehicles/decals/alf_01/batchtextures.brres
```

The loader selects whole resources and does not merge internal contents across two conflicting files.

---

## The 31-volume limit

The engine provides **31 extra native volume IDs** alongside stock volume `0`. Each named archive pair consumes one slot, and existing numbered volumes reserve their IDs first.

If discovery finds more than 31 eligible named folders, it mounts **none of the named folders** and logs the overflow. If 31 or fewer exist after numbered volumes reserve slots, named folders fill remaining slots in sorted order until none remain, skipping and logging the rest.

The bundled artwork pack and each installed font archive consume slots as well. Stable `1.4.x` does **not** merge archives automatically when slots run low.

---

## Bundled mods and installer ownership

ReRiff installs bundled artwork to `mods/reriff-assets/`, CJK fonts to `mods/noto-cjk-font/`, and Latin/European fonts to `mods/noto-latin-font/`. These packs share the same runtime loader, and disabling a language checkbox keeps its files on disk.

Installer ownership checks protect recorded files during updates, migration, and uninstall rather than acting as a manifest requirement for third-party mods. Avoid editing installer-owned packs directly; place replacements in a separate mod folder instead. Setup recreates a missing `mods/` directory without overwriting modified owned files without warning. Keep the `.reriff-vfs` migration marker when using legacy flat numbered packs.

---

## Development loose assets and overflow merge

The loader also accepts an `assets/` directory inside an immediate mod folder and builds a native archive cache in place. Loose packages shipped in `1.4.1`, and Customs exports use this layout (see the [Riff Racer Customs tutorial](Customs-tutorial)). To pack a loose tree manually into a VFS archive pair:

```sh
python scripts/package-loose-mod.py /path/to/assets my-mod.zip --name my-mod
```

The generated ZIP contains `my-mod/assets/...` with no nested archive. A mod folder uses either `assets/` or `vfs.dat`/`vfs.zip`, never both. Caches are disposable; close the game before deleting `.reriff-cache-*` or `.reriff-merged-*` files.

When active named mods exceed the 31 native slots, the development loader merges later folders into one cache directly in `mods/`, keeping later-folder-wins priority. Stable releases do not merge automatically, and native per-archive limits still apply. Cache details and fixture coverage are documented in [Mods VFS and loose cache research](Research-Mods-VFS-and-Loose-Cache).

---

## Disabling mods

Installers create `mods/.disabled/`. Move a mod folder into `mods/.disabled/` to disable it without consuming a volume slot, and move it back into `mods/` to re-enable it. Restart the game after moving mods. Modified or conflicting files are preserved and reported rather than overwritten.

---

## Car donors and missing-car fallback

Place `origin.txt` at the mod root beside `assets/` or its VFS pair:

```ini
[mod]
id=my-unique-car-package
overwrite=0

[origins]
alf=alf

[fallbacks]
alf=fab
```

| Section / Key | Purpose | Rules & Behavior |
| --- | --- | --- |
| `[fallbacks]` | Optional stock car shown when a custom slot is unavailable | Maps authored ID to a loaded stock car; independent of donor; conflicting fallbacks for one authored ID are refused |
| `[mod] id` | Stable unique package identity across updates and folder renames | Defaults to folder name if omitted (renaming then creates a different car) |
| `[mod] overwrite` | `1` replaces donor in its stock slot; `0` allocates a custom slot (`15`–`21`, runtime `r00`–`r06`) | Two enabled `overwrite=1` mods for one donor are rejected instead of picking one without warning; legacy files without `overwrite` keep their authored layout |
| `[origins]` | Maps `authored-car-id = stock-donor-id` (`alf` is Pulse) | IDs are three lowercase ASCII letters/digits; multiple mappings can share one package |

Customs defaults new exports to `overwrite=1` with a generated stable ID (change to `0` to add as a new car, or see [Customs tutorial](Customs-tutorial)); re-exporting an existing package preserves `origin.txt`.

ReRiff generates `mods/car-slots.ini` tracking each identity, authored ID, donor, current slot, runtime ID, and active status. Treat it as generated data; removed car history stays recorded while its slot is reused. A checked cache is built in `mods/` while source mod assets stay intact, and disabled/hidden folders including `mods/.disabled/` are ignored.

Each isolated save/checkpoint embeds checked car-identity metadata: moving slots moves selected paint, ownership, unlocked packs, and usage count, while removed cars retain state by identity for later reinstalls. Missing selected cars fall back to their donor (or `[fallbacks]` car), including on other ReRiff clients without the mod. Shared ghost recordings use the stock donor and default paint for vanilla/older compatibility.

For saves written before portable car identities, if active registry slots match the save's custom state exactly, you can opt into migration in `client.ini`:

```ini
[diagnostics]
legacy_car_migration=1
```

Launch once, let the game save, then remove `legacy_car_migration=1` (back up the save first; mismatches still refuse rather than reassigning progress). The loader relies on native formats (`9` paint packs max per car); malformed metadata, conflicting replacements, unsupported layouts, or exhausted slots halt preparation before save access. Keep paint count and indices stable across updates.

---

## Troubleshooting

Enable **Diagnostics → Menus, progression and saves**, restart, and inspect `logs/ReRiff-game.log`:

| Log Message | Meaning |
| --- | --- |
| `No free native VFS slot for remaining mod folders.` | All 31 extra IDs are reserved or assigned |
| `Scanned flat and named mods with original VFS discovery.` | Discovery completed (does not prove every asset decodes or renders) |
| `Skipped mod folder with multiple VFS indexes.` | Folder contains an extra `vfs*.dat` index |
| `Too many mod folders; named mods were not mounted.` | More than 31 eligible named folders were present |

If a mod has no visible effect, check its directory depth, archive pair, exact internal lowercase resource path, higher-priority competing archives, and whether the game was fully restarted.

---

## Implementation and evidence

The hook patches the secondary scan call in process memory after guarding against expected executable code, leaving `Game.exe` untouched on disk. Pinned `1.4.0` references:

- [Native discovery and hook implementation](https://github.com/Aftonstjarna/ReRiff/blob/v1.4.0/ExperimentalMenu/mods_vfs.h)
- [Native loader regressions](https://github.com/Aftonstjarna/ReRiff/blob/v1.4.0/ExperimentalMenu/test_mods_vfs.c)
- [Installer migration and ownership](https://github.com/Aftonstjarna/ReRiff/blob/v1.4.0/Patcher/ModsVfs.cs)
- [Mods VFS and loose cache research](Research-Mods-VFS-and-Loose-Cache)
- [Car capacity, slots and save migration research](Research-Car-Capacity-Slots-and-Save-Migration)

---

## See also

- [Modding](Modding)
- [Mods](Mods)
- [Customs tutorial](Customs-tutorial)
- [Mods VFS and loose cache research](Research-Mods-VFS-and-Loose-Cache)
