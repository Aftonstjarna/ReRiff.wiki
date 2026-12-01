> [Research notes](Research) · Mods, cars and saves
>
> Repository paths refer to `Aftonstjarna/ReRiff` at `reriff/main`.

# Imported car appearance and native default paint

Date: 2026-11-19. Static original behavior and local Customs implementation tests;
not an in-game validation of the new editor features or matching-byte credit.

## Provenance and original behavior

Unmodified reference:
`<game-dir>/Game.exe`
SHA-256 `2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`.
Existing decompilation `analysis/native-port/decompiled/Module.cs` SHA-256
`56de7e8eb460608ad99d20627c61bd7c497e260c234812a9b5bf4e94711315fb`.
Metadata mapping from `analysis/native-port/methods.json`:

- `gaSaveGameChunkSettings.reset`, token `0x06001272`, IL RVA `0x2FCBB8`:
  decompilation line 237990 onwards clears 88 bytes at object offset 236.
- `gaSaveGameChunkSettings.getChosenPackIndexForCar`, token `0x0600127A`,
  IL RVA `0x2FD360`: line 238476 returns the int32 at `236 + car * 4`.
- The adjacent setter stores the chosen index at that address and marks dirty.

Together these establish that reset selects paint index zero for each of 22
car slots. This is a saved per-car selection, not a separate paint-config
`defaultPaint` scalar. The observed reference paint config has `Paints` as its
only root. Vehicle selection's `default` table is a car list, not paint choice.
These are interpreted IL observations; original method bytes were not rebuilt
or compared in this task. Prior save persistence traces are in
`build/docs-current/reports/CAR-CAPACITY-AND-SAVE-TRACE.md`.

## Intentional Customs behavior

The new Use this paint as default action copies all numeric appearance fields
from the selected pack into pack zero. Pack name and price are preserved, as
are other packs and save selections. A decal is cloned to an unused per-car
ID to avoid coupling later edits between the two packs. The UI explains that
existing saved selections remain unchanged. This is an authoring operation,
not a patch to the original default/save implementation.

Imported changes combine native paint CFG/Lua, single-texture TABT decals,
localized English UTF-16 string banks, and selected EADB attachment transforms.
Original token identifiers/order and unrelated localization strings are retained.
An exported Lua initializer may already contain appended GETGLOBAL/GETTABLE
instructions; the narrow writer accepts these straight-line instructions when
reimporting, while still refusing unfamiliar control flow and prototypes.

## Validation and limits

Local integration checks passed for color isolation, unique decal IDs,
combined attachment/appearance/name export, unchanged unrelated imported files,
Unicode name round trip, reimport edits, paint reset/remove, paint-only mod
fallback, copied default appearance, and preserved prices. Independent Python
instruction evaluation of first and second exports matched all 3,261 scalar
CFG values for the three-paint Impala fixture. This is not the original game's
Lua runtime. GTK signal checks covered color widgets, paint switching, explicit
placement activation, names, and existing mouse/undo behavior.

New exported names and default appearances still require visual in-game testing.
English name tokens can be shared; changing one changes every use of that token.
