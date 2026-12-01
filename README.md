# Glyph Duotone Dark - icon theme for KDE Plasma

A complete, standalone dark icon theme based on **Tela circle dark**, with modernised small UI icons in a soft duotone style (Solar icon set).

* Apps and big folders stay colourful (Tela circle).
* Replaced: sidebar places, toolbar icons, panel/tray icons, drives, and **new pill-style battery icons** (0-100 %, red when low, green + bolt when charging).
* Wi-Fi icons are Tela's own thin-arc icons (symbolic states included).
* Self-contained: Tela circle does **not** need to be installed.
* Icons follow the colour scheme.

## Install
```
mkdir -p ~/.local/share/icons
tar -xf Glyph-duotone-dark.tar.xz -C ~/.local/share/icons
```
Then System Settings -> Appearance -> Icons. If icons look stale:
```
rm -f ~/.cache/icon-cache.kcache
systemctl --user restart plasma-plasmashell
```

## Layout
A normal freedesktop icon theme: Tela circle dark (assembled from Tela-circle + Tela-circle-dark; the `@2x` folders are symlinks) plus a `glyph/` folder with the replaced icons, listed first in `index.theme`.

## Credits and licences
* **Tela circle icon theme** by Vince Liu - GPL-3.0-or-later - https://github.com/vinceliuice/Tela-circle-icon-theme
* **Solar Icon Set** by 480 Design - CC BY 4.0 - icons were converted to SVG theme files, recoloured and resized
* Combined work distributed under **GPL-3.0-or-later**.
