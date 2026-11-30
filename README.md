# FontPackBuilder

A macOS, Windows and Linux app (Xojo) that builds **Meshtastic Font Packs** (`.mfp`): the glyphs of one font at one pixel size,
for the characters a device's built-in font doesn't have (Chinese, Japanese, Korean, Cantonese...). The format, the
firmware side and command-line tools are in [MeshtasticFontPacks](https://github.com/Kongduino/MeshtasticFontPacks).
Firmware that installs and uses the packs, with Chinese stroke and Korean (나랏글) input, is in
[meshtastic-fontpacks](https://github.com/Kongduino/meshtastic-fontpacks), a fork of the Meshtastic firmware (branch
`font-packs`).

- **Font:** GNU Unifont (16 px) or Fusion Pixel (12 px, Hong Kong forms), both bundled, or any `.ttf`/`.otf`/`.ttc`, or a `.bdf` bitmap font. A BDF font's pixels are copied as they are, at its own size (the size menu gets it); it can be Unicode, JIS X 0208 or JIS X 0201 encoded, as in `mkfontpack.py`. Japanese bitmap fonts made for small screens work this way: [k8x12](https://littlelimit.net/k8x12.htm) (8 x 12) for Japanese glyph forms on 128 x 64 OLEDs, Misaki (8 x 8), Shinonome (12, 14, 16 px).
- **Characters:** named sets (GB2312, Big5, HKSCS, JIS X 0208 and Windows Japanese CP932, KS X 1001, kana...), every
  character in the font (for a font made for one language, such as k8x12), Unicode blocks (with a filter), and hex
  ranges (`1000-109F, U+4E00`). The app counts the selected characters and those the font has.
- **Size:** 12, 16 or 24 px, one per pack, chosen in the menu before rendering. 24 px is for large screens such as the LilyGo T5 E-Paper's 960 x 540; it needs an outline font (`.ttf`/`.otf`), e.g. [Noto Sans CJK](https://github.com/notofonts/noto-cjk), as the bundled fonts are pixel fonts made for 12 and 16 px.
- **Glyph editor:** any glyph magnified, with its line box, baseline, pen and advance: draw, move, change the advance,
  revert to the font's. A character the font doesn't have can be drawn from scratch. Edits are kept across renders.
- **Packs** are written in format version 2, the same bytes as `mkfontpack.py` for the same font and characters.
- **Upload:** a rendered pack or a pack file goes to a device over USB serial or TCP (the firmware's XModem transfer),
  to `/fonts/<name>.mfp`; the device checks it before installing it. When there's no room beside the old pack, the app
  offers to remove that one first. **Remove All Packs** removes every pack from the device (files and flash slots).
- **Languages:** English, 繁體中文 or 한국어, chosen in the Language menu (see Languages below).

Glyphs are drawn with CoreText, anti-aliasing and font smoothing off, which matches FreeType's mono rendering (the
Python generator's) pixel for pixel, but for a few accents that rise above the ascender line. On Windows, GDI draws them
the same way (anti-aliasing off, the font's own glyph by its index), with the advances and the ascent taken from the
font's tables, as CoreText reports them. On Linux, FreeType draws them in its mono mode, as the Python generator does.

## Screenshots

Choosing the characters and rendering a 16 px pack, in Korean, with the Language menu open:

![Rendering a pack, in Korean](Assets/Render_Korean.png)

Editing a glyph, 佢 (U+4F62), magnified, in Traditional Chinese:

![The glyph editor, in Traditional Chinese](Assets/Edit_Chinese.png)

Uploading a pack to a device over USB, in English:

![Uploading a pack, in English](Assets/Upload_English.png)

## Building

1. `Resources/Fonts/fetch_fonts.sh` downloads the two bundled fonts (their licences are in that folder).
2. Open `FontPackBuilder.xojo_project` in Xojo (2026r2 or later) and run or build it. A Copy Files build step puts
   `Resources/Blocks.txt`, `Resources/CharSets.txt` and `Resources/Fonts` in the app; run from the IDE, the app finds
   them next to the project.

`Resources/CharSets.txt` comes from MeshtasticFontPacks (`tools/export_sets.py`), so both tools select the same
characters; `Resources/Blocks.txt` is the Unicode Character Database's block list.

## Languages

The interface is in English, 繁體中文 or 한국어, chosen in the **Language** menu; the choice applies to every open
window at once and is remembered. By default the app uses the system language when there's a file for it. The
Korean texts still need a review by a native speaker.

Each language is a JSON file in `Resources/Languages` (`en.json`, `zh-Hant.json`, `ko.json`): `"_language"` is its name
in its own script, then one `"key": "text"` per text, with `{placeholders}` the app fills in (`"status.saved": "Saved
{file}: {glyphs} glyphs, {bytes} bytes"`). A text a file doesn't have is shown in English. To add or try a language
without rebuilding the app, put its file in `~/Library/Application Support/FontPackBuilder/Languages` (on Windows
`%APPDATA%\FontPackBuilder\Languages`); a file there replaces a built-in one of the same name. `tools/check_strings.py`
checks the keys the code uses against `en.json`, and each translation against `en.json` (missing or extra keys,
placeholders that differ).

## Next

Project files (font, selection, edits), compressed transfers.

## Credits

The firmware's CJK line breaking (kinsoku) uses the rules and character lists from
[meshtastic/firmware#12469](https://github.com/meshtastic/firmware/pull/12469) (Japanese text on OLED displays) by
[mntszk](https://github.com/mntszk), who also wrote the BDF font input (in
[MeshtasticFontPacks#1](https://github.com/Kongduino/MeshtasticFontPacks/pull/1), ported here). The bundled fonts are
credited under Licence.

## Licence

GPL-3.0 (see `LICENSE`). The bundled fonts keep their own licences: Fusion Pixel Font (TakWolf) is OFL-1.1; GNU Unifont
is OFL-1.1 or GPL-2.0-or-later with the font embedding exception.
