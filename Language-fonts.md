# Optional language fonts

![Launcher Languages tab with separate CJK and Latin/European font options](https://raw.githubusercontent.com/Aftonstjarna/ReRiff/main/docs/images/reriff-languages.png)

Check **Install and enable CJK font support** during setup, or open the launcher's
**Languages** tab and check **Install and enable CJK fonts**. The component adds
missing Chinese, Japanese and Korean characters throughout the game; it does not
translate menus. The CJK pack is about 105 MiB.

A separate **Latin/European fonts** checkbox adds missing letters such as Polish
`ł`, `ą` and `ę`. Its Noto Sans download is about 350 KiB. You can select either
pack or both; both share the same single additional VFS pair.

Setup includes the font pack. The launcher downloads and verifies it if needed;
re-enabling an installed pack works offline. Restart the game after changing the
checkbox. Unchecking disables support and keeps the font files for later use.

Fonts and the Noto Open Font License stay in the game folder. Installation uses
one additional native VFS pair (`.dat` and `.zip`) and retains the original game archives and other
mods. Updates refuse changed owned files. The tested Japanese glyph forms are
used across CJK text; regional typography selection is not yet available.

![Driver profile showing a prestige star beside level 33 and a Japanese song title](https://raw.githubusercontent.com/Aftonstjarna/ReRiff/main/docs/images/reriff-profile.png)
