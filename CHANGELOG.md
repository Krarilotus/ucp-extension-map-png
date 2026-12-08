# Changelog

## 1.0.0

- Version 1.0.0.

## 0.3.0

- Let other modules write PNGs through Map PNG: `pngWriter()` returns
  `writeBuffer`, `gameDirectory` and `exists`.

## 0.2.11

- Resolve editor and minimap code through the framework and check artwork before installing controls.
- Bind the map section table through the game's section loader.

## 0.2.10 — test candidate

- Redraw the minimap after a PNG import, as the editor's land tools do.
  If the game's minimap redraw is not found, imports still work and the
  minimap updates after reopening the map.

## 0.2.9 — test candidate

- Keep the PNG link index in the UCP user data folder. An index left in the
  mapping folder by earlier versions is read and never changed.
- Keep plain PNG import/export when the linked-refresh sites are missing;
  only linked refresh turns off and hides its button, with a warning.
- Require framework 3.0.8.

## 0.2.8 — test candidate

- Read terrain PNGs and their picker preview with the own decoder, so colour
  profiles no longer change terrain colours. GDI+ remains the fallback for
  terrain files it cannot read.
- Store imported ground at exactly height 80 or 130 as mid or high plateau,
  as the editor's land tool does, so plain earth on plateaus keeps its look.
- Keep an object with an unsupported footprint size on its own tile and log
  it, instead of failing the import.

## 0.2.3 — test candidate

- Import and preview 400×400 grayscale, grayscale with alpha, indexed, RGB
  and RGBA height PNGs at their standard bit depths, including Adam7 images.
  Preserve 8-bit gray values, scale other depths to the height range and
  convert colour to brightness. Ignore colour profiles and alpha in heightmaps.
- Validate PNG chunks and zlib checksums, bound decoding and reject malformed
  heightmaps before the import can change the map.
- Include the footprint for active trees with a stored size of zero when
  checking objects affected by an editor import.

## 0.2.2 — save/load compatibility

- Correct the native resource path getter on UCP 3.0.7. Its relative AOB
  capture landed five bytes early in the map save/load callbacks. The
  editor-map, ordinary-save and custom-trail cases still require live checks.

## 0.2.1 — test candidate

- Fix missing controls with map-extensions: observe map load/save inside the
  original functions, away from shared entry hooks and allocation patches.
  Discovery regression tests cover patched normal and Extreme executables.
- Retain objects across compatible height changes, using native building height
  limits and rocky/marsh/moat permissions. Check new or worsened cliff edges
  around the final masked footprints; recheck after connected removals.
- Keep resource requirements, native connected teardown, rubble suppression and
  unit-preservation guards. Include the failing binding name in startup errors.
- UI 1.0.1 is unchanged. Live acceptance is still pending; this is an unsigned
  test build, not a verified safe import workflow for arbitrary populated maps.

## 0.2.0 — release candidate

- Refresh linked height/terrain PNGs with a fifth native minimap button; show
  linked filenames beside it. Links persist in a separate JSON sidecar, never
  in the game's map format. Missing files invalidate their links.
- Stage both PNGs before one shared import transaction. Preserve compatible
  objects and mask their occupied tiles. Remove conflicting connected structures
  through native teardown, without rubble or unit deletion.
- Replace fixed-address picker/map discovery and the version allowlist with
  shared UCP AoB bindings and independent map-layout checks. Executable-backed
  discovery tests cover normal and Extreme. Live acceptance is still pending.


## 0.1.2 — 2026-09-11

- Add approved GPLv3 code license, corresponding-source information and retained
  third-party notices. Record gynt's sourcehold license clarification.
- Record maintainer acceptance of prior testing; no runtime changes from 0.1.1.

## 0.1.1 test prerelease — 2026-09-11

- Put Import/Export first, Open folder second, and Back last in all four PNG
  submenus. Shared layout and native control order remain consistent.
- Package filenames now follow the module version in definition.yml.
- Nine concise localized store descriptions include the destructive import
  warning and one editor preview with localized alternative text.

## 0.1.0 test.4 — 2026-09-10

- Fix imports after entering map view on an empty map: the native building scan
  limit legitimately becomes zero. Keep allocation bounds and reject zero limits
  with active records. No cleanup checks are bypassed.
- Regression covers initial state, map-view transition, repeated imports and
  invalid/inconsistent limits. Native live acceptance remains pending.

## 0.1.0 test.3 — 2026-09-10

- Both PNG imports stage conversion before native structure/object cleanup.
- Reuse building, tree, rock and wall/decoration teardown; preserve units.
- Refuse occupied wall/decoration tiles before deletion; check remaining
  footprints before committing the PNG. Invalidate unsafe layer-only undo.
- Short localized deletion warning. Native live save/reload acceptance pending.

## 0.1.0 test.2 — 2026-09-10

- Remove customization-menu controls; module activation uses the existing defaults.
- Add localized Open folder above the picker confirmation/back buttons.
- Keep status text, filename and buttons in separate layout bounds.
- Warn in both import dialogs about bugs with placed objects and structures.
  Do not silently delete entities or claim layer snapshots are full-map backups.
- Extreme remains optional/unimplemented for native UI. Sourcehold and this
  module's map-layer reader recognize it, but that does not establish UI support.
- Automatic object/structure removal is still pending; units must be preserved.
  Test imports on disposable maps only. This build does not promise safe imports
  into populated maps.

## 0.1.0 test prerelease — 2026-09-10

- Four native-framed editor buttons for PNG height/terrain import and export.
- PNG file selection, editable export names, previews and overwrite confirmation.
- Native scrollbar, arrows, bounded filenames and centered action headings.
- Preserve native terminators, callback addresses and explicit control positions.
- Prioritize button hit targets over invisible vanilla controls in invasion layout.
- Reuse loaded game language/codepage; nine UCP locales plus Italian/Polish runtime labels.
- Include Monsterfish_ artwork credit, Photoshop-template contact note and third-party notices.
- Standalone unsigned module ZIP with portable test instructions; no external converter.

### Verification and limitations

99 offline tests pass locally. Local development logs show successful height/terrain
exports and height import. Latest UI/language refinements and another-PC operation
still require live acceptance. Only normal Crusader 1.41 editor properties (menu 17)
are integrated. Not a signed secure-build release; dependency activation is required.
Stable publication also awaits the attribution/license checks listed in CREDITS.md.
