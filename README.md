# map-png

Import/export height and terrain PNGs below the map editor minimap. A fifth
native button refreshes the linked PNGs without reopening the picker; their
filenames appear to its left (height above terrain).

PNGs are 400×400. Choose files and export names in `<game>/mapping/`, created
automatically. Existing exports require confirmation before replacement.
Activate the module to use it; there are no customization-menu controls. The
default terrain palette is lossless. Imports preserve compatible objects and
mask their occupied tiles. Conflicting structures are removed with native
teardown, without rubble; units are not deleted. Layer-only undo is unavailable.
Linked filenames persist in the UCP user data folder for saved maps. Missing
images invalidate their links. Native `.map` files are not modified to store links.
The picker's Open folder button opens this mapping directory in Windows.
Height import and preview preserve stored grayscale values and convert colour
to brightness without colour management. Height PNGs can use standard colour
types and bit depths, including Adam7 interlacing. Terrain imports use the
same decoder and fall back to Windows GDI+; PNG exports use GDI+. Players do not need Python or a conversion tool.

The creator's transparent glyphs are cropped and enlarged by exact pixel
replication, then drawn inside the game's native button surround. No vanilla
image slots are replaced.

## Status

The integration covers menu 17: singleplayer scenario and multiplayer editor
map properties. Other map-selection and gameplay menus are not integrated.
UCP AoB discovery and layout checks replace executable-name/version allowlists.
Discovery passes on normal Crusader 1.41 and Extreme 1.41.1-E fixtures; this is
not live acceptance for Extreme or a promise of compatibility with every older
build. Unknown layouts fail closed before controls or map writes are enabled.

Offline regression tests cover conversion round trips, palette compatibility,
PNG preview encoding, selection/overwrite state, localization coverage, icon
transparency and native control field names. The latest fixes for reload
positioning, picker previews, action labels and supplied artwork await live
acceptance. A passing offline suite does not establish native UI correctness.

See [testing](docs/TESTING.md), [picker acceptance](docs/PICKER_TEST.md), and the
[modder integration guide](docs/NATIVE_UI.md). The original design remains in
[IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md); it is not a completion report.

See [credits and third-party provenance](CREDITS.md) for authors, retained license
notices. GPLv3 code licensing and Monsterfish_ artwork permission are recorded.

## For other modules

`modules["map-png"]:pngWriter()` returns `writeBuffer(path, width, height, stride,
pixelFormat, scan0)`, which saves any GDI+ pixel format as PNG, plus
`gameDirectory()` and `exists(path)`. It returns nil while GDI+ is off.

## Palettes

- `mappng` (default): lossless terrain round trips.
- `sourcehold`: compatible with the sourcehold/monsterfish1 palette. Shared
  colors lose distinctions between plateau levels and moat states.

## Development

```console
python -m pip install lupa==2.6 Pillow PyYAML capstone pefile
python tools/build_icons.py
python -m unittest discover -s tests -v
```

Tests execute pure Lua in Lua 5.4 with native game/FFI dependencies stubbed.
Rebuild icons only from `resources/icons/creator-v2/`; the older opaque originals
are retained for provenance, not runtime rendering.
