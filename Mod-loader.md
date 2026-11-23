# How the ReRiff mod loader works

This describes the loader shipped in **ReRiff 1.4.0**. For installing the bundled
font and artwork packs, see [Mods](Mods) and [Language fonts](Language-fonts).

## What it loads

ReRiff extends Riff Racer's original virtual file system (VFS). It discovers
additional native archives and passes them through the game's existing index
parser, ZIP reader and resource lookup. This is an **asset archive loader**,
not a script or arbitrary DLL plugin loader.

The stock `vfs.dat` and `vfs.zip` stay beside `Game.exe`. A named mod uses this
layout:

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

`vfs.dat` is the native resource index; `vfs.zip` holds its corresponding data.
Both must agree. Renaming an ordinary ZIP or putting loose textures into a
folder is insufficient. No manifest or manually assigned volume number is
required for named mods. Resource paths inside the archive must match the
paths requested by the game; use the archive writer's lowercase resource names.
Supporting files such as licenses can also live in the folder.

## Discovery and mounting

1. ReRiff locates `mods/` relative to the running game executable. A missing
   folder means there are no additional mods to discover. A linked/reparse-point
   `mods/` directory is not used.
2. It hooks the original secondary archive scan, preserving stock discovery.
   The original scanner also handles legacy numbered archives in `mods/`.
3. It collects occupied volume IDs from both discovered entries and already
   mounted volumes. Stock volume **0** is reserved.
4. It examines the **immediate subfolders** of `mods/` and collects eligible
   folders, then sorts their full paths using a case-sensitive ordinal wide-string
   comparison (`wcscmp`). This is not natural numeric ordering: for example,
   `10-example` sorts before `2-example`.
5. Each named folder is scanned using the original scanner. Its unnumbered
   volume-0 entry is assigned the lowest unused ID from **1 through 31** in
   memory. The archive files are not renumbered or rewritten.
6. The game's secondary loader mounts the resulting volumes. If initial mounting
   already happened before ReRiff initialized, ReRiff invokes that same loader
   to mount the additions.

Discovery runs once per process through this hook. Fully close and restart the
game after adding, editing, renaming or removing a mod; there is no hot reload.

### Folder eligibility

A named folder must contain regular `vfs.dat` and `vfs.zip` files. Discovery skips:

- Dot-prefixed folders, linked/reparse-point folders and linked archive files.
- Folders without both files, or with directories in place of those files.
- Folders containing another `vfs*.dat` index, such as `vfs2.dat`.
- Paths too long for the loader's fixed Windows `MAX_PATH` buffers.

It does not recursively search deeper directories. For example,
`mods/category/my-livery/vfs.dat` is not discovered as a named mod.
Passing discovery checks does not prove an archive is valid; native parsing and
resource decoding still need to succeed.

## Overrides and load order

The native secondary loader inserts volumes in **descending volume-ID order**.
Resource lookup takes the first matching path. Thus:

- A higher-ID volume overrides the same path in a lower-ID volume.
- Named folders receive increasing free IDs in sorted order, so the **later
  sorted named folder wins** when named mods contain the same resource.
- Legacy numbered archives retain their IDs. A high-ID numbered archive can
  override a named mod regardless of folder naming.
- A path absent from higher-priority volumes falls back to the remaining
  volumes, including stock volume 0.

For example, with no numbered archives reserving IDs, `10-base` receives ID 1
and `20-replacement` receives ID 2. If both contain the same texture path,
`20-replacement` supplies that texture. Other resources from `10-base` remain
available. Use consistently padded prefixes if you want to control named-mod
ordering.

For a concrete original resource, ALF's first livery uses:

```text
graphics/vehicles/decals/alf_01/batchtextures.brres
```

A valid archive entry at that path overrides the original resource without
changing the stock archive. The loader selects whole resources; it does not
merge the internal contents of two conflicting textures or other assets.

## The 31-volume limit

There are **31 extra native volume IDs**, in addition to stock volume 0. Each
named archive pair uses one. Existing numbered volumes reserve their IDs first,
so 31 is not a guaranteed allowance for 31 additional named mods.

If discovery finds more than 31 eligible named folders, it mounts **none of the
named folders** and logs the overflow. If there are 31 or fewer but numbered
volumes have consumed some slots, named folders are assigned in order until no
slot remains; the remaining folders are skipped and logged.

The artwork pack and each installed font archive consume slots too. Stable
1.4.0 does **not** automatically merge archives when slots run low. Archive
consolidation is an unreleased experiment, not a shipped workaround.

## Bundled mods and installer ownership

ReRiff installs its artwork to `mods/reriff-assets/`, CJK fonts to
`mods/noto-cjk-font/`, and Latin/European fonts to `mods/noto-latin-font/`.
The packs are independent and use the same archive-loading mechanism.
Language checkboxes control font support; disabling a language keeps its files.

Installer ownership checks are separate from runtime discovery. They protect
recorded files during updates, migration and uninstall; they are not a manifest
requirement for third-party mods. Avoid editing installer-owned packs directly:
put replacements in a separate mod folder instead. Setup recreates a missing
`mods/` directory, but does not silently overwrite changed owned files.

Legacy flat numbered packs remain supported. Keep the `.reriff-vfs` migration
marker when using that layout. For new mods, prefer one unnumbered pair per
immediate subfolder.

## Troubleshooting

Enable **Diagnostics → Menus, progression and saves**, restart, and inspect
`logs/ReRiff-game.log`. Relevant loader messages include:

| Message | Meaning |
| --- | --- |
| `Skipped mod folder with multiple VFS indexes.` | The folder contains another `vfs*.dat` index. |
| `Too many mod folders; named mods were not mounted.` | More than 31 eligible named folders were found. |
| `No free native VFS slot for remaining mod folders.` | All extra IDs have been reserved or assigned. |
| `Scanned flat and named mods with original VFS discovery.` | Discovery finished; this does not verify every asset renders correctly. |

If a mod has no visible effect, check its directory depth, archive pair, exact
internal resource path, competing higher-priority archives and whether the game
was fully restarted. Some ineligible folders are skipped without a dedicated
message. Native read tests establish which bytes win; they do not establish
that every replacement is compatible with the renderer or shader.

## Implementation and evidence

The hook is guarded against the expected original executable code. It changes
the secondary scan call in process memory; this mechanism does not rewrite
`Game.exe` on disk. Unsupported original code must not be treated as compatible
without verification.

These links are pinned to 1.4.0 so the implementation matches this page:

- [Native discovery and hook implementation](https://github.com/Aftonstjarna/ReRiff/blob/v1.4.0/ExperimentalMenu/mods_vfs.h)
- [Native loader regressions](https://github.com/Aftonstjarna/ReRiff/blob/v1.4.0/ExperimentalMenu/test_mods_vfs.c)
- [Installer migration and ownership](https://github.com/Aftonstjarna/ReRiff/blob/v1.4.0/Patcher/ModsVfs.cs)
- [Original scanner and archive-loading evidence](https://github.com/Aftonstjarna/ReRiff/blob/v1.4.0/reports/MODS-VFS-DIRECTORY.md)
- [Override priority and native read validation](https://github.com/Aftonstjarna/ReRiff/blob/v1.4.0/reports/MODS-VFS-OVERRIDES.md)

## Development loose assets and overflow merge

The development loader also accepts an `assets/` directory inside an immediate
mod folder and builds the native archive cache in place. This is not part of
stable 1.4.0. Customs exports use this layout; see the
[Riff Racer Customs tutorial](Customs-tutorial). Package a loose tree with:

```sh
python scripts/package-loose-mod.py /path/to/assets my-mod.zip --name my-mod
```

The ZIP contains `my-mod/assets/...` and no nested archive. A mod uses either
`assets/` or `vfs.dat`/`vfs.zip`, not both. Caches are disposable; close the
game before removing `.reriff-cache-*` or `.reriff-merged-*` files.

When active named mods exceed the 31 native slots, the development loader merges
later folders into one cache directly in `mods/`, preserving later-folder-wins
order. Stable releases do not merge. Native per-archive limits still apply, so
merging does not make archive capacity unlimited. The cache implementation and
native fixture coverage are recorded in the
[loose mod cache research](https://github.com/Aftonstjarna/ReRiff/blob/main/reports/MODS-LOOSE-CACHE.md).

## Disabling mods

Installers create `mods/.disabled/`. Move a mod folder into it to disable that
mod, and back into `mods/` to enable it. The loader skips the directory and its
contents, so disabled archives use no volume slots. Restart the game after
changing mods. Modified or conflicting files are preserved and reported rather
than overwritten.

## Car donors and missing-car fallback

Place `origin.txt` at the mod root, beside `assets/` or its packed VFS pair:

```ini
[mod]
id=my-unique-car-package
overwrite=0

[origins]
alf=alf

[fallbacks]
alf=fab
```

The mapping is **authored car ID = stock donor ID**. `alf` is Pulse. Use the
package's actual authored ID on the left; do not guess a donor from its geometry.
Multiple mappings may share one package. IDs in `[origins]` are three lowercase
ASCII letters/digits. Keep the package `id` stable across updates and renames.
If `id` is omitted, the folder name becomes its identity, so renaming that folder
creates a different car.

`[fallbacks]` is optional and uses the same authored IDs. It names the stock car
shown when the custom car's slot is unavailable, for example after disabling or
removing the mod. It is independent of the donor: the donor still supplies copied
assets, configuration, save identity and ghost identity. Without a fallback
entry, or if the declared car is not a valid loaded stock car, the donor is used.
Conflicting fallbacks for one authored ID are refused.

`overwrite=1` replaces the donor in its existing stock slot and retains that
stock car's save identity. Two enabled replacements for the same donor are
rejected rather than choosing one silently. `overwrite=0` allocates a custom
slot and copies missing assets/configuration from the donor. The native roster
has seven spare slots (15–21). ReRiff combines car configurations and assigns
runtime IDs `r00`–`r06`; those IDs are not permanent package identities.

Customs defaults new exports to `overwrite=1` with a generated stable package ID.
Change it to `0` to add the car; the
[Customs tutorial](Customs-tutorial) covers the editor flow. Re-exporting an existing package preserves its
`origin.txt`, including policy and ID. Legacy files without `overwrite` retain
their authored layout and do not opt into automatic allocation.

ReRiff maintains `mods/car-slots.ini` with each identity, authored ID, donor,
current slot, runtime ID and active status. Treat it as generated data rather
than an editable slot assignment file. Removed records remain as history, but
their slots are reused. A checked cache is built in `mods/` and mounted by the
existing native loader; source mod assets remain unchanged. Disabled and hidden
folders, including `mods/.disabled`, are ignored.

Each isolated save/checkpoint carries its own checked car-identity metadata.
Moving a slot moves that car's selected paint, ownership, unlocked packs and
usage count. Removed cars' state is retained by identity for reinstalling them.
A new occupant starts with clean state and receives the game's native unlock
rules. A missing selected car falls back to its donor, including on another
ReRiff client without that mod. Stock progression is preserved.

A save written before portable car identities carries no layout trailer. ReRiff
refuses to guess which package owns its custom slots. If the save's custom state
matches the active registry exactly, an explicit local opt-in may assert
ownership in `client.ini`:

```ini
[diagnostics]
legacy_car_migration=1
```

Launch once and let the game save. The next save records the portable identities;
remove the setting afterwards. Back up the save first. A mismatch still refuses
rather than moving another package's progress. Shared ghost recordings use the
stock donor and its default paint, preserving compatibility with older and
vanilla clients.

The loader uses native configuration, localization and save formats; it does not
expand the game's fixed car or paint capacities. Cars are limited to nine paint
packs. Malformed metadata, conflicting replacements, unsupported configuration
layouts and exhausted slots stop preparation before save access. Changes to a
package's number or order of paints can still require a separate paint migration;
keep paint indices stable across updates.
