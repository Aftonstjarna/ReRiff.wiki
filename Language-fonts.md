> [Home](Home) · [Modding and Custom Cars](Home#modding-and-custom-cars) · Language Fonts

# Optional language fonts

ReRiff ships optional CJK and Latin/European Noto font packs as independent native VFS archives so missing Chinese, Japanese, Korean, and extended Latin glyphs render throughout the game without translating menus.

| At a Glance | Details |
| --- | --- |
| **Category** | Fonts & Localization |
| **Applies To** | Stable `1.4.9` and Beta `1.5.0-beta.12` |
| **Key Config / Tabs / Files** | Launcher **Languages** tab, `mods/noto-cjk-font/`, `mods/noto-latin-font/`, `mods/reriff-assets/` |
| **Status** | Shipped |

**Contents:** [Available font packs](#available-font-packs) · [Installation and toggling](#installation-and-toggling) · [Notes and quirks](#notes-and-quirks) · [See also](#see-also)

---

![Launcher Languages tab with separate CJK and Latin/European font options](https://raw.githubusercontent.com/Aftonstjarna/ReRiff/main/docs/images/reriff-languages.png)

## Available font packs

| Font Pack | Folder | Approx. Size | Coverage | License | VFS Slots |
| --- | --- | --- | --- | --- | --- |
| **CJK fonts** | `mods/noto-cjk-font/` | ~105 MiB | Missing Chinese, Japanese, and Korean glyphs | Noto Open Font License (`OFL.txt`) | 1 extra native volume |
| **Latin/European fonts** | `mods/noto-latin-font/` | ~350 KiB | Missing European Latin characters such as Polish `ł`, `ą`, and `ę` | Noto Open Font License (`OFL.txt`) | 1 extra native volume |

Either pack or both can be enabled independently, and each uses its own native VFS archive pair (`vfs.dat`/`vfs.zip`).

---

## Installation and toggling

1. During initial setup, check **Install and enable CJK font support**, or open the launcher's **Languages** tab afterward and check **Install and enable CJK fonts** and/or **Latin/European fonts**.
2. Setup bundles the font pack, while the launcher downloads and verifies it if needed. Once installed, re-enabling a pack works offline.
3. Restart the game after changing either checkbox.

Unchecking a language disables font support while keeping the downloaded files on disk for later re-enabling. Bundled ReRiff artwork stays separate in `mods/reriff-assets/`.

![Driver profile showing a prestige star beside level 33 and a Japanese song title](https://raw.githubusercontent.com/Aftonstjarna/ReRiff/main/docs/images/reriff-profile.png)

---

## Notes and quirks

- Font packs add character glyphs only; they do not translate game menus.
- Setup creates a missing `mods/` directory and installs selected packs while retaining stock archives and third-party mods; updates refuse to overwrite modified installer-owned files.
- Tested Japanese glyph forms are currently shared across CJK text; regional typography selection is not yet available.

---

## See also

- [Mods](Mods)
- [How the mod loader works](Mod-loader)
- [Music search and current features](Music-search-and-beta-features)
- [Fonts, CJK, Latin and Unicode research](Research-Fonts-CJK-Latin-and-Unicode)
