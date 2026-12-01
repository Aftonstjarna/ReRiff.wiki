> [Research notes](Research) · Mods, cars and saves
>
> Repository paths refer to `Aftonstjarna/ReRiff` at `reriff/main`.

# Original multiplier bracket atlas variants

2026-11-19. Asset inspection for the Customs HUD style selector.

## Provenance

Unmodified Windows reference:
`<game-dir>/`.
Reference Game.exe SHA-256:
`2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`.
Assets below were read directly from that reference's `vfs.zip`, not the working
installation or an Impala mod. This is asset-format evidence; no new executable
addresses or metadata tokens are claimed.

| Original member | Bytes | SHA-256 |
| --- | ---: | --- |
| graphics/be/hud/car/alf/batchTextures.brres | 504161 | 084801b9133d7a7927375cbfb7e64645576c861fe69140f7687977e57912cc3c |
| graphics/be/hud/car/mot/batchTextures.brres | 504161 | 0b6c8d0e7c81b2cd8a3c15a4f91a23d5d8e710468cf99e415e66ef4156d39e1c |

## Verified original data

Both TABT v4 containers contain `car_meter` (512 x 768) and `multiplier`
(384 x 288). The multiplier is the second record, at byte 52; its DDS is
110720 bytes, at payload-relative offset 393344, with record flags 2.
The original native textures were decoded and visually inspected:

- Pulse (`alf`): the first 96 x 96 atlas cell has only the two upper brackets.
- Harrington (`mot`): that cell has all four corner brackets.
- The neighboring cell supplies the corresponding glow treatment. The remaining
  cells contain multiplier glyphs. Rocket and Havana also visibly use four corners.

Original multiplier DDS hashes:

- alf: `816b42b6e720687019d0c0e9de21ee0b4bad2866699131619d2e4e3719c681e0`
- mot: `45308b85f397c556f6152b3bf2fe1b0ea85b0122dfb7a94c5daea1a905d0be91`

## Intentional Customs change and limits

The new authoring option copies the selected original `multiplier` DDS into the
target car's existing HUD batch. It validates dimensions, compression, mip count,
flags, caps and payload size first. It does not recompress textures or alter
`car_meter`, the batch header/records/string pool, node transforms, or paint data.
Original/custom style remains restorable from the imported source. The option is
per car, not per paint. HUD-only loose mods are now recognized by the editor.

This is an intentional authoring transformation, not original reconstruction.
Offline checks compare all bytes outside the multiplier payload and reimport the
export. The new editor selection still needs visual in-game confirmation; existing
loose HUD assets worked in the earlier Impala clone, but that does not establish
new visual validation or matching-byte recovery credit.

## Native HUD preview layout follow-up

The original decompiled `analysis/native-port/decompiled/Module.cs` and method
inventory `analysis/native-port/methods.json` identify:

- `gaVehicleVisNode.tickWindowHud`: token `0x06000e34`, IL RVA `0x2AD3F8`.
- `gaVehicleVisNode.tickPanelHud`: token `0x06000e35`, IL RVA `0x2AD948`.

`tickWindowHud` divides the attachment X/Y basis by 96 and uses 96-pixel
square children centered at (-48,-48). UV cells are 1/4 by 1/3 of the
384 x 288 atlas. Frame and glow use cells 0 and 1; the numeric cell is multiplier
plus one, with special mappings 15 -> 5 and 11 -> 6 before that increment.
Thus x4 is column 1, row 1.

`tickPanelHud` divides attachment X by 256 and Y by 64 and centers children
at (-128,-32). Its 512 x 768 atlas cells have UV size 1/2 by 1/12.
Cell 0 is the frame and cell 1 the glow. Ten paired charge segments iterate
num8 = 0,2,...,18; solid/glow cells are num8+2 / num8+3. Native colors come from
the track manager, and gameplay supplies visibility and charge values.

The intentional Customs preview composes a static x4 and seven solid segment
pairs (70% charge), on the current unit attachment footprints. It uses ordinary
alpha blending and car-surface depth testing; animated glow, track tint and
native gameplay visibility are not simulated. This is a placement aid, not a
claim that the native HUD renderer or D3D pipeline has been reconstructed.
